@cal1|Números reales: inducción, valor absoluto, supremo|90|1|c-num:8-24
? Lo que distingue a $\mathbb R$ de $\mathbb Q$ es el **axioma de completitud**: todo conjunto no vacío y acotado superiormente tiene supremo. De ahí sale todo lo demás de la asignatura.
- $|x|\le a\iff-a\le x\le a$. Triangular: $|x+y|\le|x|+|y|$. Inversa: $\big||x|-|y|\big|\le|x-y|$.
- **Supremo** = menor cota superior. Es **máximo** si pertenece al conjunto. Lo mismo con ínfimo y mínimo.
- **Caracterización**: si $\alpha$ es cota superior de $A$, $\alpha=\sup A\iff\forall\varepsilon>0\ \exists a\in A:\alpha-\varepsilon<a\le\alpha$.
- **Arquimediana**: dados $x>0$, $y$, existe $n\in\mathbb N$ con $nx>y$. Consecuencia: $\inf\{1/n\}=0$.
- Entre dos reales distintos hay racionales e irracionales. **Intervalos encajados** cerrados y acotados: intersección no vacía.
+ **Inducción**: caso base; hipótesis escrita explícitamente; en el paso, *haz aparecer* la hipótesis.
+ **Inecuaciones con valor absoluto**: parte la recta en los puntos donde se anula cada valor absoluto y resuelve en cada trozo.
+ **Supremo**: (1) es cota; (2) ninguna menor lo es, dando $\varepsilon$.
* Prueba que $5^{2n}-16n-1$ es múltiplo de 8 (examen del 4 de noviembre).
= $n=1$: $25-16-1=8$ ✓. Paso: $5^{2(n+1)}-16(n+1)-1=25\,(5^{2n}-16n-1)+384n+8$. El primer sumando es múltiplo de 8 por hipótesis y $384n+8=8(48n+1)$ también.
! $\sup A$ puede no estar en $A$. Y $\sup(-A)=-\inf A$: al multiplicar por negativos se intercambian.
# En el parcial, la teoría era definir ínfimo y mínimo y probar su caracterización con $\varepsilon$. Apréndete la del supremo y la del ínfimo.
~ supremo e ínfimo demostración epsilon ejercicios resueltos
> Sea $A\neq\emptyset$ acotado inferiormente y $\alpha$ cota inferior. Prueba: $\alpha=\inf A\iff\forall\varepsilon>0\ \exists a\in A:\ \alpha\le a<\alpha+\varepsilon$. | Examen 4-11, teoría 1.1
< ($\Rightarrow$) Dado $\varepsilon>0$, $\alpha+\varepsilon>\alpha=\inf A$ no es cota inferior (el ínfimo es la mayor). Luego existe $a\in A$ con $a<\alpha+\varepsilon$; y $\alpha\le a$ por ser cota.

($\Leftarrow$) Si $\beta>\alpha$ fuese cota inferior, con $\varepsilon=\beta-\alpha$ existiría $a\in A$ con $a<\beta$: contradicción. Luego $\alpha$ es la mayor cota inferior. ∎
> Prueba que $\sqrt2+\sqrt3$ es irracional. | Examen 4-11, cuestión 2(a)
< Si $r=\sqrt2+\sqrt3\in\mathbb Q$, entonces $r^2=5+2\sqrt6$ y $\sqrt6=\frac{r^2-5}2\in\mathbb Q$.

Pero $\sqrt6$ es irracional: si $\sqrt6=\frac pq$ irreducible, $p^2=6q^2$, $p$ es par, $p=2k$, $2k^2=3q^2$, $q$ es par: contradicción. Tu profesor recordó en la corrección que **esto último hay que probarlo**.
> Resuelve $|2x-1|\le|x+2|$ y halla supremo e ínfimo de $A=\left\{\frac{\cos(n\pi)}n:n\in\mathbb N\right\}$. | Relación, 6(m) y 12(f)
< Elevando al cuadrado (ambos $\ge0$): $4x^2-4x+1\le x^2+4x+4\iff3x^2-8x-3\le0\iff x\in[-\frac13,3]$.

$A=\{\frac{(-1)^n}n\}=\{-1,\frac12,-\frac13,\frac14,\dots\}$: $\inf A=\min A=-1$, $\sup A=\max A=\frac12$.
@cal2|Funciones elementales|50|2|c-fun:4-19
? Dominio, inversa y gráfica de las funciones que vas a usar todo el rato. Son cuestiones cortas y muy rentables.
- **Dominio** de una composición: impón condiciones **de dentro hacia afuera**. $\log$: argumento $>0$; raíz par: $\ge0$; cociente: denominador $\ne0$; $\arcsin,\arccos$: en $[-1,1]$.
- Estrictamente monótona $\Rightarrow$ inyectiva. Existe inversa sobre la imagen; su gráfica es la simétrica respecto de $y=x$.
- $\arcsin:[-1,1]\to[-\frac\pi2,\frac\pi2]$, $\arccos:[-1,1]\to[0,\pi]$, $\arctan:\mathbb R\to(-\frac\pi2,\frac\pi2)$.
- $\cosh^2x-\sinh^2x=1$, $\cosh x=\frac{e^x+e^{-x}}2$, $\sinh x=\frac{e^x-e^{-x}}2$.
- $f^+=\max\{f,0\}=\frac{|f|+f}2$, $f^-=\frac{|f|-f}2$.
+ Desigualdades con logaritmos: aplica $e^x$ (creciente) a los dos lados y anota la condición nueva en cada paso.
* Dominio de $\log(\log(\log\sqrt{\log x}))$.
= Desde fuera: $\log\log\sqrt{\log x}>0\iff\log\sqrt{\log x}>1\iff\sqrt{\log x}>e\iff\log x>e^2\iff x>e^{e^2}$. Dominio $(e^{e^2},+\infty)$.
! $\sqrt{x^2}=|x|$, no $x$. Y $\log(x^2)=2\log|x|$.
# Cayó como verdadero/falso con el dominio **mal** escrito ($(e^e,+\infty)$). Basta dar un punto que falle y razonar.
~ dominio de funciones compuestas logaritmos raíces
> Dominio de $f(x)=\sqrt{\frac{1-|x|}{2-|x|}}$. | Relación funciones, 1(d)
< Con $t=|x|\ge0$: $\frac{1-t}{2-t}\ge0\iff t\le1$ o $t>2$. Dominio: $(-\infty,-2)\cup[-1,1]\cup(2,+\infty)$.
> Prueba que $\tan(\arcsin x)=\frac x{\sqrt{1-x^2}}$ para $|x|<1$ y que $\arcsin x+\arccos x=\frac\pi2$. | Relación funciones, 11
< Sea $\theta=\arcsin x\in(-\frac\pi2,\frac\pi2)$: $\sin\theta=x$ y $\cos\theta=+\sqrt{1-x^2}$ (positivo en ese intervalo). Dividiendo sale la primera.

$\cos(\frac\pi2-\theta)=\sin\theta=x$ y $\frac\pi2-\theta\in[0,\pi]$, luego $\frac\pi2-\theta=\arccos x$. ∎
@cal3|Sucesiones I: definición, monotonía y recurrentes|90|1|c-suc:1-11
? «Converge a $x$» significa: digas la tolerancia que digas, a partir de cierto término **todos** están dentro. Y monótona + acotada ⇒ converge, aunque no sepas a dónde.
- $x_n\to x$: $\forall\varepsilon>0\ \exists n_0:\ n\ge n_0\Rightarrow|x_n-x|<\varepsilon$.
- El límite es único. Convergente $\Rightarrow$ acotada; el recíproco es falso.
- **Weierstrass**: monótona y acotada $\Rightarrow$ convergente (creciente, al supremo). Monótona no acotada $\Rightarrow$ diverge a $\pm\infty$.
- **Emparedado**: $x_n\le y_n\le z_n$ con $x_n,z_n\to l$ $\Rightarrow y_n\to l$. Acotada × infinitésima → 0.
+ **Recurrentes** $x_{n+1}=f(x_n)$: (1) candidatos: $l=f(l)$. (2) Calcula dos o tres términos y conjetura. (3) Acota por inducción. (4) Monotonía: signo de $x_{n+1}-x_n$, o inducción si $f$ es creciente. (5) Concluye que existe el límite y **solo entonces** pasa al límite.
* $a>0$, $x_1=b>\sqrt a$, $x_{n+1}=\frac12\left(x_n+\frac a{x_n}\right)$. Prueba que converge y halla el límite (examen 4-11).
= **Acotada**: $x_{n+1}-\sqrt a=\frac{(x_n-\sqrt a)^2}{2x_n}>0$, así que $x_n>\sqrt a$ siempre. **Decreciente**: $x_{n+1}-x_n=\frac{a-x_n^2}{2x_n}<0$. Converge por Weierstrass a $l\ge\sqrt a>0$. Paso al límite: $l=\frac12(l+\frac al)\Rightarrow l^2=a\Rightarrow l=\sqrt a$.
! Resolver $l=f(l)$ **no demuestra** que haya límite: $x_{n+1}=2x_n$, $x_1=1$ da $l=0$ y diverge.
# Problema 3 del parcial. Es casi seguro que habrá una recurrente: automatiza los cinco pasos.
~ sucesiones recurrentes monótona y acotada límite ejercicio resuelto
& cobweb
> $x_1=1$, $x_{n+1}=\sqrt{6+x_n}$. Estudia la convergencia. | Relación sucesiones, 13(a)
< Candidatos: $l^2=6+l\Rightarrow l=3$ (la otra, $-2$, es negativa).

**Acotada por 3**: $x_1<3$; si $x_n<3$, $x_{n+1}<\sqrt9=3$. **Creciente**: $x_2=\sqrt7>1$; si $x_n>x_{n-1}$, como $\sqrt{6+x}$ es creciente, $x_{n+1}>x_n$. Converge, y el único límite posible es 3.
> Prueba con la definición que $\lim\frac{2n+3}{3n-50}=\frac23$. | Relación sucesiones, 1
< $\left|\frac{2n+3}{3n-50}-\frac23\right|=\frac{109}{3(3n-50)}$ para $n\ge17$. Es $<\varepsilon$ si $3n-50>\frac{109}{3\varepsilon}$. Basta $n_0>\max\left\{17,\frac13\left(50+\frac{109}{3\varepsilon}\right)\right\}$.
> Prueba que toda sucesión monótona decreciente converge o diverge a $-\infty$. | Examen 4-11, teoría 1.2
< Si está acotada inferiormente, sea $l=\inf\{x_n\}$. Dado $\varepsilon>0$ hay $n_0$ con $x_{n_0}<l+\varepsilon$; para $n\ge n_0$, $l\le x_n\le x_{n_0}<l+\varepsilon$: $x_n\to l$.

Si no lo está, dado $M>0$ hay $n_0$ con $x_{n_0}<-M$ y para $n\ge n_0$, $x_n\le x_{n_0}<-M$: $x_n\to-\infty$. ∎
@cal4|Sucesiones II: indeterminaciones, Stolz, Cauchy|90|1|c-suc:11-26
? Cada indeterminación tiene su llave. Y Cauchy permite decir «converge» **sin conocer el límite**.
- **Equivalentes** si $a_n\to0$: $\sin a_n\sim a_n$, $\tan a_n\sim a_n$, $\log(1+a_n)\sim a_n$, $e^{a_n}-1\sim a_n$, $1-\cos a_n\sim\frac{a_n^2}2$.
- $1^\infty$: $\lim x_n^{y_n}=e^{\lim y_n(x_n-1)}$.
- **Stolz**: si $y_n\nearrow+\infty$ estrictamente y $\frac{x_{n+1}-x_n}{y_{n+1}-y_n}\to l$, entonces $\frac{x_n}{y_n}\to l$.
- Media aritmética y geométrica: si $a_n\to a$, también $\frac{a_1+\dots+a_n}n\to a$ y $\sqrt[n]{a_1\cdots a_n}\to a$ ($a_n>0$). Raíz: si $\frac{x_{n+1}}{x_n}\to l$, $\sqrt[n]{x_n}\to l$.
- **Bolzano-Weierstrass**: toda sucesión acotada tiene una subsucesión convergente. Dos subsucesiones con límites distintos ⇒ no converge.
- **Cauchy**: $\forall\varepsilon\ \exists n_0:\ m,n\ge n_0\Rightarrow|x_m-x_n|<\varepsilon$. En $\mathbb R$: Cauchy $\iff$ convergente.
+ $\infty-\infty$ con raíces: conjugado. Sumas $1+2+\dots+n$ en el numerador: Stolz. Raíz $n$-ésima de un producto: toma logaritmos y Stolz.
* $\displaystyle\lim_n\frac{n^3\log\left(\frac n{n+1}\right)\sin\frac1{n^2}}{(3n^2+1)\left[1-\cos\frac\pi{6n+3}\right]}$ (examen 4-11).
= $\log\frac n{n+1}\sim-\frac1n$, $\sin\frac1{n^2}\sim\frac1{n^2}$, $1-\cos\frac\pi{6n+3}\sim\frac12\left(\frac\pi{6n}\right)^2=\frac{\pi^2}{72n^2}$. Queda $\dfrac{-1}{3\pi^2/72}=-\dfrac{24}{\pi^2}$.
! Los equivalentes solo se sustituyen en **productos y cocientes**, no en sumas. En $\sin a_n-a_n$ daría 0 y perderías la información.
~ criterio de Stolz límites sucesiones ejercicios infinitésimos equivalentes
> Si $a_n>0$ y $a_n\to a>0$, calcula $\lim\sqrt[n^2]{a_1a_2^2a_3^3\cdots a_n^n}$. | Examen 4-11, problema 2
< Logaritmo: $\frac{\sum k\log a_k}{n^2}$. Stolz con $n^2\nearrow\infty$: $\frac{n\log a_n}{2n-1}\to\frac{\log a}2$. Por continuidad de la exponencial, el límite es $\sqrt a$.
> Calcula $\lim\frac{1+\sqrt2+\dots+\sqrt n}{n\sqrt n}$ y $\lim\left(\frac{n+2}{n-1}\right)^{2n}$. | Tipo relación, 16
< **Stolz**: $\frac{\sqrt n}{n\sqrt n-(n-1)\sqrt{n-1}}$. Como $n^{3/2}-(n-1)^{3/2}\sim\frac32n^{1/2}$, el límite es $\frac23$.

**$1^\infty$**: $2n\left(\frac{n+2}{n-1}-1\right)=\frac{6n}{n-1}\to6$: límite $e^6$.
> Sea $x_n=1+\frac12+\dots+\frac1n$. Prueba que $|x_{n+1}-x_n|\to0$ pero no es de Cauchy. | Relación sucesiones, 23
< $|x_{n+1}-x_n|=\frac1{n+1}\to0$. Sin embargo $x_{2n}-x_n=\frac1{n+1}+\dots+\frac1{2n}\ge n\cdot\frac1{2n}=\frac12$ para todo $n$: falla Cauchy con $\varepsilon=\frac12$. Por tanto diverge.
@cal5|Límites de funciones e infinitésimos|90|1|c-t4:7-34,c-ej:3-11
? Igual que las sucesiones, pero acercándote a $x_0$ por todas partes a la vez. El **teorema fundamental** traduce uno a otro: $f(x)\to L\iff f(x_n)\to L$ para **toda** $x_n\to x_0$, $x_n\ne x_0$.
- $\lim_{x\to x_0}f=L$: $\forall\varepsilon>0\ \exists\delta>0:\ 0<|x-x_0|<\delta\Rightarrow|f(x)-L|<\varepsilon$. No importa lo que pase **en** $x_0$.
- Existe $\iff$ existen los laterales y coinciden.
- **No existe**: encuentra dos sucesiones con límites distintos ($\sin\frac1x$ en 0).
- Equivalentes en 0: $\sin x\sim\tan x\sim\arcsin x\sim\arctan x\sim\log(1+x)\sim e^x-1\sim x$; $1-\cos x\sim\frac{x^2}2$; $(1+x)^a-1\sim ax$.
- $f=o(g)$ si $\frac fg\to0$. **Orden** $\alpha$ y parte principal $kx^\alpha$ si $\frac{f(x)}{kx^\alpha}\to1$.
- Jerarquía en $+\infty$: $\log x\ll x^a\ll e^x$.
+ Si $x\to x_0\ne0$, cambia $y=x-x_0$ para usar los equivalentes en 0.
+ $1^\infty,\infty^0,0^0$: escribe $e^{g\log f}$.
* $\displaystyle\lim_{x\to+\infty}\left(\frac{x-1}{x+3}\right)^x$ y $\displaystyle\lim_{x\to0}(e^x+x)^{1/x}$ (relación resuelta 1.1.5).
= Las dos son $1^\infty$. Primera: $x\left(\frac{x-1}{x+3}-1\right)=\frac{-4x}{x+3}\to-4$: $e^{-4}$. Segunda: $\frac{e^x+x-1}x\to1+1=2$: $e^2$.
! $\sin x\sim x$ solo cuando $x\to0$. En $\frac{\sin x}x$ con $x\to+\infty$ el límite es 0 (acotada × infinitésima).
~ límites infinitésimos equivalentes orden de infinitésimo parte principal
& eps
> Calcula $\lim_{x\to-\infty}\left(\frac{x^2-x+1}{x^2+1}\right)^{2x}$ y $\lim_{x\to0^+}\sqrt x\,\sin\frac1x$. | Ejercicios resueltos 1.1
< Primera, $1^\infty$: $2x\cdot\frac{-x}{x^2+1}\to-2$: $e^{-2}$.

Segunda: $|\sqrt x\sin\frac1x|\le\sqrt x\to0$: vale 0 por el sándwich.
> Orden de infinitésimo y parte principal, para $x\to0$, de $\sin(2x^2)\left(\sqrt{1+3x}-1\right)$ y de $\frac{1-\cos x}{\sqrt{x+x^2}}$ ($x>0$). | Ejercicio resuelto 1.1.6
< Primera: $2x^2\cdot\frac32x=3x^3$: orden 3, parte principal $3x^3$.

Segunda: $\frac{x^2/2}{x^{1/2}}=\frac{x^{3/2}}2$: orden $\frac32$.
> Halla $\lambda$ para que $\lim_{x\to-\infty}\sqrt{x^2-1}\left(\sqrt{x^2+\lambda}+x\right)=2$. | Ejercicio resuelto 1.1.7
< Conjugado: $\sqrt{x^2-1}\cdot\frac\lambda{\sqrt{x^2+\lambda}-x}$. Con $x<0$, $\sqrt{x^2}=|x|=-x$, y queda $\lambda\cdot\frac{|x|}{2|x|}=\frac\lambda2$. Luego $\lambda=4$.
@cal6|Continuidad: Weierstrass y Bolzano|80|1|c-t4:35-56,c-ej:12-28
? Una función continua en un intervalo cerrado y acotado no se escapa (**Weierstrass**) ni da saltos (**Bolzano**). Casi todas las demostraciones de existencia vienen de aquí.
- $f$ continua en $x_0$: $\lim_{x\to x_0}f(x)=f(x_0)$.
- Discontinuidades: **evitable** (hay límite finito, pero no coincide con $f(x_0)$ o $f$ no está definida ahí), **de salto** (laterales finitos y distintos), **esencial** (algún lateral no existe o es infinito).
- **Weierstrass**: $f$ continua en $[a,b]$ ⇒ alcanza máximo y mínimo absolutos.
- **Bolzano**: continua en $[a,b]$ y $f(a)f(b)<0$ ⇒ $\exists c\in(a,b)$ con $f(c)=0$. **Valores intermedios**: toma todos los valores entre $f(a)$ y $f(b)$.
- Continua e inyectiva en un intervalo ⇒ estrictamente monótona, con inversa continua.
+ **«Prueba que la ecuación $g(x)=h(x)$ tiene solución»**: define $F=g-h$, di que es continua **y por qué**, busca dos puntos con signos opuestos y aplica Bolzano.
+ **Punto fijo**: $F(x)=f(x)-x$.
+ **Unicidad**: monotonía estricta (con la derivada, por Rolle).
* $f:[0,1]\to[0,1]$ continua. Prueba que existe $c$ con $f(c)=c$ (ejercicio 1.2.11).
= $F(x)=f(x)-x$ es continua, $F(0)=f(0)\ge0$ y $F(1)=f(1)-1\le0$. Si alguna es 0, ya está. Si no, $F(0)>0>F(1)$ y Bolzano da $c\in(0,1)$ con $F(c)=0$.
! Comprueba las **hipótesis**: $\frac1x$ en $[-1,1]$ cambia de signo y no se anula, porque no es continua.
# Formato habitual: función a trozos con parámetros + un problema de Bolzano con una función auxiliar.
~ teorema de Bolzano ejercicios función auxiliar punto fijo
> Halla $a,b$ para que sea continua en $\mathbb R$: $f(x)=\frac{\sin(ax)}x$ si $x<0$; $\;x^2+b$ si $0\le x\le1$; $\;\frac{\log x}{x-1}+2$ si $x>1$. | Tipo ejercicio 1.2.5
< En 0: $\lim_{x\to0^-}=a$ y $f(0)=b$: $a=b$. En 1: $f(1)=1+b$ y $\lim_{x\to1^+}=1+2=3$: $b=2$. Luego $a=b=2$.
> $f$ continua en $[0,1]$ con $f(0)=f(1)$. Prueba que existe $c\in[0,\frac12]$ con $f(c)=f(c+\frac12)$. | Ejercicio 1.2.17
< $g(x)=f(x)-f(x+\frac12)$, continua en $[0,\frac12]$. $g(0)=f(0)-f(\frac12)$ y $g(\frac12)=f(\frac12)-f(1)=-g(0)$. Si $g(0)=0$, $c=0$; si no, signos opuestos y Bolzano. ∎
> Prueba que todo polinomio de grado impar tiene al menos una raíz real. | Ejercicio 1.2.13
< Podemos suponer coeficiente principal positivo. Entonces $p(x)\to+\infty$ si $x\to+\infty$ y $p(x)\to-\infty$ si $x\to-\infty$. Hay $a<b$ con $p(a)<0<p(b)$; $p$ es continua y Bolzano termina. ∎
@cal7|Derivada, reglas y recta tangente|75|1|c-t5:3-24,c-ej:29-41
? Derivable en $x_0$ = de cerca, la función **parece una recta**: $f(x)=f(x_0)+f'(x_0)(x-x_0)+o(x-x_0)$.
- Definición (Cauchy): $f'(x_0)=\lim_{h\to0}\frac{f(x_0+h)-f(x_0)}h$. Derivable ⇒ continua; al revés no ($|x|$ en 0).
- Cadena: $(f\circ g)'=f'(g)\,g'$. Inversa: $(f^{-1})'(y_0)=\frac1{f'(x_0)}$ con $y_0=f(x_0)$.
- $(\arctan x)'=\frac1{1+x^2}$, $(\arcsin x)'=\frac1{\sqrt{1-x^2}}$, $(\sinh x)'=\cosh x$, $(\cosh x)'=\sinh x$.
- $f^g$: deriva $e^{g\log f}$.
- Tangente: $y=f(x_0)+f'(x_0)(x-x_0)$.
+ **Funciones a trozos**: primero continuidad. Si es continua, calcula las derivadas laterales **por la definición** en el punto de pegado, o usa $\lim f'$ si existe.
* Estudia en 0: $f(x)=x^2\sin\frac1x$ si $x\neq0$, $f(0)=0$.
= $\frac{f(h)-f(0)}h=h\sin\frac1h\to0$: derivable con $f'(0)=0$. Pero para $x\ne0$, $f'(x)=2x\sin\frac1x-\cos\frac1x$, sin límite en 0: $f$ es derivable y **no** es $C^1$.
! Que $\lim_{x\to0}f'(x)$ no exista **no** implica que $f'(0)$ no exista. El ejemplo de arriba es la prueba.
~ derivabilidad función a trozos definición derivadas laterales parámetros
> Halla $\alpha,\beta$ para que sea derivable en 0: $f(x)=e^{\alpha x}+\beta$ si $x\le0$, $f(x)=2+\sin3x$ si $x>0$. | Tipo ejercicio 2.1.7
< Continuidad: $1+\beta=2\Rightarrow\beta=1$. Derivadas laterales: $f'_-(0)=\alpha$, $f'_+(0)=3$. Luego $\alpha=3$, $\beta=1$.
> Estudia según $p>0$ la continuidad y derivabilidad en 0 de $f(x)=|x|^p\sin\frac1x$, $f(0)=0$. | Tipo ejercicio 1.1.10
< $|f(x)|\le|x|^p\to0$: continua para todo $p>0$. Cociente incremental: $\pm|h|^{p-1}\sin\frac1h$, con límite (0) $\iff p>1$. Derivable exactamente si $p>1$.
> Deriva $x^{\sin x}$ ($x>0$) y da la recta tangente a $y=\arctan(e^x)$ en $x=0$. | Tipo ejercicio 2.1.1
< $x^{\sin x}\left(\cos x\log x+\frac{\sin x}x\right)$.

$y(0)=\frac\pi4$, $y'=\frac{e^x}{1+e^{2x}}$, $y'(0)=\frac12$: $y=\frac\pi4+\frac x2$.
@cal8|Fermat, Rolle, Lagrange y monotonía|90|1|c-t5:25-37,c-ej:42-54
? El teorema del valor medio es el puente entre lo **local** (la derivada) y lo **global** (cómo se comporta $f$ en un intervalo).
- **Fermat**: extremo relativo en un punto **interior** donde es derivable ⇒ $f'=0$. No es suficiente ($x^3$).
- **Rolle**: continua en $[a,b]$, derivable en $(a,b)$, $f(a)=f(b)$ ⇒ $\exists c$ con $f'(c)=0$.
- **Lagrange**: mismas hipótesis sin $f(a)=f(b)$ ⇒ $f(b)-f(a)=f'(c)(b-a)$. **Cauchy**: $\frac{f(b)-f(a)}{g(b)-g(a)}=\frac{f'(c)}{g'(c)}$.
- Corolarios: $f'=0$ en un **intervalo** ⇒ constante; $f'>0$ ⇒ estrictamente creciente; $|f'|\le K$ ⇒ $|f(x)-f(y)|\le K|x-y|$.
- Contar raíces: si $f'$ tiene $k$ ceros en un intervalo, $f$ tiene como mucho $k+1$.
+ **Número exacto de soluciones**: Bolzano para «al menos», Rolle o monotonía para «como mucho».
+ **Desigualdades**: Lagrange entre 0 y $x$, o estudia el signo de $F'$ con $F=$ diferencia.
+ **Extremos absolutos en $[a,b]$**: compara $f$ en puntos críticos, puntos no derivables y extremos.
* Prueba que $\frac x{1+x}<\log(1+x)<x$ para $x>0$.
= Lagrange a $\log(1+t)$ en $[0,x]$: $\log(1+x)=\frac x{1+c}$ con $0<c<x$. Como $1<1+c<1+x$, se tiene $\frac x{1+x}<\frac x{1+c}<x$.
! $f'=0$ solo implica constante **en un intervalo**. En $(0,1)\cup(2,3)$ puede valer 1 en un trozo y 5 en el otro.
# Enunciado y prueba de Rolle y Lagrange: teoría muy probable. La función auxiliar es $g(x)=f(x)-\frac{f(b)-f(a)}{b-a}(x-a)$.
~ teorema de Rolle y valor medio número de soluciones de una ecuación
> Prueba que $x^3+3x-1=0$ tiene exactamente una solución real y que está en $(0,1)$. | Tipo ejercicio 2.2.10
< $f(0)=-1<0$, $f(1)=3>0$, continua: Bolzano da una en $(0,1)$. Si hubiera dos, Rolle daría $c$ con $f'(c)=3c^2+3=0$: imposible. ∎
> Demuestra el teorema de Lagrange a partir del de Rolle. | Teoría, 2.2.4
< $g(x)=f(x)-\frac{f(b)-f(a)}{b-a}(x-a)$ es continua en $[a,b]$, derivable en $(a,b)$ y $g(a)=f(a)=g(b)$. Por Rolle hay $c$ con $0=g'(c)=f'(c)-\frac{f(b)-f(a)}{b-a}$. ∎
> Extremos absolutos de $f(x)=x\,e^{-x}$ en $[0,3]$. | Tipo ejercicio 2.2.8
< $f'(x)=e^{-x}(1-x)$: crítico $x=1$. $f(0)=0$, $f(1)=\frac1e\approx0{,}368$, $f(3)=3e^{-3}\approx0{,}149$. Máximo $\frac1e$ en 1, mínimo 0 en 0.
@cal9|Regla de L'Hôpital|45|2|c-t5:38-44
? Sirve para $\frac00$ y $\frac\infty\infty$, y es el **último** recurso: antes, equivalentes; después, Taylor.
- Si $f,g$ son derivables cerca de $x_0$, $g'\ne0$, el cociente es $\frac00$ o $\frac\infty\infty$ y $\frac{f'}{g'}\to L$, entonces $\frac fg\to L$.
- Si $\lim\frac{f'}{g'}$ **no existe**, la regla no dice nada sobre $\lim\frac fg$.
- $0\cdot\infty$: baja uno al denominador. $\infty-\infty$: común denominador.
+ Simplifica con equivalentes antes de derivar, y otra vez entre derivada y derivada.
* $\displaystyle\lim_{x\to0^+}x^x$.
= $e^{x\log x}$ y $x\log x=\frac{\log x}{1/x}\to\frac{1/x}{-1/x^2}=-x\to0$. Límite $e^0=1$.
! $\lim_{x\to+\infty}\frac{x+\sin x}x=1$, pero L'Hôpital daría $1+\cos x$, que no tiene límite. No es que falle: es que no se puede aplicar.
~ regla de L'Hôpital indeterminaciones ejercicios
> Calcula $\lim_{x\to0}\left(\frac1x-\frac1{e^x-1}\right)$. | Tipo relación
< $\frac{e^x-1-x}{x(e^x-1)}\sim\frac{e^x-1-x}{x^2}$. L'Hôpital dos veces (o Taylor): $\frac{e^x-1}{2x}\to\frac12$.
> Calcula $\lim_{x\to+\infty}x\left(\frac\pi2-\arctan x\right)$. | Tipo relación
< $\frac{\frac\pi2-\arctan x}{1/x}\to\frac{-1/(1+x^2)}{-1/x^2}=\frac{x^2}{1+x^2}\to1$.
@cal10|Polinomio de Taylor|100|1|c-t6:3-29,c-ej:55-74
? Taylor cambia una función por el polinomio que más se le parece cerca de un punto. Sirve para **límites, aproximaciones con error controlado** y clasificar extremos.
- $T_{n,x_0}f(x)=\sum_{k=0}^n\frac{f^{(k)}(x_0)}{k!}(x-x_0)^k$ y $f(x)-T_n(x)=o((x-x_0)^n)$.
- **Resto de Lagrange**: $R_n(x)=\frac{f^{(n+1)}(c)}{(n+1)!}(x-x_0)^{n+1}$, con $c$ entre $x_0$ y $x$.
- $e^x=1+x+\frac{x^2}2+\frac{x^3}6+\dots$; $\sin x=x-\frac{x^3}6+\frac{x^5}{120}-\dots$; $\cos x=1-\frac{x^2}2+\frac{x^4}{24}-\dots$
- $\log(1+x)=x-\frac{x^2}2+\frac{x^3}3-\dots$; $\frac1{1-x}=1+x+x^2+\dots$; $(1+x)^a=1+ax+\frac{a(a-1)}2x^2+\dots$; $\arctan x=x-\frac{x^3}3+\dots$
+ **En límites**: desarrolla hasta que aparezca el primer término que **no se cancela**, en numerador y denominador, y mantén el $o(\cdot)$.
+ **Composición**: sustituye el polinomio de dentro en el de fuera y descarta lo que pase del orden.
+ **Aproximar con error $<\varepsilon$**: acota $|f^{(n+1)}(c)|$ y prueba $n=1,2,3\dots$ hasta que el resto baje de $\varepsilon$.
* $\displaystyle\lim_{x\to0}\frac{\sin x-x\cos x}{x^3}$.
= $\sin x=x-\frac{x^3}6+o(x^3)$ y $x\cos x=x-\frac{x^3}2+o(x^3)$. La resta es $\frac{x^3}3+o(x^3)$: límite $\frac13$.
! Quedarte corto: si todo se cancela, no es que el límite sea 0; es que te faltan términos.
# Los límites con parámetro («halla $a,b,c$ para que el límite sea finito», ejercicio 3.1.11) son la versión de examen.
~ polinomio de Taylor límites resto de Lagrange aproximación error
& taylor
> Halla $a,b$ para que $\lim_{x\to0}\frac{e^x-1-ax-bx^2}{x^3}$ sea finito, y calcúlalo. | Tipo ejercicio 3.1.11
< $e^x-1-ax-bx^2=(1-a)x+(\frac12-b)x^2+\frac{x^3}6+o(x^3)$. Finito $\iff a=1$, $b=\frac12$, y entonces vale $\frac16$.
> Aproxima $\log(1{,}5)$ con error menor que $0{,}01$. | Ejercicio 3.1.6
< $f(x)=\log(1+x)$, $|f^{(n+1)}(c)|=\frac{n!}{(1+c)^{n+1}}\le n!$ con $c\in(0,\frac12)$: $|R_n|\le\frac{(1/2)^{n+1}}{n+1}$. Para $n=4$: $\frac1{160}=0{,}00625<0{,}01$ ✓ (con $n=3$ sale $\frac1{64}$, no basta).

$T_4(\frac12)=\frac12-\frac18+\frac1{24}-\frac1{64}\approx0{,}4010$. El valor real es $0{,}4055$.
> Polinomio de Taylor de orden 4 en 0 de $f(x)=\cos x\cdot e^{x^2}$. | Tipo ejercicio 3.1.2
< $(1-\frac{x^2}2+\frac{x^4}{24})(1+x^2+\frac{x^4}2)=1+\frac{x^2}2+x^4\left(\frac12-\frac12+\frac1{24}\right)+\dots$: $T_4=1+\frac{x^2}2+\frac{x^4}{24}$.
@cal11|Convexidad y estudio completo de funciones|80|1|c-t6:30-51,c-ej:75-88
? Un estudio de función es un guion fijo. Si lo sigues siempre en el mismo orden, la gráfica se dibuja sola y cada paso **comprueba** el anterior.
- Si $f'(x_0)=\dots=f^{(n-1)}(x_0)=0$ y $f^{(n)}(x_0)\ne0$: con $n$ **par**, mínimo si es $>0$ y máximo si es $<0$; con $n$ **impar**, no hay extremo.
- **Convexa** en un intervalo ($f''\ge0$): la gráfica queda por encima de sus tangentes. **Cóncava**: $f''\le0$. Punto de inflexión: cambia la convexidad.
- Asíntotas: vertical ($\lim_{x\to a^\pm}f=\pm\infty$); horizontal ($\lim_{x\to\pm\infty}f=L$); oblicua $y=mx+n$ con $m=\lim\frac{f(x)}x$, $n=\lim(f(x)-mx)$.
+ 1. Dominio y simetrías. 2. Cortes y signo. 3. Límites en la frontera y asíntotas. 4. $f'$: monotonía y extremos. 5. $f''$: convexidad e inflexión. 6. Gráfica.
* Estudia $f(x)=\frac{x^2}{x-1}$.
= Dominio $\mathbb R\setminus\{1\}$. Vertical $x=1$. $f(x)=x+1+\frac1{x-1}$: oblicua $y=x+1$. $f'(x)=\frac{x(x-2)}{(x-1)^2}$: crece en $(-\infty,0)$ y $(2,\infty)$, máximo relativo $(0,0)$, mínimo relativo $(2,4)$. $f''(x)=\frac2{(x-1)^3}$: cóncava antes de 1, convexa después, sin inflexión.
! $f''(x_0)=0$ no basta para que haya inflexión ($x^4$ en 0). Tiene que **cambiar el signo**.
~ estudio completo y representación de funciones asíntotas convexidad
> Estudia $f(x)=x\,e^{-x}$: dominio, asíntotas, extremos, convexidad e inflexión. | Tipo ejercicio 3.2.2
< $\mathbb R$; horizontal $y=0$ solo en $+\infty$ ($f\to-\infty$ en $-\infty$). $f'=(1-x)e^{-x}$: máximo absoluto $(1,\frac1e)$. $f''=(x-2)e^{-x}$: cóncava en $(-\infty,2)$, convexa en $(2,\infty)$, inflexión $(2,2e^{-2})$.
> Sea $f(x)=\cos x+\frac{x^2}2$. ¿Hay extremo en 0? | Tipo cuestión
< $f'(0)=f''(0)=f'''(0)=0$ y $f^{(4)}(0)=\cos0=1>0$. Orden par y positivo: **mínimo relativo**. También se ve en Taylor: $f(x)=1+\frac{x^4}{24}+o(x^4)$.
@cal12|Simulacro de Cálculo|150|1||final
? Mismo reparto que tu examen de noviembre: una pregunta de teoría a elegir, cuatro verdadero/falso y problemas. Aquí con todo el temario.
> **Teoría (2 puntos), elige una.** (1) Enuncia y demuestra el teorema de Rolle. (2) Define sucesión de Cauchy y prueba que toda sucesión convergente es de Cauchy. | Simulacro
< (1) $f$ continua en $[a,b]$ alcanza máximo $M$ y mínimo $m$ (Weierstrass). Si ambos se alcanzan en los extremos, $M=m$ porque $f(a)=f(b)$, $f$ es constante y $f'=0$. Si no, alguno se alcanza en $c\in(a,b)$, extremo interior, y por Fermat $f'(c)=0$.

(2) Si $x_n\to x$, dado $\varepsilon$ hay $n_0$ con $|x_n-x|<\frac\varepsilon2$ para $n\ge n_0$. Si $m,n\ge n_0$: $|x_m-x_n|\le|x_m-x|+|x-x_n|<\varepsilon$.
> **Verdadero o falso (2 puntos), con prueba o contraejemplo.** (a) Si $\{x_n^2\}$ converge, $\{x_n\}$ converge. (b) Si $f$ es derivable en $x_0$ y $f'(x_0)>0$, $f$ es continua en $x_0$. (c) Si $f''(x_0)=0$, hay inflexión en $x_0$. (d) $e^x=10-x$ tiene una única solución real. | Simulacro
< (a) **F**: $x_n=(-1)^n$. (b) **V**: derivable ⇒ continua. (c) **F**: $x^4$ en 0. (d) **V**: $F(x)=e^x+x-10$ es continua, $F(0)=-9<0$, $F(3)>0$ (Bolzano) y $F'=e^x+1>0$ (única).
> **Problema 1 (1,5 puntos).** $x_1=2$, $x_{n+1}=\frac{3(1+x_n)}{3+x_n}$. Prueba que converge y calcula el límite. | Relación sucesiones, 13(b)
< Candidatos: $l(3+l)=3+3l\Rightarrow l^2=3$, $l=\sqrt3$. $x_{n+1}-\sqrt3=\frac{(3-\sqrt3)(x_n-\sqrt3)}{3+x_n}$: como $x_1>\sqrt3$, por inducción $x_n>\sqrt3$. $x_{n+1}-x_n=\frac{3-x_n^2}{3+x_n}<0$: decreciente. Converge a $\sqrt3$.
> **Problema 2 (1,5 puntos).** Calcula (a) $\lim_{x\to0}\frac{\log(1+x)-x+\frac{x^2}2}{x-\sin x}$; (b) $\lim_{x\to0}(\cos x)^{1/x^2}$. | Simulacro
< (a) Numerador $\frac{x^3}3+o(x^3)$, denominador $\frac{x^3}6+o(x^3)$: límite 2. (b) $\frac{\cos x-1}{x^2}\to-\frac12$: $e^{-1/2}$.
> **Problema 3 (1,5 puntos).** Halla $a,b$ para que $f(x)=ax+b$ si $x\le0$, $f(x)=\frac{\log(1+2x)}x$ si $x>0$ sea derivable en 0. | Simulacro
< $\frac{\log(1+2x)}x=\frac{2x-2x^2+o(x^2)}x=2-2x+o(x)$. Continuidad: $b=2$. Derivada por la derecha: $-2$. Luego $a=-2$, $b=2$.
> **Problema 4 (1,5 puntos).** Estudia y representa $f(x)=\frac{\log x}x$. ¿Cuántas soluciones tiene $\log x=kx$ según $k$? | Simulacro
< Dominio $(0,\infty)$; $x\to0^+$: $-\infty$ (vertical $x=0$); $x\to\infty$: 0 (horizontal). $f'=\frac{1-\log x}{x^2}$: máximo absoluto $(e,\frac1e)$. $f''=\frac{2\log x-3}{x^3}$: inflexión en $x=e^{3/2}$.

Soluciones de $f(x)=k$: ninguna si $k>\frac1e$; una si $k=\frac1e$ o $k\le0$; dos si $0<k<\frac1e$.
@cal13|Repaso final de Cálculo|75|1||final
? Los enunciados exactos y los guiones. Si te bloqueas en un problema, pregúntate: ¿qué teorema tiene estas hipótesis?
- **Existe solución** → Bolzano. **Es única** → monotonía o Rolle.
- **Existe un máximo** → Weierstrass (cerrado y acotado, continua).
- **Desigualdad para todo $x$** → Lagrange o signo de la derivada de la diferencia.
- **Recurrente** → candidatos, acotación, monotonía, Weierstrass, paso al límite.
- **$1^\infty$** → $e^{\lim g(f-1)}$. **Sumas arriba** → Stolz. **Todo se cancela** → Taylor.
- **No existe límite** → dos subsucesiones.
+ Escribe de memoria: caracterización del supremo, Weierstrass para sucesiones, Rolle, Lagrange.
+ Escribe los siete desarrollos de Taylor sin mirar.
> Prueba que toda sucesión creciente y acotada superiormente converge a su supremo. | Teoría
< Sea $l=\sup\{x_n\}$. Dado $\varepsilon>0$, existe $n_0$ con $x_{n_0}>l-\varepsilon$. Para $n\ge n_0$: $l-\varepsilon<x_{n_0}\le x_n\le l<l+\varepsilon$. ∎
