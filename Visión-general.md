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

Este paso es clave, ya que la calidad del sistema RAG depende directamente de la calidad, variedad y organización de los documentos que se le proporcionen. Estos documentos serán de distintos tipos con el objetivo de nutrir la base de datos con la máxima variedad posible de fuentes de información.

### 1.1.1) Documentos

- 1. (Libro) La Imagen de los Vinos de Jerez - José Saldaña Trigo y Juan L. Repeto Prieto
- 2. (Libro) Jerez de la Frontera - Banco de Vizcaya
- 3. (Libro) El Vino de Jerez - Julian Jeffs
- 4. (Estudio) El Jerez hacedor de Culturas I
- 5. (Estudio) El Jerez hacedor de Culturas III
- 6. (Estudio) La Formación del Capitalismo en el Marco del Jerez
- 7. (Estudio) Nueve bodegueros del Marco del Jerez (siglos XVIII-XX)
- 8. (Estudio técnico) Las exportaciones de Vino y Brandy de Jerez
- 9. (Estudio técnico) Reglamento del Consejo Regulador de Jerez

## 1.2) Preprocesamiento del contenido

Este paso consiste en preparar los documentos para poder introducirlos en una base de datos vectorial más adelante.

### 1.2.1) Conversión del formato

Convertiré el formato de los documentos a .txt usando Adobe Acrobat y LovePDF para la lectura de los documentos pdf que no tienen texto seleccionable mediante OCR PDF.

### 1.2.2) Limpieza del contenido

Se eliminan encabezados, pies de página repetidos, números de página. Se corrigen errores de OCR si los hubo. Se eliminan saltos de línea innecesarios o se uniforman. Automatizado con un script en Python.