@bas1|Proposiciones, implicación y tablas de verdad|45|2|b:8-17
? En matemáticas «si P, entonces Q» solo es falso cuando P es verdadera y Q falsa. Todo lo demás (contrarrecíproco, negaciones, vacío) sale de ahí.
- Una **proposición** es verdadera o falsa, no ambas. «$n$ es primo» no lo es hasta cuantificar $n$.
- $P\Rightarrow Q\equiv\neg P\vee Q\equiv\neg Q\Rightarrow\neg P$ (**contrarrecíproco**). El **recíproco** $Q\Rightarrow P$ es otra cosa.
- $\neg(P\Rightarrow Q)\equiv P\wedge\neg Q$: negar una implicación es dar un **contraejemplo**.
- De Morgan: $\neg(P\wedge Q)\equiv\neg P\vee\neg Q$. Cuantificadores: $\neg(\forall x\,P)\equiv\exists x\,\neg P$.
- «$\forall x\exists y$» no es lo mismo que «$\exists y\forall x$».
+ Tabla de verdad: una fila por cada combinación ($2^n$), columnas intermedias, y compara las dos columnas finales.
* Niega: «para todo $\varepsilon>0$ existe $\delta>0$ tal que si $|x|<\delta$ entonces $|f(x)|<\varepsilon$».
= Existe $\varepsilon>0$ tal que para todo $\delta>0$ existe $x$ con $|x|<\delta$ y $|f(x)|\ge\varepsilon$.
! La negación de «$P\Rightarrow Q$» **no** es «$P\Rightarrow\neg Q$».
~ lógica proposicional implicación contrarrecíproco negación cuantificadores
> Prueba con una tabla que $P\Rightarrow Q$ equivale a $\neg Q\Rightarrow\neg P$ y que no equivale a $Q\Rightarrow P$. | Tipo capítulo 1
< En el orden VV, VF, FV, FF: $P\Rightarrow Q$ da V, F, V, V. $\neg Q\Rightarrow\neg P$ da V, F, V, V: iguales. $Q\Rightarrow P$ da V, V, F, V: difiere en VF y FV.
> Demuestra: si $n^2$ es par, entonces $n$ es par. ¿Qué técnica usas? | Capítulo 1
< **Contrarrecíproco**: si $n$ es impar, $n=2k+1$, $n^2=2(2k^2+2k)+1$, impar. ∎
@bas2|Conjuntos y técnicas de demostración|60|1|b:18-30
? Para probar $A=B$, dos inclusiones; para probar $A\subseteq B$, «sea $x\in A$… luego $x\in B$». Parece un ritual, y lo es: el ritual puntúa.
- $x\in A\cup B$: $x\in A$ **o** $x\in B$. $\cap$: **y**. $A\setminus B$: en $A$ y no en $B$. $A\triangle B=(A\setminus B)\cup(B\setminus A)$: en uno **y solo uno**.
- $\mathcal P(A)$: conjunto de todos los subconjuntos, con $2^{|A|}$ elementos. $\emptyset\subseteq A$ siempre. Distingue $\in$ de $\subseteq$.
- Técnicas: directa, contrarrecíproco, reducción al absurdo, por casos, inducción, contraejemplo.
+ Con **tablas de verdad**: cada conjunto es una columna ($x\in A$, $x\in B$) y cada operación su conectiva. Dos conjuntos son iguales si sus columnas coinciden.
* Prueba con tablas que $B=A\triangle(A\triangle B)$ (ejercicio 2 del examen que me has pasado).
= $x\in A\triangle B$ es el «o exclusivo». Filas $(A,B)$ = VV, VF, FV, FF: $A\triangle B$ = F, V, V, F. $A\triangle(A\triangle B)$ = V, F, V, F, que es justo la columna de $B$. ∎
! $\{1\}\subseteq\{1,2\}$ pero $\{1\}\notin\{1,2\}$; en cambio $\{1\}\in\mathcal P(\{1,2\})$.
# Ejercicio 2 del parcial. Es mecánico: hazlo con todas las columnas intermedias.
~ demostración igualdad de conjuntos doble inclusión diferencia simétrica tabla de verdad
> Prueba que $A\setminus(B\cap C)=(A\setminus B)\cup(A\setminus C)$ por doble inclusión. | Capítulo 1
< ($\subseteq$) Si $x\in A$ y $x\notin B\cap C$, entonces $x\notin B$ o $x\notin C$; en el primer caso $x\in A\setminus B$ y en el segundo $x\in A\setminus C$.

($\supseteq$) Si $x\in A\setminus B$, $x\in A$ y $x\notin B$, luego $x\notin B\cap C$. Análogo con $C$. ∎
> ¿Es cierto que $A\cup B=A\cup C$ implica $B=C$? ¿Y $A\triangle B=A\triangle C$? | Tipo examen
< Lo primero es **falso**: $A=\{1\}$, $B=\emptyset$, $C=\{1\}$.

Lo segundo es **verdadero**: haciendo $A\triangle$ a los dos lados y usando $A\triangle(A\triangle B)=B$, queda $B=C$. Es una consecuencia preciosa del ejercicio anterior.
@bas3|Inducción y buena ordenación|60|1|b:32-37
? Fichas de dominó: cae la primera, y cada una tira a la siguiente. En la **fuerte**, para tirar una usas todas las anteriores.
- **Inducción**: $P(n_0)$ y $\forall n\ge n_0:P(n)\Rightarrow P(n+1)$.
- **Inducción fuerte**: se supone $P(k)$ para todo $n_0\le k\le n$. Necesaria con recurrencias que miran dos o más pasos atrás (y entonces hacen falta **varios casos base**).
- **Buena ordenación**: todo subconjunto no vacío de $\mathbb N$ tiene mínimo. Equivale a la inducción.
+ Escribe siempre las cuatro frases: «Caso base… Hipótesis de inducción… Quiero probar… Por hipótesis…».
* $\sum_{k=1}^nk2^k=(n-1)2^{n+1}+2$ (ejercicio 1 del examen).
= Base $n=1$: $2=0+2$ ✓. Paso: $\sum_{k=1}^{n+1}k2^k=(n-1)2^{n+1}+2+(n+1)2^{n+1}=2n\cdot2^{n+1}+2=n\,2^{n+2}+2$, que es la fórmula para $n+1$. ∎
! El paso inductivo **solo** no prueba nada: «$2+2^2+\dots+2^n=2^{n+1}$» cumple el paso y es falsa para todo $n$.
# Ejercicio 1 del examen. Una suma o una divisibilidad: cinco minutos y puntuación completa.
~ inducción matemática sumatorios divisibilidad inducción fuerte
> Prueba que $3^{2n+1}+2^{n+2}$ es múltiplo de 7 para todo $n\ge0$, por inducción. | Examen, ejercicio 5(b)
< $n=0$: $3+4=7$ ✓. Paso: $3^{2n+3}+2^{n+3}=9\cdot3^{2n+1}+2\cdot2^{n+2}=2(3^{2n+1}+2^{n+2})+7\cdot3^{2n+1}$. Los dos sumandos son múltiplos de 7. ∎
> $a_0=2$, $a_1=5$, $a_{n+1}=5a_n-6a_{n-1}$. Prueba que $a_n=2^n+3^n$. | Tipo inducción fuerte
< Bases: $1+1=2$, $2+3=5$ ✓. Paso ($n\ge1$): $5(2^n+3^n)-6(2^{n-1}+3^{n-1})=2^{n-1}(10-6)+3^{n-1}(15-6)=2^{n+1}+3^{n+1}$. ∎
@bas4|Aplicaciones: inyectivas, sobreyectivas, inversas|75|1|b:38-51
? Mira las **fibras** $f^{-1}(b)$: inyectiva = cada fibra tiene **como mucho** un elemento; sobreyectiva = **al menos** uno; biyectiva = **exactamente** uno.
- Inyectiva: $f(a)=f(a')\Rightarrow a=a'$. Sobreyectiva: $\forall b\,\exists a:f(a)=b$.
- Composición de inyectivas es inyectiva; de sobreyectivas, sobreyectiva.
- $g\circ f$ inyectiva ⇒ $f$ inyectiva. $g\circ f$ sobreyectiva ⇒ $g$ sobreyectiva. (Al revés no.)
- $f$ tiene inversa por la izquierda ⟺ es inyectiva ($A\neq\emptyset$); por la derecha ⟺ es sobreyectiva; inversa ⟺ biyectiva.
- $(g\circ f)^{-1}=f^{-1}\circ g^{-1}$. $f(A\cap B)\subseteq f(A)\cap f(B)$, con igualdad si $f$ es inyectiva.
+ Para probar inyectividad, empieza por «sean $a,a'$ con $f(a)=f(a')$». Para sobreyectividad, «sea $b$; busco $a$».
* Determina si es verdadero: si $f$ y $g$ son sobreyectivas y $g\circ f$ es inyectiva, entonces $f$ y $g$ son biyectivas (ejercicio 3c).
= **Verdadero.** $g\circ f$ inyectiva ⇒ $f$ inyectiva; con sobreyectiva, $f$ es biyectiva. Entonces $g=(g\circ f)\circ f^{-1}$ es composición de inyectivas, luego inyectiva, y por hipótesis sobreyectiva. ∎
! El conjunto de llegada forma parte de la función: $x^2:\mathbb R\to\mathbb R$ no es sobreyectiva, pero $x^2:\mathbb R\to[0,\infty)$ sí.
# Ejercicio 3 del examen completo. Practica también el contraejemplo del recíproco.
~ función inyectiva sobreyectiva biyectiva composición demostraciones
> Prueba: (a) $g\circ f$ inyectiva ⇒ $f$ inyectiva; (b) $g\circ f$ sobreyectiva ⇒ $g$ sobreyectiva. Da un ejemplo con $g\circ f$ biyectiva y ni $f$ sobreyectiva ni $g$ inyectiva. | Examen, ejercicio 3(a) y (b)
< (a) Si $f(x)=f(x')$, $g(f(x))=g(f(x'))$ y por hipótesis $x=x'$. (b) Dado $z$, hay $x$ con $g(f(x))=z$: $y=f(x)$ cumple $g(y)=z$.

Ejemplo: $X=Z=\{1\}$, $Y=\{1,2\}$, $f(1)=1$, $g(1)=g(2)=1$.
> Estudia $f:\mathbb Z\times\mathbb Z\to\mathbb Z$, $f(m,n)=6m+10n$. Describe la imagen. | Tipo examen
< No inyectiva: $f(5,-3)=0=f(0,0)$. No sobreyectiva: toma solo valores pares. Por Bézout, $\operatorname{im}f=2\mathbb Z$, porque $\operatorname{mcd}(6,10)=2$.
@bas5|Relaciones de equivalencia, cociente y factorización|90|1|b:52-78
? Toda relación de equivalencia es «**tener la misma imagen**» por alguna aplicación. Las clases son las fibras no vacías. Esa es *la* idea de tus apuntes.
- Equivalencia: reflexiva, simétrica y transitiva. Clase $\bar a=\{x:x\sim a\}$. Las clases forman una **partición**: o iguales o disjuntas.
- Relación asociada a $f$: $a\sim_fb\iff f(a)=f(b)$.
- **Conjunto cociente** $A/{\sim}$: conjunto de las clases. Proyección $\pi:A\to A/{\sim}$, sobreyectiva.
- **Factorización canónica**: $f=i\circ\bar f\circ\pi$, con $\pi:A\to A/{\sim_f}$ sobreyectiva, $\bar f:A/{\sim_f}\to f(A)$ **biyectiva** e $i:f(A)\hookrightarrow B$ inyectiva.
- Construcciones: $\mathbb Z$ con $(a,b)\sim(c,d)\iff a+d=b+c$; $\mathbb Q$ con $(a,b)\sim(c,d)\iff ad=bc$.
+ Para describir un cociente: busca **qué comparten** los elementos de una clase, define la $f$ que lo mide y aplica la factorización.
* $f:\mathbb Z\to\mathbb Z$, $f(n)=\lfloor n/3\rfloor$ (ejercicio 4 del examen).
= **Fibras**: $f^{-1}(k)=\{3k,3k+1,3k+2\}$ para cada $k\in\mathbb Z$. **Cociente**: $\mathbb Z/{\sim}=\{\{3k,3k+1,3k+2\}:k\in\mathbb Z\}$. **Biyección**: $\bar f:\mathbb Z/{\sim}\to\mathbb Z$, $\bar f(\{3k,3k+1,3k+2\})=k$. Cada clase tiene 3 elementos y hay infinitas clases.
! No confundas con la congruencia módulo 3: allí hay 3 clases infinitas; aquí infinitas clases de 3 elementos.
# Ejercicio 4, con tres apartados. Piden siempre lo mismo: fibras, cociente, biyección. Sigue ese orden.
~ relación de equivalencia clases conjunto cociente factorización canónica
> En $\mathbb R^2$, $(x,y)\sim(x',y')\iff x^2+y^2=x'^2+y'^2$. Prueba que es de equivalencia, describe las clases y da una biyección del cociente con un subconjunto de $\mathbb R$. | Tipo examen
< Es la relación asociada a $f(x,y)=x^2+y^2$: automáticamente de equivalencia. Clases: circunferencias centradas en el origen (y $\{(0,0)\}$). $\bar f:\mathbb R^2/{\sim}\to[0,\infty)$, clase $\mapsto x^2+y^2$, es biyectiva.
> ¿Es de equivalencia en $\mathbb Z$: (a) $a\sim b\iff a+b$ es par; (b) $a\sim b\iff|a-b|\le1$? | Capítulo 2
< (a) **Sí**: $a+b$ par $\iff$ tienen la misma paridad; es $f(n)=n\bmod2$. Dos clases: pares e impares.

(b) **No**: falla la transitividad, $0\sim1$ y $1\sim2$ pero $0\not\sim2$.
> ¿Cuántas relaciones de equivalencia hay en un conjunto de 3 elementos? | Capítulo 2 (números de Bell)
< Tantas como particiones: $\{3\}$: 1; $\{2,1\}$: 3; $\{1,1,1\}$: 1. Total **5**.
@bas6|Numerabilidad y conteo|45|3|b:43-46,b:52-54,b:79-79
? Dos conjuntos tienen el mismo tamaño si hay una biyección entre ellos. Con esa definición, $\mathbb N$, $\mathbb Z$ y $\mathbb Q$ empatan, y $\mathbb R$ gana.
- Numerable: en biyección con $\mathbb N$ (o finito, según el convenio). Basta una **inyección** en $\mathbb N$.
- $\mathbb N^2\to\mathbb N$, $(a,b)\mapsto2^a3^b$ es inyectiva. $\mathbb Z$ y $\mathbb Q$ son numerables; $\mathbb R$ no (**diagonal de Cantor**).
- **Schröder-Bernstein**: inyecciones en los dos sentidos ⇒ biyección.
- $|A|<|\mathcal P(A)|$ siempre.
- Finitos: aplicaciones de $k$ en $n$ elementos: $n^k$; inyectivas: $n(n-1)\cdots(n-k+1)$; biyecciones: $n!$; subconjuntos de $k$: $\binom nk$.
* Prueba de Cantor: $|A|<|\mathcal P(A)|$.
= $a\mapsto\{a\}$ es inyectiva. Si $\psi:A\to\mathcal P(A)$ fuera sobreyectiva, sea $C=\{a:a\notin\psi(a)\}$ y $c$ con $\psi(c)=C$. Si $c\in C$, entonces $c\notin C$; si $c\notin C$, entonces $c\in C$. Contradicción. ∎
! «Infinito» no significa «todos del mismo tamaño», y «subconjunto propio» no significa «más pequeño»: $2\mathbb N$ y $\mathbb N$ son equipotentes.
~ conjuntos numerables diagonal de Cantor cardinal
> Da una biyección explícita $\mathbb N\to\mathbb Z$ (con $0\in\mathbb N$). | Capítulo 2
< $f(n)=\frac n2$ si $n$ es par, $f(n)=-\frac{n+1}2$ si es impar: $0,-1,1,-2,2,\dots$ Inversa: $m\ge0\mapsto2m$, $m<0\mapsto-2m-1$.
@bas7|Euclides y Bézout|60|1|b:80-84,b:91-94
? Dividir una y otra vez hasta que el resto sea 0: el último resto no nulo es el mcd. Y leyéndolo **hacia atrás** sale Bézout, que es la llave de todas las ecuaciones modulares.
- División: dados $a$, $b\neq0$, existen únicos $q,r$ con $a=bq+r$, $0\le r<|b|$. $\operatorname{mcd}(a,b)=\operatorname{mcd}(b,r)$.
- **Bézout**: existen $x,y\in\mathbb Z$ con $ax+by=\operatorname{mcd}(a,b)$. Las combinaciones enteras de $a,b$ son exactamente los múltiplos del mcd.
- $a,b$ coprimos $\iff$ existen $x,y$ con $ax+by=1$.
- **Lema de Euclides**: $p$ primo, $p\mid ab$ ⇒ $p\mid a$ o $p\mid b$. $\operatorname{mcd}(a,b)\cdot\operatorname{mcm}(a,b)=|ab|$.
+ Tabla: columnas $r,q,x,y$ con filas iniciales $(a;1,0)$ y $(b;0,1)$ y nueva fila = penúltima − $q$·última.
* mcd e identidad de Bézout de 2024 y 1309 (problema asignado 2).
= $2024=1309+715$; $1309=715+594$; $715=594+121$; $594=4\cdot121+110$; $121=110+11$; $110=10\cdot11$. mcd = **11**. Hacia atrás: $11=11\cdot2024-17\cdot1309$. Comprueba: $22264-22253=11$ ✓.
! Bézout **no es único**: puedes sumar $(\frac bd,-\frac ad)$ las veces que quieras.
~ algoritmo de Euclides extendido identidad de Bézout ejemplo
> Resuelve en enteros $1309x\equiv143\pmod{2024}$. | Problema asignado 2(c)
< mcd = 11 y $11\mid143$: hay 11 soluciones módulo 2024. Dividiendo: $119x\equiv13\pmod{184}$. De Bézout, $-17\cdot119=1-11\cdot184$, así que $119^{-1}\equiv-17$. $x\equiv-221\equiv147\pmod{184}$.

Módulo 2024: $x=147+184j$, $j=0,\dots,10$.
> Prueba que si $a\mid bc$ y $\operatorname{mcd}(a,b)=1$, entonces $a\mid c$. | Capítulo 3
< $1=ax+by$. Multiplicando por $c$: $c=acx+bcy$. $a$ divide a los dos sumandos, luego a $c$. ∎
> ¿Cuál es la mayor cantidad que no puede dar un cajero con billetes de 7 y 11 euros? | Capítulo 3, sección 5
< $ab-a-b=77-18=$ **59**.
@bas8|Congruencias, inversas y ecuaciones lineales|75|1|b:85-90,b:95-96
? Congruencia módulo $m$ = **mismo resto** al dividir por $m$. Puedes sumar, multiplicar y elevar con tranquilidad; dividir, solo si el número es coprimo con $m$.
- $a\equiv b\pmod m\iff m\mid a-b$. Compatible con suma, producto y potencias. $\mathbb Z_m=\{\bar0,\dots,\overline{m-1}\}$.
- $a$ tiene inverso módulo $m$ $\iff\operatorname{mcd}(a,m)=1$ (se halla con Bézout). Si no, es divisor de cero.
- $ax\equiv b\pmod m$ tiene solución $\iff d=\operatorname{mcd}(a,m)\mid b$; entonces hay **exactamente $d$** soluciones módulo $m$, separadas por $\frac md$.
- Con $p$ primo, $\mathbb Z_p$ no tiene divisores de cero: $ab\equiv0\Rightarrow a\equiv0$ o $b\equiv0$.
+ Para «verdadero para todo $a$»: comprueba los $m$ restos posibles. Los cuadrados módulo pequeño son muy pocos.
* ¿Es cierto que $a^2+b^2\equiv0\pmod5$ implica $a\equiv b\equiv0$? (ejercicio 5a)
= **Falso**: $1^2+2^2=5$. Los cuadrados módulo 5 son 0, 1, 4 y $1+4\equiv0$. (Módulo 3 sí sería cierto: los cuadrados son 0 y 1.)
! De $6x\equiv6\pmod9$ no sale $x\equiv1$. Hay que dividir **también el módulo**: $2x\equiv2\pmod3$.
# Ejercicio 5 del examen. El verdadero/falso se resuelve con una tabla de cuadrados; ten a mano los de módulo 3, 4, 5, 7 y 8.
~ congruencias lineales inverso modular ecuaciones ax≡b mod m
& clock
> Prueba que $3^{2n+1}+2^{n+2}\equiv0\pmod7$ para todo $n\ge0$, con congruencias. | Examen, ejercicio 5(b)
< $3^{2n+1}=3\cdot9^n\equiv3\cdot2^n$ y $2^{n+2}=4\cdot2^n$. Suma: $7\cdot2^n\equiv0$. ∎ Dos líneas, frente a la inducción.
> Resuelve (a) $15x\equiv6\pmod{21}$; (b) $15x\equiv5\pmod{21}$. | Tipo examen
< $d=3$. (a) $3\mid6$: $5x\equiv2\pmod7$; $5^{-1}=3$; $x\equiv6\pmod7$: módulo 21, $x=6,13,20$. (b) $3\nmid5$: **no tiene solución**.
> Prueba que ningún entero de la forma $4k+3$ es suma de dos cuadrados. | Capítulo 3
< Los cuadrados módulo 4 son 0 y 1; las sumas posibles son 0, 1, 2. Nunca 3. ∎
@bas9|Teorema chino, potencias y factorización|75|1|b:97-111
? El teorema chino pega varias congruencias en una sola. Y las potencias módulo $m$ se repiten: encuentra el **ciclo** y reduce el exponente.
- **TCR**: módulos coprimos dos a dos ⇒ solución única módulo el producto.
- No coprimos: $x\equiv a\ (n)$, $x\equiv b\ (m)$ tiene solución $\iff\operatorname{mcd}(n,m)\mid b-a$; única módulo $\operatorname{mcm}$.
- Potencias: busca un exponente $k$ con $a^k\equiv\pm1$, y divide el exponente por $k$.
- **Teorema fundamental de la aritmética**: descomposición en primos única salvo orden. Infinitos primos (Euclides).
+ Sistema: escribe $x=a+nk$ de la primera, sustituye en la segunda, despeja $k$, vuelve a $x$. No memorices fórmulas.
* $x\equiv2\pmod5$, $x\equiv3\pmod7$, $x\equiv1\pmod4$.
= $x=2+5k$; $5k\equiv1\pmod7\Rightarrow k\equiv3$: $x=17+35j$. Módulo 4: $1+3j\equiv1\Rightarrow j\equiv0$: $x\equiv17\pmod{140}$. Comprueba: 17 da restos 2, 3 y 1 ✓.
! $x\equiv\dots$ módulo el **producto** solo si los módulos son coprimos. Si no, módulo el mcm (y puede no haber solución).
~ teorema chino del resto ejemplo potencias modulares último dígito
> Calcula las dos últimas cifras de $7^{2026}$ y el resto de $2^{100}$ al dividir por 7. | Capítulo 3, sección 7
< $7^2=49$, $7^4=2401\equiv1\pmod{100}$; $2026\equiv2\pmod4$: **49**.

$2^3\equiv1\pmod7$; $100=3\cdot33+1$: resto **2**.
> Resuelve $x\equiv16\pmod{40}$, $x\equiv22\pmod{26}$. | Capítulo 3, sección 6
< $\operatorname{mcd}(40,26)=2\mid6$ ✓. $x=16+40k$; $40k\equiv6\pmod{26}\Rightarrow20k\equiv3\pmod{13}\Rightarrow7k\equiv3\Rightarrow k\equiv6$. $x\equiv256\pmod{520}$.
> Prueba que hay infinitos primos. | Capítulo 1 y 3
< Si solo hubiera $p_1,\dots,p_n$, sea $N=p_1\cdots p_n+1>1$, que tiene algún divisor primo $p_i$. Entonces $p_i\mid N-p_1\cdots p_n=1$: contradicción. ∎
@bas10|Simulacro de Álgebra Básica|120|1||final
? Cinco ejercicios con la misma estructura que el examen que me has pasado de los capítulos 1 a 3.
> **1 (2 puntos).** Prueba por inducción que $\sum_{k=1}^n\frac1{k(k+1)}=\frac n{n+1}$. | Simulacro
< $n=1$: $\frac12=\frac12$ ✓. Paso: $\frac n{n+1}+\frac1{(n+1)(n+2)}=\frac{n(n+2)+1}{(n+1)(n+2)}=\frac{(n+1)^2}{(n+1)(n+2)}=\frac{n+1}{n+2}$. ∎
> **2 (2 puntos).** Prueba con tablas de verdad que $A\cap(B\triangle C)=(A\cap B)\triangle(A\cap C)$. | Simulacro
< Ocho filas para $(A,B,C)$. Si $x\notin A$, ambos lados son F. Si $x\in A$, a la izquierda queda $B\triangle C$ y a la derecha $B\triangle C$. Las columnas en el orden VVV, VVF, VFV, VFF, FVV, FVF, FFV, FFF son F, V, V, F, F, F, F, F en los dos casos. ∎
> **3 (2 puntos).** Verdadero o falso, $f:X\to Y$, $g:Y\to Z$. (a) Si $g\circ f$ es inyectiva, $g$ es inyectiva. (b) Si $g\circ f$ es inyectiva y $f$ es sobreyectiva, $g$ es inyectiva. (c) Si $f$ es inyectiva, $f(A\cap B)=f(A)\cap f(B)$. | Simulacro
< (a) **F**: $X=\{1\}$, $Y=\{1,2\}$, $Z=\{1\}$. (b) **V**: si $g(y)=g(y')$, $y=f(x)$, $y'=f(x')$, luego $x=x'$ y $y=y'$. (c) **V**: $\subseteq$ siempre; si $y=f(a)=f(b)$ con $a\in A$, $b\in B$, entonces $a=b\in A\cap B$.
> **4 (2 puntos).** $f:\mathbb Z\to\mathbb Z$, $f(n)=n^2$, y $\sim$ la relación que define. Fibras, cociente y biyección con un subconjunto de $\mathbb Z$. ¿Cuántos elementos tienen las clases? | Simulacro
< $f^{-1}(m)=\{\sqrt m,-\sqrt m\}$ si $m$ es cuadrado perfecto positivo, $\{0\}$ si $m=0$, $\emptyset$ en otro caso. Cociente $\{\{n,-n\}:n\ge0\}$. $\bar f:\{n,-n\}\mapsto n^2$, biyección con los cuadrados perfectos. Dos elementos todas, salvo $\{0\}$.
> **5 (2 puntos).** (a) ¿Implica $a^2\equiv b^2\pmod8$ que $a\equiv\pm b\pmod8$? (b) Resuelve $x\equiv3\pmod8$, $x\equiv5\pmod{11}$. | Simulacro
< (a) **Falso**: $1^2\equiv3^2\equiv1\pmod8$ y $3\not\equiv\pm1$. (b) $x=3+8k$; $8k\equiv2\pmod{11}$; $8^{-1}=7$; $k\equiv14\equiv3$; $x\equiv27\pmod{88}$.
@bas11|Repaso final de Álgebra Básica|60|1||final
? El examen que tienes es un molde: inducción, tabla de verdad, verdadero/falso de aplicaciones, una relación $\sim_f$, y congruencias. Cinco plantillas.
- **Inducción**: base, hipótesis, paso, «por hipótesis».
- **Aplicaciones**: $g\circ f$ inyectiva ⇒ la de **dentro**; sobreyectiva ⇒ la de **fuera**.
- **$\sim_f$**: fibras → cociente → $\bar f$ biyectiva sobre $f(A)$.
- **Congruencias**: tabla de restos; inverso ⟺ coprimo; $d$ soluciones o ninguna.
- **TCR**: sustituye una en otra.
+ Demostraciones para llevar escritas en la cabeza: $\sqrt2$ irracional, infinitos primos, Cantor, lema de Euclides, «las clases forman una partición».
> Prueba que dos clases de equivalencia o son iguales o son disjuntas. | Teoría
< Si $z\in\bar a\cap\bar b$, $z\sim a$ y $z\sim b$; por simetría y transitividad $a\sim b$. Entonces, si $x\in\bar a$, $x\sim a\sim b$, luego $x\in\bar b$; y al revés igual. Así $\bar a=\bar b$. ∎
