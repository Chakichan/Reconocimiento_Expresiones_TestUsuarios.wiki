 Para esta parte de la aplicación se recurre a los siguientes módulos:

 # OpenCV
 
 Módulo principal, utilizado en la asignatura de Imagen Digital. Utilizado para capturar y procesar imágenes y vídeos. En esta aplicación, es utilizada 
 para capturar el video de la webcam así como dibujar rectángulos y etiquetas en el rostro. También se controla el flujo del video, su terminación y 
 muestra los fotogramas con la detección de expresiones.

 # FER(Facial Expression Recognition)

>  Procedente de fer, para el reconocimiento de expresiones faciales.
>  
>  El detector analiza las caras en cada fotograma y devuelve un diccionario con la probabilidad de cada emoción. Para esta versión de la aplicación, las 
>  expresiones reconocidas serán las siguientes:

> *  Expresión Neutral

> *  Sonrisa

> *  Rechazo- para el rechazo, se tendrá en cuenta una unión de expresión enfadada y de disgusto, ya que para FER, el reconocimiento de estas es muy 
>    parecido y puede ser de utilidad para la finalidad del proyecto.

 # Time

> Proporciona funciones para el tiempo, en este caso, el tiempo de ejecución. En la aplicación se utiliza para guardar los tiempos en los que se detecta
> cada expresión y los tiempos totales de cada expresión en función del tiempo total de ejecución. Este módulo se ayuda de una función para convertir los 
> tiempos obtenidos con time al formato HH:MM:SS. 
> ![image](https://github.com/user-attachments/assets/215af532-825b-4c2c-a213-fa83966814dd)

# 

 La idea de esta parte del proceso es que OpenCV y FER actuarán en primer plano activando la cámara y el reconocimiento facial mientras que Time estará 
 trabajando en un segundo plano.

 Esto estará en ejecución hasta pulsar la tecla ‘q’(quit). La expresión detectada por FER irá incrementando su tiempo en función del tiempo total de 
 ejecución y OpenCV mostrará los elementos que indican qué expresión está siendo detectada. En el momento en el que se detecta un cambio de expresión, se 
 guarda un “timestamp” en el que sucede este cambio de expresión y se actualizan los elementos correspondientes.

