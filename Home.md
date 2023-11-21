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
def integracion(f: Double => Double, inferior: Double, superior: Double): Double =
  val media:Double = (superior + inferior) / 2
  (superior - inferior) * ((f(inferior) + 4 * f(media) + f(superior)) / 6)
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
4. Función 4
```math
I\:=\:\int _1^2\frac{2x+1}{x^2+x}dx
```
```scala
val f4: Double => Double = (x: Double) => ( (2*x+1) / (Math.pow(x,2)+x) )
val rt4: Double = integracion(f4,1,2)
// val rt4: Double = 1.0999999999999999
```
5. Función 5
```math
I\:=\:\int _0^1e^xdx
```
```scala
val f5: Double => Double = (x: Double) =>  Math.pow(Math.E,x)
val rt5: Double = integracion(f5,0,1)
// val rt5: Double = 1.7188611518765928
```
6. Función 6
```math
I\:=\:\int _2^3\frac{1}{\sqrt{x-1}}dx
```
```scala
val f6: Double => Double = (x: Double) => ( 1 / (Math.sqrt(x-1)) )
val rt6: Double = integracion(f6,2,3)
// val rt6: Double = 0.8288488508162422
```
7. Función 7 
```math
I\:=\:\int _0^1\frac{1}{1+x^2}dx
```
```scala
val f7: Double => Double = (x: Double) => ( 1 / (1+Math.pow(x,2)))
val rt7: Double = integracion(f7,0,1)
// val rt7: Double = 0.7833333333333333
```
# Error

Este método nos sirve para **aproximar** integrales definidas, por lo tanto siempre tendrá un margen de error en la aporximación. A continuación vamos a generar una función que nos calcule el error de aproximación.
```scala
def error(esperado:Double, recibido:Double): Double =
  Math.abs(esperado-recibido)
```
Esta función recibe dos parámetros `esperado:Double` de tipo Double y `recibido:Double` de tipo Double, que son: el valor que esperamos y la aproximación que recibimos. Devuelve un valor tipo Double que es el valor absoluto de la diferencia de ambos parámetros. Vamos a calcular el error de cada aproximación.
* Aproximación 1
```scala
// val rt1: Double = 7.333333333333333
error(7.33,rt1)
// val res0: Double = 0.0033333333333329662
```
* Aproximación 2
```scala
// val rt2: Double = 8.0
error(8,rt2)
// val res1: Double = 0.0
```
* Aproximación 3
```scala
// val rt3: Double = 4.666666666666667
error(3.33, rt3)
// val res2: Double = 1.336666666666667
```
* Aproximación 4
```scala
// val rt4: Double = 1.0999999999999999
error(1.09861,rt4)
// val res3: Double = 0.0013899999999997803
```
* Aproximación 5
```scala
// val rt5: Double = 1.7188611518765928
error(1.71828,rt5)
// val res4: Double = 5.811518765928003E-4
```
* Aproximación 6
```scala
// val rt6: Double = 0.8288488508162422
error(0.828427,rt6)
// val res5: Double = 4.2185081624213083E-4
```
* Aproximación 7
```scala
// val rt7: Double = 0.7833333333333333
error(0.785398,rt7 )
// val res6: Double = 0.0020646666666667146
```