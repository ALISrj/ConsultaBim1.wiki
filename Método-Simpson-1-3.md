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
