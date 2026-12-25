@inf1|Python básico, variables e iteradores (T1 y T2)|60|2|nb:1,nb:2
? Lo mínimo para no perder puntos tontos: qué devuelve cada operador, la diferencia entre **imprimir y devolver**, y cómo recorre los números `range`.
- `/` siempre da `float` (`6/2` es `3.0`); `//` es división entera; `%` es el resto; `**` potencia. Precedencia lógica: `not` > `and` > `or`.
- `return` devuelve un valor que puedes seguir usando; `print` solo escribe y la función devuelve `None`.
- `range(a,b,paso)` **excluye** `b`. `range(10,4,-2)` recorre 10, 8, 6.
- Asignación múltiple: `a, b = b, a` intercambia. Complejos: `z.real`, `z.imag`, `z.conjugate()`, `abs(z)`.
- Patrón acumulador: inicializa **antes** del bucle, actualiza dentro, devuelve **después**.
+ Lee el enunciado y escribe primero la llamada de ejemplo y lo que debe devolver.
+ Decide el acumulador: ¿número (0 o 1), cadena (`""`) o lista (`[]`)?
+ Comprueba el caso raro: lista vacía, 0, un solo elemento.
* Número de múltiplos de `n` entre `a` y `b`.
= ```python
def num_multiplos(a, b, n):
    cont = 0
    for x in range(a, b + 1):
        if x % n == 0:
            cont += 1
    return cont
```
`num_multiplos(10,21,3)` da 4: son 12, 15, 18 y 21.
! Poner el `return` dentro del `for`: la función acaba en la primera vuelta. Mira siempre la indentación.
# No me has pasado ningún examen de Informática, así que los ejercicios siguen las relaciones oficiales de tu asignatura. Si consigues uno, pégalo en el chat y ajustamos.
~ python return vs print funciones bucle for range principiantes
> Define `divisores_primos_de(x)`, que devuelve la lista de divisores primos de `x`. | Relación T1, ejercicio 17
< ```python
def es_primo(n):
    if n < 2:
        return False
    for d in range(2, int(n**0.5) + 1):
        if n % d == 0:
            return False
    return True

def divisores_primos_de(x):
    res = []
    for d in range(2, x + 1):
        if x % d == 0 and es_primo(d):
            res.append(d)
    return res
```
`divisores_primos_de(34986)` → `[2, 3, 7, 17]`.
> Define `recorrido(n,s,m)`: casillas que pisa un conejo en una pista circular de `n` casillas si empieza en la 0, avanza `s` en cada salto y da `m` saltos. | Relación T2, ejercicio 10
< ```python
def recorrido(n, s, m):
    pos = 0
    res = [0]
    for _ in range(m):
        pos = (pos + s) % n
        res.append(pos)
    return res
```
El `% n` es lo que «cierra» el círculo. `recorrido(10,2,7)` → `[0, 2, 4, 6, 8, 0, 2, 4]`.
@inf2|Secuencias: strings, tuplas y listas (T3)|80|1|nb:3
? Strings y tuplas son **inmutables**; las listas, mutables. Casi todos los errores difíciles de encontrar salen de olvidar que una variable es una **referencia**.
- Slicing `s[inicio:fin:paso]`, sin incluir `fin`. `s[::-1]` invierte. `s[-1]` es el último.
- `q = p` **no copia**: ambos nombres apuntan a la misma lista. Copia con `p[:]` o `p.copy()`; si hay listas dentro, `copy.deepcopy(p)`.
- Métodos **destructivos** (modifican y devuelven `None`): `append`, `extend`, `insert`, `remove`, `sort`, `reverse`. `pop` modifica y además devuelve el elemento.
- `sorted(l)` devuelve una lista nueva; `l.sort()` modifica `l`.
- Strings: `split`, `join`, `replace`, `strip`, `lower`, `count`, `find` (−1 si no está), `index` (error si no está).
+ ¿Te piden **devolver** una lista nueva o **modificar** la que te dan? Subráyalo en el enunciado.
+ Matriz = lista de filas. `m[i][j]`: fila `i`, columna `j`. `len(m)` filas, `len(m[0])` columnas.
* `p=[3,4]; t=[1,p,2]; r=t[:]; r[0]=8; r[1][0]=5`. ¿Cuánto valen `t` y `r`?
= `r` es `[8,[5,4],2]` y `t` es `[1,[5,4],2]`. La copia `t[:]` es superficial: el primer nivel es nuevo, pero la sublista `p` es la misma para los dos.
! `l = l.append(3)` deja `l` en `None`. Y `[[0]*3]*2` crea dos veces **la misma** fila.
~ python listas mutabilidad referencias copia superficial deepcopy
> Define `invertir_lista(l)`, que **modifica** `l` invirtiendo su orden, sin usar `reverse`. | Relación T3, ejercicio 19
< ```python
def invertir_lista(l):
    for i in range(len(l) // 2):
        l[i], l[-1 - i] = l[-1 - i], l[i]
```
Solo hasta la mitad: si recorres entera, la vuelves a dejar como estaba. No lleva `return`.
> Define `escalar_mat_destr(x,m)`: multiplica la matriz `m` por `x` modificándola, y la devuelve. | Relación T3, ejercicio 21
< ```python
def escalar_mat_destr(x, m):
    for i in range(len(m)):
        for j in range(len(m[i])):
            m[i][j] *= x
    return m
```
Con `for x in fila: x *= k` no cambiaría nada: estarías reasignando la variable del bucle.
> Define `sublista_consecutiva_mayor(l)`: la racha más larga de elementos iguales (al menos dos); si no hay, `[]`; si empatan, la primera. | Relación T3, ejercicio 24
< ```python
def sublista_consecutiva_mayor(l):
    mejor, actual = [], l[:1]
    for x in l[1:]:
        if x == actual[-1]:
            actual.append(x)
        else:
            actual = [x]
        if len(actual) >= 2 and len(actual) > len(mejor):
            mejor = actual[:]
    return mejor
```
El `>` estricto garantiza que gane la primera en caso de empate.
@inf3|Control de flujo, excepciones y funciones (T4)|90|1|nb:4
? `for` cuando sabes qué recorres; `while` cuando sabes **cuándo parar**. Y el `else` de un bucle se ejecuta solo si no hubo `break`.
- `break` sale del bucle más interno; `continue` salta a la siguiente vuelta; `return` acaba la función entera.
- `for i, x in enumerate(l)` da posición y elemento. `for x, y in zip(l, m)` los recorre en paralelo y para en el más corto.
- `zip(*m)` **traspone** una matriz (da tuplas).
- Excepciones: `try: … except ValueError: …`. Lanzar: `raise ValueError("mensaje")`. Las típicas: `ValueError`, `TypeError`, `IndexError`, `KeyError`, `ZeroDivisionError`.
- Argumentos por defecto al final (`def f(x, y=0)`); `*args` recoge los que sobren en una tupla; `f(*lista)` desempaqueta.
- Las variables de dentro de una función son **locales**.
+ `while`: escribe primero la condición de parada y asegúrate de que algo cambia en cada vuelta.
+ Pedir datos válidos: `while True` + `try` + `return`/`break` si es correcto.
* Comprueba con `while` si una lista está ordenada.
= ```python
def ordenada(l):
    i = 0
    while i < len(l) - 1 and l[i] <= l[i + 1]:
        i += 1
    return i >= len(l) - 1
```
Funciona también con la lista vacía y con un solo elemento.
! Un valor por defecto **mutable** (`def f(l=[])`) se crea una sola vez y se comparte entre llamadas. Usa `None` y créalo dentro.
~ python while break continue else enumerate zip try except
> Define `mezcla(l1,l2)`: recibe dos listas ordenadas y devuelve su mezcla ordenada, sin usar `sort` ni `sorted`. | Relación T4, ejercicio 13
< ```python
def mezcla(l1, l2):
    i, j, res = 0, 0, []
    while i < len(l1) and j < len(l2):
        if l1[i] <= l2[j]:
            res.append(l1[i])
            i += 1
        else:
            res.append(l2[j])
            j += 1
    return res + l1[i:] + l2[j:]
```
Al salir del `while` una de las dos se ha agotado; lo que quede de la otra ya está ordenado.
> Define `factoriza_primos(n)`, que devuelve `[(p1,e1),(p2,e2),…]`, sin usar una lista de primos. | Relación T4, ejercicio 16
< ```python
def factoriza_primos(n):
    res = []
    p = 2
    while p * p <= n:
        e = 0
        while n % p == 0:
            n //= p
            e += 1
        if e > 0:
            res.append((p, e))
        p += 1
    if n > 1:
        res.append((n, 1))
    return res
```
No hace falta comprobar que `p` es primo: si fuera compuesto, sus factores ya habrían salido. `factoriza_primos(272250)` → `[(2,1),(3,2),(5,3),(11,2)]`.
> Define `conectados_n_q(n,q)`: grupos de personas de una mesa redonda de `n` que se alcanzan contando de `q` en `q`. | Relación T4, ejercicio 17
< ```python
def conectados_n_q(n, q):
    vistos, res = [], []
    for i in range(n):
        if i not in vistos:
            grupo, x = [], i
            while x not in grupo:
                grupo.append(x)
                vistos.append(x)
                x = (x + q) % n
            res.append(grupo)
    return res
```
`conectados_n_q(12,8)` → `[[0,8,4],[1,9,5],[2,10,6],[3,11,7]]`. Dato curioso de Básica: hay $\operatorname{mcd}(n,q)$ grupos.
@inf4|Recursión (T5)|90|1|nb:5
? Una función recursiva resuelve un caso pequeño directamente y **confía** en sí misma para el resto. Tu trabajo son solo dos cosas: el caso base y cómo combinar.
- **Caso base**: la entrada más simple, sin llamada recursiva. **Caso recursivo**: llama con algo *estrictamente más pequeño*.
- Esquema sobre listas: vacía → base; si no, combina `l[0]` con `f(l[1:])`.
- Esquema sobre números: `n//10` y `n%10` para dígitos; `n-1` para sumas y productos.
- **Recursión de cola** con acumulador: la llamada recursiva es lo último que se hace. `def f(l, acc=0)`.
- Listas **anidadas**: si `l[0]` es una lista, hay que llamar a la función sobre `l[0]` **y** sobre `l[1:]`.
- Python limita la profundidad (unas 1000 llamadas): `RecursionError`.
+ Escribe la frase: «el resultado para `l` es … usando el resultado para `l[1:]`».
+ Traza a mano con una entrada de tamaño 2.
* Número de apariciones de `x` en una lista anidada a cualquier profundidad.
= ```python
def ocurrencias_prof(x, l):
    if l == []:
        return 0
    if type(l[0]) is list:
        return ocurrencias_prof(x, l[0]) + ocurrencias_prof(x, l[1:])
    return (1 if l[0] == x else 0) + ocurrencias_prof(x, l[1:])
```
! Olvidar el `return` delante de la llamada recursiva: la función devuelve `None` y no da error hasta más tarde.
# En tu cuaderno del tema 5 tienes hechos los ejercicios 1 a 5 y vacíos los demás, justo los de listas anidadas. Empieza por ahí.
~ recursividad python listas anidadas caso base paso a paso
& hanoi
> Define `sustituye_prof(x,y,l)`: cambia `x` por `y` en una lista anidada a cualquier nivel. | Relación T5, ejercicio 7 (lo tienes sin hacer)
< ```python
def sustituye_prof(x, y, l):
    if l == []:
        return []
    if type(l[0]) is list:
        return [sustituye_prof(x, y, l[0])] + sustituye_prof(x, y, l[1:])
    return [y if l[0] == x else l[0]] + sustituye_prof(x, y, l[1:])
```
Compara con `aplana`: aquí la sublista se vuelve a meter **entre corchetes** para conservar la estructura.
> Define `mitadPares(xs)` por recursión y con recursión de cola: elementos en posición par. | Relación T5, ejercicio 10
< ```python
def mitadPares(xs):
    if xs == []:
        return []
    return [xs[0]] + mitadPares(xs[2:])

def mitadPares_cola(xs, acc=None):
    acc = acc or []
    if xs == []:
        return acc
    return mitadPares_cola(xs[2:], acc + [xs[0]])
```
Con un solo elemento, `xs[2:]` es `[]`: no hace falta caso base extra.
> Define `hanoi(n)`, que imprime los movimientos para llevar `n` discos de A a C. ¿Cuántos son? | Relación T5, ejercicio 12
< ```python
def hanoi(n, x="A", y="B", z="C"):
    if n == 1:
        print(f"Mover disco de {x} a {z}")
    else:
        hanoi(n - 1, x, z, y)
        print(f"Mover disco de {x} a {z}")
        hanoi(n - 1, y, x, z)
```
Movimientos: $T(n)=2T(n-1)+1$, $T(1)=1$, luego $T(n)=2^n-1$ por inducción.
@inf5|Conjuntos y diccionarios (T6)|80|1|nb:6
? Conjunto: ¿**está** o no está? Diccionario: ¿qué **valor** le corresponde a esta clave? Elegir bien la estructura es medio ejercicio.
- Conjuntos: `{1,2}`, vacío `set()` (`{}` es un diccionario). `|` unión, `&` intersección, `-` diferencia, `^` diferencia simétrica, `<=` contenido. Métodos `add`, `remove`, `discard`.
- Los elementos de un conjunto y las claves deben ser **inmutables**: sirven tuplas y strings, no listas.
- Diccionarios: `d[k]` (error si no existe), `d.get(k, defecto)`, `k in d` mira **claves**. Recorre con `d.items()`, `d.keys()`, `d.values()`.
- Patrón **contar**: `d[x] = d.get(x, 0) + 1`.
- Patrón **agrupar**: `d.setdefault(k, []).append(v)`, o comprobar `if k not in d`.
+ Invertir un diccionario donde se repiten valores es siempre agrupar en listas.
+ No modifiques un diccionario mientras lo recorres: itera sobre `list(d)`.
* A partir de `{alumno: grupo}`, construye `{grupo: [alumnos]}`.
= ```python
def alumnos_grupo(d):
    res = {}
    for alumno, grupo in d.items():
        if grupo not in res:
            res[grupo] = []
        res[grupo].append(alumno)
    return res
```
! `for x in d` recorre claves, no pares. Y `d[k] += 1` da `KeyError` si `k` no estaba.
~ python diccionarios contar agrupar get items conjuntos
> Define la función recursiva `subconjuntos(s)`, que devuelve una lista con todos los subconjuntos de `s`. | Relación T6, ejercicio 4
< ```python
def subconjuntos(s):
    if s == set():
        return [set()]
    l = list(s)
    x, resto = l[0], set(l[1:])
    sin_x = subconjuntos(resto)
    return [c | {x} for c in sin_x] + sin_x
```
Cada subconjunto tiene a `x` o no lo tiene: por eso hay $2^n$. Es la misma idea que la prueba por inducción de $|\mathcal P(A)|=2^{|A|}$.
> Define `grafo_inverso(g)` para un grafo dado como `{nodo: [descendientes]}`. | Relación T6, ejercicio 10
< ```python
def grafo_inverso(g):
    inv = {n: [] for n in g}
    for n in g:
        for m in g[n]:
            inv[m].append(n)
    return inv
```
Hay que inicializar todos los nodos para que aparezcan los que quedan sin flechas.
> Define `alcanzables(g,n)`: nodos a los que se llega desde `n`. | Relación T6, ejercicio 11
< ```python
def alcanzables(g, n):
    res = [n]
    for x in res:
        for y in g[x]:
            if y not in res:
                res.append(y)
    return res
```
El `for` sobre `res` ve los elementos que se van añadiendo: hace de cola. `alcanzables(grafo1,"A")` → `['A','C','E','B','D']`.
@inf6|Comprensión (T7, primera parte)|60|1|nb:7
? Es la notación de conjuntos de Básica escrita en Python: $\{f(x):x\in A,\ p(x)\}$ es `[f(x) for x in A if p(x)]`.
- `[expr for x in it if cond]`. El `if` del final **filtra**; el `a if c else b` del principio **elige** un valor.
- Anidadas: los `for` van en el mismo orden que si escribieras los bucles: `[x for fila in m for x in fila]` aplana.
- Conjuntos `{expr for …}` y diccionarios `{k: v for …}`.
- Matriz de matrices: `[[… for j in …] for i in …]` conserva las filas.
+ Escribe primero el bucle de fuera a dentro y luego «dóblalo» en una línea.
+ Si necesitas posición, `enumerate`; si son dos listas, `zip`.
* Producto de matrices por comprensión.
= ```python
def prod_mat(a, b):
    return [[sum(x * y for x, y in zip(fila, col)) for col in zip(*b)]
            for fila in a]
```
`zip(*b)` va dando las columnas de `b`. Esta línea merece sabérsela.
! `[x if x > 0 for x in l]` es error de sintaxis. O filtras (`for x in l if x > 0`) o eliges con `else`.
~ listas por comprensión python anidadas condicional diccionarios
> Define por comprensión `dic_posiciones_coincidentes(l,m)`: posiciones en que coinciden dos listas, con el elemento. | Relación T7, ejercicio 6
< ```python
def dic_posiciones_coincidentes(l, m):
    return {i: x for i, (x, y) in enumerate(zip(l, m)) if x == y}
```
Atento a los paréntesis de `(x, y)`: `enumerate(zip(...))` da `(i, (x, y))`.
> Con `t = [(nombre, [(asig, nota), …]), …]`, define `aprobados(t)`: nombres de quienes aprueban todo. | Relación T7, ejercicio 27
< ```python
def aprobados(t):
    return [n for n, notas in t if all(nota >= 5 for _, nota in notas)]
```
> Define `es_cuadrado_magico(a)`, suponiendo que sus elementos están entre 1 y $n^2$. | Relación T7, ejercicio 18
< ```python
def es_cuadrado_magico(a):
    n = len(a)
    distintos = len({x for f in a for x in f}) == n * n
    sumas = [sum(f) for f in a] + [sum(c) for c in zip(*a)]
    sumas += [sum(a[i][i] for i in range(n)),
              sum(a[i][n - 1 - i] for i in range(n))]
    return distintos and len(set(sumas)) == 1
```
@inf7|Generadores, yield, any y all (T7, segunda parte)|75|1|nb:7
? Un generador no guarda la secuencia: **sabe fabricarla** elemento a elemento cuando se la piden. Por eso puede ser infinito.
- Expresión generadora: `(x**2 for x in l)`. Función generadora: cualquier `def` con `yield`.
- `yield` entrega un valor y **congela** la función; el siguiente `next` sigue justo después.
- Se agota: tras recorrerlo una vez, está vacío (`StopIteration`). No admite `len` ni índices.
- **Iterable**: se puede recorrer (lista). **Iterador**: además recuerda por dónde va y admite `next`. `iter(lista)` crea uno. Todo generador es iterador.
- `any` para en el primer verdadero y `all` en el primer falso: con generadores no calculan de más. `any([])` es `False`; `all([])` es `True`.
- `itertools.tee(it)` da copias independientes; `itertools.count(a)` cuenta sin fin.
+ Generador infinito: `while True:` con un `yield` dentro y el estado actualizado después.
+ Para tomar los primeros `n`: `[next(g) for _ in range(n)]`.
* Generador de Fibonacci y los 6 primeros términos.
= ```python
def gen_fib():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

g = gen_fib()
[next(g) for _ in range(6)]   # [0, 1, 1, 2, 3, 5]
```
! `max(it) - min(it)` con un generador falla: `max` lo agota y `min` recibe una secuencia vacía (`ValueError`). Usa `tee` o convierte a lista.
~ generadores python yield next iterador iterable explicación
> Define la función generadora `potenciasMenores(x,y)`: potencias de `x` menores que `y`, empezando en `x`. | Relación T7, ejercicio 19
< ```python
def potenciasMenores(x, y):
    p = x
    while p < y:
        yield p
        p *= x
```
Cuando el `while` acaba, el generador termina solo.
> Define `genera_unitarios(d)`, generador de `d, dd, ddd, …`, y con él `multiplosUnitarios(x,y)`: múltiplos de `x` entre los 100 primeros. | Relación T7, ejercicios 29 y 30
< ```python
def genera_unitarios(d):
    n = d
    while True:
        yield n
        n = 10 * n + d

def multiplosUnitarios(x, y):
    g = genera_unitarios(y)
    return [n for n in (next(g) for _ in range(100)) if n % x == 0]
```
> ¿Qué imprime? `g = (x*x for x in range(4)); print(sum(g)); print(sum(g)); print(any(x > 2 for x in [1, 5, 7]))` | Tipo cuestión
< `14`, `0` y `True`. La segunda suma es 0 porque el generador ya está agotado. El `any` se detiene en el 5.
@inf8|Funciones de orden superior (T8)|80|1|nb:8
? Una función es un dato más: se puede guardar, pasar como argumento y **devolver**. Eso permite escribir el patrón una vez y cambiar solo la pieza.
- `lambda x, y: expr`: función sin nombre, de una sola expresión, sin `return`.
- `map(f, l)` aplica; `filter(p, l)` filtra. Ambas devuelven **iteradores**: envuelve en `list(...)`.
- `sorted(l, key=f)`, `max(l, key=f)`: ordenar o elegir según `f`.
- `reduce(f, l, ini)` pliega por la izquierda: $f(\dots f(f(ini,v_1),v_2)\dots,v_n)$.
- Funciones que **devuelven funciones**: la interior recuerda las variables de la exterior (clausura).
+ Muchos ejercicios piden tres versiones: comprensión (`_C`), recursión (`_R`) y orden superior (`_OS`). Entrénate a escribir las tres.
* Las tres versiones de `filtraAplica(f,p,l)`.
= ```python
def filtraAplica_C(f, p, l):
    return [f(x) for x in l if p(x)]

def filtraAplica_R(f, p, l):
    if len(l) == 0:
        return []
    resto = filtraAplica_R(f, p, l[1:])
    return [f(l[0])] + resto if p(l[0]) else resto

def filtraAplica_OS(f, p, l):
    return list(map(f, filter(p, l)))
```
! Pasar `f(x)` cuando te piden `f`. `map(cubo(x), l)` está mal; es `map(cubo, l)`.
# El tema une Básica y Cálculo: grupos módulo $n$, particiones, bisección (Bolzano) y Newton. Son candidatos naturales a problema de examen en este grado.
~ python lambda map filter reduce funciones de orden superior clausuras
> Implementa `dicotomia(f,a,b,epsilon)` para hallar una raíz de `f` en `[a,b]`, con `f(a)` y `f(b)` de distinto signo. | Relación T8, ejercicio 15
< ```python
def dicotomia(f, a, b, epsilon):
    c = (a + b) / 2
    while b - a >= epsilon and f(c) != 0:
        if f(a) * f(c) < 0:
            b = c
        else:
            a = c
        c = (a + b) / 2
    return c

dicotomia(lambda x: x**2 - 2, 1, 3, 1e-9)   # 1.41421356...
```
Es la demostración del teorema de Bolzano convertida en programa.
> Define `modular(n)`, que devuelve el conjunto $\mathbb Z_n$ y su suma, y `es_grupo(s,o)`. | Relación T8, ejercicios 2 y 3
< ```python
def modular(n):
    return set(range(n)), lambda x, y: (x + y) % n

def es_grupo(s, o):
    cerrada = all(o(x, y) in s for x in s for y in s)
    if not cerrada:
        return False
    asoc = all(o(o(x, y), z) == o(x, o(y, z))
               for x in s for y in s for z in s)
    neutros = [e for e in s if all(o(e, x) == x == o(x, e) for x in s)]
    if not asoc or neutros == []:
        return False
    e = neutros[0]
    return all(any(o(x, y) == e == o(y, x) for y in s) for x in s)
```
`es_grupo(set5, lambda x,y: x*y%5)` es `False`: el 0 no tiene inverso.
> Define `potenciaFuncional(n,f,x)`: aplicar `n` veces `f` a `x`. Después, `compon(f,n)`, que **devuelva** la función $f^n$. | Relación T8, ejercicio 14
< ```python
def potenciaFuncional(n, f, x):
    for _ in range(n):
        x = f(x)
    return x

def compon(f, n):
    return lambda x: potenciaFuncional(n, f, x)
```
`potenciaFuncional(3, lambda x: 10*x, 5)` → `5000`.
@inf9|Ficheros y JSON (T9)|75|1|nb:9
? Abre con `with` y olvídate de cerrar. Lo demás es leer líneas, quitar el `\n` y aplicar lo que ya sabes de strings.
- Modos: `"r"` leer, `"w"` escribir (**borra** lo que hubiera), `"a"` añadir, `"x"` crear y dar error si existe.
- `with open(nombre, encoding="utf-8") as f:` y después `for linea in f`, `f.read()`, `f.readlines()`.
- Cada línea trae `\n` al final: `linea.strip()` o `linea.rstrip("\n")`. `f.write(s)` no añade salto.
- Si no existe: `FileNotFoundError`. Con modo `"x"` y existente: `FileExistsError`.
- JSON: `json.load(f)` y `json.dump(obj, f, indent=4, ensure_ascii=False)`. Los objetos JSON son diccionarios.
+ Para modificar un fichero «sobre sí mismo»: lee todo, cierra, procesa, y vuelve a abrir en `"w"`.
+ Separa en funciones: leer, transformar, escribir. Se corrige (y se puntúa) por partes.
* Número de palabras de un fichero, o `None` si no existe.
= ```python
def contarPalabras(nombre):
    try:
        with open(nombre, encoding="utf-8") as f:
            return len(f.read().split())
    except FileNotFoundError:
        return None
```
`split()` sin argumentos separa por cualquier espacio o salto y descarta los vacíos.
! Abrir en `"w"` antes de haber leído: el contenido se pierde en ese instante.
~ python leer y escribir ficheros with open json load dump
> Define `eliminar_lineas_blanco(fichero)`: quita del propio fichero las líneas en blanco. | Relación T9, ejercicio 3
< ```python
def eliminar_lineas_blanco(fichero):
    with open(fichero, encoding="utf-8") as f:
        lineas = [l for l in f if l.strip() != ""]
    with open(fichero, "w", encoding="utf-8") as f:
        f.writelines(lineas)
```
> Define `mi_grep(cadena, fichero)`: imprime las líneas en que aparece, con su número y un subrayado `^` bajo la primera aparición. | Relación T9, ejercicio 6
< ```python
def mi_grep(cadena, fichero):
    with open(fichero, encoding="utf-8") as f:
        for i, linea in enumerate(f, 1):
            pos = linea.find(cadena)
            if pos != -1:
                pre = f"Línea {i}: "
                print(pre + linea.rstrip("\n"))
                print(" " * (len(pre) + pos) + "^" * len(cadena))
```
> Dada una lista de nombres de usuario posiblemente repetidos, genera los definitivos añadiendo 1, 2… a los repetidos (`agomgon, agomgon1, …`). | Parte del ejercicio 8, relación T9
< ```python
def sin_repetir(usuarios):
    veces, res = {}, []
    for u in usuarios:
        n = veces.get(u, 0)
        res.append(u if n == 0 else f"{u}{n}")
        veces[u] = n + 1
    return res
```
@inf10|Simulacro de Informática|120|1||final
? Dos horas, a mano o en un cuaderno vacío, sin chat. Como no tengo exámenes anteriores de Informática, está montado con ejercicios al nivel de tus relaciones que mezclan temas.
> **Ejercicio 1.** Define `histograma(s)`: dado un texto, devuelve la lista de pares `(palabra, veces)` sin distinguir mayúsculas y quitando los signos `¿?¡!:;,.`, en orden de aparición. | T3 + T6
< ```python
def histograma(s):
    s = s.lower()
    for c in "¿?¡!:;,.":
        s = s.replace(c, " ")
    d = {}
    for p in s.split():
        d[p] = d.get(p, 0) + 1
    return list(d.items())
```
Los diccionarios de Python conservan el orden de inserción.
> **Ejercicio 2.** Define por recursión `profundidad(l)`: nivel máximo de anidamiento (0 si no es lista, 1 para `[]` o una lista plana). | T5
< ```python
def profundidad(l):
    if type(l) is not list:
        return 0
    if l == []:
        return 1
    return max(1 + profundidad(l[0]), profundidad(l[1:]))
```
`profundidad([1,[1,[1,[1,1],1],[1,1]],1])` → `4`.
> **Ejercicio 3.** Define la función generadora `gen_primos()` y úsala para `suma_primos_menores(n)`. | T7
< ```python
def gen_primos():
    n = 2
    while True:
        if all(n % d != 0 for d in range(2, int(n**0.5) + 1)):
            yield n
        n += 1

def suma_primos_menores(n):
    total = 0
    for p in gen_primos():
        if p >= n:
            return total
        total += p
```
`suma_primos_menores(10)` → `17`. No vale `sum(p for p in gen_primos() if p < n)`: no termina nunca.
> **Ejercicio 4.** Define `colas(l)` (todas las colas no vacías de una lista) por comprensión, por recursión y con orden superior. | T8
< ```python
def colas_C(l):
    return [l[i:] for i in range(len(l))]

def colas_R(l):
    return [] if l == [] else [l] + colas_R(l[1:])

def colas_OS(l):
    return list(map(lambda i: l[i:], range(len(l))))
```
> **Ejercicio 5.** Un fichero tiene líneas `nombre,nota`. Define `media_fichero(nombre)`: media de las notas ignorando líneas mal formadas; `None` si el fichero no existe o no hay notas. | T4 + T9
< ```python
def media_fichero(nombre):
    notas = []
    try:
        with open(nombre, encoding="utf-8") as f:
            for linea in f:
                try:
                    _, nota = linea.strip().split(",")
                    notas.append(float(nota))
                except ValueError:
                    pass
    except FileNotFoundError:
        return None
    return sum(notas) / len(notas) if notas else None
```
Tanto el desempaquetado incorrecto como `float("x")` lanzan `ValueError`: un solo `except` cubre los dos.
@inf11|Repaso final de Informática|60|1||final
? Repasa patrones, no programas enteros. Si te sabes estos moldes, cualquier ejercicio es combinar dos.
- **Contar/acumular**: inicializa, recorre, devuelve fuera del bucle.
- **Buscar**: `for … if … return`, y `return` del «no encontrado» al final, fuera del bucle.
- **Agrupar**: diccionario de listas.
- **Recursión en listas**: vacía / `l[0]` con `f(l[1:])`. Anidada: también `f(l[0])`.
- **Generador**: `while True`, `yield`, actualizar.
- **Matrices**: `zip(*m)` da las columnas.
- **Fichero**: `with open`, `strip`, `split`, `try/except FileNotFoundError`.
+ Escribe de memoria: `es_primo` con `all`, `aplana` recursiva, `mezcla`, `prod_mat`, `subconjuntos`.
+ Relee tus ejercicios fallados y haz uno de cada tema sin mirar.
> ¿Qué devuelve `f([1,[2,3],[4,[5]]])`? `def f(l): return sum(f(x) if type(x) is list else x for x in l)` | Traza
< `15`. Suma recursivamente todos los números de la lista anidada.
