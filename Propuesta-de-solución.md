# Image Generation

**Modelo seleccionado**: SDXL (Stable Diffusion XL) [Desarrollado por Stability AI]

**Tipo de modelo**: Modelo generativo texto-imagen

**Descripción del modelo**:

Es un modelo capaz de generar y modificar imágenes a partir de indicaciones mediante una entrada de texto. 

**Licencias del modelo seleccionado**: [CreativeML Open RAIL++-M License](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/blob/main/LICENSE.md)

**Uso permitido del modelo seleccionado:** 

* Generación de obras de arte y uso en diseño y otros procesos artísticos.
* Aplicaciones en herramientas educativas o creativas.
* Investigación sobre modelos generativos.
* Utilización segura de modelos con potencial para generar contenidos nocivos.
* Indagación y comprensión de las limitaciones y sesgos de los modelos generativos.

**Limitaciones del modelo:**

* El modelo no consigue un fotorrealismo perfecto
* El modelo no puede representar texto legible.
* El modelo tiene problemas con las tareas más difíciles que implican composicionalidad, como la representación de una imagen correspondiente a "Un cubo rojo sobre una esfera azul".
* Es posible que las caras y las personas en general no se generen correctamente.
* La parte de autocodificación del modelo tiene pérdidas.

**Arquitectura básica de la solución:**

1. Preprocesamiento de texto
1. Generación de latentes con el modelo base
1. Refinamiento de latentes
1. Posprocesamiento y visualización


# Text Generation

**Modelo seleccionado**: GPT-4 [Desarrollado por OpenAI]

**Tipo de modelo**: Modelo generativo texto-texto. Modelo basado en transformadores.

**Descripción del modelo**:

Es el sistema más avanzado de OpenAI, capaz de producir respuestas más seguras y útiles. Es un modelo multimodal grande que puede resolver problemas difíciles con mayor precisión que cualquiera de los modelos anteriores, gracias a su conocimiento general más amplio y capacidades avanzadas de razonamiento. Puede generar, editar e iterar con los usuarios en tareas de escritura creativa y técnica.

**Licencias del modelo seleccionado**: 

OpenAI ofrece una licencia comercial para GPT-4. Teniendo los siguientes precios para el modelo con la version GPT-4 (longitud de contexto de 8k):

* $0.03 por cada 1k tokens de entrada
* $0.06 por cada 1k tokens de salida

**Uso permitido del modelo seleccionado:**

* El modelo puede generar texto en lenguaje natural, lo que incluye la creación de mensajes promocionales. Puede adaptarse a diferentes estilos y tonos de escritura, lo que lo hace útil para la creación de contenido de marketing.
* El modelo puede personalizar los mensajes basándose en los inputs proporcionados. En el código, por ejemplo, se personaliza el mensaje promocional basándose en los productos específicos mencionados.
* El modelo puede generar texto en varios idiomas, incluyendo español. Esto es útil para crear promociones dirigidas a diferentes mercados lingüísticos.

**Limitaciones del modelo:**

* GPT-4 tiene un límite en la cantidad de palabras que puede procesar en el texto de entrada y salida combinado. Esto puede limitar la longitud de los mensajes promocionales que se pueden generar.
* El modelo tiene límites de velocidad más agresivos para mantenerse al día con la demanda. Estos límites pueden afectar la cantidad de mensajes promocionales que se pueden generar en un período de tiempo determinado.

**Arquitectura básica de la solución:**

Se utiliza la API de OpenAI para interactuar con el modelo GPT-4. Se crea una lista de mensajes que se envían al modelo y se recibe una respuesta. Esta respuesta se añade a una lista de respuestas para su posterior uso.