# **Diagrama de arquitectura**
![](https://github.com/anderson-ardila/ai-edge-computing/blob/master/Modelo%20de%20arquitectura.png?raw=true)

# **Modelo de arquitectura**
![](https://github.com/anderson-ardila/ai-edge-computing/blob/master/Diagrama%20de%20actividades.png?raw=true)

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
![](https://github.com/anderson-ardila/ai-edge-computing/blob/master/se%C3%B1alesEcg.png)

* **Supraventricular premature** Los latidos prematuros supraventriculares son contracciones auriculares desencadenadas por focos ectópicos en lugar del nodo sinoauricular . Surgen dentro de las aurículas (latidos prematuros auriculares) o, a través de la conducción retrógrada, en el nódulo auriculoventricular (latidos prematuros de unión). Se pueden encontrar latidos prematuros en individuos sanos, así como en pacientes con enfermedades cardíacas subyacentes. 

* **Premature VC** Las contracciones ventriculares prematuras (PVC) son latidos cardíacos adicionales que comienzan en una de las dos cámaras de bombeo inferiores (ventrículos). Estos latidos adicionales interrumpen su ritmo cardíaco regular, a veces causando que sienta un aleteo o un latido omitido en su pecho.

* **Fusion Beat** Un latido de fusión ocurre cuando un impulso supraventricular y un ventricular coinciden para producir un complejo híbrido. Indica que hay dos focos de células marcapasos disparando simultáneamente: un marcapasos supraventricular

## **Machine Learning**
Existe un dataset para entrenamiento y otro para pruebas.
Se recibe una señal ECG que es enviada por el módulo de IoT. La señal recibida es normalizada escogiendo el valor máximo absoluto y dividiendo todos los valores de la señal por este número. La señal se normaliza para que los valores queden entre 0 y 1, de esta manera la máquina puede realizar una mejor predicción.
![](https://www.degruyter.com/view/journals/cdbme/2/1/graphic/j_cdbme-2016-0054_fig_001.jpg)

A continuación verá una imagen de la señal ECG que es recibida y la predicción que realiza el algoritmo:
![](https://www.degruyter.com/view/journals/cdbme/2/1/graphic/j_cdbme-2016-0054_fig_001.jpg)

En la documentación encontrará deficiones de cómo funciona Random Forest, pues, se usaba como segunda opción para entrenar el modelo. Usamos arboles de decisión, pero, no descartamos el uso de Random Forest.
### **Modelos de aprendizaje**
* **Boosting usando Decision Tree**

`bdt =  AdaBoostClassifier(DecisionTreeClassifier(max_depth=20),
                               random_state=0)`

`bdt.fit(features,labels)`

* **AdaBoost:** es un algoritmo que puede ser utilizado junto con otros algoritmos de aprendizaje para mejorar su rendimiento. AdaBoost funciona eligiendo un algoritmo base y mejorándolo iterativamente al tomar en cuenta los casos incorrectamente clasificados en el conjunto de entrenamiento. En AdaBoost asignamos pesos iguales a todos los ejemplos de entrenamiento y elegimos un algoritmo base. En cada paso de iteración, aplicamos el algoritmo base al conjunto de entrenamiento y aumentamos los pesos de los ejemplos incorrectamente clasificados. Iteramos n veces, cada vez aplicando el algoritmo base en el conjunto de entrenamiento con pesos actualizados.

* **Decision Tree:** Un árbol de decisiones es una herramienta de soporte de decisiones que utiliza un gráfico o modelo de decisiones en forma de árbol y sus posibles consecuencias, incluidos los resultados de eventos fortuitos, los costos de recursos y la utilidad. Es una forma de mostrar un algoritmo que solo contiene sentencias de control condicional.

![](https://res.cloudinary.com/practicaldev/image/fetch/s--NFD01EmD--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://cdn-images-1.medium.com/max/720/1%2AWerHJ14JQAd3j8ASaVjAhw.jpeg)

* **Random Forest:** Random Forest, como su nombre lo indica, consiste en una gran cantidad de árboles de decisión individuales que operan como un conjunto . Cada árbol individual en el bosque aleatorio escupe una predicción de clase y la clase con más votos se convierte en la predicción de nuestro modelo.

![](https://miro.medium.com/max/526/1*VHDtVaDPNepRglIAv72BFg.jpeg)

## **Comunicación usando MQTT**
* **MQTT:** MQTT es un protocolo de conectividad máquina a máquina (M2M) / "Internet de las cosas". Fue diseñado como un transporte de mensajes de publicación / suscripción extremadamente ligero. Es útil para conexiones con ubicaciones remotas donde se requiere una pequeña huella de código y / o el ancho de banda de la red es muy importante.

### **Cliente:**
Puede usar la clase de cliente como una instancia, dentro de una clase o mediante subclases. El flujo de uso general es el siguiente:

* Crear una instancia de cliente
* Conéctese a un intermediario utilizando una de las funciones `connect*()`
* Llame a una de las funciones de `loop*()` para mantener el flujo de tráfico de red con el intermediario
* Use `subscribe()` para suscribirse a un tema y recibir mensajes
* Use `publish()` para publicar mensajes en el corredor
* Use `disconnect()` para desconectarse del corredor

### **Código en Python**

`import ssl`

`import sys`

`import paho.mqtt.client`

`import json`

`import pickle`

`def on_connect(client, userdata, flags, rc):`

   `print('connected (%s)' % client._client_id)`

   `client.subscribe(topic='IOT', qos=2)`

    
`def on_message(client, userdata, message):`

   `print('------------------------------')`

   `print('topic: %s' % message.topic)`

   `print('payload: %s' % message.payload)`

   `print('qos: %d' % message.qos)`

   `m_in=json.loads(message.payload) #decode json data`

    
`def on_publish(client,userdata,result):`             #create function for callback

   `print("data published \n")`

   `print(result)`

    


`client = paho.mqtt.client.Client(client_id='IA', clean_session=False)`

`client.on_connect = on_connect`

`client.on_message = on_message`

`client.on_publish = on_publish`

`client.connect(host='127.0.0.1', port=1883)`

`client.loop_forever()`


![](https://www.securityartwork.es/wp-content/uploads/2019/02/MQTT_img02-740x436.png)

# **Referencias**
[1]"MQTT", Mqtt.org, 2020. [Online]. Available: http://mqtt.org/. [Accessed: 28- Feb- 2020].

[2]T. Yiu, "Understanding Random Forest", Medium, 2020. [Online]. Available: https://towardsdatascience.com/understanding-random-forest-58381e0602d2. [Accessed: 28- Feb- 2020].

[3]R. Brid, "Decision Trees — A simple way to visualize a decision", Medium, 2020. [Online]. Available: https://medium.com/greyatom/decision-trees-a-simple-way-to-visualize-a-decision-dc506a403aeb. [Accessed: 28- Feb- 2020].

[4]R. Briega, "Boosting en Machine Learning con Python", Relopezbriega.github.io, 2020. [Online]. Available: https://relopezbriega.github.io/blog/2017/06/10/boosting-en-machine-learning-con-python/. [Accessed: 28- Feb- 2020].

[5]"Normal ECG", Elentra.healthsci.queensu.ca, 2020. [Online]. Available: https://elentra.healthsci.queensu.ca/assets/modules/ECG/normal_ecg.html. [Accessed: 28- Feb- 2020].

[6]"Supraventricular premature beats – Knowledge for medical students and physicians", Amboss.com, 2020. [Online]. Available: https://www.amboss.com/us/knowledge/Supraventricular_premature_beats. [Accessed: 28- Feb- 2020].

[7]"Premature ventricular contractions (PVCs) - Symptoms and causes", Mayo Clinic, 2020. [Online]. Available: https://www.mayoclinic.org/diseases-conditions/premature-ventricular-contractions/symptoms-causes/syc-20376757. [Accessed: 28- Feb- 2020]