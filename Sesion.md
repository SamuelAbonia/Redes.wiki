# Comparación de los modelos de referencia OSI y TCP/IP

Cada modelo de referencia se basas en el concepto de pilas de protocolos diferenciados por capas que son totalmente independientes. Cabe aclarar que en esta comparación de se comparar los protocolos sino los modelos de referencia.

## Modelo OSI

hay tres conceptos básicos dentro del modelo OSI:

* Servicios: 
Cada una de las capas especificadas en el modelo OSI presta una serie de servicio a las otras capas que están por encima de ella. Un servicio especifica que hace la capa, más no cómo funciona dicha capa o cómo las otras capas se comunican con ella.

* Interfaz:
La interfaz de una capa indica a los procesos superiores como pueden acceder a dicha capa, especificando los parámetros y resultados que pueden recibir de la capa pero no como funciona la capa. 

* Protocolos:
Para los protocolos cada capa decide que protocolos usar siempre y cuando entregue los servicio que especifica.


## Contraste entre el modelo OSI y TCP/IP

* Debido a que el modelo OSI se desarrollo mucho antes de que existieran protocolos para cada una de las capas lo hace más general y adaptable a los cambios de tecnologías que se presenten. Por otra parte, este modelo no tenia en cuenta la interconexión de redes debido a que se agregaban sub-capas lo que dificulta esta interconexión.

* De modo contrario el modelo TCP/IP comenzó con los protocolos y luego el modelo el cual encajo perfectamente con los protocolos. El único problema que existía era que el TCP/IP no encajaba con ninguna otra pila de protocolos. Por tanto, no servia para describir otras redes que no tuvieran el protocolo TCP/IP.

* El Modelo OSI tiene 7 capas mientras que el TCP/IP , ambos tiene capa red, transporte, y aplicación, pero las demás son diferentes

* Hay otra diferencia en el área de la comunicación sin conexión frente a la comunicación orientada
a conexión. El modelo OSI soporta ambos tipos de comunicación en la capa de red, pero sólo la comunicación orientada a conexión en la capa de transporte, en donde es más importante (ya que el servicio
de transporte es visible a los usuarios). El modelo TCP/IP sólo soporta un modo en la capa de red (sin
conexión) pero soporta ambos en la capa de transporte, de manera que los usuarios tienen una alternativa,
que es muy importante para los protocolos simples de petición-respuesta.