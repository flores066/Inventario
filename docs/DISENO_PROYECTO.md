# Diseño y análisis del proyecto Less Perfum

## 1. Propósito y alcance

Less Perfum es una tienda web de fragancias con catálogo público, cuentas de clientes, carrito y pedidos persistentes, integración de pagos Wompi y dos áreas operativas: administración y recepción de inventario por proveedores. Aunque el repositorio se llama Inventario, el producto que implementa es una solución de comercio electrónico para la marca Less Perfum.

Este documento describe la arquitectura y el diseño que existen en el código inspeccionado. No presenta como terminadas funciones que solo aparecen en textos promocionales o páginas estáticas.

## 2. Vista general de arquitectura

```mermaid
flowchart LR
    Visitor[Cliente / administrador / proveedor]
    Browser[Navegador<br/>HTML + CSS + JavaScript]
    Express[Servidor Express<br/>backend/server.js]
    Mailer[Servicio de correo<br/>backend/mailer.js]
    DB[(PostgreSQL<br/>usuarios, catálogo, carritos,<br/>pedidos e inventario)]
    Google[Google Identity Services]
    Turnstile[Cloudflare Turnstile]
    Wompi[Checkout alojado y eventos Wompi]
    Gmail[Gmail SMTP]
    Images[Unsplash CDN]
    StaticCDN[Google Fonts / Bootstrap CDN]

    Visitor --> Browser
    Browser -->|HTTP /api/* y archivos estáticos| Express
    Express -->|pg, SQL parametrizado| DB
    Express -->|validación de ID token| Google
    Browser -->|desafío CAPTCHA| Turnstile
    Express -->|Siteverify| Turnstile
    Express -->|creación y validación de pedido| Wompi
    Wompi -->|webhook firmado| Express
    Express -->|plantillas HTML de correo| Mailer
    Mailer -->|Nodemailer| Gmail
    Browser --> Images
    Browser --> StaticCDN
```

### Capas reales

1. **Presentación:** páginas HTML en `frontend/`, estilos en `frontend/css/` y scripts de navegador en `frontend/js/`. No hay framework SPA: son documentos HTML tradicionales con JavaScript que consume la API usando `fetch`.
2. **Aplicación y API:** un servidor Express en `backend/server.js` sirve los archivos estáticos y define las rutas, validaciones, sesiones, reglas de negocio, consultas SQL y llamadas a proveedores externos. No existe una separación física por controladores, servicios y repositorios.
3. **Persistencia:** PostgreSQL es la fuente persistente para cuentas, productos, carritos, pedidos, pagos y movimientos de inventario. La configuración de conexión se proporciona mediante `DATABASE_URL`.
4. **Integraciones:** Google Identity Services, Cloudflare Turnstile, Gmail mediante Nodemailer, Wompi y recursos gráficos de Unsplash. Google Fonts, Bootstrap e iconos se cargan desde CDN.

### Límites del sistema

- La aplicación y la API se despliegan juntas desde el mismo proceso Node/Express.
- La tienda no conserva datos de tarjetas: el formulario de pago se envía al checkout alojado de Wompi.
- PostgreSQL centraliza las operaciones de catálogo, identidad, inventario y ventas; no se identificó una cola de mensajes ni un servicio separado.
- `backend/database/data.sql` es el esquema canónico. El `data.sql` de la raíz actúa como entrada compatible de `psql` que incluye el archivo canónico.

## 3. Mapa funcional y páginas

Hay 12 páginas HTML: seis en la raíz de `frontend/` y seis bajo `frontend/formularios/`.

| Página                                       | Función                                                                                                                          |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `frontend/index.html`                       | Tienda: portada, categorías, destacados, ofertas, selección de nicho, búsqueda, ficha rápida, favoritos en memoria y carrito. |
| `frontend/checkout.html`                    | Datos de entrega, resumen con IVA y envío, inicio de pago Wompi y consulta del estado al regresar.                               |
| `frontend/account.html`                     | Perfil, carrito asociado a la cuenta, historial de compras y descarga de facturas de pedidos pagados.                             |
| `frontend/admin.html`                       | Panel protegido con indicadores, productos, clientes, pedidos y recepciones registradas por proveedor.                            |
| `frontend/supplier.html`                    | Portal protegido para consultar existencias, registrar entregas y revisar los últimos movimientos propios.                       |
| `frontend/help.html`                        | Información estática de fragancias, envíos, cambios y preguntas frecuentes.                                                    |
| `frontend/formularios/login.html`           | Inicio con correo y contraseña o Google; entrada común para los roles.                                                          |
| `frontend/formularios/register.html`        | Registro, CAPTCHA, preferencias de boletín, verificación por código y flujo de registro Google.                                |
| `frontend/formularios/address.html`         | Alta/edición de dirección y ciudad del cliente.                                                                                 |
| `frontend/formularios/forgot-password.html` | Formulario visual de recuperación; actualmente solo muestra un `alert`, no inicia un restablecimiento real.                    |
| `frontend/formularios/terms.html`           | Texto estático de términos y condiciones.                                                                                       |
| `frontend/formularios/privacy.html`         | Texto estático de privacidad.                                                                                                    |

### Recorridos principales

**Compra:** catálogo → carrito persistente → inicio de sesión/registro → captura y validación de datos de entrega → creación transaccional del pedido y reserva de stock → redirección al checkout Wompi → notificación firmada del proveedor → actualización del pago/pedido → historial y factura PDF.

**Registro convencional:** formulario + Turnstile → contraseña protegida con bcrypt → cuenta inactiva y código de seis dígitos almacenado como hash → envío de correo → verificación en un máximo de 15 minutos → cuenta activa y sesión.

**Registro/inicio con Google:** token de Google verificado en el servidor; cookie CSRF para la solicitud; si es una cuenta nueva, perfil pendiente firmado de corta duración, CAPTCHA y captura de datos faltantes.

**Recepción de inventario:** proveedor autenticado elige productos activos e indica cantidades → transacción bloquea y actualiza productos → registra movimientos con referencia, notas, fecha y proveedor → los cambios se reflejan en catálogo y panel administrativo.

**Administración:** la cuenta de administrador se configura por entorno, no como rol de usuario persistido; el panel resume ventas confirmadas y permite administrar catálogo, clientes y estados válidos de pedidos.

## 4. API y responsabilidades del servidor

Las 31 rutas HTTP encontradas se concentran en `backend/server.js`:

| Dominio            | Rutas                                                                                                                                                                                                                                                                                                                                            |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Salud y catálogo  | `GET /api/health`, `GET /api/products`, `GET /api/perfume-images`                                                                                                                                                                                                                                                                          |
| Autenticación     | `GET /api/auth/captcha/config`, `POST /api/auth/register`, `POST /api/auth/resend-code`, `POST /api/auth/verify-email`, `POST /api/auth/login`, `GET /api/auth/google/config`, `POST /api/auth/google`, `GET /api/auth/google/pending`, `POST /api/auth/google/register`, `GET /api/auth/session`, `POST /api/auth/logout` |
| Perfil del cliente | `GET /api/account/summary`, `PUT /api/account/address`                                                                                                                                                                                                                                                                                       |
| Administración    | `GET /api/admin/session`, `POST /api/admin/logout`, `GET /api/admin/summary`, `PUT /api/admin/customers/:id/status`, `POST /api/admin/products`, `PUT /api/admin/products/:id`, `PUT /api/admin/orders/:id/status`                                                                                                                 |
| Proveedor          | `GET /api/supplier/summary`, `POST /api/supplier/receipts`                                                                                                                                                                                                                                                                                   |
| Carrito            | `GET /api/cart`, `PUT /api/cart`                                                                                                                                                                                                                                                                                                             |
| Compra y pago      | `POST /api/orders`, `GET /api/orders/:id/status`, `GET /api/orders/:id/invoice`, `POST /api/payments/wompi/events`                                                                                                                                                                                                                       |

`frontend/js/main.js`, `login.js`, `register.js`, `account.js`, `address.js`, `checkout.js`, `admin.js` y `supplier.js` consumen estos dominios. `backend/mailer.js` centraliza plantillas de correo y `backend/database/data.sql` define tablas e índices.

## 5. Datos y reglas de negocio

El esquema contiene 11 tablas:

| Tabla                      | Responsabilidad / relación                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `usuarios`               | Identidad, correo, contraseña hasheada, teléfono, estado, rol cliente/proveedor, vínculo Google, boletín y fecha. |
| `clientes`               | Perfil de cliente y dirección/ciudad; relación 1:1 con `usuarios`.                                                |
| `proveedores`            | Perfil operativo y estado del proveedor; relación 1:1 con `usuarios`.                                              |
| `categorias`             | Catálogo de categorías únicas. Incluye mujer, hombre, nicho, árabe y oferta.                                      |
| `productos`              | Marca, nombre, precio, precio anterior, stock, imagen, insignias, género, categoría y disponibilidad.               |
| `carritos`               | Carrito identificado por UUID, asociado opcionalmente a usuario.                                                      |
| `carrito_detalles`       | Productos y cantidades del carrito; clave compuesta carrito/producto.                                                 |
| `ordenes`                | Cliente, datos de entrega, estados de pedido/pago, referencias Wompi, reserva y valores monetarios.                   |
| `orden_detalles`         | Copia histórica del nombre, marca y precio por línea de pedido.                                                     |
| `codigos_verificacion`   | Hash del código, expiración e intentos; relación 1:1 con usuario pendiente.                                        |
| `movimientos_inventario` | Recepciones auditables: proveedor, producto, cantidad, referencia, notas y fecha.                                     |

Relaciones clave: una categoría contiene muchos productos; una orden contiene varios detalles; un carrito contiene varias líneas; cada recepción relaciona un proveedor con un producto. Los detalles de orden conservan nombres y precios históricos aunque el catálogo cambie.

**Reglas observadas:** precios y cantidades no negativos; cantidad de línea positiva; correo único; cuentas con estado activo/inactivo; el pedido maneja estados de pedido y pago separados; una reserva vence a las 24 horas. El servidor descuenta stock en la transacción que crea el pedido y lo restaura al vencer o cuando Wompi rechaza/cancela el pago. El proceso de limpieza de reservas se programa cada minuto mientras el servidor está activo. IVA configurado como 19% y costo de envío fijo de COP 20.000 para pedidos.

El administrador obtiene una identidad a partir de `ADMIN_EMAIL`/`ADMIN_PASSWORD`; no es un rol permitido por el `CHECK` de `usuarios.rol`. El inicio crea la sesión administrativa desde configuración. Al iniciar el backend, `provisionSupplierAccount()` crea o actualiza la cuenta configurada del proveedor.

## 6. Diseño de interfaz y lenguaje visual

El diseño combina una tienda pública editorial y oscura con páginas operativas claras. La idea visual es premium, con carbón, dorado y fotografía de fragancias, pero **los colores no están centralizados en un solo sistema global**: cada conjunto de páginas define sus propios tokens y existen pequeñas variaciones de dorado, fondos y tipografía. Las tablas siguientes registran lo que efectivamente aparece en los CSS; no significan que todas las páginas usen simultáneamente cada tono.

### Paleta observada en el sitio público

Origen principal: `frontend/css/styles.css`.

| Token | Hex | Uso visual observado |
|---|---|---|
| `--dark` | `#0f0d0b` | Carbón principal: anuncios, footer y áreas oscuras. |
| `--dark-2` | `#1a1714` | Superficie oscura secundaria. |
| `--dark-3` | `#252119` | Superficie oscura elevada. |
| `--gold` | `#b8965a` | Acento de marca, enlaces y detalles. |
| `--gold-light` | `#d4b483` | Texto/acentos dorados claros sobre fondo oscuro. |
| `--gold-pale` | `#f5ede0` | Dorado muy claro para fondos o detalles suaves. |
| `--mid` | `#4a4540` | Texto secundario sobre fondos claros. |
| `--muted` | `#8a8078` | Texto de menor jerarquía. |
| `--light` | `#f8f4ef` | Superficie cálida clara. |
| `--white` | `#ffffff` | Fondo de contenido y contraste. |
| Acento de WhatsApp | `#25D366` | Botón flotante de contacto; excepción al dorado. |

### Paletas de otras áreas

| Área / archivo | Tokens y códigos principales | Aplicación |
|---|---|---|
| Inicio de sesión y registro (`login.css`, `register.css`) | carbón `#0e0d0b`; capas `#161410`, `#1f1c17`, superficie `#252117`; dorado `#b89a60`, claro `#d4b97a`; texto `#e8e0d0`; error `#c0574a`; borde dorado translúcido `rgba(184,154,96,0.2)`. | Formularios oscuros a dos columnas: imagen con velo oscuro a la izquierda y formulario a la derecha. |
| Dirección (`address.css`) | fondo `#faf8f5`; panel oscuro `#0f0f0f`; oro `#c5a059`, hover `#b08c46`; texto `#1a1a1a`; secundario `#666666`; línea `#e2e2e2`; error `#a7473d`; éxito `#3d7a47`. | Formulario claro con marca dorada y panel visual oscuro. |
| Cuenta y proveedor (`account.css`, `supplier.css`) | papel `#f7f6f2`; tinta `#292720`; texto secundario `#89867d`; oro `#a7844d`; líneas `#e9e6df`; foco `#c3a36b`; fondo de estado suave `#f3efe6`. | Vistas operativas claras con tarjetas blancas, bordes ligeros, banners café/dorados y controles discretos. |
| Administración (`admin.css`) | papel `#f7f7f4`; tinta `#25231f`; oro `#b89357`, oro oscuro `#8d6a35`; línea `#eae8e2`; éxito `#2f8c64`; error `#b4544d`; foco `#c3a36b`. | Dashboard de alta densidad: sidebar blanca, métricas en tarjetas, tablas y estados semánticos. |
| Checkout (`checkout-auth.css` + `styles.css`) | hereda la base clara/oscura de la tienda; tarjeta `#ffffff`; feedback beige `#f7f0e5`, texto `#59451f`; campos de solo lectura `#f7f5f1`. | Resumen y formulario de entrega con superficies claras y aviso de seguridad. |
| Correo (`backend/mailer.js`) | carbón `#0f0e0c`, panel `#181613`, encabezado `#141210`, dorado `#c9a96e`, texto claro `#e8e2d5`. | Plantillas HTML con identidad oscura y dorada. |

### Tipografía y jerarquía

- **Cormorant Garamond:** títulos editoriales, nombre de marca y frases aspiracionales de la tienda y formularios de autenticación.
- **Jost:** cuerpo, navegación, etiquetas y controles de las páginas principales y formularios.
- **Inter / Segoe UI / Arial:** interfaz de cuenta, administración y proveedor; sus encabezados usan Georgia/Times en vez de Cormorant.
- **Bootstrap Icons 1.13.1:** iconografía de acciones y navegación; Bootstrap 5.3.3 se carga en la página de inicio.
- **Jerarquía típica:** títulos serif grandes; etiquetas de sección cortas, en mayúsculas y con tracking; cuerpo sans; textos auxiliares en tonos muted; acciones principales con alto contraste.

### Componentes, composición e interacción

- **Tienda:** barra de anuncio, navegación sticky, hero fotográfico con cambio de diapositivas, secciones de categorías/marcas/productos, chips de filtros, tarjetas con precio e insignias, búsqueda superpuesta, menú móvil, modal de producto, selector de cantidad, mini carrito lateral y notificaciones toast.
- **Autenticación:** composición split con imagen a pantalla completa en un lado y formulario en el otro; overlay oscuro para legibilidad; campos, feedback, medidor visual de contraseña, CAPTCHA y acceso Google.
- **Cuenta:** cabecera compacta, banner de bienvenida, columnas de perfil/carrito y tarjetas de pedidos.
- **Administración:** sidebar con secciones y contadores, barra superior sticky, tarjetas de indicadores, tablas con cabecera fija y herramientas de búsqueda; sidebar se convierte en menú móvil.
- **Proveedor:** cabecera de identidad, banner de bienvenida, formulario de recepción y tablas de existencias/historial.
- **Checkout:** panel central de datos de entrega y resumen lateral; muestra el destino de pago externo y nota de seguridad.
- **Forma y superficie:** tarjetas blancas con borde fino y sombra suave en áreas administrativas; esquinas mayormente entre 7–14 px, y más redondeadas en banners y diálogos; las páginas de autenticación mantienen esquinas casi rectas para un aspecto editorial.
- **Fotografía:** fragancias como elemento protagonista, con overlay oscuro donde el texto va encima. Se usan URLs externas de Unsplash y una imagen de categoría de otro CDN.
- **Movimiento:** transiciones y animaciones de hero/revelado; administración y proveedor incluyen reglas `prefers-reduced-motion` para reducir movimiento.

### Adaptabilidad y accesibilidad visual

- La tienda define ajustes responsive alrededor de 1100, 900 y 600 px.
- Administración adapta la cuadrícula alrededor de 1180, 850 y 600 px; a tamaños pequeños la navegación lateral pasa a menú desplegable.
- Cuenta ajusta columnas en 720 y 440 px; proveedor en 600 px; dirección y login en 768 px; registro en 900, 768 y 480 px.
- Las vistas operativas establecen ancho mínimo cercano a 320 px y reorganizan tarjetas/formularios a una columna en móvil. Las tablas pueden desplazarse horizontalmente.
- Cuenta, administración y proveedor muestran un foco visible de 3 px (`#c3a36b`).
- Para una nueva presentación o actualización visual conviene mantener contraste suficiente, no depender únicamente del color para comunicar estados y comprobar foco/lectura en móvil. No se midieron ratios WCAG en este análisis.

### Cómo explicar los requisitos de color

- **¿Por qué carbón y dorado?** Son los colores dominantes declarados por la propia interfaz y el correo; juntos sostienen la identidad premium de perfumería. El carbón da profundidad visual y el dorado se reserva principalmente para acentos.
- **¿Cuál es el color principal exacto?** En la tienda es `#0f0d0b` para carbón y `#b8965a` para oro. Login/registro usan `#0e0d0b` y `#b89a60`. Las vistas de administración usan fondos claros y oro `#b89357`/`#a7844d`.
- **¿El sitio usa un único tema?** No. Tiene una identidad común, pero los CSS de páginas independientes repiten tokens con valores ligeramente diferentes. No hay un archivo de tokens global compartido entre todas las vistas.
- **¿El oro se usa en todo el fondo?** No: se usa como acento en marca, etiquetas, enlaces y foco. Los fondos principales son carbón en tienda/autenticación y blanco cálido/papel en cuenta, proveedor y administración.
- **¿Los colores de estado son los mismos que los de marca?** No necesariamente. Éxito y error usan verdes/rojos semánticos, por ejemplo `#3d7a47` y `#a7473d` en dirección o `#2f8c64` y `#b4544d` en administración.
- **¿Son requisitos funcionales o una decisión estética?** Son decisiones visuales existentes en CSS; los HEX documentados sirven para describir la implementación. Si se desea un rediseño uniforme, se deben acordar tokens comunes antes de cambiar las hojas.

### Recomendación visual para las diapositivas

Para representar fielmente la marca, usar carbón `#0f0d0b` o blanco cálido como fondo, dorado `#b8965a` para títulos cortos, líneas e iconos, y texto claro/oscuro de alto contraste. Mostrar los otros valores como variaciones reales por pantalla, no como una falsa paleta única. Usar Cormorant Garamond en títulos, Jost/una sans legible en cuerpo y fotografías con overlay cuando el texto se superponga.

El carrito se guarda en PostgreSQL y se localiza por una cookie UUID `httpOnly`. Los favoritos, en cambio, solo viven en un `Set` de JavaScript durante la sesión de la página: no se conservan al recargar ni se sincronizan con la cuenta.

## 7. Tecnologías y configuración

- **Servidor:** Node.js (el README requiere 20 o posterior), JavaScript CommonJS, Express 4.21.2.
- **Persistencia:** PostgreSQL 14 o posterior, cliente `pg` 8.13.1.
- **Seguridad/sesión:** bcrypt 5.1.1, jsonwebtoken 9.0.2, cookie-parser 1.4.7, Helmet 8.0.0, express-rate-limit 7.5.0.
- **Integraciones/librerías:** google-auth-library 11.3.3, Nodemailer 10.6.0, PDFKit 0.20.2, dotenv 16.4.7.
- **Cliente:** HTML, CSS y JavaScript nativo, Bootstrap 5.3.3 en la página principal, Bootstrap Icons 1.13.1, Google Fonts.
- **Ejecución:** `npm start` o `npm run dev`; Express sirve `frontend/` desde el mismo puerto (3000 por defecto).
- **Persistencia y despliegue:** esquema aplicable con `psql`; configuración local en `.env`; el servidor valida variables críticas, conexión a PostgreSQL y provisión de proveedor antes de escuchar.

La lista anterior refleja las versiones declaradas en `package.json`; el prefijo `^` permite resolver versiones compatibles posteriores al instalar. No se encontró script de test, build o lint en los scripts del paquete.

## 8. Controles y límites observados

### Controles implementados

- Cookies de sesión JWT `httpOnly`, `SameSite=Lax` y atributo `Secure` en producción.
- Verificación de rol en servidor para clientes, administración y proveedores; consulta del estado activo de cliente/proveedor.
- Hash de contraseñas de usuarios con bcrypt y factor 12.
- Consultas SQL parametrizadas y transacciones para registro, carrito, pedido, pagos y recepción de mercancía.
- Límites de frecuencia para autenticación, registro, códigos y pagos; límite de tamaño JSON.
- Helmet, validación de campos, propiedad del carrito/pedido y verificación del monto, moneda, entorno y firma del evento Wompi.
- Validación del CAPTCHA con Siteverify y comparación de hashes del código de correo con tiempo constante.
- Acceso a factura limitado al dueño del pedido pagado.

### Pendientes, brechas y discrepancias verificables

1. **Correo:** `README.md` y `API_INTEGRATIONS.md` describen Gmail API/OAuth con `GMAIL_REFRESH_TOKEN`; `backend/server.js` exige esas variables, pero `backend/mailer.js` construye Nodemailer con `GMAIL_SENDER` y `GMAIL_APP_PASSWORD`. Los mecanismos no coinciden y deben alinearse y probarse antes de dar por operativo el correo.
2. **Configuración de ejemplo:** al inspeccionar `.env.example` se encontraron valores que parecen credenciales reales, no solo marcadores de posición. No se reproducen aquí. Como ese archivo tiene cambios preexistentes en el árbol de trabajo, no se modificó; verificarlo, sustituir credenciales por placeholders y rotar cualquier secreto real antes de compartir o publicar.
3. **Recuperación de contraseña:** la vista existe, pero el script solo muestra una alerta; no hay ruta de recuperación ni tabla/token asociado en el backend/esquema.
4. **Favoritos y recompensas:** los favoritos no persisten en servidor y el esquema no muestra puntos de fidelidad; algunas frases de registro sugieren funciones que el código no implementa.
5. **Información comercial:** el banner principal anuncia envío gratis desde COP 150.000, mientras el servidor calcula envío fijo de COP 20.000. La página de ayuda afirma que el pago es simulado, pero existe un flujo Wompi real configurable. Los textos de catálogo, envíos, cambios, tracking y contactos no se traducen en módulos logísticos o de atención integrados en este código.
6. **Pruebas automatizadas:** no hay comando de test definido en `package.json`; esta revisión fue estática y no certifica el estado de cuentas de terceros ni pagos reales.

## 9. Ubicación del código principal

- [README.md](../README.md): instalación, operación y flujos descritos por el proyecto.
- [package.json](../package.json): comandos y dependencias.
- [backend/server.js](../backend/server.js): servidor, API y reglas de negocio.
- [backend/mailer.js](../backend/mailer.js): plantillas y envío de correo.
- [backend/database/data.sql](../backend/database/data.sql): esquema, índices y datos iniciales.
- [frontend/index.html](../frontend/index.html), [frontend/checkout.html](../frontend/checkout.html), [frontend/account.html](../frontend/account.html), [frontend/admin.html](../frontend/admin.html), [frontend/supplier.html](../frontend/supplier.html): principales pantallas.
- [API_INTEGRATIONS.md](../API_INTEGRATIONS.md): inventario de integraciones documentado, con la discrepancia de correo descrita arriba.
