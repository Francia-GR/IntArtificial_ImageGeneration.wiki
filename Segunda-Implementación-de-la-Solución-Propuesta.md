## Entrega de Reto: Segundo MVP
El enfoque de esta segunda entrega busca mejorar la calidad del flyer final, a través de la generación de fondo y texto para luego agregar una imagen real del producto. El objetivo es garantizar que la representación del producto en el anuncio sea lo más fiel posible a la realidad.


## Componentes

1.  **Text Generation:**
    
    -   **Input:** Prompt (texto descriptivo).
    -   **Output:** Texto a incluir en el anuncio.
2.  **Background Image:**
    
    -   **Input:** Descripción de la imagen de fondo.
    -   **Output:** Imagen de fondo seleccionada.
3.  **Choosing Product Image:**
    
    -   **Input:** Nombre del producto.
    -   **Output:** Imagen del producto seleccionada aleatoriamente.
4.  **Ensemble of All Components:**
    
    -   **Input:**
        -   Texto descriptivo.
        -   Ubicación del texto en el anuncio.
        -   Objeto (imagen del producto).
        -   Ubicación y escala del objeto en el anuncio.
    -   **Output:** Anuncio publicitario (flyer) generado.


## Código
### 1. Configuración Inicial

#### 1.1 Instalación de Bibliotecas

Se instalan las bibliotecas necesarias, incluyendo `diffusers`, `accelerate`, `transformers`, `ftfy`, `gradio`, y `bitsandbytes`. Estas bibliotecas proporcionan herramientas esenciales para el entrenamiento y la ejecución del modelo.

#### 1.2 Importación de Módulos

Se importan los módulos a usar como `torch`, `PIL`, y otros desde `diffusers`, `transformers`, y `bitsandbytes`. Estos para la manipulación de datos, el procesamiento de imágenes y la configuración del modelo.

### 2. Configuración de Conceptos

#### 2.1 Conceptos Iniciales

Se establecen los conceptos que el modelo aprenderá durante el proceso de entrenamiento. En este caso, se configura el prompt de instancia y se especifican las URL de las imágenes asociadas a este.

#### 2.2 Descarga de Imágenes

Se descargan las imágenes asociadas con el nuevo concepto utilizando las URL proporcionadas. Estas imágenes se almacenan en una carpeta local para su posterior procesamiento y entrenamiento.

#### 2.3 Configuración del Modelo

Se configuran parámetros esenciales para el entrenamiento, como el modelo preentrenado a utilizar, el prompt de instancia, y la clase previa.

### 3. Entrenamiento del Modelo

#### 3.1 Configuración de Clases

Se establece una clase de `DreamBoothDataset` para gestionar el conjunto de datos de entrenamiento. Esto incluye la manipulación de imágenes de instancia y, opcionalmente, imágenes de clase para la preservación previa.

#### 3.2 Entrenamiento

El modelo se entrena utilizando el conjunto de datos configurado. Durante el entrenamiento, se aplican técnicas específicas, como la adición de ruido a las representaciones latentes y la preservación de clase previa, para mejorar la fidelidad y generalización del modelo.

### 4. Ejecución del Modelo Entrenado

#### 4.1 Configuración del Pipeline

Se configura un pipeline utilizando el modelo entrenado y un scheduler específico para la ejecución del modelo en Colab. Este pipeline se utiliza para generar anuncios de productos basados en el fondo y el texto proporcionados.

#### 4.2 Generación de Anuncios

El modelo entrenado se utiliza para generar anuncios de productos. Se configuran parámetros como el prompt de fondo, el número de muestras y el diseño de la cuadrícula de imágenes resultante.

### 5. Selección de Imagen del Producto

#### 5.1 Búsqueda de Imágenes en Google Drive

Se implementa una función que busca y selecciona aleatoriamente una imagen del producto desde una carpeta en guardada Google Drive.

#### 5.2 Visualización de la Imagen Seleccionada

La imagen seleccionada se visualiza utilizando el visor de imágenes predeterminado en Colab.

-foto de la coca-

### 6. Ensamble de Todos los Componentes

#### 6.1 Escala y Colocación de Imágenes

Se escalan las imágenes del producto según la configuración proporcionada y se colocan en el fondo generado. Esto se para crear una composición visual coherente al resto del flyer.

#### 6.2 Adición de Texto

Se añade texto al fondo en una posición específica, proporcionando información adicional o promocional en el anuncio.

#### 6.3 Generación del Flyer

El resultado final es un flyer que incluye el fondo, el texto y la imagen aleatoria del producto, guardado en formato JPEG.