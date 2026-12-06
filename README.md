# ANALIZADOR INTELIGENTE DE DOCUMENTOS CON IA

Made with NLP models through Transformers.js https://huggingface.co/docs/transformers.js/index
Used pdfjs for text extraction

Models used:
- Falconsai/text_summarization
- onnx-community/tinyroberta-squad2-ONNX

pdfToText function from here https://stackoverflow.com/a/75944374

# HOW TO USE
- npm install
- npx vite

# ASSIGNMENT
# 📄🤖 ANALIZADOR INTELIGENTE DE DOCUMENTOS CON IA

## 1. 🎯 Contexto del problema

Actualmente, las personas manejan una gran cantidad de documentos digitales, como informes, manuales, reglamentos, artículos y trabajos académicos. Revisar manualmente toda esta información puede consumir mucho tiempo y dificultar la identificación de los aspectos más importantes.

Una empresa de desarrollo de software desea implementar una aplicación web que utilice Inteligencia Artificial para facilitar el análisis de documentos digitales, permitiendo obtener resúmenes, identificar información relevante y responder preguntas sobre su contenido.

Para ello, se solicita desarrollar un **Analizador Inteligente de Documentos**, que permita cargar archivos y procesar su contenido mediante herramientas de Inteligencia Artificial.

## 2. 🎯 Objetivo general

Desarrollar individualmente una aplicación web que utilice Inteligencia Artificial para analizar documentos digitales, generar resúmenes automáticos, identificar información relevante y responder preguntas relacionadas con su contenido.

## 3. 📌 Objetivos específicos

- 📂 Implementar una interfaz web para cargar documentos digitales.
- 🔍 Extraer el texto contenido en archivos PDF o TXT.
- 🤖 Integrar un servicio o modelo de Inteligencia Artificial.
- 📝 Generar resúmenes automáticos.
- ❓ Implementar un sistema de preguntas y respuestas sobre el documento.
- 🏷️ Identificar palabras clave e información relevante.
- 💻 Diseñar una interfaz intuitiva y adaptable.

## 4. ⚙️ Requerimientos funcionales

La aplicación deberá implementar las siguientes funcionalidades:

### 1. 📂 Carga de documentos

- Permitir seleccionar documentos desde el equipo.
- Admitir archivos PDF y TXT como mínimo.
- Mostrar el nombre del archivo seleccionado.

### 2. 🔍 Extracción de contenido

- Extraer el texto del documento seleccionado.
- Mostrar una vista previa del contenido.
- Validar que el documento contenga información procesable.

### 3. 📝 Generación de resúmenes

- Utilizar IA para generar un resumen automático.
- Identificar las ideas principales.
- Presentar el resultado de manera organizada.

### 4. ❓ Preguntas sobre el documento

- Permitir que el usuario escriba preguntas relacionadas con el contenido.
- Utilizar IA para analizar el documento y responder.
- Mostrar respuestas basadas en la información disponible.

### 5. 🏷️ Identificación de información relevante

- Extraer palabras clave y conceptos importantes.
- Identificar fechas, nombres y datos relevantes cuando sea posible.
- Mostrar los resultados en una sección independiente.

### 6. 💻 Diseño de la aplicación

- Implementar una interfaz moderna y amigable.
- Incorporar botones para cargar, analizar y limpiar documentos.
- Organizar los resultados en secciones o paneles.

## 5. 🛠️ Tecnologías sugeridas

| Tecnología | Aplicación |
| --- | --- |
| HTML5 | Estructura de la página web. |
| CSS3 / Bootstrap | Diseño de la interfaz. |
| JavaScript | Funcionalidad e interacción. |
| PDF.js | Extracción de texto de documentos PDF. |
| IA generativa | Análisis, resúmenes y respuestas. |
| Git y GitHub | Control de versiones y publicación del proyecto. |

**Consideración:** Si se utiliza una API de IA, las credenciales deberán mantenerse protegidas en un servidor o backend, evitando exponerlas directamente en JavaScript del navegador.

## 6. 🚀 Actividades que deberá realizar el alumno

1. Analizar el problema y definir las funcionalidades de la aplicación.
2. Diseñar la estructura y la interfaz utilizando HTML y CSS.
3. Implementar la carga y extracción de texto de documentos.
4. Integrar un servicio de Inteligencia Artificial.
5. Desarrollar las funcionalidades de resumen y preguntas.
6. Realizar pruebas con diferentes documentos.
7. Publicar el código fuente en un repositorio de GitHub.
8. Elaborar el archivo README.md con las instrucciones de uso.
