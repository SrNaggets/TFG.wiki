### **1. Funcionamiento General del Chatbot en el TFG**  

El chatbot servirá como **asistente especializado en vinos del Marco de Jerez**, permitiendo a los investigadores hacer preguntas y obtener respuestas basadas en información estructurada. Su funcionamiento se basará en **Deepseek AI** y un enfoque de **RAG (Retrieval-Augmented Generation)** para mejorar la precisión de las respuestas.  

---

### **2. Flujo de Funcionamiento del Chatbot**  

1️⃣ **El usuario (investigador) escribe una pregunta** en la interfaz web.  
2️⃣ **El backend recibe la pregunta** y primero busca información en la base de datos  
3️⃣ **La base de datos devuelve fragmentos de información** relacionados con la pregunta.  
4️⃣ **Deepseek AI recibe la pregunta junto con el contexto recuperado** y genera una respuesta más precisa.  
5️⃣ **El backend envía la respuesta generada** de vuelta al frontend.  
6️⃣ **El usuario recibe la respuesta en la interfaz** del portal web.  

