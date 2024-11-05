# Funciones sin nombre
Las funciones sin nombre o funciones “ lambda ”se definen en una sola línea para ejecutar una operación específica y que probablemente no se reutilizara en otra parte del código.

Una función “lambda” o sin nombre se define => donde los parámetros están a la izquierda de => y el cuerpo de la función esta a la derecha.

```scala
// en la izquierda parámetros, valores que se van a recibir, derecha cuerpo de la función es lo q va a hacer
val suma =(a: Int, b: Int) => a + b 
```
## Como se implementa en Scala
### Funciones de orden Superior y Lambdas
Las lambda suelen usarse junto con funciones de Orden superior como _map, filter, reduce_, las cuales aplican la lambda a cada elemento de una coleccion.

Ejemplos:

_map_ Aplica una operación a cada elemento de la colección y devuelve una nueva colección
```scala
val nums = list(1, 2, 3, 4)
val cuadrado= nums.map(n => n * n)`
```
_filter_ Selecciona elementos que cumplen una condición
```scala
val pares = nums.filter(_% == 2) //filtra los números pares
val pares = nums.filter(num => num%==2)
```
_reduce_ Combina todos los elementos de la colección en un solo valor
```scala
val producto = nums.reduce((a,b)=>a*b)// producto de todos los números
```
Las lambdas son funciones anónimas que permiten una sintaxis concisa para funciones de una sola vez.

Son útiles en funciones de orden superior como _map, filter, reduce_.

### Ejemplo de una función con Nombre de una sin Nombre
```scala
// funcion con nombre
def f(n: Int)= (1 to n).product
// funcion sin nombre
val f=(n: Int) => (1 to n).producto
```

1. Función con Nombre
Una función con nombre se declara utilizando def y puede llamarse repetidamente por su nombre. 
```scala
def cuadrados (x: Int): Int = x*x
println(cuadrado(5)) // salida: 25
```
En este caso, cuadrado es una función con nombre que toma un numero x y devuelve su cuadrado

2. Función sin nombre(Lambda)
Una función sin nombre (o lambda) es una función anónima que no se declara con def y se suele usar para operaciones rápidas o cuando se pasa directamente como argumento.
```scala
val cuadradoLambda = (x: Int)=> x*x
```
Aquí cuadrado lambda es una referencia a una lambda que realiza la misma operación que la función con nombre cuadrado, pero sin declarar un nombre específico para la función.


