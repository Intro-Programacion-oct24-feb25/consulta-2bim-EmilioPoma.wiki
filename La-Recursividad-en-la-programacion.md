### Nombre: Emilio Poma
# La recursividad:


El termino recursividad hace referencia a una función o procedimiento la cual posee la capacidad de llamarse así misma de manera repetida hasta cumplir con una condición especifica. El proceso de usa esencialmente para computaciones repetidas en las que cada acción se determinan mediante el resultado anterior. De esta manera se pueden escribir muchos problemas iterativos.

Gracias a la recursividad podemos resolver problemas complejos dividiéndolos en sub-problemas mas simples logrando así mismo, un código mas compacto.

De acuerdo a la Facultad de **Ingeniería de la UNAM** en su material didáctico, la recursividad posee dos características esenciales: 
1. Una condición que detiene la recursion. Sin una condición bien definida, la función recursiva podría llamarse de manera indefinida, causando lo que definimos como "desbordamiento de pila".
2. Una llamada, donde la funcion se realiza la llamada a si misma, pero con un sub-problema mas pequeño o simplificado.
## Aplicaciones de la Recursividad:
La recursividad se puede llegar a aplicar en diversas áreas de la programación para resolver numerosos problemas y algoritmos, por nombrar algunos ejemplos tenemos:

* Algoritmos de ordenamiento: Utiliza recursividad para dividir el arreglo en sub-arreglos y ordenarlos(Quicksort). Divide el arreglo en mitades, las ordena recursivamente y luego las combina(Mergesort).
* Estructuras de Datos: Arboles, Grafos.
* Problemas matemáticos: Cálculos factoriales, números de Fibonacci, etc.

## Ventajas:
* El código recursivo suele ser más fácil de entender y escribir, especialmente para problemas que se pueden dividir en subproblemas.
* La recursividad puede reducir la cantidad de código necesario para resolver un problema.
* Algunos problemas, como los de árboles y grafos, son más fáciles de resolver con recursividad.

## Desventajas: 
* Cada llamada recursiva consume espacio en la pila de llamadas, lo que puede llevar a un desbordamiento de pila si la recursión es muy profunda.

* La recursividad puede ser menos eficiente que la iteración debido a la sobrecarga de las llamadas a funciones.

* El seguimiento de múltiples llamadas recursivas puede ser complicado.

## Ejemplos:
### Recursividad en Java(ejemplo realizado en Netbeans):
![imagen](https://github.com/user-attachments/assets/85cc71c7-a9ca-45bf-a5f3-5009b60e593e)
### Recursividad en Python(ejemplo realizado en Visual Studio Code): 
![imagen](https://github.com/user-attachments/assets/803d1c29-e85f-4305-ba76-b5f62a50629b)


## BIBLIOGRAFÍA: 
Programarya. (n.d.). Recursividad en programación: Aprende con ejemplos. Recuperado de https://www.programarya.com/Cursos/C++/Estructuras-de-Control/Recursividad

Morales, J. I. S. (s/f). Recursividad. Ugr.es. Recuperado el 2 de febrero de 2025, de https://ccia.ugr.es/~jfv/ed1/c/cdrom/cap6/cap66.htm

Platzi. (n.d.). Curso de Fundamentos de Programación. Recuperado de https://platzi.com/cursos/programacion-basica/

Matesfacil. (n.d.). Recursividad en matemáticas. Recuperado de https://www.matesfacil.com/recursividad/recursividad.html
