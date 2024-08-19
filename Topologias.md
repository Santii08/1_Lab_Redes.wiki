# Topología de red
La implementación de la solución acordada entre los integrantes del equipo debía cubrir distintos requisitos concernientes a la capa física, dentro de los más llamativos se encontraba la topología de la red, o lo que sería, la forma en la que iban a estar conectados los nodos tanto terminales como intermedios de la red local. Existen factores determinantes para escoger alguna una de las topologías mas notables usadas en las telecomunicaciones, en este caso de aplicación se analizaron aquellos factores que en caso de ser aplicados en la vida real podrían tener incidencia tanto negativa como positiva. A continuación se exponen los aspectos tenidos en cuenta y su razón detrás de esta decisión.

## El objetivo

Repasando el objetivo de la implementación, se busca que varios dispositivos en una red local (LAN) se conecten con un servidor fuera de la red, siendo esta una prioridad. La cualidad de la comunicación de datos entre los dispositivos resulta ser una fin fuera del objetivo propuesto en el reto. Si bien esta cualidad es propia de las redes informáticas en general, es este caso resulta ser de prioridad secundaria pero que se podría llegar a implementar en futuras mejoras.

## El modelo
El reto propuesto responde al modelo cliente-servidor. Este sencillo modelo consiste de manera general en una máquina (cliente) que realiza una solicitud (query) a otra máquina (Servidor) y este devuelve una respuesta (response). Tanto la solicitud como la respuesta viajan a través de la red Internet. La siguiente imagen ilustra el modelo de forma sencilla

![Modelo cliente-servidor](https://upload.wikimedia.org/wikipedia/commons/9/9a/Modelo_Cliente-Servidor.png)

fuente: YurikaH, CC BY-SA 4.0 <https://creativecommons.org/licenses/by-sa/4.0>, via Wikimedia Commons

## Implementación y costo

Más allá de que la solución propuesta funcione, se debe tener en cuenta el costo (que asume el cliente) que implicaría la implementación, uso y mantenimiento de la red. Si hipotéticamente se utilizara una topología de red en malla, esta podría cumplir la tarea de comunicación de datos entre dispositivos y también con el servidor en otra red, no obstante, el costo de implementar esta topología implicaría un alto costo de instalación y posterior mantenimiento[1].Otras topología usadas en antaño, como la conexión en bus resultaban ineficientes para el objetivo propuesto en este reto, por lo que fueron descartadas.

Finalmente la topología que resultaba adecuada para la red era la conexión en estrella. Esta topología resulta ser altamente rentable a las demás por la cantidad de conexiones reducidas al número de dispositivos conectados, además de que las fallas pueden ser identificadas fácilmente, lo que representa menor costo de mantenimiento[1].

![Topología en estrella](https://github.com/user-attachments/assets/b38a8a0a-75dd-4f3c-951b-59e49acd4a7c)

## Referencias
[1] “¿Qué son las topologías de red y cuál es su clasificación?” axessnet. Accedido el 19 de agosto de 2024. [En línea]. Disponible: https://axessnet.com/topologias-de-red/

