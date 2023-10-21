Esta implementación se encuentra en la carpeta **Implementation of Proposal** y consta de dos partes: generación de texto y descripción del anuncio a crear y generación de la imagen como tal.

Dentro de esta carpeta se encuentra el notebook ***IMAGE_GENERATION_sd_dreambooth_training.ipynb***. A continuación se describe el modelo y la detalles de la implementación del mismo para la resolución del reto.

## **Generación de Texto**

(aqui ponen lo suyo xd)

## **Generación de Imágenes**

El modelo utilizado es de Stable Difussion (cuenta con licencia del tipo MIT*). En la primera sección del código se instalan e importan las librerías necesarias para el uso del modelo. Posteriormente, se encuentra la sección correspondiente a Fine-Tuning

#### **Fine-Tuning**

El fine tuning en lo relativo a la generación de imágenes por AI es un proceso de ajuste fino de un modelo pre-entrenado para adaptarlo a tareas específicas de generación de imágenes. Implica tomar un modelo de inteligencia artificial, como una red neuronal convolucional (CNN) o una red generativa adversarial (GAN), que ya ha sido entrenado en una gran cantidad de datos, y luego afinarlo con datos adicionales o tareas de generación de imágenes específicas. El modelo que estamos utilizando ya ha sido entrenado con una amplia base de datos de imagenes. Sin embargo, no nos consta que ese dataset incluyera imagenes especificas al producto que buscamos anunciar. Por lo tanto, recurrimos al fine tuning para agregar nuevas imagenes asociadas con palabras clave para un ajuste de entrenamiento final del modelo.


Para poder realizar esto en la solución implementada, incluimos las urls a imagenes que nos interesa incluir. Despues, especificamos una etiqueta y descripción relacionada con estas imagenes, para que asi el modelo pueda relacionar un prompt dado con las imagenes. Una vez que se cargan las imagenes al modelo, en el código se definen las funciones de entrenamiento y se procede con el mismo.

![image](https://github.com/Francia-GR/IntArtificial_ImageGeneration/assets/101297091/61d6efe1-ecb6-4eeb-b6cc-a0d0ae68aca3)


Finalmente se incluye una sección interactiva en donde se puede especificar un prompt, y el modelo genera la imagen relacionada con el texto proporcionado como input.

![image](https://github.com/Francia-GR/IntArtificial_ImageGeneration/assets/101297091/776e5dc0-34bd-4c1a-ac9c-147b0d45d712)



* Esta licencia permite el uso comercial de las imágenes generadas por el modelo.