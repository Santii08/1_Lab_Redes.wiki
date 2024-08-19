# ARQUITECTURA

## ¿Nos encontramos frente a una red peer to peer o cliente-servidor?

En una red peer-to-peer (P2P), no podremos encontrar un servidor central con toda la información, por lo contrario, cada dispositivo conectado actua como cliente y servidor a la vez, compartiendo información y servicios entre ellos. Mientas que en la red cliente-servidor, toda la información esta centralizada en el servidor, el cual se vuelve el responsable de gestionar y distribuir los recursos a los clientes, que no son mas que cada uno de los dispositivos conectados al servidor realizando diferentes peticiones.

Teniendo la anterior información en cuenta, y viendo nuestras conexiones desde la vista lógica de Cisco Packet Tracer y el funcionamiento de nuestra red, podemos concluir en que la arquitectura presente es cliente-servidor, debido a que la familia Pérez o cualquier otra familia, desde su hogar realiza una petición en el navegador del dispositivo que este utilizando, y el servidor de Disney que puede estar en cualquier parte del mundo responde sus peticiones, otorgando así todos los recursos al cliente.

# SERVICIOS

## DNS (Domain name system)

El DNS se encarga de traducir un dominio a una dirección IP, de lo contrario tendríamos que aprendernos una dirección IP necesaria para acceder a cada pagina, y es mas sencillo para el usuario-cliente saber su dominio. [1] [3]

### ¿Pero como funciona todo esto?

Primero tenemos que saber que existen 4 tipos de servidores DNS, el DNS recursivo, DNS root, DNS de primer nivel, DNS autoritativo. Cada vez que algún integrante de la familia Pérez desea hacer una petición al navegador introduciendo el dominio "www.disneyplus.com", el Wireless Router de la casa tendrá una conexión directa con el servidor DNS recursivo, el cual es el primero en actuar y normalmente este es el de la operadora de internet, aunque existen muchos mas DNS's recursivos como el de Google. Este primer servidor DNS actúa como intermediario entre un cliente y un servidor de nombres DNS, si el DNS recursivo no encuentra entre su datos cache el dominio buscado, entonces enviara una solicitud al servidor DNS root, existen 13 servidores DNS root, y estos se encargaran de enviar una solicitud a DNS de primer nivel, dependiendo de la extensión del dominio, en este caso ".com". El DNS de primer nombre nos dirigirá al DNS autoritativo, quien devolverá un dirección IP, este servidor DNS autoritativo es Disney+, el cual tiene la información del dominio "www.disneyplus.com". Como se evidencia en las siguientes imágenes:

# ![image](https://github.com/user-attachments/assets/651f8338-e1a2-4162-8e7d-4d8eb8276bcf)
# ![image](https://github.com/user-attachments/assets/19f273cc-4b72-4dcf-bf50-eb9d964cf3cb)

## DCHP (Dynamic Host Configuration Protocol)

Todos los dispositivos conectados a una red necesitan tener de una IP para poder comunicarse entre ellos, es así que surgen dos maneras para adquirir esta IP, de manera estática o de manera dinámica con DCHP. En el pasado, las IP se manejaban de manera estática, lo que significaba configurar manualmente una dirección IP para cada dispositivo. Sin embargo, en una red empresarial con miles de dispositivos, esto resultaba ser una tarea extremadamente extenuante. Así surgió DCHP, que permite la asignación automática de IP a los dispositivos dentro de una red LAN O WLAN. Normalmente, un router actúa como servidor DHCP que es proporcionado por la operadora de internet. Estas direcciones IP suelen expirar después de un cierto tiempo (lease time), lo que implica que no son fijas, debido a que pueden haber cambios de dispositivos dentro de la red por distintas razones. Sin embargo es posible reservar algunas IP para ciertos dispositivos específicos, como impresoras, utilizando su dirección física MAC. [2] [4]

En nuestro caso, el router que maneja las IP de los dispositivos conectados a la red de la casa Perez, esta configurado con DCHP, por lo que asignara a cada dispositivo una IP de manera dinámica.

Por otro lado la relación que hay entre el DCHP del router y servidor externo Disney + , es que el router es un cliente DCHP en su interfaz WAN, por lo tanto obtendrá una configuración para entrar a el host del server.

![image](https://github.com/user-attachments/assets/b37f2d37-ca64-4d70-a2c3-90ebd4331112)


## REFERNCIAS

[1] “¿Qué es un servidor DNS? | IBM”. IBM - United States. Accedido el 17 de agosto de 2024. [En línea]. Disponible: https://www.ibm.com/es-es/topics/dns-server

[2] Enreta Services. 🟣 ¿Qué es DHCP? Para qué sirve y porqué es IMPORTANTE. (23 de febrero de 2022). Accedido el 17 de agosto de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=0T2eA-01w9Y

[3] Enreta Services. 🟣 ¿Qué es el DNS? Para qué sirve un servidor DNS? Tutorial BÁSICO. (7 de septiembre de 2021). Accedido el 17 de agosto de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=t7EGv2I5FpM

[4] “Protocolo de configuraciÃ³n dinÃ¡mica de host (DHCP)”. Microsoft Learn: Build skills that open doors in your career. Accedido el 17 de agosto de 2024. [En línea]. Disponible: https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/dhcp-top
