# La Esquina Café

Landing page responsive de práctica para una cafetería ficticia. Proyecto estático en HTML, CSS y JavaScript nativo (sin dependencias ni compilación).

## Cómo arrancar
- Abre `index.html` en un navegador para revisar la página localmente.
- Para una vista local más fiable, ejecuta `python -m http.server 8000` desde esta carpeta y visita `http://localhost:8000`.

## Qué está simulado
- Nombre, dirección, horario, carta, productos y precios son datos ficticios.
- El enlace del mapa busca una dirección de ejemplo en Sevilla.
- Las fotografías se cargan desde Unsplash y requieren conexión a Internet.
- El formulario está preparado para Netlify Forms. En local no envía mensajes ni almacena datos.

## Cómo activar el envío real del formulario
1. Publica esta carpeta en Netlify (puedes arrastrar la carpeta o conectar un repositorio).
2. En la configuración del sitio, comprueba que Netlify Forms esté habilitado.
3. Tras el primer despliegue, envía un mensaje de prueba desde la web publicada y verifica que aparece en la sección Forms del panel de Netlify.
4. Si Netlify solicita verificar la detección del formulario, vuelve a desplegar el sitio.

## Cómo reiniciar los datos de ejemplo
No hay base de datos ni datos persistentes en esta demo. Para restaurar el ejemplo original, vuelve a subir los archivos originales del proyecto. Sustituye los datos ficticios directamente en `index.html`.

## Antes de usarla para un negocio real
Sustituye dirección, horarios, carta, precios y datos de contacto. Añade una política de privacidad adecuada y revisa los textos legales aplicables.
