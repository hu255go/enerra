@al1|Sistemas, Gauss, rango y Rouché|75|1|al-t1:32-72
? Todo el tema 1 gira sobre una idea: **escalonar sin cambiar las soluciones**. Los pivotes te lo cuentan todo: cuántos hay (rango), dónde están (columnas básicas) y si el sistema se puede resolver.
- **Forma escalonada por filas**: cada pivote está más a la derecha que el de arriba y las filas nulas van al final. En la **reducida**, además, los pivotes valen 1 y son lo único no nulo de su columna. La reducida es única; la escalonada no.
- **Rango** = número de pivotes. **Columnas básicas** = las columnas de la matriz *original* donde caen los pivotes. Cada columna no básica es combinación lineal de las básicas que tiene a su izquierda.
- **Rouché-Frobenius**: $Ax=b$ es compatible $\iff \operatorname{rg}(A)=\operatorname{rg}(A|b)$, es decir, la columna $b$ no es básica en la ampliada. Si además $\operatorname{rg}(A)=n$ (número de incógnitas), la solución es única.
- **Estructura de las soluciones**: solución general = una solución particular de $Ax=b$ + todas las soluciones del homogéneo $Ax=0$. El homogéneo tiene $n-\operatorname{rg}(A)$ parámetros libres.
+ Escribe la ampliada y escalona solo con operaciones por filas: $F_{ij}$, $F_i(\alpha)$, $F_{ij}(\alpha)$.
+ Con parámetros, **no dividas nunca** por algo que lleve $a$: arrastra la expresión y factorízala al final.
+ Iguala a cero cada pivote con parámetro: esos son los casos que hay que estudiar por separado.
+ En cada caso, vuelve a la matriz escalonada, sustituye y localiza los pivotes otra vez.
* Discute el rango y las columnas básicas de $A_a=\begin{pmatrix}1&1&a&2\\1&a&1&2\\a&1&1&2\end{pmatrix}$ (examen de tu grupo, 28 de octubre).
= Escalonando: $$\begin{pmatrix}1&1&a&2\\0&a-1&-(a-1)&0\\0&0&-(a-1)(a+2)&-2(a-1)\end{pmatrix}$$ **Caso $a=1$**: solo queda la primera fila, rango 1, básica la columna 1. **Caso $a=-2$**: la tercera fila es $(0,0,0,6)$, rango 3, básicas 1, 2 y 4. **Resto**: rango 3, básicas 1, 2 y 3. Fíjate en que con $a=-2$ el rango no baja: solo se mueve el pivote.
! Si no se te ocurre nada, revisa el caso en que un pivote se anula: el rango puede no bajar porque aparezca otro pivote más a la derecha. Es justo lo que pasa con $a=-2$.
# En la prueba de octubre esto valió 4 puntos de 10: rango con parámetro, escribir $PA=E$, buscar $a$ y $b$ que hagan incompatible el sistema y una demostración corta con $C^{-1}$.
~ discusión de sistemas con parámetros Rouché Frobenius Gauss
> Discute y resuelve según $a\in\mathbb R$: $\;x+y+z=1,\quad x+ay+z=1,\quad x+y+az=2$. | Tipo examen
< Restando la primera ecuación a las otras: $(a-1)y=0$ y $(a-1)z=1$.

**Si $a\neq1$**: rango 3, compatible determinado: $y=0$, $z=\frac1{a-1}$, $x=1-\frac1{a-1}=\frac{a-2}{a-1}$.

**Si $a=1$**: la tercera queda $0=1$. Entonces $\operatorname{rg}(A)=1$ y $\operatorname{rg}(A|b)=2$: incompatible.
> Sea $C$ cuadrada y $v\neq w$ con $Cv=Cw$. Prueba que $C$ no es invertible. | Examen 28-10, ejercicio 1.4
< Por reducción al absurdo: si existiera $C^{-1}$, multiplicando por la izquierda $C^{-1}Cv=C^{-1}Cw$, o sea $v=w$, contradicción.

Otra forma: $C(v-w)=0$ con $v-w\neq0$, así que el homogéneo tiene solución no trivial y $\operatorname{rg}(C)<n$.
> Calcula la forma escalonada reducida, el rango y las columnas básicas de $\begin{pmatrix}1&1&-1&-1&2\\2&2&0&3&1\\1&1&0&-1&-1\end{pmatrix}$. | Relación 1.40
< Primero $F_{21}(-2)$ y $F_{31}(-1)$: filas $(0,0,2,5,-3)$ y $(0,0,1,0,-3)$. Usando la tercera como pivote se llega a $$\begin{pmatrix}1&1&0&0&-\tfrac25\\0&0&1&0&-3\\0&0&0&1&\tfrac35\end{pmatrix}$$ Rango 3; columnas básicas 1, 3 y 4. Lectura rápida: la columna 5 original es $-\tfrac25 C_1-3C_3+\tfrac35C_4$.
@al2|Matrices elementales, inversa y equivalencia|60|2|al-t1:41-49,al-t1:73-85
? Hacer una operación por filas es **multiplicar por la izquierda** por una matriz elemental. Por eso, todo el proceso de Gauss se puede guardar en una sola matriz invertible $P$ con $PA=E$.
- La matriz elemental se obtiene aplicando la operación a la identidad. Por la **izquierda** actúa sobre filas; por la **derecha**, sobre columnas.
- El producto se escribe **al revés** de como operas: si primero haces $E_1$ y luego $E_2$, entonces $P=E_2E_1$.
- Para $A$ de orden $n$ son equivalentes: es invertible, $\operatorname{rg}(A)=n$, su forma reducida es $I_n$, es producto de elementales, $Ax=0$ solo tiene la solución trivial, y $\det A\neq0$.
- $A$ y $B$ (del mismo tamaño) son **equivalentes** si $B=PAQ$ con $P,Q$ invertibles, y eso ocurre $\iff$ tienen el mismo rango. **Equivalentes por filas** ($B=PA$) $\iff$ tienen la misma forma reducida por filas.
- $\operatorname{rg}(A)=\operatorname{rg}(A^t)$ y toda matriz de rango $r$ es equivalente a $\begin{pmatrix}I_r&0\\0&0\end{pmatrix}$.
+ **Inversa**: pon $(A\,|\,I)$, reduce por filas hasta $(I\,|\,A^{-1})$.
+ **Hallar $P$ con $PA=E$**: pon $(A\,|\,I)$ y escalona; a la derecha te queda $P$.
+ **Hallar $P,Q$ con $PAQ=\begin{pmatrix}I_r&0\\0&0\end{pmatrix}$**: primero reduce por filas (sale $P$), después limpia con columnas, anotándolas en $(I_n)$ para obtener $Q$.
* Para $A_0=\begin{pmatrix}1&1&0&2\\1&0&1&2\\0&1&1&2\end{pmatrix}$ halla $E$ escalonada y $P$ con $PA_0=E$.
= Con $F_{21}(-1)$ y luego $F_{32}(1)$ queda $E=\begin{pmatrix}1&1&0&2\\0&-1&1&0\\0&0&2&2\end{pmatrix}$ y $$P=E_{32}(1)\,E_{21}(-1)=\begin{pmatrix}1&0&0\\0&1&0\\0&1&1\end{pmatrix}\begin{pmatrix}1&0&0\\-1&1&0\\0&0&1\end{pmatrix}=\begin{pmatrix}1&0&0\\-1&1&0\\-1&1&1\end{pmatrix}.$$
! El orden de las elementales. La primera operación que haces es la que queda **pegada a $A$**, a la derecha del todo.
# Apareció tal cual (ejercicio 1.2). Es punto seguro si no te equivocas con el orden.
~ matrices elementales PA=E inversa Gauss Jordan
> Halla $P$, como producto de elementales, tal que $PA=I$ para $A=\begin{pmatrix}0&1\\2&4\end{pmatrix}$. | Tipo examen
< Operaciones: intercambiar filas, dividir la primera por 2, y $F_{12}(-2)$. Por tanto $$P=\begin{pmatrix}1&-2\\0&1\end{pmatrix}\begin{pmatrix}\frac12&0\\0&1\end{pmatrix}\begin{pmatrix}0&1\\1&0\end{pmatrix}=\begin{pmatrix}-2&\frac12\\1&0\end{pmatrix}=A^{-1}.$$
> Verdadero o falso, con prueba o contraejemplo: (a) si $A$ es equivalente por filas a $B$, entonces $A^t$ es equivalente por columnas a $B^t$; (b) si $A$ es equivalente a $B$, lo es por filas. | Relación 1.69
< **(a) Verdadero.** $B=PA\Rightarrow B^t=A^tP^t$ y $P^t$ es invertible.

**(b) Falso.** $A=\begin{pmatrix}1&0\\0&0\end{pmatrix}$ y $B=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ tienen rango 1, luego son equivalentes. Pero ambas ya están en forma reducida y son distintas, así que no son equivalentes por filas.
> Sean $A$ y $B$ con $AB=O$, cuadradas. ¿Es $BA=O$? | Relación 1.7
< No. $A=\begin{pmatrix}0&1\\0&0\end{pmatrix}$, $B=\begin{pmatrix}1&0\\0&0\end{pmatrix}$: $AB=O$ pero $BA=\begin{pmatrix}0&1\\0&0\end{pmatrix}\neq O$.
@al3|Determinantes, orlado y Cramer|75|2|al-t1:86-115
? El determinante mide cuánto escala volúmenes una matriz y, sobre todo, **detecta la singularidad**: vale 0 exactamente cuando las filas son dependientes.
- Efecto de las operaciones por filas: intercambiar cambia el **signo**; multiplicar una fila por $\alpha$ multiplica por $\alpha$; sumar a una fila un múltiplo de otra **no cambia nada**.
- $\det(AB)=\det A\det B$, $\det A^t=\det A$, $\det A^{-1}=1/\det A$, $\det(\alpha A)=\alpha^n\det A$. En general $\det(A+B)\neq\det A+\det B$.
- **Laplace**: desarrolla por la fila o columna con más ceros. $\det A=\sum_j a_{ij}(-1)^{i+j}M_{ij}$.
- **Orlado**: si un menor de orden $r$ es no nulo y todos los menores de orden $r+1$ que lo contienen son cero, el rango es $r$.
- **Cramer**: si $\det A\neq0$, $x_i=\det(A_i)/\det A$, con $A_i$ cambiando la columna $i$ por $b$. Inversa: $A^{-1}=\frac1{\det A}\operatorname{Adj}(A)$, donde la adjunta es la **traspuesta** de la matriz de cofactores.
+ Antes de calcular nada, mira si las filas suman lo mismo: suma todas las columnas a la primera y saca factor común.
+ Haz ceros con $F_{ij}(\alpha)$ y desarrolla por esa columna.
+ Con determinantes de orden $n$: busca una recurrencia desarrollando por la primera fila y prueba la fórmula por inducción.
* Calcula $\begin{vmatrix}1&1&\lambda\\1&\lambda&1\\\lambda&1&1\end{vmatrix}$.
= Las filas suman $\lambda+2$. Sacando ese factor: $(\lambda+2)\begin{vmatrix}1&1&\lambda\\1&\lambda&1\\1&1&1\end{vmatrix}$. Restando la primera fila: $(\lambda+2)\begin{vmatrix}\lambda-1&1-\lambda\\0&1-\lambda\end{vmatrix}=-(\lambda-1)^2(\lambda+2)$.
! $\det(5A)=5\det A$ es falso: si $A$ es de orden 3, es $5^3\det A$. Y $\det(-A)=-\det A$ solo cuando el orden es impar.
# Los verdadero/falso de las relaciones 1.81 y 1.86 son el formato perfecto para una cuestión corta. Practícalos dando contraejemplo de $2\times2$.
~ propiedades determinantes sin desarrollar ejercicios resueltos
> $A$ de orden 4 con $\det A=-3$. Calcula $\det(A^{-1})$, $\det((A^t)^3)$, $\det(-A)$ y $\det B$, donde las columnas de $B$ son $2A_1-5A_2,\;2A_3,\;-A_2,\;-A_4$. | Relación 1.74
< $\det(A^{-1})=-\frac13$. $\det((A^t)^3)=(-3)^3=-27$. $\det(-A)=(-1)^4(-3)=-3$.

Para $B$: como $A_2$ aparece en otra columna, el sumando $-5A_2$ no aporta. Queda $2\cdot2\cdot(-1)\cdot(-1)\det(A_1|A_3|A_2|A_4)=4\cdot(-\det A)=12$.
> Sea $D_n$ el determinante tridiagonal de orden $n$ con 2 en la diagonal y $-1$ justo encima y debajo. Prueba que $D_n=n+1$. | Relación 1.79
< Desarrollando por la primera fila: $D_n=2D_{n-1}-D_{n-2}$.

Inducción fuerte: $D_1=2$ y $D_2=3$ cumplen la fórmula. Si vale hasta $n-1$: $D_n=2n-(n-1)=n+1$. ∎
> Verdadero o falso: (a) si $A^3=0$ entonces $\det A=0$; (b) si $\det A=2$ y $\det B=3$ entonces $\det(A+B)=5$; (c) $\det(A^tA)\ge0$ para $A$ real. | Relación 1.86
< (a) **V**: $(\det A)^3=0$. (b) **F**: $A=\operatorname{diag}(2,1)$, $B=\operatorname{diag}(3,1)$, $\det(A+B)=10$. (c) **V**: $\det(A^tA)=(\det A)^2\ge0$.
@al4|Dependencia lineal, generadores y bases|75|1|al-t2:13-31
? Una base es un sistema con **la cantidad justa** de vectores: suficientes para generar todo y sin que sobre ninguno. La dimensión es ese número, y no depende de la base que elijas.
- $\{v_1,\dots,v_r\}$ es **linealmente independiente** si $\alpha_1v_1+\dots+\alpha_rv_r=0$ obliga a que todos los $\alpha_i$ sean 0.
- Dependiente $\iff$ **alguno** es combinación lineal de los demás (¡no necesariamente todos!).
- Con coordenadas, pon los vectores como **columnas**: independientes $\iff$ pivote en todas las columnas; generadores $\iff$ pivote en todas las filas; base $\iff$ matriz cuadrada invertible.
- Si $\dim V=n$: más de $n$ vectores son dependientes, menos de $n$ no generan, y con exactamente $n$ basta comprobar **una** de las dos condiciones.
- De todo sistema generador se puede **extraer** una base (las columnas básicas) y todo sistema independiente se puede **ampliar** a una base.
+ **Para probar independencia en abstracto**: plantea la combinación igualada a 0, reagrupa según los vectores que sabes independientes y resuelve el sistema triangular.
+ **Para ampliar a base**: escalona $(v_1|\dots|v_r|e_1|\dots|e_n)$ y quédate con las columnas básicas.
* Prueba que $\{u_1,u_2,u_3\}$ es independiente $\iff$ lo es $\{u_1,\;u_1+u_2,\;u_1+u_2+u_3\}$ (examen de octubre).
= ($\Rightarrow$) De $\alpha_1u_1+\alpha_2(u_1+u_2)+\alpha_3(u_1+u_2+u_3)=0$ sale $(\alpha_1+\alpha_2+\alpha_3)u_1+(\alpha_2+\alpha_3)u_2+\alpha_3u_3=0$. Por independencia, los tres coeficientes son 0 y de abajo arriba $\alpha_3=\alpha_2=\alpha_1=0$.

($\Leftarrow$) Escribe $u_2=(u_1+u_2)-u_1$ y $u_3=(u_1+u_2+u_3)-(u_1+u_2)$, sustituye y repite el argumento.
! En un «si y solo si» hay que hacer **las dos implicaciones**. Dejarse la vuelta cuesta la mitad de la puntuación.
# Ejercicio 2 de octubre (2 puntos) y base del ejercicio 3. Los polinomios $\mathbb R[x]_3$ son el escenario favorito: pásalos a coordenadas en la primera línea y olvídate de la $x$.
~ Combinaciones lineales, subespacio generado y bases Esencia del álgebra lineal 3Blue1Brown español
> En $\mathbb R[x]_3$ sea $S=\{1+x^2,\;1+x,\;3+2x+x^2,\;1+x^3\}$. ¿Es independiente? ¿Genera? Construye una base con tres elementos de $S$ y uno de $\{2+x^2+x^3,\;x^2\}$. | Examen 28-10, ejercicio 3
< En coordenadas, el rango es 3: $g_3=g_1+2g_2$. Ni independiente ni generador ($\dim=4$).

Pivotes en las columnas 1, 2 y 4, luego $\{g_1,g_2,g_4\}$ es independiente. $2+x^2+x^3=g_1+g_4$ **no** sirve porque depende de ellos. Con $x^2$ el rango sube a 4: base $\{1+x^2,\,1+x,\,1+x^3,\,x^2\}$.
> Sea $\{v_1,\dots,v_n\}$ base de $\mathbb R^n$. ¿Es base $\{v_1+v_2,\;v_2+v_3,\dots,\;v_n+v_1\}$? | Relación 2.49
< Depende de la paridad de $n$. La matriz de coordenadas tiene determinante $1+(-1)^{n+1}$ (desarrolla por la primera fila).

Si $n$ es **impar** vale 2: es base. Si $n$ es **par** vale 0: no lo es; de hecho, la suma alternada $(v_1+v_2)-(v_2+v_3)+\dots-(v_n+v_1)=0$.
> ¿Para qué $a\in\mathbb R$ es base de $\mathbb R^3$ el sistema $(1,a,1)^t,\;(a,1,1)^t,\;(1,1,a)^t$? | Tipo examen
< Reordenando columnas es el determinante de siempre: $\pm(a-1)^2(a+2)$. Es base $\iff a\neq1$ y $a\neq-2$.
@al5|Coordenadas y cambio de base|60|1|al-t2:32-40
? Cambiar de base es cambiar de idioma: el vector es el mismo, cambian los números. La matriz de cambio es el **diccionario**.
- Si $v=\alpha_1u_1+\dots+\alpha_nu_n$ con $B=\{u_i\}$, sus coordenadas son $v_B=(\alpha_1,\dots,\alpha_n)^t$, únicas.
- $M_{B'B}$ (de $B'$ a $B$) tiene por **columnas** las coordenadas de los vectores de $B'$ respecto de $B$. Se cumple $v_B=M_{B'B}\,v_{B'}$.
- Es siempre invertible, y $M_{BB'}=(M_{B'B})^{-1}$. Se encadenan: $M_{B'B''}=M_{BB''}M_{B'B}$.
+ Regla para no equivocarte: *las columnas hablan de la base de salida, escritas en la base de llegada*.
+ Entre dos bases cualesquiera $B_1,B_2$ de $\mathbb K^n$: pon $(B_2\,|\,B_1)$ y reduce a $(I\,|\,M_{B_1B_2})$.
* Halla una base $B'$ de $\mathbb R[x]_3$ en la que $r(x)=1+x+x^2+x^3$ tenga coordenadas $(1,0,0,1)^t$. ¿Es única?
= Buscamos $r=v_1+v_4$. Tomando $v_1=1$ queda $v_4=x+x^2+x^3$, independientes. Completamos con $v_2=x$, $v_3=x^2$: la matriz es triangular con unos en la diagonal, rango 4. No es única: vale cualquier descomposición $r=v_1+v_4$ con $v_1,v_4$ independientes, completada de cualquier modo.
! Para que una matriz pueda ser un cambio de base tiene que ser **invertible**. Si dos filas son proporcionales, respuesta inmediata: imposible.
# Ejercicios 3.3 y 3.4 de octubre. Los dos se resuelven sabiendo solo qué son las columnas de $M_{B'B}$.
~ Cambio de Bases Esencia del álgebra lineal 3Blue1Brown español
> Sean $B_1=\{(1,1,1)^t,(1,1,0)^t,(1,0,0)^t\}$ y $B_2=\{(0,0,1)^t,(0,1,0)^t,(1,1,1)^t\}$. Calcula $M_{B_1B_2}$. | Relación 2.24
< Coordenadas en $B_2$ de cada vector de $B_1$ (la tercera coordenada es la primera componente): $(1,1,1)\to(0,0,1)$; $(1,1,0)\to(-1,0,1)$; $(1,0,0)\to(-1,-1,1)$. $$M_{B_1B_2}=\begin{pmatrix}0&-1&-1\\0&0&-1\\1&1&1\end{pmatrix}$$
> ¿Puede $\begin{pmatrix}1&0&2&3\\0&2&1&3\\0&0&2&2\\0&0&1&1\end{pmatrix}$ ser matriz de cambio de base de $B_2$ a la base habitual de $\mathbb R[x]_3$? ¿Y si la última fila es $(0,0,1,3)$? | Examen 28-10, ejercicio 3.4
< La primera **no**: las filas 3 y 4 son proporcionales, así que no es invertible.

La segunda **sí** (determinante $2\cdot(6-2)=8\ne0$): se leen las columnas, $B=\{1,\;2x,\;2+x+2x^2+x^3,\;3+3x+2x^2+3x^3\}$.
@al6|Subespacios: paramétricas e implícitas|90|1|al-t3:3-23
? Un subespacio se puede dar **desde dentro** (generadores → paramétricas) o **desde fuera** (condiciones → implícitas). Saber pasar de una a otra en los dos sentidos es la herramienta más usada del examen.
- $W\subset V$ es **subespacio** si contiene al 0 y es cerrado para suma y producto por escalares. Equivale a: $\alpha u+\beta v\in W$ para todos $u,v\in W$.
- $\dim W$ + número de ecuaciones implícitas **independientes** = $\dim V$.
- $\operatorname{Col}(A)$ está generado por las columnas (base: las columnas básicas de $A$); $\operatorname{null}(A)$ son las soluciones de $Ax=0$. Se cumple $\dim\operatorname{Col}(A)+\dim\operatorname{null}(A)=$ número de columnas.
- Si $W_1\subset W_2$ y tienen la misma dimensión, entonces son iguales.
+ **De implícitas a paramétricas**: resuelve el sistema homogéneo; cada parámetro libre te da un vector de la base.
+ **De paramétricas a implícitas**: pon los generadores como columnas junto a la columna $(x_1,\dots,x_n)^t$, escalona, y exige que la última columna **no** sea básica. Lo que queda en las filas nulas, igualado a 0, son las ecuaciones.
+ Comprueba: cada generador debe cumplir todas las ecuaciones. Tarda diez segundos y te salva el ejercicio.
* Halla ecuaciones implícitas de $W=\langle(1,0,1,2)^t,(0,1,1,1)^t\rangle\subset\mathbb R^4$.
= $$\left(\begin{array}{cc|c}1&0&x_1\\0&1&x_2\\1&1&x_3\\2&1&x_4\end{array}\right)\to\left(\begin{array}{cc|c}1&0&x_1\\0&1&x_2\\0&0&x_3-x_1-x_2\\0&0&x_4-2x_1-x_2\end{array}\right)$$ Luego $W:\;x_1+x_2-x_3=0,\;2x_1+x_2-x_4=0$. Cuadra: $2+2=4$.
! Para ver que algo **no** es subespacio basta un contraejemplo concreto; para ver que **sí** lo es hay que probarlo en general. Y prueba lo primero si el 0 está dentro.
~ ecuaciones implícitas y paramétricas de un subespacio vectorial
> Halla una base y la dimensión de $W=\{x\in\mathbb R^4: x_1-x_2+x_3=0,\;x_2+x_4=0\}$. | Relación 3.21
< Parámetros $x_3=a$, $x_4=b$: $x_2=-b$, $x_1=x_2-x_3=-a-b$. Base $\{(-1,0,1,0)^t,\;(-1,-1,0,1)^t\}$, dimensión 2.
> ¿Son subespacios de $M(2\times2,\mathbb R)$? (a) matrices de traza 0; (b) matrices con $\det=0$; (c) matrices con $Av=0$ para un $v\ne0$ fijo. Da la dimensión cuando lo sean. | Relaciones 3.6 y 3.14
< (a) **Sí**: $\operatorname{tr}(\alpha A+\beta B)=0$. Una ecuación, $\dim=3$.

(b) **No**: $\begin{pmatrix}1&0\\0&0\end{pmatrix}+\begin{pmatrix}0&0\\0&1\end{pmatrix}=I$, con determinante 1.

(c) **Sí**: $(\alpha A+\beta B)v=0$. Cada fila es ortogonal a $v$: dos ecuaciones independientes, $\dim=4-2=2$.
> Si $U,W$ son subespacios de $V$, ¿es $U\cup W$ subespacio? | Tipo cuestión
< En general **no**: en $\mathbb R^2$, los ejes. $(1,0)+(0,1)=(1,1)$ no está en ninguno. Solo lo es cuando uno contiene al otro.
@al7|Intersección, suma y suma directa|90|1|al-t3:24-34
? Para la **intersección**, junta las ecuaciones. Para la **suma**, junta los generadores. Si te acuerdas de esto, el resto es Gauss.
- $W_1+W_2=\{w_1+w_2\}$ es el menor subespacio que contiene a los dos.
- **Fórmula de la dimensión**: $\dim(W_1+W_2)=\dim W_1+\dim W_2-\dim(W_1\cap W_2)$.
- La suma es **directa**, $W_1\oplus W_2$, si $W_1\cap W_2=\{0\}$; equivale a que cada vector de la suma se descomponga **de forma única**.
- $V=W_1\oplus W_2$ $\iff$ uniendo una base de cada uno sale una base de $V$. Entonces $W_2$ es un **complementario** de $W_1$, que nunca es único salvo casos triviales.
+ Pasa los dos subespacios a implícitas y a generadores: tendrás lo que necesitas para cada operación.
+ Intersección: une las implícitas y resuelve. Suma: une generadores, escalona y toma las columnas básicas.
+ Remata comprobando la fórmula de la dimensión.
* Sean $W_1=\langle(1,1,0,0)^t,(0,0,1,1)^t\rangle$ y $W_2:\{x_1-x_3=0,\;x_2-x_4=0\}$ en $\mathbb R^4$. Halla $W_1\cap W_2$ y $W_1+W_2$.
= Un vector de $W_1$ es $(a,a,b,b)$; para estar en $W_2$, $a=b$. Luego $W_1\cap W_2=\langle(1,1,1,1)^t\rangle$, dimensión 1. Entonces $\dim(W_1+W_2)=2+2-1=3$: una sola ecuación, $x_1-x_2-x_3+x_4=0$, que cumplen los generadores de ambos.
! «La suma es directa» no significa «la suma es $V$». Son dos cosas distintas y hay que comprobar ambas para tener $V=W_1\oplus W_2$.
~ suma e intersección de subespacios vectoriales fórmula de Grassmann ejercicio
> Prueba que $M(n\times n,\mathbb R)=W_1\oplus W_2$, con $W_1$ las simétricas y $W_2$ las antisimétricas. | Relación 3.30
< **Suma**: $A=\frac{A+A^t}2+\frac{A-A^t}2$; el primer sumando es simétrico y el segundo antisimétrico.

**Directa**: si $A=A^t$ y $A=-A^t$, entonces $2A=0$ y $A=0$. ∎ Dimensiones: $\frac{n(n+1)}2+\frac{n(n-1)}2=n^2$.
> Sea $\dim V=n$, $\dim W=n-1$ y $U\not\subset W$ un subespacio. Prueba que $\dim(U\cap W)=\dim U-1$. | Relación 3.25
< Como $U\not\subset W$, $U+W$ contiene estrictamente a $W$, así que $\dim(U+W)>n-1$, es decir, $U+W=V$. Por la fórmula: $\dim(U\cap W)=\dim U+(n-1)-n=\dim U-1$. ∎
> En $\mathbb R^3$, $W_1:\{x+y+z=0\}$ y $W_2=\langle(1,1,a)^t\rangle$. ¿Para qué $a$ es $\mathbb R^3=W_1\oplus W_2$? Descompón $(3,0,0)^t$ para $a=1$. | Tipo examen
< Hace falta que $(1,1,a)\notin W_1$: $a\neq-2$.

Con $a=1$: $(3,0,0)=w_1+t(1,1,1)$ y $w_1$ suma 0, luego $3-3t=0$, $t=1$. $(3,0,0)=(2,-1,-1)+(1,1,1)$.
@al8|Espacio cociente|45|2|al-t3:35-41
? $V/W$ es lo que ves si decides que **todo $W$ cuenta como cero**. Dos vectores son la misma clase cuando su diferencia está en $W$.
- $v+W=\{v+w:w\in W\}$, y $u+W=v+W\iff u-v\in W$.
- Operaciones: $(u+W)+(v+W)=(u+v)+W$, $\alpha(v+W)=\alpha v+W$. El cero es la clase $0+W=W$.
- $\dim(V/W)=\dim V-\dim W$.
- **Base del cociente**: toma una base de $W$, amplíala a una base de $V$; las clases de los vectores **añadidos** forman una base de $V/W$.
+ Para dar coordenadas de $v+W$: escribe $v$ en la base ampliada de $V$ y **tira** las coordenadas que corresponden a $W$.
+ Si $W$ viene por ecuaciones implícitas, los valores de esas ecuaciones en $v$ ya distinguen las clases.
* En $\mathbb R^3$ con $W:\{x+y+z=0\}$, da una base de $\mathbb R^3/W$ y las coordenadas de $(1,2,3)^t+W$.
= $\dim=3-2=1$. Como $e_1\notin W$, base $\{e_1+W\}$. $(1,2,3)-6e_1=(-5,2,3)\in W$, así que $(1,2,3)+W=6(e_1+W)$: coordenada 6, justo el valor de $x+y+z$.
! Los elementos de $V/W$ son **clases**, no vectores. Escribir $e_1$ en vez de $e_1+W$ resta.
# Suele salir junto al primer teorema de isomorfía y es la base de la prueba de Jordan. Con la definición y la receta de la base tienes el 90 %.
~ espacio vectorial cociente base y coordenadas ejercicio resuelto
> En $\mathbb R^4$, $W=\langle(1,1,0,0)^t,(0,0,1,1)^t\rangle$. Halla una base de $\mathbb R^4/W$ y las coordenadas de $(1,2,3,4)^t+W$. | Tipo relación
< Ampliamos con $e_1$ y $e_3$: base de clases $\{e_1+W,\;e_3+W\}$.

$(1,2,3,4)=\alpha e_1+\beta e_3+\gamma(1,1,0,0)+\delta(0,0,1,1)$: $\gamma=2$, $\delta=4$, $\alpha=-1$, $\beta=-1$. Coordenadas $(-1,-1)$.
> Prueba que si $\{v_1+W,\dots,v_r+W\}$ es independiente en $V/W$, entonces $\{v_1,\dots,v_r\}$ lo es en $V$. ¿Y al revés? | Tipo cuestión
< Si $\sum\alpha_iv_i=0$, pasando a clases $\sum\alpha_i(v_i+W)=0+W$, luego todos los $\alpha_i=0$.

El recíproco es **falso**: si $v\in W$ no nulo, $\{v\}$ es independiente pero $v+W=0+W$.
@al9|Homomorfismos y su matriz|75|1|al-t4:5-13
? Una aplicación lineal queda determinada por lo que hace a una **base**. Su matriz es la lista ordenada de esas imágenes.
- $f$ es homomorfismo si $f(\alpha u+\beta v)=\alpha f(u)+\beta f(v)$. En particular $f(0)=0$.
- $M_{B,B'}(f)$: sus **columnas** son las coordenadas en $B'$ de $f(u_1),\dots,f(u_n)$. Y $f(v)_{B'}=M_{B,B'}(f)\,v_B$.
- Dada una base $\{u_i\}$ de $V$ y vectores cualesquiera $w_i\in V'$, existe **un único** homomorfismo con $f(u_i)=w_i$.
- Composición ↔ producto: $M(g\circ f)=M(g)M(f)$, en ese orden. $\dim\operatorname{Hom}(V,V')=\dim V\cdot\dim V'$.
+ Aplica $f$ a cada vector de la base de salida, escribe el resultado en la base de llegada y ponlo en columna.
+ Con matrices o polinomios, fija la base habitual al principio y trabaja solo con coordenadas.
* Sea $f:\mathbb R[x]_3\to\mathbb R[x]_3$, $f(p)=xp'(x)-p(x)$. Matriz en $\{1,x,x^2,x^3\}$, núcleo e imagen.
= $f(x^k)=kx^k-x^k=(k-1)x^k$. La matriz es $\operatorname{diag}(-1,0,1,2)$. Núcleo $\langle x\rangle$, imagen $\langle1,x^2,x^3\rangle$.
! Las imágenes van en **columnas**. Si te salen en filas, tienes la traspuesta y todo lo demás sale mal.
~ Transformaciones lineales y matrices Esencia del álgebra lineal 3Blue1Brown español
& lin
> Sea $V=M(2\times2,\mathbb R)$ y $f(X)=X+X^t$. Prueba que es lineal, da su matriz en la base $\{E_{11},E_{12},E_{21},E_{22}\}$ y halla núcleo e imagen. | Tipo relación 4.2
< Lineal porque la traspuesta lo es. $f(E_{11})=2E_{11}$, $f(E_{12})=f(E_{21})=E_{12}+E_{21}$, $f(E_{22})=2E_{22}$: $$\begin{pmatrix}2&0&0&0\\0&1&1&0\\0&1&1&0\\0&0&0&2\end{pmatrix}$$ $\ker f$ = antisimétricas (dim 1), $\operatorname{im}f$ = simétricas (dim 3). $1+3=4$.
> ¿Existe $f:\mathbb R^2\to\mathbb R^2$ lineal con $f(1,1)=(1,0)$, $f(1,-1)=(0,1)$ y $f(2,0)=(1,2)$? | Tipo cuestión
< No. $(2,0)=(1,1)+(1,-1)$, así que debería ser $f(2,0)=(1,1)$.
@al10|Núcleo, imagen, inyectividad y sobreyectividad|75|1|al-t4:14-31
? El núcleo mide **lo que se pierde** y la imagen **lo que se alcanza**. Y siempre suman la dimensión de partida.
- $\ker f=\{v:f(v)=0\}$ ↔ resolver $Ax=0$. $\operatorname{im}f$ ↔ columnas básicas de $A$.
- **Fórmula**: $\dim V=\dim\ker f+\dim\operatorname{im}f$, con $\dim\operatorname{im}f=\operatorname{rg}(A)$.
- $f$ inyectiva $\iff\ker f=0\iff$ lleva sistemas independientes a independientes.
- $f$ sobreyectiva $\iff\operatorname{rg}(A)=\dim V'\iff$ lleva generadores a generadores.
- Si $\dim V=\dim V'$ (finita): inyectiva $\iff$ sobreyectiva $\iff$ biyectiva.
+ Escalona $A$ una sola vez: pivotes → rango e imagen; parámetros libres → núcleo.
+ Con parámetros, si $A$ es cuadrada empieza por $\det A$.
* Estudia $f_\lambda:\mathbb R^3\to\mathbb R^3$ de matriz $\begin{pmatrix}1&1&\lambda\\1&\lambda&1\\\lambda&1&1\end{pmatrix}$.
= $\det=-(\lambda-1)^2(\lambda+2)$. **$\lambda\ne1,-2$**: isomorfismo. **$\lambda=1$**: rango 1, $\ker:\{x+y+z=0\}$, $\operatorname{im}=\langle(1,1,1)^t\rangle$. **$\lambda=-2$**: rango 2, $\ker=\langle(1,1,1)^t\rangle$, $\operatorname{im}:\{x+y+z=0\}$.
! $\ker f$ vive en $V$ e $\operatorname{im}f$ en $V'$. En $\mathbb R[x]$ o matrices, devuelve la respuesta en polinomios o matrices, no en coordenadas.
~ núcleo e imagen de una aplicación lineal con parámetros
> Sea $f:V\to V'$ lineal inyectiva y $\{v_1,\dots,v_k\}$ independiente. Prueba que $\{f(v_1),\dots,f(v_k)\}$ es independiente. | Relación 4.22
< Si $\sum\alpha_if(v_i)=0$, por linealidad $f(\sum\alpha_iv_i)=0$. Como $\ker f=0$, $\sum\alpha_iv_i=0$ y por independencia todos los $\alpha_i=0$. ∎
> Sea $f:V\to V$ con $f\circ f=0$ y $\dim V=n$. Prueba que $\operatorname{im}f\subset\ker f$ y que $\operatorname{rg}f\le n/2$. | Tipo relación 5.40
< Si $w=f(v)$, $f(w)=f(f(v))=0$: $w\in\ker f$. Entonces $\operatorname{rg}f\le\dim\ker f=n-\operatorname{rg}f$, de donde $2\operatorname{rg}f\le n$. ∎
> Verdadero o falso: existe $f:\mathbb R^5\to\mathbb R^2$ lineal con $\ker f=\{x_1=x_2=x_3=0\}$. | Tipo cuestión
< **Falso.** Ese núcleo tiene dimensión 2, así que la imagen tendría dimensión 3, y no cabe en $\mathbb R^2$.
@al11|Isomorfía y cambio de base en homomorfismos|75|2|al-t4:36-52
? Si identificas todos los vectores que tienen la misma imagen, $f$ se vuelve biyectiva sobre su imagen: eso es el primer teorema de isomorfía.
- **Primer teorema**: $\bar f:V/\ker f\to\operatorname{im}f$, $\bar f(v+\ker f)=f(v)$, está bien definida y es isomorfismo.
- **Segundo teorema**: $\dfrac{W_1+W_2}{W_2}\simeq\dfrac{W_1}{W_1\cap W_2}$. Tomando dimensiones sale la fórmula de la dimensión de la suma.
- Dos espacios de dimensión finita son isomorfos $\iff$ tienen la misma dimensión.
- **Cambio de base**: $M_{C,C'}(f)=M_{B',C'}\;M_{B,B'}(f)\;M_{C,B}$. Léelo de derecha a izquierda: entro en $C$, traduzco a $B$, aplico $f$, traduzco a $C'$.
- Dos matrices representan el mismo $f$ en distintas bases $\iff$ son equivalentes (mismo rango).
+ Para demostrar el primer teorema en el examen: (1) bien definida, (2) lineal, (3) inyectiva, (4) sobreyectiva. Cuatro líneas.
* Demuestra que $\bar f$ está bien definida y es inyectiva.
= $v+\ker f=v'+\ker f\iff v-v'\in\ker f\iff f(v-v')=0\iff f(v)=f(v')$. Leyendo hacia la derecha: bien definida. Leyendo hacia la izquierda: inyectiva.
! «Bien definida» significa que el resultado no depende del representante elegido. No es un trámite: es lo primero que se puntúa.
# Candidato claro a teoría: enunciado y prueba del primer teorema, y deducir de él $\dim V=\dim\ker f+\dim\operatorname{im}f$.
~ primer teorema de isomorfía espacios vectoriales demostración
> Sea $f(x,y)=(2x+y,\;x+2y)$ y $C=\{(1,1)^t,(1,-1)^t\}$. Calcula $M_C(f)$ de dos maneras. | Tipo relación 4.25
< **Directo**: $f(1,1)=(3,3)=3(1,1)$; $f(1,-1)=(1,-1)$. Luego $M_C(f)=\operatorname{diag}(3,1)$.

**Con matrices**: $P=\begin{pmatrix}1&1\\1&-1\end{pmatrix}$, $P^{-1}\begin{pmatrix}2&1\\1&2\end{pmatrix}P=\operatorname{diag}(3,1)$.
> Usa el primer teorema para probar que $\mathbb R[x]_n/\{p:p(1)=0\}\simeq\mathbb R$. | Tipo examen
< $f:\mathbb R[x]_n\to\mathbb R$, $f(p)=p(1)$ es lineal, sobreyectiva (las constantes) y $\ker f=\{p:p(1)=0\}$. Por el primer teorema, el cociente es isomorfo a $\mathbb R$; en particular ese núcleo tiene dimensión $n$.
@al12|Autovalores y autovectores|75|1|al-t5:4-16
? Un autovector es una dirección que $f$ **no gira**: solo la estira. Buscarlos es buscar los ejes naturales de $f$.
- $f(v)=\lambda v$ con $v\ne0$. $\lambda$ es autovalor $\iff\det(A-\lambda I)=0$.
- El polinomio característico no depende de la base: matrices **semejantes** ($B=P^{-1}AP$) tienen el mismo, y por tanto igual determinante, traza, rango y autovalores.
- $V_1(\lambda)=\ker(f-\lambda\,\mathrm{id})$ es el subespacio de autovectores.
- **Multiplicidad algebraica** $m(\lambda)$: como raíz. **Geométrica** $q(\lambda)=\dim V_1(\lambda)=n-\operatorname{rg}(A-\lambda I)$. Siempre $1\le q\le m$.
- Autovectores de autovalores **distintos** son independientes.
- Atajos: suma de autovalores = traza, producto = determinante.
+ Calcula $\det(A-\lambda I)$ buscando factorizar (suma filas, saca factor), nunca desarrollando a lo bruto.
+ Comprueba con la traza.
+ Para cada $\lambda$, resuelve $(A-\lambda I)x=0$.
* Autovalores y autovectores de $A=\begin{pmatrix}4&1&-1\\2&5&-2\\1&1&2\end{pmatrix}$.
= $p(\lambda)=-(\lambda-3)^2(\lambda-5)$; traza $11=3+3+5$ ✓. Para $\lambda=3$: $A-3I$ tiene rango 1, ecuación $x+y-z=0$: $V_1(3)=\langle(1,-1,0)^t,(1,0,1)^t\rangle$. Para $\lambda=5$: $V_1(5)=\langle(1,2,1)^t\rangle$.
! El vector 0 **nunca** es autovector, pero 0 sí puede ser autovalor: pasa justo cuando $A$ es singular.
~ Vectores propios y valores propios Esencia del álgebra lineal 3Blue1Brown español
& lin
> Sea $v$ autovector de $A$ con autovalor $\lambda$. Prueba que lo es de $A^k$ con $\lambda^k$ y, si $A$ es invertible, de $A^{-1}$ con $1/\lambda$. | Relación 5.10
< Inducción: $A^{k+1}v=A(\lambda^kv)=\lambda^{k+1}v$. Si $A$ es invertible, $\lambda\neq0$ (si no, $Av=0$ con $v\ne0$); aplicando $A^{-1}$ a $Av=\lambda v$: $v=\lambda A^{-1}v$, luego $A^{-1}v=\frac1\lambda v$. ∎
> Si los elementos de cada fila de $A$ suman $c$, prueba que $c$ es autovalor. | Relación 5.55
< $A\,(1,1,\dots,1)^t=(c,\dots,c)^t=c\,(1,\dots,1)^t$, y ese vector no es nulo. ∎
> Prueba que $A$ y $A^t$ tienen el mismo polinomio característico. ¿Tienen los mismos autovectores? | Relación 5.8
< $\det(A^t-\lambda I)=\det((A-\lambda I)^t)=\det(A-\lambda I)$.

Los autovectores no coinciden en general: $A=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ tiene $V_1(0)=\langle e_1\rangle$ y $A^t$ tiene $\langle e_2\rangle$.
@al13|Diagonalización|75|1|al-t5:17-23
? Diagonalizar es encontrar una **base de autovectores**. En ella, $f$ solo multiplica cada coordenada por un número.
- $f$ es diagonalizable sobre $\mathbb K$ $\iff$ el polinomio característico tiene todas sus raíces en $\mathbb K$ **y** $q(\lambda_i)=m(\lambda_i)$ para todo $i$.
- Si hay $n$ autovalores distintos en $\mathbb K$, es diagonalizable automáticamente. Lo contrario no es cierto (la identidad).
- $P^{-1}AP=D$: las columnas de $P$ son los autovectores, **en el mismo orden** que los autovalores en $D$.
- $A^n=PD^nP^{-1}$.
+ Autovalores con multiplicidad. Los simples ($m=1$) nunca dan problema: ahí $q=1$ siempre.
+ En los múltiples, calcula $\operatorname{rg}(A-\lambda I)$ y compara $q$ con $m$.
+ Con parámetros: los casos conflictivos son aquellos en que dos autovalores **coinciden**.
* Calcula $A^n$ para $A=\begin{pmatrix}2&1\\1&2\end{pmatrix}$.
= Autovalores 3 y 1, autovectores $(1,1)^t$ y $(1,-1)^t$. $$A^n=\frac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}\begin{pmatrix}3^n&0\\0&1\end{pmatrix}\begin{pmatrix}1&1\\1&-1\end{pmatrix}=\frac12\begin{pmatrix}3^n+1&3^n-1\\3^n-1&3^n+1\end{pmatrix}$$
! El cuerpo importa: $\begin{pmatrix}0&-1\\1&0\end{pmatrix}$ es diagonalizable sobre $\mathbb C$ pero no sobre $\mathbb R$.
# «¿Para qué valores de $a$ y $b$ es diagonalizable?» (relación 5.16) es el formato más probable. Escribe la condición $q=m$ antes de operar.
~ diagonalización de matrices con parámetros ejercicio resuelto
> Estudia según $a,b\in\mathbb R$ cuándo es diagonalizable $\begin{pmatrix}1&a&0\\0&1&0\\0&0&b\end{pmatrix}$. | Tipo relación 5.16
< Autovalores: 1 (doble) y $b$.

**$b\ne1$**: $\operatorname{rg}(A-I)$ es 1 si $a=0$ y 2 si $a\ne0$. Como $m(1)=2$, hace falta $q(1)=2$: $a=0$.

**$b=1$**: $m(1)=3$, hace falta $A-I=0$: $a=0$.

Conclusión: diagonalizable $\iff a=0$, sin importar $b$.
> Diagonaliza $A=\begin{pmatrix}4&1&-1\\2&5&-2\\1&1&2\end{pmatrix}$ dando $P$ y $D$. | Tipo examen
< Ya vimos $V_1(3)$ de dimensión $2=m(3)$ y $V_1(5)$ de dimensión 1. $$P=\begin{pmatrix}1&1&1\\-1&0&2\\0&1&1\end{pmatrix},\quad D=\operatorname{diag}(3,3,5).$$
> Si $A$ es diagonalizable y todos sus autovalores son 0 o 1, prueba que $A^2=A$. | Tipo cuestión
< $A=PDP^{-1}$ con $D$ diagonal de ceros y unos, así que $D^2=D$. $A^2=PD^2P^{-1}=PDP^{-1}=A$. ∎
@al14|Jordan I: qué forma tiene|90|1|al-t5:24-32
? Cuando faltan autovectores, Jordan es lo más cerca que se puede estar de una diagonal. La forma se decide **solo contando dimensiones**, sin calcular ninguna base.
- Un **bloque** $J_k(\lambda)$ tiene $\lambda$ en la diagonal y unos justo **encima**. Sobre $\mathbb C$ toda matriz es semejante a una de Jordan, única salvo el orden de los bloques.
- $V_j(\lambda)=\ker(A-\lambda I)^j$: autovectores generalizados. $V_1\subset V_2\subset\dots$ crece hasta estabilizarse en $M(\lambda)$, con $\dim M(\lambda)=m(\lambda)$.
- Número de bloques de $\lambda$ $=\dim V_1=q(\lambda)$.
- Número de bloques de tamaño $\ge j$ $=\dim V_j-\dim V_{j-1}$.
- El bloque más grande tiene tamaño el índice $e$: el primer $j$ con $V_j=V_{j+1}$.
+ Autovalores y multiplicidades algebraicas.
+ Para cada $\lambda$: $\dim V_1=n-\operatorname{rg}(A-\lambda I)$, $\dim V_2=n-\operatorname{rg}(A-\lambda I)^2$… y **para en cuanto llegues a $m(\lambda)$**.
+ Resta dimensiones consecutivas, dibuja las columnas de puntos y lee los bloques por filas.
* $\lambda$ con $m=5$, $\dim V_1=2$, $\dim V_2=4$, $\dim V_3=5$. ¿Bloques?
= Diferencias: 2, 2, 1. Hay 2 bloques de tamaño $\ge1$, 2 de tamaño $\ge2$ y 1 de tamaño $\ge3$. Por tanto, uno de tamaño 3 y uno de tamaño 2.
! Con $m\le3$, basta $q$ para saber la forma. Con $m=4$ y $q=2$ **no**: puede ser $2+2$ o $3+1$, y hay que mirar $(A-\lambda I)^2$.
# Las últimas lecciones del curso suelen caer en el final porque no estaban en el parcial. Este bloque y el siguiente son prioridad máxima.
~ forma canónica de Jordan paso a paso ejercicio resuelto
> Escribe todas las formas de Jordan posibles de una matriz $4\times4$ con un único autovalor $\lambda$. | Relación 5.26
< Una por cada partición de 4: $4$; $3+1$; $2+2$; $2+1+1$; $1+1+1+1$. Cinco en total. Las que comparten $q=2$ son $3+1$ y $2+2$.
> Halla la forma de Jordan de $A=\begin{pmatrix}7&-2&-1&3\\1&3&0&1\\1&-1&4&1\\-2&1&1&2\end{pmatrix}$, cuyo único autovalor es 4. | Ejemplo 5.5.5 de tus apuntes
< $\operatorname{rg}(A-4I)=2$, luego $\dim V_1=2$: dos bloques. $(A-4I)^2=0$, así que $\dim V_2=4$: los dos son de tamaño 2. $$J=\begin{pmatrix}4&1&&\\&4&&\\&&4&1\\&&&4\end{pmatrix}$$
> ¿Son semejantes $\begin{pmatrix}2&1&0\\0&2&0\\0&0&2\end{pmatrix}$ y $\begin{pmatrix}2&1&0\\0&2&1\\0&0&2\end{pmatrix}$? | Tipo relación 5.29
< No. Mismo polinomio característico, pero $\operatorname{rg}(A-2I)=1$ frente a $\operatorname{rg}(B-2I)=2$. Son formas de Jordan con bloques distintos ($2+1$ y $3$).
@al15|Jordan II: la base canónica|90|1|al-t5:33-72
? Cada bloque es una **cadena**: empiezas por el vector más alto y vas aplicando $A-\lambda I$ hasta caer en un autovector. Las cadenas, ordenadas, son las columnas de $P$.
- Cadena de longitud $k$: $v_k\to v_{k-1}=(A-\lambda I)v_k\to\dots\to v_1\to0$.
- En $P$ se escribe **del autovector hacia arriba**: $v_1,v_2,\dots,v_k$. Así $Av_j=\lambda v_j+v_{j-1}$ y el 1 cae encima de la diagonal.
- El vector de arranque $v_k$ está en $V_k$ pero **no** en $V_{k-1}$.
+ Determina antes la forma (lección anterior): sabrás cuántas cadenas hay y de qué longitud.
+ Empieza por la más larga: elige $v_k\in V_k\setminus V_{k-1}$ (muchas veces sirve un $e_i$) y aplica $A-\lambda I$.
+ Para la siguiente cadena, elige un arranque independiente **módulo** $V_{j-1}$ y los vectores que ya tienes en ese nivel.
+ Completa las cadenas de longitud 1 con autovectores que falten.
+ Comprueba $AP=PJ$ (más rápido que invertir $P$).
* Base canónica de $A=\begin{pmatrix}3&1\\-1&1\end{pmatrix}$.
= $p(\lambda)=(\lambda-2)^2$, $A-2I=\begin{pmatrix}1&1\\-1&-1\end{pmatrix}\ne0$: un bloque de tamaño 2. $v_2=e_1$, $v_1=(A-2I)e_1=(1,-1)^t$. $P=\begin{pmatrix}1&1\\-1&0\end{pmatrix}$, $J=\begin{pmatrix}2&1\\0&2\end{pmatrix}$.
! No elijas el autovector $v_1$ al azar y luego intentes «subir»: puede que $(A-\lambda I)v_2=v_1$ no tenga solución. **Siempre de arriba abajo.**
# Es el ejercicio «largo» natural del examen final. Aunque te falle una cuenta, escribe el diagrama de cadenas: enseña que sabes el método.
~ base canónica de Jordan cadenas autovectores generalizados ejemplo 4x4
> Halla $J$ y $P$ para la matriz $4\times4$ de la lección anterior: $\begin{pmatrix}7&-2&-1&3\\1&3&0&1\\1&-1&4&1\\-2&1&1&2\end{pmatrix}$. | Ejemplo 5.5.5 de tus apuntes
< Dos cadenas de longitud 2. Como $V_2=\mathbb R^4$, arrancamos en $w_{12}=e_1$ y $w_{22}=e_2$:

$w_{11}=(A-4I)e_1=(3,1,1,-2)^t$, $\;w_{21}=(A-4I)e_2=(-2,-1,-1,1)^t$, independientes.

$P=(w_{11}|w_{12}|w_{21}|w_{22})=\begin{pmatrix}3&1&-2&0\\1&0&-1&1\\1&0&-1&0\\-2&0&1&0\end{pmatrix}$ y $J$ con dos bloques $J_2(4)$.
> Halla $J$ y una base canónica de $\begin{pmatrix}1&1&0\\-1&3&0\\0&0&2\end{pmatrix}$. | Tipo examen
< $p(\lambda)=-(\lambda-2)^3$. $\operatorname{rg}(A-2I)=1$: $q=2$, bloques $2+1$.

$v_2=e_2$, $v_1=(A-2I)e_2=(1,1,0)^t$. Falta un autovector independiente de $v_1$: $w=e_3$. $$P=\begin{pmatrix}1&0&0\\1&1&0\\0&0&1\end{pmatrix},\quad J=\begin{pmatrix}2&1&0\\0&2&0\\0&0&2\end{pmatrix}.$$
@al16|Simulacro de Álgebra Lineal|150|1||final
? Dos horas y media, sin apuntes y sin chat. Cubre los cinco temas con el estilo de la prueba de octubre: calcular, justificar y una demostración corta en cada ejercicio.
> **Ejercicio 1 (2,5 puntos).** Sea $A_a=\begin{pmatrix}1&2&a\\2&a+3&2a+1\\1&2&a^2\end{pmatrix}$. (a) Rango y columnas básicas según $a$. (b) ¿Para qué $a$ existe $b$ con $A_ax=b$ incompatible? (c) Prueba que si $M$ es cuadrada y $M^2=M$ con $M$ invertible, entonces $M=I$. | Simulacro
< (a) Escalonando: $\begin{pmatrix}1&2&a\\0&a-1&1\\0&0&a^2-a\end{pmatrix}$. Si $a\neq0,1$: rango 3, básicas 1, 2, 3. Si $a=0$: filas $(1,2,0),(0,-1,1),(0,0,0)$, rango 2, básicas 1 y 2. Si $a=1$: $(1,2,1),(0,0,1),(0,0,0)$, rango 2, básicas 1 y 3.

(b) Para $a=0$ y $a=1$, porque $\operatorname{rg}A<3$; por ejemplo $b=(0,0,1)^t$, que tras escalonar deja la última fila $0=1$.

(c) Multiplica $M^2=M$ por $M^{-1}$: $M=I$.
> **Ejercicio 2 (2,5 puntos).** En $\mathbb R^4$, $W_1:\{x_1+x_2=0,\;x_3+x_4=0\}$ y $W_2=\langle(1,-1,1,1)^t,(0,0,1,0)^t\rangle$. (a) Bases de $W_1\cap W_2$ y $W_1+W_2$. (b) Implícitas de $W_1+W_2$. (c) Base de $\mathbb R^4/W_1$ y coordenadas de la clase de $(1,1,1,1)^t$. | Simulacro
< (a) Un vector de $W_2$: $(s,-s,s+t,s)$. En $W_1$: $s-s=0$ ✓ y $2s+t=0$: $t=-2s$, $(s,-s,-s,s)$. $W_1\cap W_2=\langle(1,-1,-1,1)^t\rangle$. Dimensión de la suma: $2+2-1=3$; base $\{(1,-1,0,0)^t,(0,0,1,-1)^t,(0,0,1,0)^t\}$.

(b) $x_1+x_2=0$.

(c) Base de $W_1$: $(1,-1,0,0),(0,0,1,-1)$; ampliamos con $e_1,e_3$. Base del cociente $\{e_1+W_1,e_3+W_1\}$. Coordenadas: los valores de $x_1+x_2$ y $x_3+x_4$, es decir $(2,2)$.
> **Ejercicio 3 (2 puntos).** Sea $f:\mathbb R[x]_2\to\mathbb R[x]_2$, $f(p)=p(x)+p'(x)$. (a) Matriz en $\{1,x,x^2\}$. (b) ¿Es isomorfismo? (c) Enuncia y demuestra el primer teorema de isomorfía. | Simulacro
< (a) $f(1)=1$, $f(x)=x+1$, $f(x^2)=x^2+2x$: $\begin{pmatrix}1&1&0\\0&1&2\\0&0&1\end{pmatrix}$.

(b) Sí, determinante 1.

(c) Mira la lección «Isomorfía»: bien definida, lineal, inyectiva y sobreyectiva.
> **Ejercicio 4 (3 puntos).** Sea $A=\begin{pmatrix}2&0&0\\1&1&-1\\1&-1&1\end{pmatrix}$. (a) Autovalores y multiplicidades. (b) ¿Es diagonalizable? (c) Si lo es, $P$ y $D$; si no, su forma de Jordan y una base canónica. | Simulacro
< (a) $\det(A-\lambda I)=(2-\lambda)[(1-\lambda)^2-1]=-\lambda(\lambda-2)^2$. Autovalores 0 (simple) y 2 (doble).

(b) $A-2I=\begin{pmatrix}0&0&0\\1&-1&-1\\1&-1&-1\end{pmatrix}$, rango 1: $q(2)=2=m(2)$. **Sí**.

(c) $V_1(2):\{x-y-z=0\}=\langle(1,1,0)^t,(1,0,1)^t\rangle$; $V_1(0)$: $x=0$, $y=z$: $\langle(0,1,1)^t\rangle$. $P=\begin{pmatrix}1&1&0\\1&0&1\\0&1&1\end{pmatrix}$, $D=\operatorname{diag}(2,2,0)$.
@al17|Repaso final de Álgebra Lineal|90|1||final
? Última vuelta. No aprendas nada nuevo hoy: repite en voz alta estas recetas y haz solo los ejercicios que marcaste como flojos.
- **Rango con parámetro** → escalona sin dividir, factoriza pivotes, estudia cada caso. Columnas básicas en la matriz original.
- **Subespacios** → intersección: junta ecuaciones. Suma: junta generadores. Verifica $\dim(W_1+W_2)+\dim(W_1\cap W_2)=\dim W_1+\dim W_2$.
- **Cociente** → amplía base de $W$ a base de $V$; las clases de los añadidos son la base.
- **Matriz de $f$** → imágenes de la base en columnas. $\dim V=\dim\ker+\dim\operatorname{im}$.
- **Cambio de base** → columnas = base de salida escrita en la de llegada.
- **Diagonalizable** → raíces en $\mathbb K$ y $q=m$ en cada autovalor.
- **Jordan** → bloques $\ge j$: $\dim V_j-\dim V_{j-1}$. Cadenas de arriba abajo, $P$ del autovector hacia arriba.
+ Diez minutos: escribe de memoria las demostraciones del primer teorema de isomorfía y de «autovectores de autovalores distintos son independientes».
+ Veinte minutos: un rango con parámetro y un Jordan $3\times3$ a contrarreloj.
+ Prepara la mochila y duerme. Dormir bien esta noche vale más que otro tema.
> Demuestra que autovectores $v_1,\dots,v_r$ asociados a autovalores distintos $\lambda_1,\dots,\lambda_r$ son linealmente independientes. | Teoría clásica
< Inducción sobre $r$. Para $r=1$, $v_1\ne0$. Supuesto para $r-1$, sea $\sum_{i=1}^r\alpha_iv_i=0$. Aplicando $f$: $\sum\alpha_i\lambda_iv_i=0$. Multiplicando la primera por $\lambda_r$ y restando: $\sum_{i<r}\alpha_i(\lambda_i-\lambda_r)v_i=0$. Por hipótesis $\alpha_i(\lambda_i-\lambda_r)=0$, y como $\lambda_i\ne\lambda_r$, $\alpha_i=0$ para $i<r$. Entonces $\alpha_rv_r=0$ y $\alpha_r=0$. ∎
