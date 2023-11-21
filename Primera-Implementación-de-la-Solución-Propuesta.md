Esta implementación se encuentra en la carpeta **Implementation of Proposal** y consta de dos partes: generación de texto y descripción del anuncio a crear y generación de la imagen como tal.

Dentro de esta carpeta se encuentra el notebook ***IMAGE_GENERATION_sd_dreambooth_training.ipynb***. A continuación se describe el modelo y la detalles de la implementación del mismo para la resolución del reto.

## **Generación de Texto**

Para la generación automática de textos de promociones en nuestro proyecto, hemos integrado con éxito la API de GPT-4 de OpenAI. La configuración inicial implicó establecer una conexión segura y eficiente con la API, garantizando que nuestro sistema interactúe sin problemas con el avanzado modelo de lenguaje.

Con los datos de nuestro inventario, que incluyen detalles esenciales como nombres de productos, características y precios, GPT-4 se encarga de elaborar descripciones promocionales. Esta tarea se realiza mediante un proceso automatizado donde el modelo recibe la información del producto y, aprovechando su habilidad para entender y generar texto natural, crea promociones únicas y atractivas. Hemos prestado especial atención a que estas descripciones no solo sean informativas, sino que también capten la atención de los clientes potenciales, destacando las cualidades y beneficios de cada artículo.

Un aspecto crucial de este proceso ha sido la fase de optimización. A través de pruebas iterativas, hemos ajustado los parámetros de la generación de texto, como longitud, estilo y tono, para alinear las promociones con nuestras preferencias. Esta optimización es un proceso dinámico, que evoluciona constantemente en respuesta a las tendencias del mercado y los comentarios de los usuarios.


## **Generación de Imágenes**

El modelo utilizado es de Stable Difussion (cuenta con licencia del tipo MIT*). En la primera sección del código se instalan e importan las librerías necesarias para el uso del modelo. Posteriormente, se encuentra la sección correspondiente a Fine-Tuning

#### **Fine-Tuning**

El fine tuning en lo relativo a la generación de imágenes por AI es un proceso de ajuste fino de un modelo pre-entrenado para adaptarlo a tareas específicas de generación de imágenes. Implica tomar un modelo de inteligencia artificial, como una red neuronal convolucional (CNN) o una red generativa adversarial (GAN), que ya ha sido entrenado en una gran cantidad de datos, y luego afinarlo con datos adicionales o tareas de generación de imágenes específicas. El modelo que estamos utilizando ya ha sido entrenado con una amplia base de datos de imagenes. Sin embargo, no nos consta que ese dataset incluyera imagenes especificas al producto que buscamos anunciar. Por lo tanto, recurrimos al fine tuning para agregar nuevas imagenes asociadas con palabras clave para un ajuste de entrenamiento final del modelo.


Para poder realizar esto en la solución implementada, incluimos las urls a imagenes que nos interesa incluir. Despues, especificamos una etiqueta y descripción relacionada con estas imagenes, para que asi el modelo pueda relacionar un prompt dado con las imagenes. Una vez que se cargan las imagenes al modelo, en el código se definen las funciones de entrenamiento y se procede con el mismo.

![image](https://github.com/Francia-GR/IntArtificial_ImageGeneration/assets/101297091/61d6efe1-ecb6-4eeb-b6cc-a0d0ae68aca3)


Finalmente se incluye una sección interactiva en donde se puede especificar un prompt, y el modelo genera la imagen relacionada con el texto proporcionado como input.

![image](https://github.com/Francia-GR/IntArtificial_ImageGeneration/assets/101297091/776e5dc0-34bd-4c1a-ac9c-147b0d45d712)



* Esta licencia permite el uso comercial de las imágenes generadas por el modelo.