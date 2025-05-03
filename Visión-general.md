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

- Descargar Python y crear un entorno virtual. Ya que Python es ideal para desarrollar un sistema RAG (Retrieval-Augmented Generation) debido a su amplia adopción en la comunidad de inteligencia artificial y su ecosistema robusto de bibliotecas especializadas.
- Descargar el modelo Meta Llama 3 8B Instruct con Ollama . Ya que este modelo ha sido afinado específicamente para tareas de conversación y generación de texto basada en recuperación de información, lo que lo hace ideal para tus necesidades.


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

## 1.4) Generar embeddings y moverlos a la base de datos vectorial

Los embeddings son representaciones numéricas (vectores) de un texto que capturan su significado.
En lugar de trabajar con palabras o frases como texto plano, los modelos de IA convierten esas frases en vectores (listas de números), que luego se pueden comparar fácilmente.

Para esto voy a usar sentence-transformers, una biblioteca de Python que te permite convertir frases, párrafos o textos enteros en embeddings. Es fácil de usar y compatible con LangChain y ChromaDB, que será la base de datos vectorial que usaré.

He utilizado el modelo de embeddings de sentence transformers: "intfloat/multilingual-e5-large". He elegido este por su capacidad para generar embeddings de alta calidad que capturan las sutilezas semánticas del lenguaje, facilitando una recuperación de información más precisa y relevante.

Necesitamos una base de datos vectorial para guardar embeddings eso no se puede hacer bien con bases de datos normales (como MySQL o SQLite), porque esas trabajan con palabras exactas o consultas estructuradas. 

La pregunta del usuario también se convierte en un vector, entonces la base busca los vectores más parecidos y así encuentra los chunks más relevantes, aunque no contengan exactamente las mismas palabras.

He decidido usar ChromaDB porque es una base de datos local, ligera y de fácil implementación, ideal para un entorno de desarrollo como el de un Trabajo de Fin de Grado. A diferencia de soluciones más complejas como Pinecone, ChromaDB no requiere conexión a internet ni configuración de servicios externos, lo que permite mantener todos los datos y operaciones en el entorno local, garantizando mayor control, privacidad y sencillez. Además, su integración nativa con bibliotecas como sentence-transformers y LangChain la convierte en una herramienta eficiente y accesible para construir sistemas de recuperación aumentada por generación (RAG) sin necesidad de infraestructura adicional.

"pip install chromadb sentence-transformers"

Para generar los embeddings a partir de los chunks y meterlos en la base de datos todo esto se hace en un script de Python

## 1.5) Recuperación Aumentada

Ahora es el momento de probar si el modelo descargado de Deepseek usando el contexto de la base de datos vectorial puede responder a la pregunta que se le haga sobre estos documentos de forma mas correcta. Esto se hara mediante un script en python que:

1 - Pregunta al usuario.

2 - Busca los NUM_CHUNKS más relevantes en la base de datos vectorial.

3 - Construye un prompt RAG (pregunta + contexto).

4 - Llama a DeepSeek localmente usando Ollama.

5 - Muestra la respuesta final.