# PARTE 1: Generalidades



## Conceptos

### Modelo Cliente-Servidor

El modelo cliente-servidor implica que cada computador que hace parte de una red es un cliente o un servidor. El cliente suele ser una estación de trabajo que envía una solicitud de servicio al servidor. El servidor suele ser una maquina robusta que tenga un hardware y software para almacenar datos para funcionar como administrador de bases de datos y aplicaciones. Este se encarga de responder la solicitud del cliente. Este modelo tiene como proposito establecer conexiones de varios clientes con los servicios que proveen sus servidores mediante el uso del protocolo TCP/IP.

Existen tres tipos de modelo cliente-servidor: dos capas, tres capas y n capas. En el modelo de 2 capas clasifican los sistemas donde el cliente realiza una demanda y el servidor responde a esa demanda con sus propios recursos sin necesidad de una aplicación adicional. En el modelo de tres capas se habla de los sitemas en los cuales el cliente realiza la solicitud por medio de una interfaz de usuario o un navegador web. La última capa sería el servidor que almacena los datos proporcionando al servidor de aplicaciones la información necesaria para generar el cumplimiento de la demanda del cliente. Por ultimo el modelo de n capas recoge las funciones de los tipos dos y tres y significa que el servidor puede acudir a n servidores para cumplir con el servicio que fue solicitado.


### Funcionamiento ping

El comando ping es "Packet Internet Grover" que significa buscador de paquetes en redes lo cual nos indica que es un sistema que envía un paquete de datos y proporciona información acerca de la calidad de su transmisión. El protocolo que utiliza este comando es el ICMP (Internet Control Message) al enviar un paquete a una maquina determinada y calcular el tiempo de envío y respuesta para registrar el retraso que se conoce como latencia. El uso de este comando sirve para verificar conectividad IP entre equipos enviando un paquete ICMP y recibir una respuesta que permita observar la actividad del paquete, si existe perdida del mismo o el tiempo que se tarda en recibirlo.


### Socket TCP y UDP

Cuando dos o más hosts necesitan establecer un intercambio de información a través de una red en el modelo cliente-servidor se necesita un socket, que se refiere al punto final entre   un flujo de datos transferidos entre procesos por medio de una red. Para realizar este procedimiento de manera fiable y organizada los sockets deben cumplir con ciertos paramentros, entre esos: dirección IP de origen, dirección IP de destino, puerto de origen, puerto de destino y los protocolos TCP o UDP. El protocolo TCP se ubica en la capa de trasporte y realiza la transmisión de datos sin errores, ordenados en su forma original y garantiza que el paquete sea enviado nuevamente en caso de no ser recibido. El protocolo UDP envía los datos se forma mas eficiente sin embargo los envía directamente y no garantiza el error ni el orden en el que lleguen los datos a su destino. 

### ¿Cómo comunicar dos maquinas virtuales?




