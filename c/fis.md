@fis1|Magnitudes, dimensiones y vectores|30|3|f11:1-19
? El análisis dimensional es tu detector de errores gratis: si los dos lados de una fórmula no tienen las mismas dimensiones, está mal seguro.
- $[F]=MLT^{-2}$, $[W]=[E]=ML^2T^{-2}$, $[P_{ot}]=ML^2T^{-3}$, $[P]=ML^{-1}T^{-2}$, $[I]=ML^2$, $[L]=ML^2T^{-1}$.
- Solo se suman magnitudes iguales; los argumentos de $\sin$, $\log$, $e$ son **adimensionales**.
- Producto escalar $\vec a\cdot\vec b=ab\cos\theta$; vectorial $|\vec a\wedge\vec b|=ab\sin\theta$, perpendicular a ambos (mano derecha).
+ Todo al SI antes de sustituir. Al acabar: unidades, orden de magnitud y un caso límite.
* ¿Qué combinación de $\ell$, $g$ y $m$ puede dar el periodo de un péndulo?
= $[\ell^ag^bm^c]=L^{a+b}T^{-2b}M^c=T$: $c=0$, $b=-\frac12$, $a=\frac12$. $T\propto\sqrt{\ell/g}$, sin la masa.
! Un ángulo en grados dentro de $\omega=\dot\theta$ o de $s=R\theta$. Siempre radianes.
~ análisis dimensional homogeneidad física problemas
> En $A(\omega)=\frac{F_0/m}{\sqrt{(\omega^2-\omega_0^2)^2+4\gamma^2\omega^2}}$, comprueba la homogeneidad. | Tipo examen
< Numerador: $LT^{-2}$. Dentro de la raíz: $T^{-4}$ en los dos sumandos ($[\gamma]=T^{-1}$). Raíz: $T^{-2}$. Cociente: $L$ ✓.
@fis2|Cinemática y componentes intrínsecas|75|1|f12:1-34,ex-fp:1-1
? La aceleración hace dos trabajos: la **tangencial** cambia cuánto corres; la **normal** cambia hacia dónde.
- $\vec v=\dot{\vec r}$, siempre tangente a la trayectoria; $\vec a=\dot{\vec v}$.
- $a_t=\frac{dv}{dt}=\frac{\vec a\cdot\vec v}v$, $\;a_n=\frac{v^2}R=\frac{|\vec a\wedge\vec v|}v$, $\;a^2=a_t^2+a_n^2$.
- Parabólico: MRU en $x$, MRUA en $y$. Circular: $v=\omega R$, $a_t=\alpha R$, $a_n=\omega^2R$.
- Vectorial: $\vec v=\vec\omega\wedge\vec r$, $\vec a=\vec\alpha\wedge\vec r+\vec\omega\wedge(\vec\omega\wedge\vec r)$.
+ Te dan $\vec v(t)$: integra con condiciones iniciales → $\vec r$; deriva → $\vec a$; despeja $t$ → trayectoria.
* $v_x=4t^3-3t$, $v_y=4t$, posición inicial $(1,2)$ m (parcial, ejercicio A2).
= $x=1+t^4-\frac32t^2$, $y=2+2t^2$. Con $t^2=\frac{y-2}2$: $x=1+\frac{(y-2)^2}4-\frac34(y-2)$. En $t=1$: $\vec v=(1,4)$, $v=\sqrt{17}=4{,}12$ m/s; $\vec a=(9,4)$; $a_t=\frac{9+16}{4{,}12}=6{,}06$; $a_n=\frac{|1\cdot4-4\cdot9|}{4{,}12}=7{,}76$ m/s²; $R=\frac{17}{7{,}76}=2{,}19$ m.
! $a_t\neq|\vec a|$. Y $\frac{d|\vec v|}{dt}$ no es $\left|\frac{d\vec v}{dt}\right|$.
# Ejercicio 2 del parcial del 18 de noviembre. Fíjate en el atajo: $a_t$ con producto escalar y $a_n$ con vectorial, sin derivar $v(t)$.
~ componentes intrínsecas de la aceleración radio de curvatura problema
> Salto de esquí: rampa de altura $h=20$ m a 60°, viento horizontal en contra de 70 N mientras baja, $m=70$ kg. En B salta hacia arriba con 2 m/s y aterriza en una rampa que baja 10°. ¿A qué distancia de B cae? ($g=10$) | Ejercicio de examen
< **Energía hasta B**: $\frac12mv^2=mgh-F\frac h{\tan60°}=14000-808$: $v_x=19{,}4$ m/s (horizontal tras el tramo llano).

**Vuelo**: $x=19{,}4\,t$, $y=2t-5t^2$. Rampa: $y=-x\tan10°$. $2-5t=-3{,}42\Rightarrow t=1{,}08$ s, $x=21{,}1$ m. Distancia sobre la rampa: $\frac{x}{\cos10°}\approx$ **21,4 m**.
@fis3|Movimiento relativo|60|1|f13:1-20,ex-fp:1-2
? ¿Quién lo mira? La velocidad depende del observador. La aceleración, solo si el observador **acelera**.
- Traslación: $\vec r=\vec r'+\overrightarrow{OO'}$, $\vec v=\vec v'+\vec v_{OO'}$, $\vec a=\vec a'+\vec a_{OO'}$.
- **Galileo**: $\vec v_{OO'}$ constante, $t=t'$ ⇒ $\vec a=\vec a'$. Válida si $v\ll c$. Todos los sistemas inerciales ven las mismas leyes.
- Con $O'$ acelerado aparece la fuerza de inercia $-m\vec a_{OO'}$.
- Rotación: $\vec a=\vec a'+2\vec\omega\wedge\vec v'+\vec\omega\wedge(\vec\omega\wedge\vec r)$ con $\vec\omega$ constante: Coriolis y centrípeta.
+ Dibuja el triángulo de velocidades: agua/tierra + barca/agua = barca/tierra.
* Autobús que arranca con $\vec a$ constante y objeto que se suelta en ese instante, visto por padre, hijo y motorista (parcial, A1).
= **Padre**: velocidad inicial 0 y solo gravedad: recta **vertical**. **Hijo**: $\vec a'=\vec g-\vec a_{au}$, constante, y velocidad inicial relativa 0: recta **inclinada hacia atrás**. **Motorista** (velocidad constante $v$): velocidad inicial relativa $-v$ horizontal y aceleración $\vec g$: **parábola** hacia atrás.
! El hijo **no** ve una parábola: con velocidad inicial nula y aceleración constante, la trayectoria es siempre recta.
# Pregunta 1 en los dos modelos del parcial: teoría de Galileo + aplicación razonada.
~ movimiento relativo transformación de Galileo barca río
& bus
> Remas a velocidad $v$ respecto del agua; la corriente va a $v/2$; anchura $D$. (a) Rumbo para llegar justo enfrente. (b) Tiempo. (c) Si quieres cruzar en el menor tiempo, ¿qué ángulo ve alguien en tierra? | Parcial, B1
< (a) Componente contra corriente $v\sin\theta=\frac v2$: **30°** aguas arriba respecto de la perpendicular. (b) $t=\frac D{v\cos30°}=\frac{2D}{\sqrt3\,v}$.

(c) Tiempo mínimo $\frac Dv$ remando perpendicular a la orilla. Desde tierra: $\tan\varphi=\frac{v/2}v$, $\varphi=26{,}6°$ respecto de la perpendicular (63,4° con la orilla).
@fis4|Leyes de Newton y sistemas no inerciales|80|1|f21:1-30,ex-f1:1-1
? Aísla cada cuerpo, dibuja **solo** las fuerzas que otros le hacen y escribe $\sum\vec F=m\vec a$ por componentes. El 80 % del problema es ese dibujo.
- 1ª: inercia; define los sistemas inerciales. 2ª: $\vec F=\frac{d\vec p}{dt}=m\vec a$. 3ª: $\vec F_{12}=-\vec F_{21}$, **en cuerpos distintos**.
- Rozamiento estático $F_r\le\mu_eN$ (se ajusta); dinámico $F_r=\mu_dN$.
- **No inercial**: se cumple $\sum\vec F+\vec F_{in}=m\vec a'$ con $\vec F_{in}=-m\vec a_{O'}$. Las de inercia no tienen reacción.
- Impulso $\vec I=\int\vec F\,dt=\Delta\vec p$. Momento angular $\vec L=\vec r\wedge\vec p$, $\vec M=\frac{d\vec L}{dt}$.
+ Ejes: uno según la aceleración. Ligaduras: cuerda inextensible → misma $a$. Comprueba con casos límite ($\theta\to0$, $m\to0$).
* Persona ($M$) sobre plataforma ($m$) que se eleva a sí misma tirando de una cuerda por una polea fija (parcial, B2).
= La cuerda tira dos veces del conjunto: $2T-(M+m)g=(M+m)a$. Sobre la persona: $T+N-Mg=Ma$. Resulta $T=\frac{(M+m)(g+a)}2$ y $$N=\frac{(M-m)(g+a)}2.$$ Es posible porque $M>m$ hace $N>0$; la fuerza externa que eleva el conjunto la hace la polea.
! $N=mg$ solo en plano horizontal, sin aceleración vertical ni otras fuerzas. Calcúlala siempre.
# «Enuncie y discuta las leyes de Newton. ¿Cómo cambian en un sistema no inercial?» ha caído en el parcial y en el ejercicio de examen de la cuña. Llévala redactada.
~ sistemas de referencia no inerciales fuerza de inercia cuña bloque
> Bloque $m$ sobre cuña $M$ de ángulo $\theta$, con rozamiento entre ambos y suelo liso. Una fuerza horizontal $F$ tira de la cuña **hacia el lado al que baja la rampa**, y el bloque no desliza. En el sistema de la cuña, dibuja las fuerzas y escribe las ecuaciones. | Ejercicio de examen (c)
< $a=\frac F{M+m}$. Sobre $m$, en el sistema de la cuña (en reposo): peso, normal $N$, rozamiento $F_r$ e inercia $ma$ **opuesta** a $\vec a$, es decir, hacia el lado alto.

Paralelo a la rampa (positivo hacia abajo): $mg\sin\theta-ma\cos\theta-F_r=0$. Perpendicular: $N-mg\cos\theta-ma\sin\theta=0$. La inercia empuja el bloque contra la rampa y le ayuda a no bajar. Condición: $|F_r|\le\mu_eN$.

Sobre la cuña: horizontal, $F$ más las reacciones de $N$ y $F_r$ más la inercia $-Ma$, suma 0; vertical, $N_{suelo}=(M+m)g$.
> Coche de 2100 kg: 0 a 100 km/h en 0,9 s. Presión aerodinámica 4,5 kPa sobre 4 m², $\mu=1{,}15$. Aceleración, distancia, fuerza total, normal, rozamiento, fuerza del motor, impulso, $E_c$ y potencia media. | Previo 18-12, problema 1
< $a=\frac{27{,}8}{0{,}9}=30{,}9$ m/s²; $d=\frac12at^2=12{,}5$ m; $F=ma=6{,}48\cdot10^4$ N. $N=mg+\Delta P\,S=20\,580+18\,000=3{,}86\cdot10^4$ N; $F_r=\mu N=4{,}44\cdot10^4$ N; motor: $F-F_r=2{,}04\cdot10^4$ N. $I=mv=5{,}83\cdot10^4$ N·s; $E_c=8{,}10\cdot10^5$ J; $\bar P=9{,}0\cdot10^5$ W.

(Solución mía: el examen no trae la oficial. Tomo la presión empujando el coche hacia el suelo.)
@fis5|Trabajo, energía y conservación|80|1|f22:1-22,ex-fp:1-2
? Si no te piden tiempos ni fuerzas intermedias, usa **energía**: solo mira el principio y el final.
- $W=\int\vec F\cdot d\vec r$; $W_T=\Delta E_c$ siempre. $P=\vec F\cdot\vec v$.
- **Conservativa**: el trabajo no depende del camino; $W=-\Delta E_p$; $\vec F=-\nabla E_p$; trabajo cero en un ciclo.
- $E_p$: $mgh$, $\frac12kx^2$, $-\frac{GMm}r$.
- $\Delta E=W_{NC}$. Si solo trabajan conservativas, $E$ se conserva.
+ Elige inicio y final, escribe todas las energías en cada uno, resta el trabajo del rozamiento.
+ Si hay un aro o una rampa curva, añade Newton en la dirección **normal**: $\sum F_n=\frac{mv^2}R$.
* $m_1=4$ kg cuelga, $m_2=6$ kg en mesa con $\mu_d=0{,}2$ empujada por un muelle ($k=180$ N/m, 30 cm). Velocidad cuando $m_1$ ha bajado 40 cm (parcial, A3).
= $\frac12kx^2+m_1gh-\mu m_2gh=\frac12(m_1+m_2)v^2$: $8{,}10+15{,}68-4{,}70=5v^2$. $v=1{,}95$ m/s. El muelle solo empuja los primeros 30 cm, y lo ha dado todo.
! En la parte alta de un rizo la velocidad mínima no es 0: es $v^2=gR$, cuando la normal se anula.
# En cada parcial hay un problema de energía. Rizo + tiro parabólico (B3) es el clásico.
~ conservación de la energía rizo velocidad mínima muelle rozamiento
> Rampa semicircular de radio $R$ sin rozamiento. (a) Velocidad mínima en A para llegar a C (arriba). (b) Sale horizontal por C. ¿A qué distancia de A cae? | Parcial, B3
< (a) En C, $N=0$: $v_C^2=gR$. Energía: $v_A^2=gR+4gR$, $v_A=\sqrt{5gR}$.

(b) Cae $2R$: $t=2\sqrt{R/g}$; $x=\sqrt{gR}\cdot2\sqrt{R/g}=$ **$2R$**.
> Anilla de masa $m$ en un semiaro de radio $R$, sin rozamiento, soltada en A (extremo izquierdo). Actúa además $\vec F$ constante a 30° sobre la horizontal. (b) Trabajo de $F$ de A a B (punto más bajo). (c) Normal en B. (d) Velocidad en C. | Ejercicio de examen
< (b) $\Delta\vec r=(R,-R)$: $W=FR(\cos30°-\sin30°)=0{,}366\,FR$.

(c) $\frac12mv_B^2=mgR+0{,}366FR$. Normal: $N+F\sin30°-mg=\frac{mv_B^2}R$: $N=3mg+0{,}232F$.

(d) $\Delta\vec r=(2R,0)$, el peso no trabaja: $v_C=\sqrt{\frac{2\sqrt3\,FR}m}$.
@fis6|Oscilaciones|80|1|f23:1-20,ex-fx:3-3
? Fuerza que devuelve al equilibrio y crece con la distancia ⇒ oscilación. Añade rozamiento y se apaga; añade un empujón periódico y puede dispararse.
- **MAS**: $\ddot x=-\omega^2x$, $x=A\sin(\omega t+\varphi)$, $\omega=\sqrt{k/m}$. $v_{max}=\omega A$, $a_{max}=\omega^2A$, $E=\frac12kA^2$.
- **Péndulo**: $\ddot\theta=-\frac g\ell\sin\theta\approx-\frac g\ell\theta$: $\omega=\sqrt{g/\ell}$, $T=2\pi\sqrt{\ell/g}$.
- **Amortiguado**: $m\ddot x+b\dot x+kx=0$, $\gamma=\frac b{2m}$: $x=A_0e^{-\gamma t}\sin(\omega t+\varphi)$, $\omega=\sqrt{\omega_0^2-\gamma^2}$. $E\propto e^{-2\gamma t}$. Crítico: $b=2\sqrt{km}$.
- **Forzado**: oscila con la frecuencia de la **fuerza**; $A(\omega)=\frac{F_0/m}{\sqrt{(\omega^2-\omega_0^2)^2+4\gamma^2\omega^2}}$. Resonancia cerca de $\omega_0$.
+ Para probar que algo es un MAS: escribe Newton (o la energía y derívala) y llega a $\ddot q=-(\text{cte}>0)\,q$. La constante es $\omega^2$.
* Demuestra que el péndulo simple con pequeñas oscilaciones es un MAS (previo, teoría 1a).
= Dirección tangencial: $-mg\sin\theta=m\ell\ddot\theta$. Para ángulos pequeños $\sin\theta\approx\theta$ (error $\theta^3/6$): $\ddot\theta=-\frac g\ell\theta$, ecuación del MAS con $\omega=\sqrt{g/\ell}$. No depende de $m$ ni de la amplitud.
! En el amortiguado, $\omega<\omega_0$. Y el máximo exacto de la **amplitud** está en $\sqrt{\omega_0^2-2\gamma^2}$, algo por debajo de $\omega_0$; el de la velocidad, justo en $\omega_0$.
# Teoría 1 del previo: demostrar el péndulo y **discutir la tabla** de frecuencias y amplitudes. Escribe una frase por celda: qué fija la frecuencia y qué le pasa a la amplitud.
~ oscilador amortiguado y forzado resonancia explicación
& osc
> Discute la tabla del previo: MAS, amortiguado y forzado (frecuencia y amplitud). | Previo 18-12, teoría 1(b)
< **MAS**: la frecuencia solo depende del sistema ($k,m$); la amplitud es constante y la fijan las condiciones iniciales; la energía se conserva.

**Amortiguado**: la frecuencia baja a $\sqrt{\omega_0^2-\gamma^2}$ y la amplitud decae exponencialmente; el rozamiento disipa energía. Si $\gamma\ge\omega_0$ ya no oscila.

**Forzado**: tras el transitorio, la frecuencia es la **externa**; la amplitud es constante y depende de $\omega$: es máxima cerca de $\omega_0$ y mayor cuanto menor es $\gamma$. Con $\gamma\to0$ diverge: resonancia. La fuerza repone la energía que disipa el rozamiento.
> Un amortiguado pierde la mitad de su amplitud en 10 s. ¿Cuánto vale $\gamma$? ¿Qué fracción de energía queda? | Tipo examen
< $e^{-10\gamma}=\frac12$: $\gamma=0{,}0693$ s⁻¹. $E\propto A^2$: queda $\frac14$.
@fis7|Sistemas de partículas y colisiones|80|1|f31:1-27,ex-f2:1-1
? Las fuerzas **internas** no mueven el centro de masas. Si la externa total es cero, el CM sigue como estaba, haga lo que haga el sistema por dentro.
- $\vec r_{CM}=\frac{\sum m_i\vec r_i}{m_T}$, $\vec p_T=m_T\vec v_{CM}$, $\vec F^{ext}=m_T\vec a_{CM}$.
- $\vec L_O=\vec r_{CM}\wedge\vec p_T+\vec L'$, $\vec M^{ext}=\frac{d\vec L}{dt}$. $E_c=\frac12m_Tv_{CM}^2+E_c'$ (König).
- **Energía interna** $U=E_c'+E_p^{int}$; **propia** = $U+\frac12m_Tv_{CM}^2$; **mecánica total** = propia $+E_p^{ext}$.
- **Colisiones**: $\vec p$ se conserva siempre (fuerzas externas despreciables). Elástica: también $E_c$. Perfectamente inelástica: quedan juntos.
+ ¿Fuerza externa nula en una dirección? Conserva $p$ **en esa dirección**. ¿Momento externo nulo respecto de $O$? Conserva $L_O$.
* Ratón ($M$) en el extremo lejano de una tabla de 3 m y masa $2M$, a 1 m de la orilla. Camina al otro extremo (problema de examen).
= Externas: pesos y empuje (se anulan). Internas: ratón–tabla. Desde la orilla: $x_{CM}=\frac{M\cdot4+2M\cdot2{,}5}{3M}=3$ m, y **no cambia**. Al final, con el centro de la tabla en $x$: $\frac{(x-1{,}5)+2x}3=3\Rightarrow x=3{,}5$: el ratón y el borde de la tabla quedan a **2 m** de la orilla. Velocidades: $v_r-v_t=3$ y $v_r+2v_t=0$: ratón 2 m/s hacia la orilla, tabla 1 m/s alejándose.
! En un choque inelástico se pierde $E_c$, pero $\vec p$ se conserva igual. No uses energía donde no toca.
# La teoría 2 del previo: qué se conserva en un sistema aislado / con fuerzas conservativas / con resultante nula. La tienes abajo resuelta.
~ centro de masas conservación momento lineal tabla barca
> Sistemas: (a) aislado; (b) sometido a fuerzas conservativas; (c) sometido a fuerzas de resultante nula. ¿Se conservan $\vec p$, $\vec L$, energía mecánica, propia e interna? | Previo 18-12, teoría 2
< **(a) Aislado**: $\vec F^{ext}=0$ y $\vec M^{ext}=0$: se conservan $\vec p$ y $\vec L$. Si las fuerzas internas son conservativas, también la mecánica, la propia (no hay $E_p^{ext}$) y la interna (porque $v_{CM}$ es constante). Si hay rozamientos internos, la energía mecánica disminuye.

**(b) Conservativas**: se conserva la energía mecánica **total**. $\vec p$ y $\vec L$, no en general (péndulo, caída). La propia solo si las externas no trabajan.

**(c) Resultante nula**: se conserva $\vec p$ y $v_{CM}$ es constante. $\vec L$ no necesariamente: un **par de fuerzas** tiene resultante 0 y momento distinto de 0. Las energías dependen de si las fuerzas trabajan.

(Razonamiento mío con las definiciones de tu tema 3.1; el previo no trae solución oficial.)
> Bala de 10 g a 400 m/s se incrusta en un bloque de 1,99 kg colgado de un hilo. ¿Hasta qué altura sube? ($g=9{,}8$) | Clásico
< **Choque** ($p$): $V=\frac{0{,}01\cdot400}{2}=2$ m/s. **Subida** ($E$): $h=\frac{V^2}{2g}=0{,}20$ m. Dos fases, dos leyes: no se puede conservar la energía de principio a fin (de 800 J quedan 4).
@fis8|Sólido rígido I: momento de inercia y $M=I\alpha$|90|1|f32:1-14,ex-sr:1-1
? Cambia masa por momento de inercia, fuerza por momento y velocidad por velocidad angular: el sólido rígido es el mismo libro en otro idioma.
- $I=\sum m_iR_i^2=\int r^2dm$ (**respecto de un eje**). Anillo $MR^2$, disco $\frac12MR^2$, barra por el centro $\frac1{12}ML^2$, por el extremo $\frac13ML^2$, esfera $\frac25MR^2$.
- **Steiner**: $I=I_{CM}+MD^2$ (ejes paralelos, uno por el CM).
- $\vec L=I\vec\omega$, $\sum M^{ext}=I\alpha$, $E_c=\frac12I\omega^2$, $W=\int M\,d\theta$.
- Polea con masa: las tensiones a cada lado son **distintas**.
+ Newton para lo que se traslada, momentos para lo que gira, ligadura $a=\alpha R$. Tantas ecuaciones como incógnitas.
* Dos discos solidarios ($R_1=1{,}2$, $R_2=0{,}4$ m, $I=40$ kg·m²) con $m_1$ y $m_2$ colgando (problema extra).
= (a) $m_1g-T_1=m_1\alpha R_1$; $T_2-m_2g=m_2\alpha R_2$; $T_1R_1-T_2R_2=I\alpha$. (b) $\alpha=0$: $m_1R_1=m_2R_2\Rightarrow m_2=3m_1=7{,}2$ kg. (c) Con $m_3=1{,}2$ kg sobre $m_1$ y $H_1=0{,}5$ m: $H_2=H_1\frac{R_2}{R_1}=0{,}167$ m. Energía: $(m_1+m_3)gH_1-m_2gH_2=\frac12\left[(m_1+m_3)R_1^2+m_2R_2^2+I\right]\omega^2$: $5{,}88=\frac12(46{,}3)\,\omega^2$, **$\omega=0{,}50$ rad/s**.
! Steiner solo salta **desde el CM**. Entre dos ejes cualesquiera, pasa primero por el CM.
# Problema 2 del previo (la campana de Utrera): Steiner + dinámica de rotación + energía. Es *el* problema de este tema.
~ momento de inercia Steiner polea con masa dinámica de rotación
> Campana: barra homogénea ($M$, $L$) que gira alrededor de un eje a $\frac L3$ de un extremo. Calcula su momento de inercia. | Previo 18-12, problema 2(a)
< El eje está a $\frac L2-\frac L3=\frac L6$ del CM. $I=\frac1{12}ML^2+M\frac{L^2}{36}=\frac{ML^2}9$.
> En esa campana, un campanero de masa $m$ cuelga de una cuerda que se enrolla en el eje (radio $r$) y sube. $\theta$ es el ángulo de la barra con la horizontal, con la parte larga ($\frac{2L}3$) hacia abajo. Halla su aceleración. | Previo 18-12, problema 2(b)
< Tomo positivo el giro que hace **subir** al campanero. El peso de la barra (en el CM, a $\frac L6$) y la tensión se oponen: $$-Mg\tfrac L6\cos\theta-Tr=\tfrac{ML^2}9\alpha,\qquad T-mg=ma,\qquad a=\alpha r.$$ $$a=-\,g\,r\,\frac{\frac{ML}6\cos\theta+mr}{\frac{ML^2}9+mr^2}$$ Negativa: sube **frenando**, gracias a la velocidad que ya llevaba la campana. (Resolución mía a partir de la figura; confírmala con tu profesor si el criterio de signos no te cuadra.)
@fis9|Sólido rígido II: rodadura y conservación de L|65|1|f32:20-26,ex-fx:1-1
? Rodar sin deslizar: el punto de contacto está **quieto** en cada instante. Por eso el rozamiento estático no trabaja y la energía se conserva.
- $E_c=\frac12Mv_{CM}^2+\frac12I_{CM}\omega^2$. Rodadura: $v_{CM}=\omega R$, $a_{CM}=\alpha R$.
- Cayendo por un plano: $v^2=\frac{2gh}{1+\frac{I}{MR^2}}$. Gana quien tenga menor $\frac I{MR^2}$: esfera > disco > anillo. No depende de $M$ ni de $R$.
- Sin momento externo, $I\omega=$ cte (patinadora, púlsar). $E_c=\frac{L^2}{2I}$ **no** se conserva: sube al encoger.
- Peonza: $\vec M\perp\vec L$ ⇒ cambia la dirección de $\vec L$, no su módulo: precesión.
+ Choques contra un sólido con eje fijo: conserva $L$ **respecto del eje**, no $p$ (el eje hace fuerza).
* Disco que rueda sin deslizar por un plano de ángulo $\theta$: aceleración y rozamiento.
= $Mg\sin\theta-F_r=Ma$; $F_rR=\frac12MR^2\alpha$; $a=\alpha R$. $F_r=\frac12Ma$, $a=\frac23g\sin\theta$, $F_r=\frac13Mg\sin\theta$. Para que ruede: $\mu_e\ge\frac13\tan\theta$.
! En rodadura el rozamiento no vale $\mu N$: es estático y sale de las ecuaciones.
~ rodadura sin deslizar plano inclinado conservación momento angular
> Una patinadora gira a 2 rev/s con $I=6$ kg·m² y encoge los brazos hasta $I=2$. Nueva velocidad y variación de $E_c$. ¿De dónde sale? | Tipo examen
< $\omega'=3\omega=6$ rev/s. $E_c'=\frac{L^2}{2I'}=3E_c$: de $\frac12\cdot6\cdot(4\pi)^2=474$ J a 1421 J. Los 947 J los pone el trabajo de sus músculos.
> Campana de Utrera (c): inicialmente gira con $\omega_0$ en el ángulo $\theta_0$ y el campanero cuelga a una distancia $H$ bajo el eje. Al final él está en el extremo P del yugo ($\frac L3$ del eje) y todo se detiene. Halla el ángulo final. | Previo 18-12, problema 2(c)
< Conservación de la energía, alturas medidas desde el eje. CM de la barra a $-\frac L6\sin\theta$; P a $+\frac L3\sin\theta$. $$\tfrac12\left(\tfrac{ML^2}9+mr^2\right)\omega_0^2-\tfrac{MgL}6\sin\theta_0-mgH=\left(\tfrac{m}3-\tfrac M6\right)gL\sin\theta_f$$ $$\sin\theta_f=\frac{\frac12\left(\frac{ML^2}9+mr^2\right)\omega_0^2-\frac{MgL}6\sin\theta_0-mgH}{\left(2m-M\right)\frac{gL}6}$$ (Resolución mía; supone que no se pierde energía cuando él sube al yugo.)
@fis10|Fluidos|65|1|f33:1-17,ex-fx:2-2
? En reposo, la presión solo depende de la **profundidad**. En movimiento, donde el fluido corre más, la presión es menor. Bernoulli es energía por unidad de volumen.
- $P=P_0+\rho gh$. Pascal: la presión se transmite íntegra, $\frac{F_1}{S_1}=\frac{F_2}{S_2}$.
- Arquímedes: $E=\rho_Lg\,V_{sum}$. Flota si $\rho<\rho_L$; fracción sumergida $\frac\rho{\rho_L}$.
- **Continuidad**: $S_1v_1=S_2v_2$. **Bernoulli**: $P+\frac12\rho v^2+\rho gh=$ cte (ideal, estacionario, a lo largo de una línea de corriente).
- **Torricelli**: $v=\sqrt{2g\,\Delta h}$.
+ Elige dos puntos donde conozcas casi todo: una superficie libre ($P_0$, $v\approx0$) y una salida al aire ($P_0$).
* Depósito A con nivel a 12 m; el agua pasa por B (radio 10 cm) y sale por C (radio 4 cm) a 1,2 m. $P_0=101$ kPa (previo, problema 3).
= (a) $v_C=\sqrt{2g(12-1{,}2)}=14{,}5$ m/s. (b) $v_B=v_C\left(\frac4{10}\right)^2=2{,}33$ m/s; entre P y C a la misma altura: $P_P=P_0+\frac12\rho(v_C^2-v_B^2)=$ **204 kPa**. (c) $h=\frac{P_P-P_0}{\rho g}=$ **10,5 m** sobre P. (Con $g=9{,}8$; solución mía.)
! En la salida al aire la presión es la atmosférica, no 0. Y los radios van **al cuadrado** en la continuidad.
# Problema 3 del previo. Continuidad + Bernoulli + un tubo manométrico: tres líneas si eliges bien los puntos.
~ ecuación de Bernoulli continuidad Torricelli tubo de Venturi manómetro
> Un bloque de madera ($\rho=600$) de 2 dm³ se sujeta con un hilo al fondo de un depósito de agua. Tensión del hilo y fracción sumergida si se corta. | Tipo examen
< $T=E-P=(1000-600)\cdot0{,}002\cdot9{,}8=7{,}84$ N. Al cortarlo flota con el 60 % sumergido.
@fis11|Gas ideal y teoría cinética|50|2|f41:1-17
? La temperatura es **energía cinética media** de las moléculas. Todo lo demás del tema sale de esa frase.
- $PV=nRT=NkT$. $R=8{,}314$ J/(mol·K). $T$ siempre en **kelvin**.
- Teoría cinética: $PV=\frac23N\left\langle\frac12mv^2\right\rangle$ ⇒ $\left\langle\frac12mv^2\right\rangle=\frac32kT$, $v_{cm}=\sqrt{\frac{3RT}M}$.
- Gas ideal monoatómico: $U=\frac32nRT$, función de estado que **solo depende de $T$**.
- Principio cero: si A y B, y B y C están en equilibrio térmico, A y C también.
+ Demostración de la presión: choque ($\Delta p=2mv_x$) → tiempo entre choques ($\frac{2d}{v_x}$) → fuerza → suma → equipartición $\langle v_x^2\rangle=\frac13\langle v^2\rangle$ → dividir por $d^2$.
* Velocidad cuadrática media del N₂ a 27 °C ($M=0{,}028$ kg/mol).
= $\sqrt{\frac{3\cdot8{,}314\cdot300}{0{,}028}}=517$ m/s.
! $M$ en **kg/mol**. Con gramos sale 16 m/s y es un error muy típico.
~ teoría cinética de los gases deducción presión temperatura
> Un recipiente rígido a 300 K y 2 atm se calienta hasta 450 K. ¿Presión final? ¿Por cuánto se multiplica $v_{cm}$? | Tipo examen
< $V$ constante: $P=3$ atm. $v\propto\sqrt T$: $\sqrt{1{,}5}=1{,}22$.
@fis12|Principios de la termodinámica y entropía|90|1|f42:1-33,ex-fx:3-3
? El primer principio dice que **no puedes ganar** energía; el segundo, que **no puedes empatar**: parte del calor siempre se pierde. La entropía mide cuánto.
- Convenio de tus apuntes: $W$ **hecho por** el gas. $\Delta U=Q-W$. $\Delta U=nc_V\Delta T$ en **cualquier** proceso de un gas ideal. $c_P-c_V=R$, $\gamma=\frac{c_P}{c_V}$.
- Isócoro: $W=0$. Isóbaro: $W=P\Delta V$, $Q=nc_P\Delta T$. Isotermo: $\Delta U=0$, $Q=W=nRT\ln\frac{V_f}{V_i}$. Adiabático: $Q=0$, $PV^\gamma$ y $TV^{\gamma-1}$ constantes.
- **Kelvin-Planck**: no hay máquina cíclica que convierta todo el calor de un foco en trabajo. **Clausius**: el calor no pasa solo del frío al caliente.
- $\eta=\frac W{Q_c}=1-\frac{|Q_f|}{Q_c}\le1-\frac{T_f}{T_c}$ (Carnot).
- **Entropía**: $dS=\frac{\delta Q_{rev}}T$. Gas ideal: $\Delta S=nc_V\ln\frac{T_f}{T_i}+nR\ln\frac{V_f}{V_i}$. $\Delta S_{univ}\ge0$, con igualdad si es reversible.
+ Tabla por tramos con columnas $Q$, $W$, $\Delta U$, $\Delta S$. En un ciclo, $\Delta U=0$ y $\Delta S=0$: así te corriges.
* Deduce la entropía del gas ideal y compara pendientes de isoterma y adiabática en $PV$ (previo, teoría 3b).
= (i) $dS=\frac{dU+P\,dV}T=nc_V\frac{dT}T+nR\frac{dV}V$ (usando $\frac PT=\frac{nR}V$); se integra. (ii) Isoterma, $PV=$ cte: $\frac{dP}{dV}=-\frac PV$. Adiabática, $PV^\gamma=$ cte: $\frac{dP}{dV}=-\gamma\frac PV$. Como $\gamma>1$, **la adiabática es más inclinada**.
! En una expansión libre (contra el vacío, aislada), $Q=W=\Delta U=0$ pero $\Delta S=nR\ln\frac{V_f}{V_i}>0$. Adiabático **no** implica $\Delta S=0$: solo si es reversible.
# Teoría 3 del previo, completa. Enunciados del primer y segundo principio + las dos deducciones de arriba: redáctalas una vez y apréndelas.
~ segundo principio termodinámica entropía ciclo de Carnot explicación
& pv
> Un mol de gas ideal monoatómico: A→B isóbaro de $V$ a $2V$; B→C isócoro hasta la presión $\frac{P}2$; C→A isotermo. $T_A=300$ K. Calcula $Q$, $W$ de cada tramo y el rendimiento. | Tipo examen
< $T_B=600$, $T_C=300$ K ✓ (mismo $PV$ que A). $RT_A=2494$ J.

A→B: $W=RT_A=2494$; $Q=\frac52R\cdot300=6236$. B→C: $W=0$; $Q=\frac32R(-300)=-3741$. C→A: $W=Q=RT_A\ln\frac12=-1729$.

$W_{neto}=765$ J; $\eta=\frac{765}{6236}=12{,}3\,\%$. Carnot entre 600 y 300 K daría 50 %.
> Mezclas 1 kg de agua a 80 °C con 1 kg a 20 °C, aislados. $\Delta S$ del universo ($c=4180$ J/(kg·K)). | Tipo examen
< $T_f=50$ °C $=323$ K. $\Delta S=4180\left(\ln\frac{323}{353}+\ln\frac{323}{293}\right)=4180(-0{,}0888+0{,}0975)\approx+36$ J/K. Positiva: irreversible.
@fis13|Simulacro de Física|180|1||final
? Tres problemas y tres cuestiones de teoría, como el previo del 18 de diciembre. Tres horas. Datos nuevos para que no lo hagas de memoria.
> **Problema 1.** Un bloque de 2 kg se suelta desde $h=1{,}5$ m por una rampa lisa, recorre 1 m con $\mu=0{,}25$ y comprime un muelle de $k=400$ N/m en una zona lisa. (a) Compresión máxima. (b) ¿Hasta qué altura vuelve a subir? (c) ¿Dónde se para finalmente? | Simulacro
< (a) $mgh-\mu mgd=29{,}4-4{,}9=24{,}5=\frac12kx^2$: $x=0{,}35$ m. (b) Otra pasada: $24{,}5-4{,}9=19{,}6=mgh'$: $h'=1{,}0$ m. (c) Total de rozamiento: $\frac{29{,}4}{4{,}9}=6$ m: 6 pasadas exactas. En la sexta va del muelle a la rampa: se para en el **borde de la zona rugosa junto a la rampa**.
> **Problema 2.** Barra homogénea de 3 kg y 2 m que gira libre alrededor de un eje en su extremo superior. Una bala de 20 g a 300 m/s se incrusta en el extremo inferior. (a) $\omega$ justo después. (b) Ángulo máximo. | Simulacro
< (a) $L$ respecto del eje: $mvL=12=\left(\frac13ML^2+mL^2\right)\omega=(4+0{,}08)\omega$: $\omega=2{,}94$ rad/s. (b) $\frac12I\omega^2=17{,}6=\left(Mg\frac L2+mgL\right)(1-\cos\theta)=29{,}8(1-\cos\theta)$: $\cos\theta=0{,}408$, $\theta\approx66°$.
> **Problema 3.** Por una tubería horizontal circula agua. En la parte ancha ($S_1=20$ cm²) la velocidad es 1 m/s y en la estrecha $S_2=5$ cm². (a) $v_2$ y caudal. (b) Diferencia de presión. (c) Desnivel entre dos tubos verticales abiertos en cada zona. | Simulacro
< (a) $v_2=4$ m/s, $Q=2\cdot10^{-3}$ m³/s. (b) $\Delta P=\frac12\cdot1000(16-1)=7500$ Pa. (c) $\Delta h=\frac{7500}{9800}=0{,}77$ m.
> **Teoría 1.** Define sistema de referencia no inercial. Deduce la aceleración relativa y aplica: ¿qué ángulo forma con la vertical un péndulo colgado del techo de un vagón con aceleración $a$? | Simulacro
< Es el que acelera respecto de uno inercial: hay que añadir $-m\vec a_{O'}$. $\vec a'=\vec a-\vec a_{O'}$ (derivando dos veces $\vec r=\vec r'+\overrightarrow{OO'}$). Equilibrio en el vagón: $T\sin\theta=ma$, $T\cos\theta=mg$: $\tan\theta=\frac ag$, hacia atrás.
> **Teoría 2.** Demuestra que si la fuerza externa total es nula se conserva $\vec p$, y explica por qué la energía cinética puede cambiar. | Simulacro
< $\frac{d\vec p_T}{dt}=\sum\vec F_i^{ext}+\sum_{i\ne j}\vec F_{ij}$; por la tercera ley las internas se cancelan por parejas: $\frac{d\vec p_T}{dt}=0$. Pero el **trabajo** de las internas no se cancela, porque los desplazamientos son distintos: explosión (sube $E_c$), choque inelástico (baja).
> **Teoría 3.** Enuncia el segundo principio (Kelvin-Planck y Clausius) y calcula $\Delta S$ del gas, del entorno y del universo en una expansión isoterma de $V$ a $2V$: (a) reversible; (b) libre. | Simulacro
< Gas en ambos casos: $nR\ln2$ (función de estado). (a) Entorno: $-\frac QT=-nR\ln2$; universo 0. (b) Entorno: 0, no intercambia calor; universo $nR\ln2>0$: irreversible.
@fis14|Repaso final de Física|75|1||final
? Teoría redactada y decisión rápida de qué ley usar. Haz los problemas marcados como flojos y nada nuevo.
- ¿Tiempos o fuerzas? → Newton. ¿Solo principio y final? → **energía**. ¿Choque o explosión? → **momento**. ¿Gira con eje fijo y sin momento externo? → **$L$**.
- $a_t=\frac{\vec a\cdot\vec v}v$, $a_n=\frac{v^2}R$ · $\vec F_{in}=-m\vec a_{O'}$ · $I=I_{CM}+MD^2$ · $v=\omega R$.
- $\omega_0=\sqrt{k/m}$, $\sqrt{g/\ell}$ · $\gamma=\frac b{2m}$ · $P+\frac12\rho v^2+\rho gh$.
- $\Delta U=Q-W$ · $\Delta S=nc_V\ln\frac{T_f}{T_i}+nR\ln\frac{V_f}{V_i}$ · $\eta_C=1-\frac{T_f}{T_c}$.
+ Escribe sin mirar: Galileo, leyes de Newton + no inercial, péndulo = MAS, tabla de osciladores, conservación en sistemas, primer y segundo principio, entropía del gas ideal.
> En una frase cada una: ¿por qué el rozamiento no trabaja en la rodadura? ¿Por qué se frena un oscilador amortiguado? ¿Por qué una patinadora gana energía al encogerse? | Teoría
< El punto de contacto tiene velocidad cero, así que $P=\vec F\cdot\vec v=0$. La fuerza viscosa se opone siempre a $\vec v$ y hace trabajo negativo. Al encogerse hace trabajo contra la fuerza centrífuga con los músculos; $L$ se conserva pero $E_c=\frac{L^2}{2I}$ crece.
