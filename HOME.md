![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/logo.png)

Bienvenido a nuestra aplicación DREAMTRIP, un cómodo y sencillo buscador de vuelos que se adapta a las necesidades del usuario.

En primer lugar el usuario debe seleccionar en un menú de opciones si quiere que su/s billete/s sean solo de ida o de ida y vuelta, o si quiere salir de la aplicación. 


![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/Menu.png)

Una vez elegida una de las opciones de compra, debe registrarse introduciendo un nombre de usuario, el cual no permitirá tener más de 10 caracteres, y en el caso de tener números o signos de puntuación serán eliminados, esto lo realiza la función eliminarCaracteres. 

Ejemplo:


![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/Usuarioo.png)


Explicación de la función: La función recibe una cadena de caracteres, que es el nombre de usuario. Para detectar si un caracter de éste no es una letra se comprueba si su valor es menor de 65 o mayor de 90 (el rango entre 65 y 90 son las letras mayúsculas en la tabla ASCII) y menor de 97 o mayor de 122 (el rango entre 97 y 122 son las letras minúsculas de la tabla ASCII), en ese caso desplaza el resto de caracteres a la izquierda, la posición del iterador s debe seguir siendo la misma, pero ahora para otro caracter. 

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/eliminarCaracteres.png)

A continuación de meter el nombre de usuario y los billetes que se desean comprar, se abrirá un fichero que mostrará todos los destinos disponibles con sus respectivos aeropuertos. El destino seleccionado se guardará en el fichero pasajeros.txt. Y según el destino seleccionado los billetes tendrán un precio diferente. Al precio incial de los billetes se le irán implementando unos extras según el tipo de compañía aérea elegida, la hora del vuelo, el tipo de asiento etc. 

La función costeBilletes calcula el precio incial según el país escogido.

Fichero de destinos (read):

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/images.png)

Explicación de la función: La función recibe el número de billetes y el número del destino (ya que los países están numerados), y calcula el coste total incial (no por pasajero).

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/CosteBilletes.png)

Ejemplo: Si el usuario elige comprar 2 billetes con destino Paises Bajos, Amsterdam (número 37 de destino) la función hace el cálculo de los 2 billetes por el precio de cada uno que en este caso son 120 euros.  

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/PrecioInicial.png)

Para poder adaptarnos al consumidor se pregunta la edad del/los pasajero/s para así aplicar tarifas de descuento a los niños y personas mayores:

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/image.png)

Luego tenemos una selección de preferencias horarias para el vuelo de ida donde podrá elegir entre mañana, tarde, noche o madrugada y a partir de ahí seleccionar la hora concreta, estos horarios hemos decidido ponerlos como funciones para que ocupen menos espacio en el código y sean más fáciles de volver a implementar.

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/image1.png)

En el caso de escoger también billete/s de regreso, deberá seleccionar una de las opciones que se muestran.

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/Regreso.png)

Se tendrán en cuenta los bultos para viajar habiendo un máximo por pasajero y los kilos de cada equipaje teniendo también un máximo de peso. Se mostrará por pantalla un fichero con los distintos precios según los kilos de la maleta para seleccionar cada caso.

Fichero de equipaje (read):

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/Equipaje.png)

Después de haber elegido facturar o no su equipaje, tendrá que decidir con qué compañía aérea desea viajar, se presenta una lista de diez compañías y se pregunta sobre el tipo de billete (bussines o turista).

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/Compa%C3%B1%C3%ADaYAsiento.png)

Una vez seleccionada la compañía hemos creado una función que te indica el precio según la compañía seleccionada para así ahorrar espacio y que quede más claro para el consumidor:

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/funcioncompa%C3%B1ias.png)

Una vez elegido todo, deberá proporcionar el nombre, apellidos y DNI (sin letra) de cada uno de los pasajeros, la información se guadará en un vector de estructuras y en el fichero pasajeros.txt, este fichero simula sus billetes para poder volar. 

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/Estructura.png)

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/Datos.png)

La función letraDNI averigua la letra del DNI para los dígitos introducidos. 

Explicación de la función: La función recibe el número del DNI que es introducidos por el usuario, lo divide entre 23 y guarda el resto que ofrece la operación. El resto siempre será un valor que se encuentra entre 0 y 22, y este número determinará cuál es la letra correspondiente.

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/FuncionDNI.png)

A la hora de realizar el pago puede elegir entre tarjeta de crédito/débito o PayPal. Si el usuario escoge pagar con tarjeta deberá proporcionar todos los datos de ésta (nombre, apellidos, número de tarjeta, cvc…), por el contrario, para el pago con PayPal introducirá su número de teléfono, clave y dirección de facturación. La clave se pedirá una segunda vez para comprobar que es idéntica a la primera, en caso de no ser así, el programa la volverá a pedir hasta que ambas veces coincida. 

Pago con tarjeta:

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/Tarjetaa.png)

Pago con PayPal:

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/PayPal.png)

Una vez realizado el pago preguntamos al usuario si desea recibir o no justificante de su compra, en caso afirmativo deberá introducir su correo electrónico. Para comprobar que el correo introducido es válido, se comprobará que ha introducido un"@" y un "."

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/Correo.png)

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/Justificante.png)

Finalmente el programa termina y se volverá a repetir indefinidamente hasta que el usuario marque la opción salir en el menú de opciones. 

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/Fin.png)

En el fichero pasajeros.txt se encuentra nuestra información, así como el origen del vuelo, el destino (y el lugar de aterrizaje), las fechas y los nombres y apellidos de los pasajeros con su DNI. Este fichero se abre en modo "a" (append), se crea si no existe, y en caso de que exista no borra nada del fichero, lo que el usuario vaya escribiendo se añade a continuación de lo que ya existe. 

Ejemplo (para la opción 2, sólo billetes de ida):

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/Pasajeros.png)

Estas son las diferentes librerías usadas para facilitarnos la programación:

``#include<stdio.h>
#include<string.h>
#include<windows.h>``

La librería de ``#include<string.h>`` la hemos usado en estos diferentes casos:

1.Para calcular la longitud del nombre de usuario y que no pueda superarse de los dígitos establecidos.

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/strlen.png)

2.Para copiar el nombre de usuario introducido por el comprador (usernameOriginal) en otro que, en caso de ser necesario, habría sido corregido (username) por la función antes explicada (eliminarCaracteres).

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/strcpy.png)

3.Para comparar que las dos claves introducidas por el usuario sean las mismas y verificar que no se ha equivocado a la hora de introducirlas.

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/images/strcmp.png)

Por otro lado, la librería de ``#include<windows.h>`` es para que al ejecutar nuestro programa junto con el siguiente código ``system ("COLOR 71");`` , la salida por consola sea de tono azul/gris.

El único limpiador de buffer que hemos utilizado ha sido el ``fflush(stdin);`` para que no se salte líneas a la hora de ejecutar cuando se utilizan cadenas de caracteres.

Todos los pasos que hemos explicado anteriormente se encuentran recogidos en este diagrama de flujo:

![](https://github.com/aigora/twQ103_1920-twq103-dream_trip/blob/master/DiagramaDeFlujo.jpg)
