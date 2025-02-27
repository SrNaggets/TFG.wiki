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

### 4.1 Registro en Deepseek Platform
- Registrado en **DeepSeek Platform** para obtener una **API Key**.
- La API Key está disponible en un archivo dentro del Drive y como variable de entorno de usuario.

### 4.2 Configuración del Entorno de Desarrollo en Python
- Instalé **Python** 3.13.2.
- Creé un entorno virtual llamado **`tfg-deepseek`** para aislar las dependencias del proyecto.
- Instalé la biblioteca **`requests`**, ya que es muy útil para gestionar la comunicación con la API de Deepseek mediante **solicitudes HTTP (POST y GET)**.
- Instalé la biblioteca chromadb pues voy a usar esta base de datos vectorial. Para ello he tenido que installar Visual Studio Build Tools.

### 4.3 Creación de archivo de prueba python para comprobar la conexión con Deepseek

- Instalé VS Code junto con la extensión de Python y configuré VS Code para que use el entorno virtual.
- Cree un archivo de prueba para verificar la conexción con Deepseek (test_deepseek.py)

