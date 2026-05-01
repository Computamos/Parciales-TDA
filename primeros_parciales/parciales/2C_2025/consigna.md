
# Material útil


* Permite resolver relaciones de recurrencia de la forma:
$$T(n) = \begin{cases} a \, T(n/c) + f(n) & \text{si } n > 1 \\ 1 & \text{si } n = 1 \end{cases}$$

* Si $f(n) = O(n^{((\log_c a) - \epsilon)})$ para $\epsilon > 0$, entonces $T(n) = \Theta(n^{\log_c a})$
* Si $f(n) = \Theta(n^{\log_c a})$, entonces $T(n) = \Theta(n^{\log_c a} \log n)$
* Si $f(n) = \Theta(n^{\log_c a} \log^k n)$ para algún $k \geq 0$, entonces $T(n) = \Theta(n^{\log_c a} \log^{k+1} n)$ (generalización del caso anterior)
* Si $f(n) = \Omega(n^{((\log_c a) + \epsilon)})$ para $\epsilon > 0$ y $a f(n/c) < k f(n)$ para $k < 1$ y $n$ suficientemente grandes, entonces $T(n) = \Theta(f(n))$

---
---


# 1er Parcial - Técnica y Diseño de Algoritmos (ex Algo3)
**29 de Sept. 2025 - 2do Cuatrimestre**

**Duración:** 4 horas. Este examen es individual y a libro cerrado. La nota de aprobación es de 60/100 puntos. Solo Ej. 3 y 4 pueden responderse en hoja aparte.

---

### Ej 1: (12 Puntos)
Marque la/s opcion/es correcta/s. En el punto (3), marque la opción (C) si cree valen tanto (A) como (B). **Puntajes: Correcto: 2 pts | Parcial: 0 pts | Incorrecto: -1 pt**

| I. En el paradigma divide y vencerás, ¿qué condiciones deben cumplir para que el costo de división + combinación domine la complejidad total del algoritmo? | IV. ¿Qué determina principalmente la efectividad de la poda en backtracking? |
| :--- | :--- |
| A) Cuando el costo de combinación es mayor o igual que el de división | A) El número total de variables |
| B) Cuando el trabajo de división + combinación crece más rápido que el trabajo total de los subproblemas | B) Qué tan temprano se pueden detectar las violaciones de restricciones |
| C) Cuando hay más de dos subproblemas | C) La profundidad del árbol de búsqueda |
| D) Cuando los subproblemas no son de igual tamaño | D) El orden de las soluciones en el espacio |
| **II. Marque el orden de complejidad correcto de la recurrencia $T(n) = 16T(n/4) + n$** | **V. La propiedad de elección greedy significa:** |
| A) $\Theta(n \log n)$ | A) Cualquier elección lleva a una solución óptima |
| B) $\Theta(\log^2 n)$ | B) La elección localmente óptima lleva a una solución globalmente óptima |
| C) $\Theta(n^2 \log n)$ | C) Las elecciones pueden deshacerse si es necesario |
| D) $\Theta(n^2)$ | D) Existen múltiples soluciones óptimas |
| **III. Conviene aplicar programación dinámica si el problema en cuestión cumple:** | **VI. Marcar los sistemas de monedas donde el greedy funcionaría** |
| A) Se pueden usar soluciones óptimas de subproblemas para encontrar la solución óptima del problema | A) Las monedas son de cualquier denominación |
| B) Se usa un mismo subproblema para resolver diferentes problemas mayores | B) Monedas de 1, 3 y 9 centavos |
| C) Los dos anteriores | C) Monedas de 2, 4 y 6 centavos |
| D) Ninguna propiedad | D) Monedas de 1, 2, 7 y 10 centavos |

---

### Ej 2: (18 Puntos)
Para cada uno de los siguientes problemas, determine la técnica (Divide & Conquer, Greedy, Dinámica Top-Down, Dinámica Bottom-Up) que emplearía para resolverlo teniendo en cuenta los siguientes factores ordenados de mayor a menor importancia: corectitud, complejidad/eficiencia temporal, complejidad/eficiencia espacial y simplicidad. Justifique su elección y/o la no elección de las otras técnicas de acuerdo a estos factores. Cada ítem aporta 6 pts. a la nota.

* **I) Fibonacci**
* **II) Problema del cambio** (dar un vuelto con menor cantidad de monedas, hay monedas de $k$ diferentes valores con disponibilidad infinita)
* **III) Multiplicación de 2 números enteros de $n$ bits**

---

### Ej 3: (20 Puntos)
Dada una lista $n$ de tareas con un determinado orden, donde cada tarea $i = 1, \dots, n$ toma $t_i$ unidades de tiempo en ser completada. Sea $demora_i = \sum_{j=1}^{i} t_j$ el tiempo que se debe esperar para que la $i$-ésima tarea sea completada (es decir, para completar cada tarea es necesario que se completen todas las anteriores cada vez). Nos interesa elegir un orden en el cual resolver las tareas de manera que se minimice la sumatoria de demoras de todas: $\sum_{i=1}^{n} demora_i$.

* **a)** Plantear cómo sería el orden de las tareas en un algoritmo greedy (5pts)
* **b)** Demuestre que ese algoritmo greedy es correcto. Su demostración debe mostrar que no existe ninguna solución que requiera menos demora total que la obtenida por el algoritmo greedy (15pts)

---

### Ej 4: (30 Puntos) 

> **El orden de las secuencias importa**

Queremos contar cuántas combinaciones distintas de secuencias $v = (v_1, v_2, \dots, v_n)$ existen tal que $v_i \in \mathbb{N}, 1 \le v_i \le k$ y $\sum_{i=1}^{n} v_i = s$, donde $n, k$ y $s$ son parámetros. El algoritmo diseñado debe estar basado en la técnica de Programación Dinámica. Considere a $k$ como constante. Note que se debe cumplir $n \le s \le n \cdot k$ para que la respuesta no sea trivial.

* **a)** Definir de forma recursiva la función $combinaciones(n, k, s)$ que calcule la cantidad de formas de conseguir la suma $s$ con las restricciones explicadas. No olvide definir los casos base (10 pts).
* **b)** Demostrar que se cumple la propiedad de superposición de subproblemas (10 pts).
* **c)** Definir un algoritmo (escribir pseudocódigo) top-down para calcular $combinaciones(n, k, s)$ indicando claramente las estructuras de datos utilizadas y la complejidad temporal y espacial resultantes (10 pts).

---

### Ej 5: (10 Puntos) 
Analice la complejidad temporal del siguiente algoritmo usando el Teorema Maestro:

```python
def es_derecha_dominante(arr, inicio, fin):
    if fin - inicio == 1:
        return True, arr[inicio]
    
    medio = (inicio + fin) // 2
    
    izq_dominante, suma_izq = es_derecha_dominante(arr, inicio, medio)
    der_dominante, suma_der = es_derecha_dominante(arr, medio, fin)
    
    es_dominante = (suma_der > suma_izq) and izq_dominante and der_dominante
    suma_total = suma_izq + suma_der
    
    return es_dominante, suma_total
```

Describa $a$ (número de subproblemas), $b$ (factor de división), $f(n)$ (costo de dividir+combinar), caso del Teorema Maestro y complejidad final.

---

### Ej 6: (10 Puntos) 
El parcial terminó y tenés que repartir las $n$ entregas entre dos ayudantes (Alicia y Carlos) para que corrijan. Cada parcial tiene una cantidad de hojas $h_j$. Tu objetivo es minimizar la diferencia entre la cantidad de hojas que debe corregir cada ayudante. Para ver cuál es la mínima diferencia de hojas que podés conseguir, hacés el siguiente algoritmo de backtracking:

```python
1  def particion(h, solucion):
2      if len(solucion) == len(h):
3          return diferencia(h, solucion)
4      part_a = solucion + ['A']
5      part_c = solucion + ['C']
6      return min(particion(h, part_a),
7                 particion(h, part_c))
8
9  def diferencia(h, solucion):
10     sum_a = 0
11     sum_c = 0
12     for i in range(len(h)):
13         if solucion[i] == 'A':
14             sum_a += h[i]
15         if solucion[i] == 'C':
16             sum_c += h[i]
17     return abs(sum_a - sum_c)
```

Asumiendo que las líneas 4 y 5 son $O(1)$, reporte la complejidad del algoritmo.

Dibuje el árbol de recursión con $h = [1, 5, 3]$. Para los nodos de soluciones válidas, escriba su valor.