Para realizar mi TFG divido el proyecto en **tres partes fundamentales**, que seguiré en el siguiente orden:

- **Desarrollo del Perfil de Investigador**: Facilitar a las personas autorizadas de esta web el acceso a una inteligencia artificial especializada en los vinos del Marco de Jerez, de modo que los investigadores puedan realizar preguntas muy específicas sobre temas centrados en las bodegas concretas de esta región. El enfoque será altamente personalizado y documental, no centrado en aspectos generales del vino, sino en lo que hace única a cada bodega: su historia, sus protagonistas, sus vinos y sus procesos singulares.

- **Desarrollo del Perfil Divulgativo**: Facilitar el aprendizaje del mundo de los vinos del Marco de Jerez de la Frontera a cualquier persona mediante la creación de una web en la que los usuarios puedan acceder a explicaciones visuales y esquemáticas de aspectos como los tipos de uva, sistemas de crianza, tipos de vinos, entre otros.

- **Redacción de la memoria**

---

# 1) Perfil Investigador: Construcción del sistema RAG

Un sistema RAG es un tipo de arquitectura de inteligencia artificial que combina modelos de lenguaje (como ChatGPT) con bases de datos o repositorios de información externos, para ofrecer respuestas más precisas y actualizadas.

He elegido este sistema para la necesidad del proyecto porque RAG permite combinar el poder de un modelo de lenguaje avanzado con información específica y actualizada sobre los vinos del Marco de Jerez, almacenada en una base de conocimiento propia. Así, el chatbot podrá responder preguntas muy específicas, reduciendo errores o invenciones típicas de este tipo de modelos, ya que la información se basará en documentos reales que se recuperarán y utilizarán como contexto.

---
## 1.1) Preparación del entorno

- Descargar Python
- Descargar el modelo DeepSeek-R1 con Ollama. 

## 1.2) Recopilación de documentos relevantes

Este paso es clave, ya que la calidad del sistema RAG depende directamente de la calidad, variedad y organización de los documentos que se le proporcionen. Estos documentos serán de distintos tipos con el objetivo de nutrir la base de datos con la máxima variedad posible de fuentes de información.

### 1.2.1) Documentos

Empiezo con los textos de las bodegas para ver su funcionamiento

## 1.3) Preprocesamiento del contenido

Este paso consiste en preparar los documentos para poder introducirlos en una base de datos vectorial más adelante.

### 1.3.1) Conversión del formato

Convertiré el formato de los documentos a .txt usando Adobe Acrobat y LovePDF para la lectura de los documentos pdf que no tienen texto seleccionable mediante OCR PDF. Para los documentos word mediante un scripts de Python se puede hacer de forma rápida para convertirlo en txt.

### 1.3.2) Limpieza del contenido

Se eliminan encabezados, pies de página repetidos, números de página. Se corrigen errores de OCR si los hubo. Se eliminan saltos de línea innecesarios o se uniforman. Automatizado con un script en Python.

### 1.3.3) Dividir en chunks los textos limpios

Partir tus archivos .txt en fragmentos (chunks) ni muy cortos ni muy largos, que mantengan el sentido y sean adecuados para generar embeddings.

Tamaño ideal: entre 300 y 500 palabras o 1000 y 1500 caracteres.

Usar sliding window con solapamiento, para mantener el contexto entre fragmentos. 

Usaré la herrmaienta Langchain, Biblioteca en Python orientada a sistemas RAG, permite hacer chunking por número de tokens, por párrafos, por títulos,  etc. Tiene integración directa con bases vectoriales y LLMs.

Instalar Langchain en Python "pip install langchain tiktoken" y ejecutar un script de python para hacer el chunking.

Luego habrá que guardar los chunks en un archivo .json para no repetir el proceso cada vez, esto también está incluido en el script.


