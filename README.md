# El Rincón del Café — V9

Encargo de práctica de Kodarvia: landing de una cafetería de barrio ficticia en Tres Cantos (Madrid).

## Enlaces del proyecto

- Repositorio: https://github.com/carmenmiranda-max/el-rincon-del-cafe
- Previsualización: https://willowy-boba-4faf87.netlify.app/

## Cómo arrancar el proyecto

La aplicación está desarrollada con HTML, CSS y JavaScript, en un único archivo. No requiere instalar paquetes, configurar una base de datos ni ejecutar un proceso de compilación.

1. Descargar el archivo HTML editable del repositorio.
2. Abrirlo con un navegador moderno (por ejemplo, Chrome, Edge o Safari actualizado). Las imágenes originales de Unsplash requieren conexión a Internet.
3. Para alojar la web como página estática, guardar el HTML que se desea publicar como `index.html` en la raíz de la carpeta de publicación.

## Funcionalidades y cómo probarlas

- Navegación responsive y acceso a las secciones de carta, presentación y ubicación.
- Carta digital con categorías, fotografías, descripciones, precios y campos de alérgenos editables.
- Panel **Administrar cafetería**, disponible al final de la versión editable: permite modificar productos, nombre, textos, fotos, horarios, colores, tipografía y funcionalidades opcionales. Guardar los cambios dentro de cada apartado.
- Compresión de fotografías al incorporarlas desde el dispositivo (máximo de 1.100 píxeles en el lado mayor).
- Generador de QR: abrir «Código QR de la carta», introducir una URL pública válida, generar el QR y descargar el cartel PNG. El código dirige a la sección `#carta` de dicha URL.
- Configuración SEO: título, descripción, URL, indexación y datos estructurados opcionales. La demostración solicita no ser indexada por buscadores.
- Exportación: **Descargar copia editable** conserva la configuración y las fotografías incorporadas; **Descargar web pública** genera una copia sin el panel de administración. Guardar primero los formularios pendientes.

## Qué está simulado y limitaciones

- La cafetería, sus datos comerciales y su carta inicial son ficticios y se utilizan con fines de práctica. Los textos legales son modelos de demostración, no documentos definitivos de un negocio real.
- No existe servidor de aplicación, autenticación, base de datos compartida, sistema de pagos ni gestión automática de reservas. El editor es una herramienta local de demostración, no un panel privado seguro.
- Los cambios se guardan mediante `localStorage` del navegador en la edición editable. No se sincronizan entre dispositivos ni modifican el archivo alojado automáticamente. Para actualizar la web publicada es necesario exportar el HTML y volver a desplegarlo.
- Las opciones de WhatsApp, teléfono, correo y consultas de disponibilidad requieren datos de contacto válidos. El formulario de correo abre el cliente de correo del visitante; no hay servicio de envío propio.
- Las fotografías de ejemplo se cargan desde Unsplash. Los enlaces a servicios externos necesitan conexión. No se garantiza el posicionamiento en buscadores ni la compatibilidad con todas las versiones de navegador.

## Cómo reiniciar los datos de ejemplo

1. Abrir la versión editable.
2. Pulsar **Administrar cafetería** al final de la página.
3. En el panel, pulsar **Restaurar datos originales** y confirmar.
4. Se sustituyen las modificaciones locales por los datos iniciales de la plantilla (productos, datos del negocio, diseño y configuración).

Antes de restaurar, descargar una copia editable si se desean conservar las modificaciones. También es posible abrir el proyecto original en un perfil de navegador limpio para comprobar los datos sin las modificaciones locales. Restaurar los datos no altera el HTML publicado ni los datos del navegador de otros usuarios.

## Nota de entrega

La edición con administración se comparte como demostración académica pública con datos ficticios. Para una implantación comercial debe publicarse la copia pública, mantener el editor separado o protegido, verificar los datos reales del establecimiento y adaptar los textos legales y los servicios externos utilizados.
