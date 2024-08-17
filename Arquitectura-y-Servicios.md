# ARQUITECTURA

## ¿Nos encontramos frente a una red peer to peer o cliente-servidor?

En una red peer-to-peer (P2P), no podremos encontrar un servidor central con toda la información, por lo contrario, cada dispositivo conectado acuta como cliente y servidor a la vez, compartiendo información y servicios entre ellos. Mientas que en la red cliente-servidor, toda la información esta centralizada en el servidor, el cual se vuelve el responsable de gestionar y distribuir los recursos a los clientes, que no son mas que cada uno de los dispositivos conectados al servidor realizando diferentes peticiones.

Teniendo la anterior información en cuenta, y viendo nuestras conexiones desde la vista lógica de Cisco Packet Tracer y el funcionamiento de nuestra red, podemos concluir en que la arquitectura presente es cliente-servidor, debido a que la familia Pérez o cualquier otra familia, desde su hogar realiza una petición en el navegador del dispositivo que este utilizando, y el servidor de Disney que puede estar en cualquier parte del mundo responde sus peticiones, otorgando así todos los recursos al cliente.

# SERVICIOS

## DNS (Domain name system)

El DNS se encarga de traducir un dominio a una dirección IP, de lo contrario tendríamos que aprendernos una dirección IP necesaria para acceder a cada pagina, y es mas sencillo para el usuario-cliente saber su dominio. 

### ¿Pero como funciona todo esto?

Primero tenemos que saber que existen 4 tipos de servidores DNS, el DNS recursivo, DNS root, DNS de primer nivel, DNS autoritativo. Cada vez que algún integrante de la familia Pérez desea hacer una petición al navegador introduciendo el dominio "www.disneyplus.com", el Wireless Router de la casa tendrá una conexión directa con el servidor DNS recursivo, el cual es el primero en actuar y normalmente este es el de la operadora de internet, aunque existen muchos mas DNS's recursivos como el de Google. Este primer servidor DNS actúa como intermediario entre un cliente y un servidor de nombres DNS, si el DNS recursivo no encuentra entre su datos cache el dominio buscado, entonces enviara una solicitud al servidor DNS root, existen 13 servidores DNS root, y estos se encargaran de enviar una solicitud a DNS de primer nivel, dependiendo de la extensión del dominio, en este caso ".com". El DNS de primer nombre nos dirigirá al DNS autoritativo, quien devolverá un dirección IP, este servidor DNS autoritativo es Disney+, el cual tiene la información del dominio "www.disneyplus.com". Como se evidencia en las siguientes imágenes:

# ![image](https://github.com/user-attachments/assets/651f8338-e1a2-4162-8e7d-4d8eb8276bcf)
# ![image](https://github.com/user-attachments/assets/19f273cc-4b72-4dcf-bf50-eb9d964cf3cb)

