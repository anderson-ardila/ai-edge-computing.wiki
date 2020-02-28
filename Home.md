# **Dataset**

La base de datos de arritmia MIT-BIH contiene 48 extractos de media hora de registros de ECG ambulatorios de dos canales, obtenidos de 47 sujetos estudiados por el Laboratorio de arritmia de BIH entre 1975 y 1979. Se seleccionaron 23 registros al azar de un conjunto de 4000 24 registros de ECG ambulatorios por hora recopilados de una población mixta de pacientes hospitalizados (alrededor del 60%) y pacientes ambulatorios (alrededor del 40%) en el Hospital Beth Israel de Boston; Las 25 grabaciones restantes se seleccionaron del mismo conjunto para incluir arritmias menos comunes pero clínicamente significativas que no estarían bien representadas en una pequeña muestra aleatoria.

Las grabaciones se digitalizaron a 360 muestras por segundo por canal con una resolución de 11 bits en un rango de 10 mV. Dos o más cardiólogos anotaron independientemente cada registro; Los desacuerdos se resolvieron para obtener las anotaciones de referencia legibles por computadora para cada latido (aproximadamente 110,000 anotaciones en total) incluidas con la base de datos.

## **Contenido**
### **Conjunto de datos de arritmia**
* Número de muestras: 109446
* Número de categorías: 5
* Frecuencia de muestreo: 125Hz
* Fuente de datos: conjunto de datos de arritmia MIT-BIH de Physionet
* Clases: ['N': 0, 'S': 1, 'V': 2, 'F': 3, 'Q': 4]

## **Señal ECG**


![](https://www.researchgate.net/profile/Nelson_Dugarte2/publication/324690144/figure/fig7/AS:618382084800513@1524445186553/9-Registro-del-ECG-convencional-a-10-mm-mV-y-25-mm-s.png)
1. onda P:

* en posición vertical en las derivaciones I, aVF y V3 - V6
* duración normal de menos de o igual a 0.11 segundos
* la polaridad es positiva en las derivaciones I, II, aVF y V4 - V6; difásico en las derivaciones V1 y V3; negativo en aVR
* la forma es generalmente lisa, sin muescas ni pico
2. Intervalo PR:

 * Normalmente entre 0,12 y 0,20 segundos.
3. Complejo QRS:

* Duración menor o igual a 0.12 segundos, amplitud mayor de 0.5 mV en al menos un cable estándar y mayor de 1.0 mV en al menos un cable precordial. El límite superior de la amplitud normal es 2.5 - 3.0 mV.
* pequeñas ondas Q septales en I, aVL, V5 y V6 (duración menor o igual a 0.04 segundos; amplitud menor que 1/3 de la amplitud de la onda R en el mismo cable).
* representado por una desviación positiva con una R grande y vertical en las derivaciones I, II, V4 - V6 y una desviación negativa con una S grande y profunda en aVR, V1 y V2
* en general, procediendo de V1 a V6, las ondas R se hacen más altas mientras que las ondas S se hacen más pequeñas. En V3 o V4, estas ondas son generalmente iguales. Esto se llama la zona de transición.
4. Segmento ST:

* isoeléctrico, inclinado hacia arriba a la onda T en el ECG normal
* puede estar ligeramente elevado (hasta 2.0 mm en algunos cables precordiales)
* nunca normalmente deprimido más de 0.5 mm en cualquier cable
5. onda T:

* La desviación de la onda T debe estar en la misma dirección que el complejo QRS en al menos 5 de las 6 derivaciones de las extremidades
* normalmente redondeado y asimétrico, con un ascenso más gradual que el descenso
* debe estar en posición vertical en los cables V2 - V6, invertidos en aVR
* amplitud de al menos 0.2 mV en los cables V3 y V4 y al menos 0.1 mV en los cables V5 y V6
* La inversión aislada de la onda T en un adulto asintomático es generalmente una variante normal
6. Intervalo QT:

 * Duraciones normalmente menores o iguales a 0,40 segundos para los hombres y 0,44 segundos para las mujeres.
### **Clasficación de señales ECG**

![](https://drive.google.com/file/d/1xhvP23pPB9P6D_50N-o8pToF2_vdH_5m/view?usp=sharing)
