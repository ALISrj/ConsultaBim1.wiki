# Simpson 1/3
Simpson 1/3 es un método numérico para aproximar el valor de integrales definidas. Se basa en aproximar la función a integrar mediante un polinomio de segundo grado entre cada par de puntos de evaluación.

![image](https://github.com/ALISrj/ConsultaBim1/assets/115765816/208f9a8b-efb1-423e-bb5b-38b8d3bef2b6)



```math
\int _a^b\:f\left(x\right)dx\:=\:\left(b-a\right)\frac{f\left(a\right)+4f\left(x̄\right)\:+\:f\left(b\right)}{6}
```

Donde x̄ es:
```math
\frac{b-a}{2}
```

La principal característica de este método de integración es que evalúa la función en tres puntos:
* Limite inferior
* Limite superior
* Punto medio entre ambos límites.

# Aplicación

Para aplicar este método numérico en Scala, he definido la siguiente función llamada _integración_.
```scala
def integracion(f: Double => Double, superior: Double, inferior: Double): Double =
  val media:Double = (superior + inferior) / 2
  (inferior - superior) * ((f(superior) + 4 * f(media) + f(inferior)) / 6)
```
Esta función al ser llamada va a retornar una valor de tipo Double y tiene como parámetros:
1. Una función que recibe un valor de tipo double y devuelve un valor de tipo double. Es la función que vamos a integrar.
```scala
f: Double => Double 
```
2. El limite superior de la integral de tipo Double.
```scala
superior: Double
```
3. El limite inferior de la integral de tipo Double.
```scala
inferior: Double
```

# Pruebas

Ahora vamos a usar nuestra función en algunas funciones definidas.
```scala
def integracion(f: Double => Double, superior: Double, inferior: Double): Double =
  val media:Double = (superior + inferior) / 2
  (inferior - superior) * ((f(superior) + 4 * f(media) + f(inferior)) / 6)
```

1. Función 1
```math
I\:=\:\int _3^5\:\left(-x^2+8x-12\right)dx
```
```scala
val f1: Double => Double = (x: Double) => -Math.pow(x, 2) + 8 * x - 12
val rt1: Double = integracion(f1,3,5)
// val rt1: Double = 7.333333333333333
```
2. Función 2
```math
I\:=\:\int _0^2\:3x^2dx
```
```scala
val f2: Double => Double = (x: Double) => 3*Math.pow(x,2)
val rt2: Double = integracion(f2,0,2)
// val rt2: Double = 8.0
```
3. Función 3
```math
I\:=\:\int _{-1}^1\left(x+2x^2-x^3+5x^4\right)dx
```
```scala
val f3: Double => Double = (x: Double) => x + 2*Math.pow(x,2) - Math.pow(x,3) + 5*Math.pow(x,4)
val rt3: Double = integracion(f3,-1,1)
// val rt3: Double = 4.666666666666667
```