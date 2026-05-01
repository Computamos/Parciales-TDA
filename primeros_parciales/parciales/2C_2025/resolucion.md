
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
| B) Cuando el trabajo de división + combinación crece más rápido que el trabajo total de los subproblemas **CORRECTA**| B) Qué tan temprano se pueden detectar las violaciones de restricciones **CORRECTA**|
| C) Cuando hay más de dos subproblemas | C) La profundidad del árbol de búsqueda |
| D) Cuando los subproblemas no son de igual tamaño | D) El orden de las soluciones en el espacio |
| **II. Marque el orden de complejidad correcto de la recurrencia $T(n) = 16T(n/4) + n$** | **V. La propiedad de elección greedy significa:** |
| A) $\Theta(n \log n)$ | A) Cualquier elección lleva a una solución óptima |
| B) $\Theta(\log^2 n)$ | B) La elección localmente óptima lleva a una solución globalmente óptima **CORRECTA**|
| C) $\Theta(n^2 \log n)$ | C) Las elecciones pueden deshacerse si es necesario |
| D) $\Theta(n^2)$ **CORRECTA** | D) Existen múltiples soluciones óptimas |
| **III. Conviene aplicar programación dinámica si el problema en cuestión cumple:** | **VI. Marcar los sistemas de monedas donde el greedy funcionaría** |
| A) Se pueden usar soluciones óptimas de subproblemas para encontrar la solución óptima del problema | A) Las monedas son de cualquier denominación |
| B) Se usa un mismo subproblema para resolver diferentes problemas mayores | B) Monedas de 1, 3 y 9 centavos **CORRECTA**|
| C) Los dos anteriores **CORRECTA**| C) Monedas de 2, 4 y 6 centavos |
| D) Ninguna propiedad | D) Monedas de 1, 2, 7 y 10 centavos |

---

### Ej 2: (18 Puntos)
Para cada uno de los siguientes problemas, determine la técnica (Divide & Conquer, Greedy, Dinámica Top-Down, Dinámica Bottom-Up) que emplearía para resolverlo teniendo en cuenta los siguientes factores ordenados de mayor a menor importancia: corectitud, complejidad/eficiencia temporal, complejidad/eficiencia espacial y simplicidad. Justifique su elección y/o la no elección de las otras técnicas de acuerdo a estos factores. Cada ítem aporta 6 pts. a la nota.
> **NOTA DE ALGUIEN QUE HIZO ESTE PARCIAL EL DÍA DE SU PUBLICACIÓN:** yo no sé qué pasó en el momento en que diseñaron este parcial, pero el espacio que había para escribir era demasiado pequeño para escribir todo lo que te pedían en la consigna.

* **I) Fibonacci:** 
    
    ---

    PD-BU porque es correcto y es $O(n)$ temporal y $O(1)$ espacial. PD-TD es corecto y tiene complejidad temporal $O(n)$ pero tiene $O(n)$ espacial. D&C y Greedy no son correctos.

    ---

* **II) Problema del cambio (dar un vuelto con menor cantidad de monedas, hay monedas de $k$ diferentes valores con disponibilidad infinita):** 

    ---

    PD-TD y PD-BU porque son las únicas correctas y tienen las mismas complejidades. Tanto D&C como Greedy no son correctas.

    ---
    
* **III) Multiplicación de 2 números enteros de $n$ bits:** 

    ---
    D&C si usamos el algoritmo de Karatsuba porque es correcto y es $O(n^t)$ temporal (con $0\leq t \lt $) y $O(1)$ espacial. Greedy es $\Omega(n^2)$ temporal y $O(1)$ espacial, PD es correcto pero aumenta la complejidad temporal y espacial más que Greedy.

    ---
---

### Ej 3: (20 Puntos)
Dada una lista $n$ de tareas con un determinado orden, donde cada tarea $i = 1, \dots, n$ toma $t_i$ unidades de tiempo en ser completada. Sea $demora_i = \sum_{j=1}^{i} t_j$ el tiempo que se debe esperar para que la $i$-ésima tarea sea completada (es decir, para completar cada tarea es necesario que se completen todas las anteriores cada vez). Nos interesa elegir un orden en el cual resolver las tareas de manera que se minimice la sumatoria de demoras de todas: $\sum_{i=1}^{n} demora_i$.

* **a)** Plantear cómo sería el orden de las tareas en un algoritmo greedy (5pts)

    ---

    El orden de las tareas sería el siguiente: las tareas serían ordenadas ascendentemente según $t_i$. 
    
    ---

* **b)** Demuestre que ese algoritmo greedy es correcto. Su demostración debe mostrar que no existe ninguna solución que requiera menos demora total que la obtenida por el algoritmo greedy (15pts)

    ---

    **Lema 1:** sea $G=\{g_1, g_2, \dots, g_n\}$ la solución greedy y sea $O=\{o_1, o_2, \dots, o_n\}$ una solución óptima, sea $1\leq k \leq n$ entonces $g_k \leq o_k$
    
    > Nota del escritor: la demo de Greedy suele ser la más complicada posible para un primer parcial. A veces uno comienza haciendo la demo por un lado pero luego te chocas con una pared, si tienes más de 5 minutos en la pared puedes considerar cambiar la estrategia de demostración. Dejo un pequeño intento de demostrar esto usando Greedy Stays Ahead.
    >
    >
    >**Demostración por inducción:**
    >
    > * **Caso base (k=1):** g_1 \leq o_1$ pues la solución greedy ordena de forma ascendente según la demora de la i-ésima tarea, por lo tanto $g_1 \leq o_1$.
    >
    > * **Paso inductivo:**
        > **HI(m)**: $g_m \leq o_m$ con $1 \leq m \lt k$.
        >
        > Quiero probar que **HI(m+1)** es verdadero.
        >
        > Luego tenemos que:
        >
        > $$
        > g_{m+1} \leq o_{m+1} \\
        > $$
        > Acá medio que la cosa ya se ve mal.
        > $$
        > g_{m} + g_{m+1} \leq o_{m} + o_{m+1} \\
        > $$
        > Acá ya se pudrió, mejor ir por otro lado.
    
    **Demostración por intercambio:** Asumamos que $G \neq O$, por lo tanto existe algún valor de $k$ con $1\leq k \leq n$ tal que $g_k \neq o_k$.

    Como sabemos que $G$ ordena las tareas según el tiempo necesario para poder completarlas, entonces si $G \neq O$ es porque existen dos tareas dentro de $O$ tales que $o_{m} > o_{m+1}$ con $1\leq m \lt k$; luego, tenemos que:
    $$
    demora_{o_m} = \underbrace{\sum_{i=1}^{m-1}{o_i}}_{C} + o_{m} \\
    demora_{o_{m+1}} = demora_{o_m} + o_{m+1} = C + o_{m} + o_{m+1}\\
    $$
    Luego
    $$
    demora_{o_m} + demora_{o_{m+1}} = C + o_{m} + C + o_{m} + o_{m+1} = 2C + 2o_{m} + o_{m+1}\\
    $$

    Si intercambiamos de lugar a $o_{m}$ con $o_{m+1}$, entonces tenemos que
    $$
    demora_{o_m+1} + demora_{o_m} = C + o_{m+1} + C + o_{m+1} + o_{m} = 2C + 2o_{m+1} + o_{m}\\
    $$

    Veamos la diferencia entre realizar el intercambio o no

    $$
    \underbrace{(2C + 2o_{m} + o_{m+1})}_{\text{sin intercambiar}} - \underbrace{(2C + 2o_{m+1} + o_{m})}_{\text{intercambiando}} = o_m - o_{m+1}
    $$

    Sabiamos que $o_m > o_{m+1}$, luego 

    $$
    o_m - o_{m+1} \gt 0 \\
    \underbrace{(2C + 2o_{m} + o_{m+1})}_{\text{sin intercambiar}} - \underbrace{(2C + 2o_{m+1} + o_{m})}_{\text{intercambiando}} \gt 0 \\
    \underbrace{(2C + 2o_{m} + o_{m+1})}_{\text{sin intercambiar}} \gt \underbrace{(2C + 2o_{m+1} + o_{m})}_{\text{intercambiando}} \\
    $$

    Vemos que si intercambiamos a ambos elementos de lugar en $O$ priorizando el orden de finalización de la tarea, repetidamente hasta que no queden más pares adyacentes fuera de orden, como el numero de pares posibles es finito y en cada intercambio reducimos en 1 la cantidad de pares fuera de orden, entonces el proceso siempre termina y la suma de $O$ puede mejorar o quedarse igual; si no quedan más pares fuera de orden, entonces es porque llegamos a $G$, luego:

    $$
    \sum_{i=1}^{n}demora_{g_i} \leq \sum_{i=1}^{n}demora_{o_i}
    $$

    Como $O$ es óptima, entonces:

    $$
    \sum_{i=1}^{n}demora_{o_i} \leq \sum_{i=1}^{n}demora_{g_i}
    $$

    Finalmente como tenemos que:

    $$
    \sum_{i=1}^{n}demora_{g_i} \leq \sum_{i=1}^{n}demora_{o_i} \land \sum_{i=1}^{n}demora_{o_i} \leq \sum_{i=1}^{n}demora_{g_i} \iff \\

    \iff \sum_{i=1}^{n}demora_{g_i} = \sum_{i=1}^{n}demora_{o_i}
    $$

    y $G$ es óptima es una solución óptima.

    ---

---

### Ej 4: (30 Puntos) 

> **ACLARADO DURANTE PARCIAL:** El orden de las secuencias importa.

Queremos contar cuántas combinaciones distintas de secuencias $v = (v_1, v_2, \dots, v_n)$ existen tal que $v_i \in \mathbb{N}, 1 \le v_i \le k$ y $\sum_{i=1}^{n} v_i = s$, donde $n, k$ y $s$ son parámetros. El algoritmo diseñado debe estar basado en la técnica de Programación Dinámica. Considere a $k$ como constante. Note que se debe cumplir $n \le s \le n \cdot k$ para que la respuesta no sea trivial.

* **a)** Definir de forma recursiva la función $combinaciones(n, k, s)$ que calcule la cantidad de formas de conseguir la suma $s$ con las restricciones explicadas. No olvide definir los casos base (10 pts).
    
    ---

    $$combinaciones(n, k, s) = \begin{cases}
    0 & \text{, si } \lnot (n \le s \le n \cdot k) \\
    1 & \text{, si } n = 0 \land s = 0 \\
    \sum_{i=1}^{k}combinaciones(n-1, k, s-i) & \text{, c.c}
    \end{cases}
    $$
    
    ---

* **b)** Demostrar que se cumple la propiedad de superposición de subproblemas (10 pts).

    ---

    Existe la superposición de subproblemas porque la cantidad de estados posibles es $O(n\times k\times s) = O(n\times s)$ (porque $k$ es constante) y la cantidad de subproblemas es $\Omega(k^n)$. Finalmente tenemos que $O(n\times s) \lt\lt \Omega(k^n)$ 

    ---

* **c)** Definir un algoritmo (escribir pseudocódigo) top-down para calcular $combinaciones(n, k, s)$ indicando claramente las estructuras de datos utilizadas y la complejidad temporal y espacial resultantes (10 pts).

    ---

    ```python
    # pseudocódigo con python
    dp = matriz de n x s donde la posición i-j significa: la mayor cantidad de vectores `v` de tamaño `i` que suman `s` usando números enteros entre 1 y `k`. Se inicializa con un cero en cada casilla.

    def combinaciones(n:int, k:int, s:int):

        if not (n <= s <= n*k):
            return 0
        
        if n == 0 and s == 0:
            return 1
        
        if dp[n][s] != 0:
            return dp[n][s]

        res:int = 0
        for i in range(1, k+1):
            res += combinaciones(n-1, k, s-i)

        dp[n][s] = res

        return res
    ```
    
    > **ACLARACIÓN para aquel que lea este markdown**: no es necesario hacer esto de pseudocódigo con python, pueden usar cualquier otro tipo de pseudocódigo (el formal de la materia o mezclando con lenguajes de programación... no lo hagan con c++ porque los matan). 
    
    ---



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

$$
a = 2, \ b = 2, \ f(n) = O(1) \\
$$
$$
\text{Luego}\\
$$
$$
T(n) = 2\times T(n/2) + O(1)
$$

$$
\text{Por el caso 1 del teorema maestro tenemos que}
$$
$$
f(n) = O(n^{((\log_c a) - \epsilon)}), \epsilon > 0
$$
$$
\text{Si tomamos } \epsilon = 1 \implies \\

\implies O(1) = O(n^{((\log_{2}{2}) - 1)}) = \\
\quad\quad\ \ = O(n^{ 1- 1}) = \\ 
\quad\ \ = O(n^{0}) = \\ 
\ = O(1)
$$

Finalmente, la complejidad temporal es $O(n^{(\log_{2}{2})}) = O(n)$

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

* Asumiendo que las líneas 4 y 5 son $O(1)$, reporte la complejidad del algoritmo.

    ---

    $$
    O(h\times 2^h)
    $$

    ---

* Dibuje el árbol de recursión con $h = [1, 5, 3]$. Para los nodos de soluciones válidas, escriba su valor.

    ---

    ```mermaid
    graph TD
        Raiz("[]") --- A("[A]")
        Raiz("[]") --- C("[C]")

        A --- AA("[A, A]")
        A --- AC("[A, C]")
        C --- CA("[C, A]")
        C --- CC("[C, C]")

        AA --- AAA("[A, A, A]")
        AA --- AAC("[A, A, C]")
        AC --- ACA("[A, C, A]")
        AC --- ACC("[A, C, C]")
        CA --- CAA("[C, A, A]")
        CA --- CAC("[C, A, C]")
        CC --- CCA("[C, C, A]")
        CC --- CCC("[C, C, C]")

        AAA --- SAAA('sum_a = 9 ; sum_c = 0 ; sum_a - sum = 9')
        AAC --- SAAC('sum_a = 6 ; sum_c = 3 ; sum_a - sum = 3')
        ACA --- SACA('sum_a = 4 ; sum_c = 3 ; sum_a - sum = 1')
        ACC --- SACC('sum_a = 1 ; sum_c = 8 ; sum_a - sum = 7')
        CAA --- SCAA('sum_a = 8 ; sum_c = 1 ; sum_a - sum = 7')
        CAC --- SCAC('sum_a = 4 ; sum_c = 5 ; sum_a - sum = 1')
        CCA --- SCCA('sum_a = 3 ; sum_c = 6 ; sum_a - sum = 3')
        CCC --- SCCC('sum_a = 0 ; sum_c = 9 ; sum_a - sum = 9')
    ```

    ---
