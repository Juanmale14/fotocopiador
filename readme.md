📄 FOTOCOPIATOR: Gestión de Órdenes de Impresión Web
🚀 Descripción del Proyecto
FOTOCOPIATOR es una aplicación web frontend (un único archivo HTML autocontenido) diseñada para simular la gestión y el envío de órdenes de impresión para múltiples documentos. Su principal objetivo es proporcionar una interfaz de usuario intuitiva para configurar parámetros clave de impresión (copias, color, doble cara) antes de "enviar" la orden.
Dada la restricción de que el navegador no puede controlar directamente las configuraciones de una impresora física, esta aplicación se enfoca en la lógica de gestión de archivos y el flujo de trabajo, simulando el proceso de envío y moviendo los documentos a un historial.
🌟 Características

HTML Autocontenido: Toda la lógica, estilo (CSS) y funcionalidad (JavaScript) reside en un único archivo index.html.


Drag & Drop: Interfaz moderna para arrastrar y soltar archivos (simulados) fácilmente.


Configuración por Documento: Permite ajustar individualmente el número de copias (1-500), el modo de color (Blanco y Negro/Color) y el formato (Una Cara/Doble Cara) para cada archivo pendiente.


Flujo de Confirmación: Antes de la "impresión", se muestra un resumen de la orden y se pide confirmación.


Historial Persistente (en sesión): Los documentos procesados se mueven al apartado de "Historial de Impresiones" con todos sus datos.


Diseño Colorido e Intuitivo: Interfaz limpia con gradientes y estilos modernos.

🛠️ Tecnología
Componente	Descripción
Estructura	HTML5
Estilo	CSS Interno
Funcionalidad	JavaScript Interno (DOM Manipulation)
Backend	N/A (Pura aplicación frontend)
💻 Instalación y Uso
Dado que FOTOCOPIATOR es un archivo HTML autocontenido, no requiere servidor ni instalación compleja.

Clonar el repositorio (o descargar el archivo index.html).


Abrir el archivo index.html directamente en tu navegador web preferido (Chrome, Firefox, Edge, etc.).

La aplicación se ejecutará de inmediato.
💡 Cómo Funciona la "Impresión"
Debido a las limitaciones de seguridad del navegador:

Al pulsar "¡Mandar a Imprimir!", la aplicación primero confirma los parámetros seleccionados por el usuario.


Tras la confirmación, los documentos se mueven lógicamente al historial y se dispara la función estándar window.print().


El usuario es advertido de que debe configurar manualmente los parámetros de copias, color y doble cara en la ventana de diálogo de impresión que aparecerá, ya que JavaScript no puede forzar estas configuraciones a la impresora física.

📂 Estructura de Archivos
/fotocopiator-repo
├── index.html    # El archivo principal y único de la aplicación.
└── README.md     # Este archivo de documentación.
👥 Contribución
¡Las contribuciones son bienvenidas! Si deseas mejorar el estilo, añadir características (como almacenamiento local con localStorage) o refactorizar el código:

Haz un Fork del proyecto.


Crea una rama para tu característica (git checkout -b feature/AmazingFeature).


Haz Commit de tus cambios (git commit -m 'Add some AmazingFeature').


Empuja la rama (git push origin feature/AmazingFeature).


Abre un Pull Request.


© 2024 - Creado por Juan Manuel López Esparrell
