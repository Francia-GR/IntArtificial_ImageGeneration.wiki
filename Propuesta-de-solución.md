# Image Generation

**Modelo seleccionado**: SDXL (Stable Diffusion XL) [Desarrollado por Stability AI]

**Tipo de modelo**: Modelo generativo texto-imagen

**Descripción del modelo**:

Es un modelo capaz de generar y modificar imágenes a partir de indicaciones mediante una entrada de texto. 

**Licencias del modelo seleccionado**: [CreativeML Open RAIL++-M License](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/blob/main/LICENSE.md)

Uso permitido del modelo seleccionado: 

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

**Modelo seleccionado**: gpt-4 [Desarrollado por OpenAI

**Tipo de modelo**: Modelo generativo texto-texto

**Descripción del modelo**:

Es un modelo capaz de generar texto a partir de un prompt. A este texto se le puede dar formato y tono.

**Licencias del modelo seleccionado**: 

Uso permitido del modelo seleccionado: 

**Limitaciones del modelo:**

**Arquitectura básica de la solución:**
