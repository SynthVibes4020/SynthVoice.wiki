(LAS IMAGENES SE ENCUENTRAN ANCLADAS EN EL APARTADO DE ARCHIVOS, CON SU NNOMBRE CORRESPONDIENTE)



EL SINTETIZADOR
El sintetizador es un instrumento musical capaz de generar sonidos por procedimientos electrónicos, a diferencia de los instrumentos clásicos de cuerda, de viento, de percusión…
*********************************************************************************************************************************************************
Características:
Genera una amplia gama de sonidos complejos: sonidos únicos no replicables por otros métodos.
Puede simular sonidos de instrumentos convencionales.
Ofrece flexibilidad en el control de parámetros para dar forma al sonido.
El sintetizador es controlado en frecuencia y amplitud por otros osciladores propios del sintetizador, teclado y en nuestro caso, además, por un micrófono.
*********************************************************************************************************************************************************
BREVE RESEÑA HISTÓRICA SOBRE EL SINTETIZADOR

Los primeros sintetizadores aparecieron con el nacimiento de la electrónica (electrónica de tubo de vacío) a principios del siglo XX.
Gracias a los avances tecnológicos de los últimos años se puede realizar una conexión modular electrónica o conexión programable.

                   Primer Sintetizador (FOTO)                         Sintetizador actual (VOCODER) (FOTO) 

En resumen, la historia de los sintetizadores es una combinación de intuiciones e invenciones desarrolladas por las mejores mentes a lo largo del tiempo, y ha tenido un impacto duradero en la música moderna.

*********************************************************************************************************************************************************

ELEMENTOS BÁSICOS DEL SINTETIZADOR (CONTROLADO POR TENSIÓN, VCO, TECLADO, LFO) (FOTO) 


El control por tensión en sintetizadores va más allá de la frecuencia de los osciladores. Muchos circuitos se diseñan para ser controlados por tensiones, ya sea para gobernar elementos como los VCO o para modular la señal de audio.

En el sintetizador, la señal de control se refiere a tensiones convertibles en sonido, aunque también se puede utilizar la señal de audio para controlar otros elementos, como en el caso del modulador en anillo. El diagrama funcional del sintetizador muestra las relaciones entre sus módulos.

Los sintetizadores se dividen en tres grupos: generadores de sonido, procesadores y controladores. Los generadores de sonido incluyen osciladores y generadores de ruido, mientras que los procesadores modifican el sonido mediante filtros y amplificadores controlados por tensión. Aumentar el número de osciladores y formas de onda amplía las posibilidades sonoras. Además, el procesamiento del sonido puede ampliarse con la adición de reverberadores, moduladores y otros efectos.

El control por tensión se realiza a través de una variedad de sistemas, siendo el teclado el controlador principal. Este control por tensión permite una amplia manipulación del sonido, desde la generación hasta el procesamiento y la ejecución musical.

*********************************************************************************************************************************************************

Link para comenzar a hacer pruebas con el TEENSY (https://www.pjrc.com/store/workshop_t4.pdf)

*********************************************************************************************************************************************************

FUNDAMENTOS (diagrama de bloques) (FOTO) 

*********************************************************************************************************************************************************

ESQUEMA DE ELEMENTOS CONECTADOS (FOTO) 

*********************************************************************************************************************************************************

-Fuente de Alimentación. (FOTO) 


El esquema de esta imagen consta de una fuente de alimentación, alimentada de la línea externa, de esta fuente de alimentación obtenemos +15v, -15v y GND. 
Con un CHIP regulador de tensión 7805, se consigue regular la tensión a 5v para alimentar  los dos TEENSYs.

*********************************************************************************************************************************************************

-Preamplificador.(FOTO) 

Este es el módulo de amplificación. Es la parte encargada de nivelar la tensión eléctrica de distintas fuentes de audio, en este caso de un micrófono, para una vez igualada enviarla como señal de entrada, esta relación de nivel de salida y entrada es lo que se le conoce como ganancia. 

*********************************************************************************************************************************************************

-Filtro de paso bajo. (FOTO)

En esta parte del esquema se obtiene la salida del preamplificador. Esta parte se encarga mediante un filtro de paso bajo (filtro electrónico) permitir el paso de las frecuencias de entre 0 a 880, eliminando las frecuencias superiores e inferiores a esos rangos.

*********************************************************************************************************************************************************

-Teensy 2 (FOTO) 

El módulo recibe la salida del filtro de paso bajo y se encarga de enviar las frecuencias obtenidas del micrófono al TEENSY 1 mediante vía serie con las salidas TX1, RX1 y GND. Este módulo es alimentado con la fuente de alimentación de 5V.

*********************************************************************************************************************************************************

-TEENSY 1(FOTO) 

El TEENSY 1 recibe señal vía serie proveniente del TEENSY 2 por los puertos RX7 y TX7. Este TEENSY es el encargado de controlar los osciladores y botones con una tensión de 3.3v. Este microcontrolador puede ser reprogramado para darle distintas funciones a los osciladores. Este módulo es alimentado con la fuente de alimentación de 5V.
PLANOS DE CONSTRUCCIÓN. (ILLUSTRATOR) (FOTO) 

Conjunto de piezas de la carcasa(FOTO) 

*********************************************************************************************************************************************************

Plano trasero (FOTO) 

*********************************************************************************************************************************************************

Plano frontal (FOTO) 

*********************************************************************************************************************************************************

Lateral Izquierdo (FOTO) 

*********************************************************************************************************************************************************

Lateral Derecho (FOTO) 

*********************************************************************************************************************************************************

Tapa Superior (FOTO) 

*********************************************************************************************************************************************************

Tapa Inferior (FOTO) 



  
