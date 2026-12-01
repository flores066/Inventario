# Guía de exposición: Less Perfum

Guía de diapositivas para presentar el proyecto entre tres personas. La secuencia cubre el producto completo, su diseño, arquitectura, operación y límites comprobados. No asigna una sección ni diapositiva a una persona en particular; pueden distribuir la intervención como prefieran.

**Duración sugerida:** 12–15 minutos, más preguntas.  
**Formato sugerido:** 16 diapositivas, proporción 16:9.  
**Audiencia:** público académico o general con conocimientos básicos de aplicaciones web.

## Dirección visual de la presentación

- Fondo carbón `#0f0d0b` alternado con blanco cálido; dorado `#b8965a` para énfasis y líneas.
- Títulos con Cormorant Garamond; contenido con Jost o sans-serif legible.
- Usar fotografías de fragancias con buen contraste, capturas reales de la tienda/panel y diagramas simples.
- Mantener una idea principal por diapositiva; evitar bloques de texto. Los párrafos de “Guion” son notas para explicar, no contenido para proyectar.
- Incluir pie discreto “Less Perfum | Proyecto de tienda web” y numeración.
- No proyectar archivos `.env`, claves, tokens, contraseñas ni datos privados.

---

## Diapositiva 1 — Portada

**En pantalla**

- Less Perfum
- Tienda web para catálogo, compras y control de inventario
- Proyecto de comercio electrónico de fragancias

**Visual:** foto editorial de perfume, logo/nombre y acento dorado.  
**Guion:** Presentar Less Perfum como una aplicación full-stack para vender y administrar fragancias. El nombre del repositorio es Inventario, pero el producto desarrollado es una tienda Less Perfum.

## Diapositiva 2 — Problema y propósito

**En pantalla**

- Centralizar catálogo y disponibilidad.
- Permitir que clientes armen un carrito y gestionen sus pedidos.
- Conectar compra en línea con confirmación de pago.
- Registrar entradas de mercancía y facilitar la administración.

**Visual:** flujo “Catálogo → Compra → Operación”.  
**Guion:** Explicar que una tienda necesita coordinar la experiencia pública con operaciones internas: stock, clientes, pagos y pedidos. El sistema reúne esas capacidades sobre una API y una base común.

## Diapositiva 3 — Alcance del producto

**En pantalla**

- Tienda pública y catálogo.
- Registro e inicio de sesión.
- Perfil, carrito y compras.
- Panel de administración.
- Portal de proveedor.
- Checkout Wompi y factura PDF.
- Ayuda y páginas legales.

**Visual:** mosaico de seis capturas o iconos, distinguiendo clientes y operación.  
**Guion:** Recorrer brevemente las superficies visibles: tienda, área del cliente, administración y proveedor, además de autenticación, pago y soporte informativo.

## Diapositiva 4 — Diseño visual y experiencia

**En pantalla**

- Carbón `#0f0d0b` + dorado `#b8965a`; dorado claro `#d4b483`.
- Blancos cálidos `#f8f4ef` / `#f7f6f2` para pantallas operativas.
- Cormorant Garamond (titulares) + Jost (interfaz); Inter/Georgia en paneles.
- Fotografía, tarjetas, etiquetas y espacio editorial.
- Navegación adaptable, búsqueda, vista rápida y carrito lateral.

**Visual:** captura de `index.html` con muestras de color y las dos tipografías. Agregar una banda de paleta con HEX, mostrando carbón/dorado como identidad y fondos claros como variante de administración.  
**Guion:** El sistema visual comunica perfumería de alta gama. En la tienda, los tokens principales son carbón `#0f0d0b`, oro `#b8965a` y oro claro `#d4b483`; los formularios de login/registro tienen una variación cercana (`#0e0d0b` y `#b89a60`). Cuenta, administración y proveedor usan superficies claras para facilitar lectura de datos. No hay un tema centralizado: cada CSS conserva variaciones y conviene decirlo si preguntan por qué los HEX no son idénticos. Cormorant Garamond aporta el tono editorial y Jost se usa en navegación/controles. La tienda agrega hero rotativo, categorías, productos, ofertas, modal, favoritos temporales y carrito lateral.

## Diapositiva 5 — Cómo está construido

**En pantalla**

- Frontend: HTML, CSS y JavaScript nativo.
- Backend: Node.js + Express.
- Datos persistentes: PostgreSQL.
- El mismo servidor entrega páginas estáticas y API `/api/*`.

**Visual:** tres bloques en capas: navegador → Express → PostgreSQL.  
**Guion:** No es una SPA de React/Vue: cada vista es HTML independiente y sus scripts consumen el backend con `fetch`. Las reglas y rutas API están concentradas principalmente en `backend/server.js`.

## Diapositiva 6 — Mapa de arquitectura e integraciones

**En pantalla**

- Browser ↔ Express ↔ PostgreSQL.
- Google Identity Services: autenticación social.
- Cloudflare Turnstile: protección de registro.
- Wompi: checkout y eventos firmados.
- Gmail/Nodemailer: notificaciones de cuenta.
- Unsplash y CDN: imágenes, fuentes e iconos.

**Visual:** usar el diagrama Mermaid del documento [Diseño del proyecto](./DISENO_PROYECTO.md), redibujado como cajas y flechas.  
**Guion:** Separar qué opera el propio sistema y qué depende de proveedores externos. Wompi aloja el pago; la tienda no captura datos de tarjeta. Las integraciones requieren configuración y credenciales válidas para producción.

## Diapositiva 7 — Catálogo y compra

**En pantalla**

1. Explorar y filtrar fragancias.
2. Agregar unidades al carrito.
3. Validar sesión, dirección, ciudad y teléfono.
4. Crear pedido y reservar stock.
5. Continuar el pago en Wompi.

**Visual:** cinco etapas con iconos y una captura de checkout.  
**Guion:** El catálogo viene de PostgreSQL, se filtra por categoría/búsqueda y presenta precio, disponibilidad e insignias. El carrito también es persistente, no solo una lista en memoria.

## Diapositiva 8 — Pago, inventario y estados

**En pantalla**

- IVA configurado: 19%.
- Envío configurado en servidor: COP 20.000.
- Stock se descuenta al crear el pedido.
- Reserva vence tras 24 horas.
- Webhook Wompi firmado confirma o rechaza el pago.

**Visual:** ciclo de estados pendiente → pagado / rechazado / expirado; rama de retorno de unidades.  
**Guion:** La creación del pedido, detalle, decremento del inventario y vaciado del carrito se realizan dentro de una transacción. Si Wompi rechaza/cancela o la reserva expira, se reponen existencias. La conciliación usa el webhook, no solo la redirección del navegador.

## Diapositiva 9 — Cuentas y seguridad

**En pantalla**

- Registro con código de seis dígitos y CAPTCHA.
- Google sign-in con validación server-side.
- Contraseñas con bcrypt.
- Sesión JWT en cookie `httpOnly`.
- Roles cliente, administrador y proveedor.
- Límites de solicitudes y validaciones.

**Visual:** formulario de registro + insignias de seguridad.  
**Guion:** El registro convencional queda pendiente hasta validar el código enviado al correo. El backend controla permisos y vuelve a comprobar estado y propiedad de recursos. La cuenta administrativa proviene de configuración; la de proveedor se provisiona al iniciar.

## Diapositiva 10 — Perfil del cliente

**En pantalla**

- Datos de perfil y dirección de entrega.
- Carrito vinculado al iniciar sesión.
- Historial de hasta 50 pedidos.
- Estado del pedido y pago.
- Factura PDF disponible para pedido pagado.

**Visual:** mock/captura de `account.html` con una tarjeta de pedido.  
**Guion:** El cliente puede guardar dirección para agilizar el siguiente checkout y volver a la tienda sin perder el carrito. El servidor valida que la factura pertenezca a la cuenta y que el pago esté confirmado.

## Diapositiva 11 — Operación: administración

**En pantalla**

- Indicadores de catálogo, bajo stock, clientes, pedidos y ventas pagadas.
- Crear/editar productos y controlar su visibilidad.
- Activar/desactivar clientes.
- Consultar y actualizar estados permitidos de pedidos.
- Consultar recepciones del proveedor.

**Visual:** captura del panel `admin.html`, con áreas etiquetadas.  
**Guion:** El panel se nutre de la misma base que la tienda. Las acciones de estado validan reglas: por ejemplo, no se puede marcar como entregado un pedido cuyo pago no está confirmado.

## Diapositiva 12 — Operación: proveedor e inventario

**En pantalla**

- Consultar productos activos y existencias.
- Registrar cantidades recibidas.
- Guardar referencia y notas de entrega.
- Consultar historial reciente.
- Aumento de stock y movimiento en una transacción.

**Visual:** captura del portal `supplier.html` más una flecha de entrada de mercancía.  
**Guion:** El proveedor tiene un portal separado. Cada entrada se asocia a producto y proveedor con fecha y referencia; administración también puede consultar el historial de recepciones.

## Diapositiva 13 — Modelo de datos

**En pantalla**

- Usuarios ↔ perfiles cliente/proveedor.
- Categorías → productos.
- Usuarios → carritos → líneas de carrito.
- Usuarios → pedidos → detalles.
- Proveedor + producto → movimientos de inventario.
- Código de verificación asociado a usuario.

**Visual:** diagrama ER simplificado basado en la tabla de entidades de `DISENO_PROYECTO.md`.  
**Guion:** PostgreSQL es la fuente de persistencia. Los detalles del pedido conservan el nombre, marca y precio de la compra, para que el historial no dependa de cambios futuros al catálogo.

## Diapositiva 14 — Herramientas, ejecución y configuración

**En pantalla**

- Node.js 20+ y PostgreSQL 14+.
- Express 4, `pg`, bcrypt, JWT, Nodemailer y PDFKit.
- `npm install` → configurar `.env` → aplicar `backend/database/data.sql` → `npm start`.
- URL local predeterminada: `http://localhost:3000`.

**Visual:** terminal simplificada con los cuatro pasos; usar valores ficticios.  
**Guion:** El servidor exige datos esenciales como base, secreto de sesión y credenciales administrativas, verifica conectividad y prepara la cuenta del proveedor antes de comenzar a escuchar. Nunca incluir secretos reales en una presentación.

## Diapositiva 15 — Estado real y aspectos por completar

**En pantalla**

- Recuperación de contraseña: pantalla demostrativa, sin flujo backend.
- Favoritos: se conservan solo mientras está abierta la página.
- Correo: manuales y configuración hablan de OAuth, el mailer usa contraseña de aplicación SMTP.
- Algunas promesas de ayuda/marketing no están conectadas a servicios logísticos.
- No hay script automatizado de pruebas en `package.json`.

**Visual:** lista “Implementado / Por alinear” con iconografía discreta.  
**Guion:** Diferenciar lo construido de lo que solo se anuncia o representa visualmente. También hay textos que se contradicen: la ayuda menciona pago simulado pese a que existe integración Wompi, y el envío promocional no coincide con el costo fijo que calcula el servidor. Son temas que deben verificarse antes de presentar la aplicación como operación de producción.

## Diapositiva 16 — Cierre y demostración

**En pantalla**

- Una experiencia conectada desde catálogo hasta operación.
- Datos persistentes y responsabilidades separadas por rol.
- Próximo paso: alinear configuración/documentación y completar funciones pendientes.
- Preguntas

**Visual:** recorrido en vivo sugerido: catálogo → cuenta → checkout (sin completar cobro real) → panel proveedor/admin.  
**Guion:** Resumir que la propuesta integra venta digital y control operativo con una arquitectura sencilla de un solo servidor y PostgreSQL. Para la demo, emplear entorno local y sandbox; no mostrar credenciales ni realizar pagos reales.

---

## Preparación previa

- Revisar que PostgreSQL esté activo y que la base local tenga el esquema.
- Probar en local el registro, la sesión, catálogo, carrito y paneles con cuentas de prueba.
- Para pago, usar exclusivamente Wompi sandbox y explicar que el webhook debe ser alcanzable para validar el recorrido completo.
- No asumir que Gmail, Google o Turnstile funcionan hasta probarlos con credenciales válidas.
- Preparar capturas de respaldo si alguna integración externa no está disponible.
- Mantener oculta cualquier terminal o archivo que pueda revelar `.env` o credenciales.
- Aclarar que el material describe el código revisado; no afirma aprobación de comercio, cobros reales ni despliegue en producción.

## Fuentes del proyecto

- [Diseño y análisis del proyecto](./DISENO_PROYECTO.md)
- [README de instalación y operación](../README.md)
- [API e integraciones documentadas](../API_INTEGRATIONS.md)
- [Servidor Express](../backend/server.js)
- [Esquema PostgreSQL](../backend/database/data.sql)
- [Tienda](../frontend/index.html)
- [Administración](../frontend/admin.html)
- [Portal del proveedor](../frontend/supplier.html)
