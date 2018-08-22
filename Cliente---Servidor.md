El esquema más utilizado para el intercambio de datos actualmente es el de Cliente/Servidor, donde un equipo denominado cliente solicita servicios a otro equipo denominado servidor.

# ¿Qué es cliente/servidor?
Cliente/Servidor es una **Arquitectura** que se utiliza en la red.

Cliente/servidor divide el procesamiento entre:
* Cliente: PC particularmente con una interfaz gráfica.
* Servidor: Donde se encuentran los servicios (Bases de datos y/o aplicaciones)
* Red: Tanto cliente como servidor deben estar conectados a un medio de comunicación.

![](https://i.ytimg.com/vi/49zdlyLSwhQ/maxresdefault.jpg)

## Proceso Cliente

funciona como front-end interactúando con el usuario, es el que se encarga de enviar peticiones al servidor solicitando servicios.

(Front-end y Back-end son terminos utilizados para saber cual es el usuario inicial de las interfaces o servicios de una aplicación)

Este proceso se encarga de comenzar la ejecución de la prestación del servicio por parte del servidor, por esta razón se le conoce como proceso activo.

## Proceso Servidor 

este es el proceso pasivo ya que solo responde a las peticiones hechas por el cliente. un servidor puede ser cualquier nodo que preste uno o más servicios que puedan ser compartidos a un cliente. este proceso se ejecuta en background y actúa como back-end.
(back-end actúa para responder las solicitudes del front-end y esta tiene acceso directo a la información solicitada por el usuario)

### sistemas cliente servidor
> > > > > > > > > > > > > > > > > 
> > > > > > > > > > > > > > > > > 
> > > > > > > > > > > > > > > > > 

# Tipos de arquitecturas Cliente/Servidor

## Arquitectura de dos niveles

Es aquella en la que el cliente se comunica directamente con el servidor y consta de dos computadoras: cliente y servidor. Esta arquitectura se usa en ambientes pequeños, pero no se aconseja escalar aplicaciones hechas con esta arquitectura.

## Arquitectura de tres niveles

En esta arquitectura hay un tercer ente entre servidor y cliente y se divide en tres capas:

* Presentación 
* Funcionalidad 
* Lógica de los datos

El agente tiene como funciones monitorear la cantidad de solicitudes que se le hacen al servidor, responder al Cliente, trasladar solicitudes y recolectar resultados.

## Arquitectura de n-niveles

En este nivel la información que requiere el Cliente puede estar separada en varios servidores por lo que al momento que un Cliente hace una solicitud, la solicitud viaja a otro Servidor y ese servidor se convierte en cliente de otro servidor y así hasta retornar la respuesta al usuario. Cada nivel funciona como una conexión cliente/servidor de dos niveles.

# Ventajas y Desventajas de Cliente/Servidor

**Ventajas:** 
* Sistema Abierto: distribuir el procesamiento a través de la red
* Heterogeneidad: permite la selección y localización de los recursos acorde a las necesidades. 
* Interoperabilidad: los componentes trabajan juntos.
* Escalabilidad: Cualquier punto clave puede ser remplazado.
* Adaptabilidad: puede incorporarse nueva tecnología al sistema.

**Desventajas:**
* No es la solución correcta para todas las aplicaciones.
* Los costos son demasiado volátiles.

## Mecanismos involucrados en la interacción cliente/servidor

1. Debe conocerse la dirección IP de ambos equipos
2. Debe Conocerse cual proceso requiere el mensaje en el equipo receptor, para esto se necesita el puerto.
3. Que protocolo se requiere para el intercambio de datos TCP o UDP.

