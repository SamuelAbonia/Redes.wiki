# Direcciones IP

Las direcciones IP nacen como resultado del querer identificar los dispositivos que se encuentran conectados a la red, para garantizar la adecuada comunicación entre los dispositivos.

## Dirección IP ó Direccionamiento en internet

También llamada Número IP, es un número que permite identificar un dispositivo de forma única en el mundo tanto como la ubicación del equipo dentro de la red. 
Además la dirección IP define la identificación de la red y la identificación del host dentro de la misma.

Dirección IP = f(Red,Host)

La IPv4 esta formada por 23 bits, organizados en octetos que se representan en su forma decimal lo que es un numero del 0 al 255 y se separa por puntos.

200.3.192.127

### Clases de direcciones IP

Anteriormente el manejo de direcciones Ip estaban basados en un esquema denominado Esquema de direccionamiento Classful


### Direcciones Classful 
En este esquema de direccionamiento la direcciones se encuentran divididas en dos partes, una que identifica la red y la otra define los bits que van a identificar a cada equipo dentro de la red. Para identificar los equipos que estan dentro de la misma red se utiliza la **mascara de red**

**Direccionamiento de clase A (prefijo/8):** Este direccionamiento se utiliza para redes con un número muy grande de hosts, ya que permite definir un máximo de 16.777.214(2^24-2) equipos, sin los numeros 0.0.0.0 y 1.1.1.1 que no pueden asignarse a equipos individuales. También permite definir 126 redes ya que se tiene que restar dos de las 128 posibles debido  a que la 0.0.0.0 se reserva para uso por defecto y la 127.0.0.0 se reservar para el uso de loopback.
En la representación binaria, el primer bit de esta dirección es siempre cero, los siguientes 7 bits identifican la red y los 24 restantes al host.

**Números IP:** 001.XXX.XXX.XXX a 126.XXX.XXX.XXX
**Máscara:** 255.0.0.0

**Direcciones clase B (prefijo/16):** Estas direcciones se utilizan para redes medianas pues cada una de estas puede manejar un máximo de 65.534(2^16-2) equipos.
 
**Números IP:** 128.XXX.XXX.XXX a 191.XXX.XXX.XXX
**Máscara:** 255.255.0.0

**Direcciones clase C (prefijo/24):** Estas direcciones se utilizan para redes LAN pues cada una de estas puede manejar un máximo de 254(2^8-2) equipos.

**Números IP:** 192.XXX.XXX.XXX a 223.XXX.XXX.XXX
**Máscara:** 255.255.255.0

**Direcciones clase D:** Se utilizan para implementar el uso de comunicaciones multicast. Esto permite que un Host envié un mensaje a un grupo de Host identificados con una sola dirección IP que los identifica como grupo.

**Direcciones clase E:** Estas direcciones se utilizan para fines experimentales y no están disponibles para el uso general.

### Limitaciones de direccionamiento
Las direcciones IP mediante este direccionamiento se han agotado por lo que se plantean estas posibles soluciones:
* Crear un sub-espacio de direcciones IP
* CIDR
* Direccionamiento privado y Traductor de direcciones de Red (NAT)
* IP versión 6 (IPv6)

### Direcciones ClassLess
### Direcciones LoopBack

# DNS: DOMAIN NAME SYSTEM

Permite a los usuarios de red utilizar nombre jerarquicos sencillos para comunicarse entre si, en vez de usar directamente direcciones IP. Las aplicaciones como: browsers, servidores Web, FTP y telnet, utilizan DNS.
El DNS se compone de tres partes: resolutores, servidor de nombres y el espacio de nombres de dominio.

![](https://sistemas.com/termino/wp-content/uploads/DNS.png)

## Factory Methods

Los "Métodos de fábrica" de una clase, son aquellos métodos estáticos que devuelven una instancia de esa misma clase. Los Factory Methods de la clase InetAddress son:

* static InetAddress getLocalHost() throws UnkownHostException
* static InetAddress getByName(String host $"el nombre o su dirección"$) throws UnknownHostException
* static InetAddress[] getAllByName(String host) throws UnkownHostException

## Introspección: Métodos de Instancia
* byte[] getAddress() | Devuelve un arreglo de bytes correspondientes a la dirección IP representada por este objeto 
* InetAddress.
* String getHostName()
* String getHostAddress()
* boolean isMulticastAddress()
* String toString()
* boolean equals(Object other)
## Excepciones
* UnknownHostException: subclase de IOExcpetion. Indica que el host no pudo identificarse satisfactoriamente.
* SecurityException: puede lanzarse si el SecurityManager no permite una operación específica.


