Para realizar mi TFG divido el proyecto en 3 partes fundamentales que seguiré en este orden:

- **Desarrollo del Perfil de Investigador**: Facilitar a las personas autorizadas de esta web el acceso a una inteligencia artificial especializada en los vinos del Marco de Jerez para que los investigadores autorizados puedan hacer preguntas muy especificas sobre temas centrados en las bodegas concretas del Marco de Jerez, con un enfoque muy personalizado y documental. No tanto en los aspectos generales del vino, sino en lo que hace única a cada bodega: su historia, sus protagonistas, sus vinos y sus procesos singulares.

- **Desarrollo del Perfil Divulgativo** : Facilitar el aprendizaje del mundo de los vinos del Marco de Jerez de la Frontera a cualquier persona mediante la creación de una web en la que puedan los usuarios acceder a explicaciones visuales y esquemáticas de aspectos como: tipos de uva, sistemas de crianzas, tipos de vinos, etc.

- **Redacción de la memoria**


# 1) Perfil investigador : Construcción sistema RAG

Un sistema RAG es un tipo de arquitectura de inteligencia artificial que combina modelos de lenguaje (como ChatGPT) con bases de datos o repositorios de información externos para ofrecer respuestas más precisas y actualizadas.

He elegido este sistema para la necesidad del proyecto ya que RAG permite combinar el poder de un modelo de lenguaje avanzado con información específica y actualizada sobre los vinos del Marco de Jerez, almacenada en una base de conocimiento propia. Así el chatbot podrá responder preguntas muy específicas, reducirá errores o invenciones típicas de estos modelos de lenguaje ya que la información se basará en documentos reales que se recuperarán y se utilizarán como contexto.

## 1.1) Recopilación de documentos relevantes

Este paso es clave, porque la calidad del sistema RAG depende directamente de la calidad, variedad y organización de los documentos que le de.

He convertido todos los documentos al mismo formato para trabajar con ellos de forma más sencilla.

A partir de los documentos guardados
