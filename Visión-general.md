Para realizar mi TFG divido el proyecto en **tres partes fundamentales**, que seguiré en el siguiente orden:

- **Desarrollo del Perfil de Investigador**: Facilitar a las personas autorizadas de esta web el acceso a una inteligencia artificial especializada en los vinos del Marco de Jerez, de modo que los investigadores puedan realizar preguntas muy específicas sobre temas centrados en las bodegas concretas de esta región. El enfoque será altamente personalizado y documental, no centrado en aspectos generales del vino, sino en lo que hace única a cada bodega: su historia, sus protagonistas, sus vinos y sus procesos singulares.

- **Desarrollo del Perfil Divulgativo**: Facilitar el aprendizaje del mundo de los vinos del Marco de Jerez de la Frontera a cualquier persona mediante la creación de una web en la que los usuarios puedan acceder a explicaciones visuales y esquemáticas de aspectos como los tipos de uva, sistemas de crianza, tipos de vinos, entre otros.

- **Redacción de la memoria**

---

# 1) Perfil Investigador: Construcción del sistema RAG

Un sistema RAG es un tipo de arquitectura de inteligencia artificial que combina modelos de lenguaje (como ChatGPT) con bases de datos o repositorios de información externos, para ofrecer respuestas más precisas y actualizadas.

He elegido este sistema para la necesidad del proyecto porque RAG permite combinar el poder de un modelo de lenguaje avanzado con información específica y actualizada sobre los vinos del Marco de Jerez, almacenada en una base de conocimiento propia. Así, el chatbot podrá responder preguntas muy específicas, reduciendo errores o invenciones típicas de este tipo de modelos, ya que la información se basará en documentos reales que se recuperarán y utilizarán como contexto.

---

## 1.1) Recopilación de documentos relevantes

Este paso es clave, ya que la calidad del sistema RAG depende directamente de la calidad, variedad y organización de los documentos que se le proporcionen.

He convertido todos los documentos al mismo formato para poder trabajar con ellos de forma más sencilla.

A partir de los documentos recopilados se construirán unidades de información más pequeñas, agrupadas según la categoría del contenido. Estas categorías son una forma de organizar y estructurar mejor la base de conocimiento, facilitando así la limpieza, el procesamiento automático y, en consecuencia, mejorando la precisión del sistema RAG.


