## **1. Funcionamiento General del Chatbot en el TFG**  

El chatbot servirá como **asistente especializado en vinos del Marco de Jerez**, permitiendo a los investigadores hacer preguntas y obtener respuestas basadas en información estructurada. Su funcionamiento se basará en **Deepseek AI** y un enfoque de **RAG (Retrieval-Augmented Generation)** para mejorar la precisión de las respuestas.  

---

## **2. Flujo de Funcionamiento del Chatbot**  

1️⃣ **El usuario (investigador) escribe una pregunta** en la interfaz web.  
2️⃣ **El backend recibe la pregunta** y primero busca información en la base de datos  
3️⃣ **La base de datos devuelve fragmentos de información** relacionados con la pregunta.  
4️⃣ **Deepseek AI recibe la pregunta junto con el contexto recuperado** y genera una respuesta más precisa.  
5️⃣ **El backend envía la respuesta generada** de vuelta al frontend.  
6️⃣ **El usuario recibe la respuesta en la interfaz** del portal web.  

---

## **3. Base de Datos Vectorial**

La base de datos vectorial **no reemplaza** la base de datos tradicional del portal web, sino que complementa el funcionamiento del chatbot. Se usa para **almacenar y recuperar información de manera eficiente** cuando el chatbot responde preguntas.

### **🔹 Razón clave**
- Un chatbot basado en **Deepseek AI** no tiene conocimiento previo de los vinos de Jerez.
- Para que responda con información precisa, necesita acceder a documentos o fragmentos de texto relevantes.
- **Las bases de datos tradicionales (SQL o NoSQL) no están diseñadas para hacer búsquedas semánticas eficientes**.
- **Las bases de datos vectoriales permiten encontrar información relevante basada en significado**, en lugar de solo palabras clave exactas.

---

### **🔹 ¿Para qué se usa la Base de Datos Vectorial en este TFG?**
✅ **Almacenar información sobre los vinos de Jerez** en forma de embeddings (representaciones matemáticas de texto).  
✅ **Hacer búsquedas semánticas** cuando el usuario haga una pregunta en el chatbot.  
✅ **Devolver fragmentos de texto relevantes** a Deepseek AI para mejorar la precisión de la respuesta.

### **📌 Ejemplo Práctico**
Si el usuario pregunta: *"¿Cómo se elabora el vino Fino?"*  
1. La base de datos vectorial busca fragmentos de texto relacionados con *"crianza biológica"*, *"velo de flor"*, *"Palomino"*.  
2. El chatbot usa esta información para generar una respuesta precisa.  

---

### **🔹 ¿Es la misma base de datos donde guardarás los usuarios y la información del portal web?**
❌ **No, son bases de datos distintas.**  
- **Base de Datos Relacional (PostgreSQL/MongoDB)**:
  - Se usa para almacenar **usuarios, roles, configuración y datos estructurados del portal web**.
- **Base de Datos Vectorial (ChromaDB, FAISS, Weaviate, Milvus)**:
  - Se usa para almacenar **información en formato de embeddings** y hacer búsquedas semánticas eficientes para el chatbot.

### **🔹 Opciones de Bases de Datos Vectoriales**
**1️⃣ ChromaDB (Recomendada)**
 
✔ Fácil de usar con Python.   
✔ Se integra bien con proyectos pequeños/medianos.  

---

## **4. Pasos seguidos**

### 1 ) Instalación y Configuración de Ollama con DeepSeek-R1

- Se instala Ollama para Windows
- Se usa la CMD para mediante comando pull instalar el modelo de DeepSeek, he instalado el modelo 8b, debido a su equilibrio entre precisión y eficiencia, permitiendo generar respuestas coherentes y contextualizadas sin requerir hardware extremadamente potente. Con 16GB de RAM o una GPU con al menos 6GB de VRAM, este modelo ofrece un rendimiento adecuado para responder consultas sobre los vinos de Jerez, asegurando tiempos de respuesta razonables y evitando el uso excesivo de recursos.

### 2 ) Probar Deepseek

- En la CMD usar "ollama run deepseek-r1:8b"

### 3) Instalación de ChromaDB en mi entorno python

Los paquetes serán:

- chromadb → Base de datos vectorial. 
- langchain → Ayuda a gestionar la recuperación de información. 
- pypdf → Para extraer texto de archivos PDF. 
- python-docx → Para extraer texto de archivos DOCX. 

### 4) Procesar la información de los documentos en ChromaDB

Ahora necesitamos extraer el texto de los documentos que contienen la información sobre los vinos y almacenarlo en ChromaDB para que Deepseek pueda acceder a él. El archivo python para hacer esto se encuentra en Code -> indexar_documentos

### 5) Modificar el Chatbot para usar ChromaDB

Ahora vamos a hacer que el chatbot consulte primero ChromaDB antes de preguntar a DeepSeek-R1.