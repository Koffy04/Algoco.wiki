Indice

[Bubble sort](#Bubble-sort)

[Merge sort](#Merge-sort)

[Quick sort](#Quick-sort)

[Library sort](#library-sort)

### Bubble sort

Bubble sort se caracteriza por tener un tiempo de O(n^2) en el peor de los casos, lo que significa que a mayores datos y que estén desordenados más tiempo se va a demorar, su función principal para poder ordenar es verificar si el número que antecede a otro es mayor, si es así entonces intercambia los elementos.
Su mejor caso tiene tiempo de O(n)

Su peor caso tiene tiempo de O(n^2)

Caso promedio tiene tiempo de O(n^2)

### Merge sort
Merge sort se caracteriza por tener un tiempo en cualquiera de sus casos O(nlogn) por lo que es un algoritmo bastante rápido en términos de ordenamientos. Su función es dividir la lista en sublistas de la mitad de la lista original, así revisando si las sublistas están ordenadas o desordenadas, en el caso de que estén desordenadas las lista las fusiona en el orden correcto.

Su mejor caso tiene tiempo de O(nlog(n))

Su peor caso tiene tiempo de O(nlog(n))

Caso promedio tiene tiempo de O(nlog(n))

### Quick sort
Quick sort se caracteriza por tener un tiempo de O(nlog(n)) para sus mejores y casos promedios, exceptuando cuando tiene su peor caso que obtiene un O(n^2). ¿Pero cómo funciona exactamente?
Quick sort funciona con pivotes en un arreglo lo que permite generar una división en el arreglo entre los números mayor al pivote y menores al pivote, y es ahí donde está el problema por que resulta que ene el caso de que el arreglo ya este ordenado elegiría un pivote de los extremos, generando así una lista grande de particiones.
Para la ejecución del algoritmo el pivote y pruebas se eligió como n/2.

Su mejor caso tiene tiempo de O(nlog(n))

Su peor caso tiene tiempo de O(n^2)

Caso promedio tiene tiempo de O(nlog(n))

### Library sort
C++ posee un sort un poco particular, si revisamos su implementación veremos distintas funciones, que finalmente son una mezcla de distintos sorts, entre ellos tenemos introsort, quicksort, heap sort. 
Lo que nos permite analizar por partes ya que estos algoritmos siguen la estrategia de dividir y conquistar, para poder lograr efectividad y tiempo de espera, pero a cambio de esto el costo de uso es mayor.

Su mejor caso tiene tiempo de O(nlog(n))

Su peor caso tiene tiempo de O(nlog(n))

Caso promedio tiene tiempo de O(nlog(n))

