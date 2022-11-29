                                               UNIVERSIDAD TECNICA PARTICULAR DE LOJA

Nombre: Santiago Chavez

Fecha: 28/11/2022


¿Cómo ingresar datos por teclado en python?

Para pedir al usuario que introduzca algún dato a través del teclado, usaremos el método input(). Este método, recibe como parámetro un str con el mensaje a mostrar al usuario:

>>> edad = input('¿Qué edad tienes?')

¿Qué edad tienes?

>?

En este momento, la consola queda a la espera de la entrada de datos por parte del usuario. Al introducir cualquier texto, será asignado a la variable edad:

>>> edad = input('¿Qué edad tienes?')

¿Qué edad tienes?>? 28

>>> edad

'28'

Ten en cuenta que la entrada es convertida SIEMPRE a un objeto de tipo str UTF-8. Por tanto, si lo que necesitamos es cualquier otro tipo, por ejemplo, un int, habrá que hacer la conversión correspondiente:

>>> edad = int (edad)

>>> edad

28



