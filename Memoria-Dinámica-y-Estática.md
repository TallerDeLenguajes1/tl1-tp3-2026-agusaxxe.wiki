# Memoria Dinámica y Estática
## Memoria Estática
La memoria estática es la que es asignada antes de utilizar los datos, esto significa que no se conoce el tamaño de dichos datos antes de asignarla. Esto implica que no necesariamente se utilizará todo el espacio reservado, indicando que la cantidad de memoria reservada no es exactamente igual a la que será utilizada. Esta memoria se reserva al ejecutar el programa y se libera al finalizarlo.
Este tipo de asignación de memoria se suele utilizar para variables globales, o variables estáticas de funciones.
## Memoria Dinámica
La memoria dinámica es la que se asigna durante el tiempo de ejecución del programa. Se la asigna luego de haber leído los datos, lo que nos permite saber el tamaño exacto de memoria que se necesita. De esta manera, siempre se utilizará la cantidad exacta de memoria que se necesite. Los objetos se almacenan en el **Heap**.
Esta clase de asignación de memoria se usa para variables de tipo puntero, y también para cadenas de caracteres.