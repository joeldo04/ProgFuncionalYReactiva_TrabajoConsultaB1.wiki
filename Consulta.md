# Integración Numérica (Método de Simpson 1/3)
### Trabajo de consulta: Higher Order Functions

* **Lenguaje:** Scala

---

## 2. Fundamentación Teórica
El método de Simpson 1/3 es una técnica de integración numérica que aproxima el área bajo una curva f(x) en el intervalo [a, b] sustituyendo el arco de la curva por una parábola que une los puntos extremos y el punto medio.

La fórmula matemática implementada es:

```
∫ₐᵇ f(x)dx ≈ (b-a)/6 · [f(a) + 4f((a+b)/2) + f(b)]
```

Donde el término `(a+b)/2` representa la media aritmética de los límites de integración.

---

## 3. Arquitectura de Software
El código se ha construido siguiendo estrictamente los principios del paradigma funcional para garantizar robustez y determinismo.

### 3.1 Principios Aplicados
* **Inmutabilidad:** Todas las declaraciones utilizan `val`, garantizando que el estado de las variables no cambie durante la ejecución, lo que previene efectos secundarios (side-effects).
* **Funciones Puras:** Las funciones `integracion` y `calcularError` son deterministas; para una misma entrada, siempre retornan la misma salida sin depender de estados externos.
---

## 4. Desarrollo e Implementación

### 4.1 Función de Integración
Se ha diseñado una función genérica que acepta otra función como argumento. Esto permite reutilizar el algoritmo para cualquier ecuación polinómica, trigonométrica o exponencial sin modificar el código base.

```scala
//  Metodo de Integración Simpson 1/3
def integracion(f: Double => Double, a: Double, b: Double): Double =
  (b - a) * (f(a) + 4 * f((a + b) / 2) + f(b)) / 6
```

**Análisis:** `f: Double => Double` define la abstracción de la función matemática. El cálculo es una traducción literal de la fórmula matemática utilizando operaciones aritméticas básicas.

### 4.2 Función de Cálculo de Error

```scala
// Función para calcular error 
def calcularError(esperado: Double, obtenido: Double): Double =
  math.abs(esperado - obtenido)
```

**Explicación:** La función retorna la diferencia absoluta entre el valor esperado y el valor aproximado obtenido mediante la regla de Simpson.  
Se utiliza math.abs para garantizar que el error siempre sea positivo, lo cual facilita la comparación de resultados y su interpretación en los reportes.
Además, no se aplica redondeo dentro de la función para preservar toda la precisión numérica del cálculo.

---

## 5. Codificación de las Integrales

A continuación se presenta la implementación de los 7 escenarios de prueba propuestos.

### Integral 1: Función Polinómica

**Función:** f(x) = -x² + 8x - 12

```scala
val funcion1: Double => Double = x => -math.pow(x, 2) + 8 * x - 12
val esperado1: Double = 7.33
val obtenido1: Double = integracion(funcion1, 3, 5)
val error1: Double = calcularError(esperado1, obtenido1)
```

### Integral 2: Función Cuadrática

**Función:** f(x) = 3x²

```scala
val funcion2: Double => Double = x => 3 * math.pow(x, 2)
val esperado2: Double = 8.0
val obtenido2: Double = integracion(funcion2, 0, 2)
val error2: Double = calcularError(esperado2, obtenido2)
```

### Integral 3: Polinomio de Grado 4

**Función:** f(x) = x + 2x² - x³ + 5x⁴

```scala
val funcion3: Double => Double = x => x + 2 * math.pow(x, 2) - math.pow(x, 3) + 5 * math.pow(x, 4)
val esperado3: Double = 3.333
val obtenido3: Double = integracion(funcion3, -1, 1)
val error3: Double = calcularError(esperado3, obtenido3)
```

### Integral 4: Función Racional

**Función:** f(x) = (2x+1)/(x²+x)

```scala
val funcion4: Double => Double = x => (2 * x + 1) / (math.pow(x, 2) + x)
val esperado4: Double = 1.09861
val obtenido4: Double = integracion(funcion4, 1, 2)
val error4: Double = calcularError(esperado4, obtenido4)
```

### Integral 5: Función Exponencial

**Función:** f(x) = eˣ

```scala
val funcion5: Double => Double = x => math.exp(x)
val esperado5: Double = 1.71828
val obtenido5: Double = integracion(funcion5, 0, 1)
val error5: Double = calcularError(esperado5, obtenido5)
```

### Integral 6: Función Irracional

**Función:** f(x) = 1/√(x-1)

```scala
val funcion6: Double => Double = x => 1 / math.sqrt(x - 1)
val esperado6: Double = 0.828427
val obtenido6: Double = integracion(funcion6, 2, 3)
val error6: Double = calcularError(esperado6, obtenido6)
```

### Integral 7: Racional Trigonométrica

**Función:** f(x) = 1/(1+x²)

```scala
val funcion7: Double => Double = x => 1 / (1 + math.pow(x, 2))
val esperado7: Double = 0.785398
val obtenido7: Double = integracion(funcion7, 0, 1)
val error7: Double = calcularError(esperado7, obtenido7)
```

---

## 6. Análisis de Resultados

| Integral  | Tipo de Función | Valor Esperado | Valor Obtenido | Error Absoluto |
|:---|:---|:---|:---|:---|
| **Integral 1** | Polinomio (Grado 2) | 7.33 | 7.33 | **0.0033333333333329662** |
| **Integral 2** | Cuadrática | 8.0 | 8.0 | **0.0** |
| **Integral 3** | Polinomio (Grado 4) | 3.333 | 4.67 | **1.3336666666666668** |
| **Integral 4** | Racional | 1.09861 | 1.1 | **0.0013899999999997803** |
| **Integral 5** | Exponencial | 1.71828 | 1.72 | **5.811518765928003E-4** |
| **Integral 6** | Irracional | 0.828427 | 0.83 | **4.2185081624213083E-4** |
| **Integral 7** | Trigonométrica | 0.785398 | 0.79 | **0.0020646666666667146** |

---

## 7. Conclusiones

Tras el análisis de la implementación y los resultados obtenidos, se concluye lo siguiente:

1. **Abstracción y Reutilización:** La adopción del paradigma funcional, mediante el uso de Funciones de Orden Superior, permitió abstraer la lógica algorítmica de la integral numérica. Esto demuestra que es posible crear una única función de integración.

2. **Validación Numérica:** El método de Simpson 1/3 exhibe una precisión excepcional (con convergencia de error ≈ 0.0) para funciones cuadráticas, exponenciales y racionales dentro de intervalos controlados. Esto valida su eficacia como herramienta de aproximación.

3. **Limitaciones Teóricas:** La divergencia observada en la **Integral 3** (Polinomio de grado 4), con un error de 1.33, confirma la limitación teórica del método, el cual garantiza exactitud solo para polinomios de grado n ≤ 3. Para grados superiores, sería necesario implementar la regla de Simpson compuesta o aumentar la discretización del intervalo.

4. **Robustez del Lenguaje:** El sistema de tipos estático de Scala y la inmutabilidad de datos garantizan una ejecución segura, eliminando la posibilidad de efectos colaterales comunes en implementaciones imperativas.

---