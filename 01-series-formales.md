---
titulo: "El anillo de las series formales de potencias"
curso: "Combinatoria algebraica"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El anillo de las series formales de potencias

*En Matemáticas discretas una función generadora era una herramienta: se escribía, se dividía, se leía un coeficiente y se olvidaba. Aquí es el objeto de estudio. Las series formales forman un anillo en el que se suma, se multiplica, se divide, se compone, se deriva y se toman exponenciales y logaritmos sin preguntar nunca si algo converge, porque cada coeficiente se calcula con finitas operaciones. Con ese anillo se demuestra la fórmula de inversión de Lagrange, que despeja una serie de una ecuación como T = x·eᵀ sin resolverla, y con ella sale la fórmula de Cayley: hay nⁿ⁻² árboles con n vértices numerados.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Del truco para recurrencias al anillo que hay detrás

En [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html) la sucesión de Fibonacci se resolvía así: se colgaban sus términos de las potencias de $x$, la recurrencia se volvía la ecuación $F(x)=1+xF(x)+x^2F(x)$, se despejaba $F(x)=1/(1-x-x^2)$ y las fracciones parciales daban la fórmula de Binet. La serie era un andamio: servía para llegar a la fórmula y después se quitaba.

Este capítulo mira el andamio. Hay preguntas que allá se dejaron pasar. ¿Por qué se puede dividir entre $1-x-x^2$ y no entre $x$? ¿Qué significa una suma infinita de series, como $\sum_k(x+x^2)^k$? ¿Tiene sentido $e^{T(x)}$ si $T$ es una serie y no un número? ¿Se puede despejar $T$ de $T=x\,e^{T}$, donde la incógnita está a los dos lados? Las respuestas forman un pequeño cálculo, sin límites ni epsilones, que es el lenguaje de todo el curso.

> **Imagínalo así.** Una serie formal es una hoja de cálculo con infinitas columnas, una por cada potencia de $x$. Cada operación (sumar, multiplicar, dividir, componer) llena la columna $n$ con una fórmula que solo mira un número finito de columnas, y casi siempre solo las de la izquierda. La hoja nunca se termina de llenar, pero cada celda tiene un valor exacto que se calcula en un tiempo finito. No hace falta preguntar si la hoja «converge».

En todo el curso, $K$ es un cuerpo de característica $0$: piensa en $\mathbb Q$, $\mathbb R$ o $\mathbb C$. La característica $0$ hace falta para dividir entre $n!$, como en $e^x=\sum x^n/n!$. Los anillos de polinomios $K[x]$ están en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html); aquí se les quita la condición de tener grado finito.

*Diagrama: **La misma serie, dos usos.** A la izquierda, el uso de Matemáticas discretas: de la recurrencia a la fracción y de la fracción a la fórmula cerrada. A la derecha, lo que estudia este capítulo: el anillo $K[[x]]$, su topología, la composición, la derivada con la exponencial y el logaritmo, y la inversión de Lagrange, que termina contando árboles.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-1))

## $K[[x]]$: suma, producto y cuándo una serie es invertible

**Definición 1.1** (series formales de potencias). Una **serie formal de potencias** (*formal power series*) con coeficientes en $K$ es una sucesión $(a_n)_{n\ge0}$ de elementos de $K$, escrita $F(x)=\sum_{n\ge0}a_nx^n$. El coeficiente $a_n$ se escribe $[x^n]F$ y el término constante, $F(0)=a_0$. Dos series son iguales si tienen los mismos coeficientes. Se suman término a término y se multiplican con el **producto de Cauchy** (*Cauchy product*):

$$
\Big(\sum_n a_nx^n\Big)\Big(\sum_n b_nx^n\Big)=\sum_n\Big(\sum_{k=0}^n a_kb_{n-k}\Big)x^n.\tag{1.1}
$$

El conjunto de las series formales es $K[[x]]$.

La $x$ no es un número: es un marcador de posición. Por eso $\sum_n n!\,x^n$ es una serie perfectamente buena, aunque como función de una variable real solo converge en $x=0$. Y por eso $\sum_{n\ge0}x^{-n}$ **no** es una serie formal de potencias: tiene infinitos exponentes negativos, y su producto consigo misma pediría sumar infinitos términos para el coeficiente de $x^0$.

Para medir qué tan «pequeña» es una serie se usa su primer coeficiente no nulo.

**Definición 1.2** (orden de una serie). El **orden** (*order*) de una serie $F\ne0$ es $\operatorname{ord}F=\min\{n: [x^n]F\ne0\}$, y $\operatorname{ord}0=\infty$. Por ejemplo, $\operatorname{ord}(x^3-x^5)=3$ y $\operatorname{ord}(2+x)=0$.

**Proposición 1.3** (K[[x]] es un dominio). Con la suma y el producto de Cauchy, $K[[x]]$ es un anillo conmutativo con unidad $1$ que contiene a $K[x]$. Además, para $F,G\in K[[x]]$,

$$
\operatorname{ord}(FG)=\operatorname{ord}F+\operatorname{ord}G,\qquad \operatorname{ord}(F+G)\ge\min(\operatorname{ord}F,\operatorname{ord}G),
$$

y en particular $FG=0$ implica $F=0$ o $G=0$: $K[[x]]$ es un **dominio de integridad** (*integral domain*).

La idea: cada coeficiente de un producto es una suma finita, así que las leyes de los polinomios se comprueban coeficiente a coeficiente; y en el producto, el término de menor grado es el producto de los términos de menor grado.

**Demostración · [Proposición 1.3](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-dominio).** La asociatividad del producto sale de que $[x^n]\big((FG)H\big)$ y $[x^n]\big(F(GH)\big)$ son ambos $\sum_{i+j+k=n}a_ib_jc_k$, una suma finita sobre las ternas de naturales que suman $n$. La conmutatividad y la distributiva se ven igual, y la unidad es la serie $1+0x+0x^2+\cdots$. Los polinomios son las series con finitos coeficientes no nulos, y en ellas las operaciones coinciden con las de $K[x]$. Para el orden, sean $m=\operatorname{ord}F$ y $k=\operatorname{ord}G$, finitos. Si $i+j=n<m+k$, entonces $i<m$ o $j<k$, y $a_ib_j=0$: los coeficientes de $FG$ por debajo de $x^{m+k}$ son nulos. El de $x^{m+k}$ es $a_mb_k$, porque cualquier otro par tiene $i<m$ o $j<k$, y $a_mb_k\ne0$ porque $K$ es un cuerpo. La desigualdad de la suma es inmediata.

∎

La pregunta interesante es cuándo se puede dividir. En Matemáticas discretas se probó que una serie tiene inversa si y solo si su término constante no es nulo; aquí se recuerda la demostración, porque el mismo esquema, un sistema triangular, reaparece en todo el capítulo.

**Proposición 1.4** (las series invertibles). $F=\sum a_nx^n$ tiene inversa multiplicativa en $K[[x]]$ si y solo si $a_0\ne0$. La inversa $B=\sum b_nx^n$ se calcula con

$$
b_0=\frac1{a_0},\qquad b_n=-\frac1{a_0}\sum_{k=1}^n a_kb_{n-k}\quad(n\ge1).\tag{1.2}
$$

Si los $a_n$ son enteros, la inversa tiene coeficientes enteros si y solo si $a_0=\pm1$.

**Demostración · [Proposición 1.4](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-invertible).** Si $FB=1$, el término constante da $a_0b_0=1$, así que $a_0\ne0$. Si $a_0\ne0$, la condición $FB=1$ es el sistema $a_0b_0=1$ y $\sum_{k=0}^na_kb_{n-k}=0$ para $n\ge1$. La ecuación $n$ contiene a $b_n$ solo en el término $a_0b_n$, así que se despeja como en [(1.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#eq:c01-inversa) a partir de $b_0,\dots,b_{n-1}$; por inducción quedan determinados todos. Para la parte entera: si $a_0=\pm1$, la fórmula solo multiplica, suma y divide entre $\pm1$; si la inversa es entera, $a_0b_0=1$ en $\mathbb Z$ obliga a $a_0=\pm1$.

∎

**Ejemplo 1.5** (Fibonacci en el sistema triangular). Para $F=1-x-x^2$ la fórmula [(1.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#eq:c01-inversa) da $b_0=1$ y $b_n=b_{n-1}+b_{n-2}$: la inversa es $1+x+2x^2+3x^3+5x^4+8x^5+\cdots$, los números de Fibonacci. Para $F=2-x$ da $b_n=1/2^{n+1}$, una inversa con coeficientes racionales que no son enteros: $2-x$ es invertible en $\mathbb Q[[x]]$ pero no en $\mathbb Z[[x]]$. Y $x+x^2$ no tiene inversa: $0\cdot b_0=1$ no tiene solución.

*Diagrama: **La inversa de $1-x-x^2$, ecuación por ecuación.** Cada fila es la ecuación $[x^n](FB)=0$; la única incógnita nueva es $b_n$, que se despeja con los valores de las filas de arriba. Así salen $1,1,2,3,5,8$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-2))

> **Laboratorio interactivo: ¿Invertible? Cambia el término constante de una serie y mira cuándo aparece su inversa y cuándo deja de existir**
>
> Elige la cola de la serie y mueve el término constante $a_0$. El laboratorio resuelve el sistema triangular coeficiente a coeficiente, dibuja los coeficientes de la inversa y dice si es invertible en $\mathbb Q[[x]]$ y en $\mathbb Z[[x]]$. Con $a_0=0$, mira en qué ecuación se detiene.
>
> Cada ecuación [xⁿ](F·B) = 0 tiene una sola incógnita nueva, bₙ, multiplicada por a₀. Por eso todo depende de poder dividir entre a₀.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-lab-2

Toda serie no nula se escribe $F=x^{\operatorname{ord}F}\,U$ con $U(0)\ne0$: se saca la mayor potencia de $x$ que divide a $F$ y lo que queda es invertible. Eso describe todos los ideales del anillo.

**Corolario 1.6** (los ideales de K[[x]]). Los ideales de $K[[x]]$ son $\{0\}$ y los principales $(x^k)=x^kK[[x]]$, $k\ge0$. En particular, $(x)$ es el único **ideal maximal** (*maximal ideal*): las series no invertibles son exactamente las de término constante nulo.

**Demostración · [Corolario 1.6](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-ideales).** Sea $I\ne\{0\}$ un ideal y $k$ el menor orden de sus elementos no nulos. Si $F\in I$ tiene orden $k$, $F=x^kU$ con $U$ invertible, y $x^k=FU^{-1}\in I$. Todo $G\in I$ tiene orden al menos $k$, así que $G=x^k\cdot(G/x^k)$, con $G/x^k$ una serie: $G\in(x^k)$. Luego $I=(x^k)$. Las series no invertibles son las de $a_0=0$, por [Proposición 1.4](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-invertible), y forman $(x)$.

∎

*Diagrama: **El anillo por capas.** Las series invertibles forman la capa exterior ($a_0\ne0$). Dentro están los ideales $(x)\supset(x^2)\supset(x^3)\supset\cdots$: la capa $(x^k)$ son las series de orden al menos $k$. Toda serie es una potencia de $x$ por una invertible.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-3))

## Convergencia formal: la topología $x$-ádica

¿Qué significa $\sum_{k\ge0}(x+x^2)^k$? Cada sumando es una serie, y hay infinitos. Pero $(x+x^2)^k$ tiene orden $k$: no toca los coeficientes de $x^0,\dots,x^{k-1}$. Para saber el coeficiente de $x^5$ basta sumar los sumandos con $k\le5$; los demás aportan $0$. Cada coeficiente es una suma finita.

**Definición 1.7** (convergencia formal). Una sucesión de series $F_0,F_1,F_2,\dots$ **converge** a $F$ si cada coeficiente se estabiliza en el de $F$: para cada $n$ existe $m_0$ tal que $[x^n]F_m=[x^n]F$ para todo $m\ge m_0$. Una suma $\sum_kF_k$ converge si convergen sus sumas parciales, y un producto $\prod_k(1+F_k)$, si convergen sus productos parciales.

Esta convergencia viene de una distancia. Se define $d(F,G)=2^{-\operatorname{ord}(F-G)}$, con $2^{-\infty}=0$: dos series están cerca si coinciden en muchos coeficientes iniciales. Es una distancia **ultramétrica** (*ultrametric*): por [Proposición 1.3](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-dominio), $d(F,H)\le\max\big(d(F,G),d(G,H)\big)$, más fuerte que la desigualdad del triángulo. La topología que define se llama **topología $x$-ádica** (*$x$-adic topology*), y $F_m\to F$ en esta distancia es exactamente [Definición 1.7](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-convergencia). Un ejemplo: los polinomios truncados $F_{\le m}=\sum_{n\le m}a_nx^n$ convergen a $F$, así que los polinomios son densos en $K[[x]]$.

*Diagrama: **Cerca quiere decir «coinciden al principio».** Tres series comparadas coeficiente a coeficiente: $F$ y $G$ coinciden hasta $x^4$, así que $d(F,G)=2^{-5}$. En una distancia ultramétrica todo triángulo es isósceles: de las tres distancias, las dos mayores son iguales.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-4))

**Proposición 1.8** (cuándo converge una suma o un producto). $\sum_kF_k$ converge si y solo si $\operatorname{ord}F_k\to\infty$. Si $F_k(0)=0$ para todo $k$ y $\operatorname{ord}F_k\to\infty$, el producto $\prod_k(1+F_k)$ converge. Además, la suma y el producto de $K[[x]]$ son continuos: si $F_m\to F$ y $G_m\to G$, entonces $F_m+G_m\to F+G$ y $F_mG_m\to FG$.

La idea: el coeficiente de $x^n$ de una suma infinita es finito si y solo si a partir de cierto $k$ ningún sumando toca $x^n$, y eso es que los órdenes crezcan.

**Demostración · [Proposición 1.8](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-sumable).** Si $\operatorname{ord}F_k\to\infty$, para cada $n$ hay $k_0$ con $\operatorname{ord}F_k>n$ para $k\ge k_0$, y el coeficiente de $x^n$ de las sumas parciales deja de cambiar a partir de $k_0$. Recíprocamente, si las sumas parciales $S_m$ convergen, $F_m=S_m-S_{m-1}$ tiene, para cada $n$ fijo, coeficiente de $x^n$ nulo desde algún $m$ en adelante, así que $\operatorname{ord}F_m\to\infty$. Para el producto, $P_m=\prod_{k\le m}(1+F_k)$ cumple $P_m-P_{m-1}=P_{m-1}F_m$, de orden al menos $\operatorname{ord}F_m$, y se aplica lo anterior a la suma telescópica. La continuidad del producto: $[x^n](F_mG_m)$ usa solo los coeficientes de $x^0,\dots,x^n$ de los factores, que se estabilizan.

∎

**Ejemplo 1.9** (tres sumas infinitas). (1) $\sum_k(x+x^2)^k=1/(1-x-x^2)$: la suma converge porque el orden del sumando $k$ es $k$, y por continuidad $(1-x-x^2)\sum_{k\le m}(x+x^2)^k=1-(x+x^2)^{m+1}\to1$. (2) $\prod_{k\ge1}(1+x^k)=1+x+x^2+2x^3+2x^4+3x^5+4x^6+\cdots$ converge, y su coeficiente de $x^n$ cuenta las particiones de $n$ en partes distintas, el tema del [capítulo 4](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html). (3) $\sum_k(1+x)^k/k!$ **no** converge formalmente: todos los sumandos tienen orden $0$, y el término constante sería $\sum_k1/k!=e$, un límite del análisis, no una suma finita.

> **Laboratorio interactivo: Convergencia formal: suma infinitas series que empiezan cada vez más tarde y mira estabilizarse cada coeficiente**
>
> Elige una suma o un producto infinito y mueve el número de términos. Cada fila de la tabla es una suma parcial; las celdas que ya no van a cambiar se marcan. Compara con la suma de las potencias de $1+x$, donde ningún coeficiente se estabiliza.
>
> Cada fila agrega un término a la suma (o un factor al producto). Un coeficiente se estabiliza cuando ningún término posterior lo toca, es decir, cuando los órdenes de los términos lo superan.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-lab-3

## Composición y la serie inversa para la composición

Componer es sustituir: $F(G(x))=\sum_kf_kG(x)^k$. Es una suma infinita de series, y por [Proposición 1.8](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-sumable) tiene sentido cuando los órdenes de $G^k$ crecen. Si $G(0)=0$, entonces $\operatorname{ord}G^k\ge k$ y la suma converge.

**Definición 1.10** (composición de series). Si $F=\sum f_kx^k$ y $G(0)=0$, la **composición** (*composition*) es $F\circ G=F(G(x))=\sum_{k\ge0}f_kG^k$. Su coeficiente de $x^n$ es la suma finita $\sum_{k=0}^nf_k\,[x^n]G^k$.

Si $G(0)\ne0$ la composición no está definida en general: con $F=e^x=\sum x^k/k!$ y $G=1+x$, todos los $G^k=(1+x)^k$ tienen término constante $1$, y el de $F(G)$ sería $\sum1/k!$, otra vez una suma infinita de números. Si $F$ es un polinomio, en cambio, $F(G)$ siempre existe, porque la suma es finita.

*Diagrama: **Por qué hace falta $G(0)=0$.** Matriz de los coeficientes $[x^n]G^k$ para $G=x+x^2$: fila $k$, columna $n$. Por encima de la diagonal todo es cero, porque $G^k$ tiene orden $k$, y cada columna tiene finitas entradas no nulas. Con $G=1+x$ la matriz se llena entera y cada columna sería una suma infinita.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-5))

La composición con una $G$ fija, $F\mapsto F\circ G$, respeta sumas y productos (es un homomorfismo de anillos) y es continua, y la composición es asociativa: $(F\circ G)\circ H=F\circ(G\circ H)$ cuando $G(0)=H(0)=0$. Las tres cosas valen para polinomios, y pasan a las series por continuidad. La identidad para la composición es la serie $x$.

**Teorema 1.11** (la serie inversa para la composición). Sea $G=\sum_{n\ge1}g_nx^n$ con $G(0)=0$. Existe $H$ con $H(0)=0$ y $G(H(x))=H(G(x))=x$ si y solo si $g_1\ne0$. Esa $H$ es única y se llama la **inversa para la composición** (*compositional inverse*) de $G$, $G^{\langle-1\rangle}$.

La idea: $G(H)=x$ vuelve a ser un sistema triangular, ahora con $g_1$ en el papel que tenía $a_0$.

**Demostración · [Teorema 1.11](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-inversa-composicion).** Si $G(H)=x$, el coeficiente de $x$ da $g_1h_1=1$, así que $g_1\ne0$. Supón $g_1\ne0$ y busca $H=\sum_{n\ge1}h_nx^n$. Como $H^k$ tiene orden al menos $k$,

$$
[x^n]G(H)=g_1h_n+\sum_{k=2}^ng_k[x^n]H^k,
$$

y para $k\ge2$, $[x^n]H^k$ solo usa $h_1,\dots,h_{n-1}$ (un producto de $k$ factores de orden $\ge1$ que llegue a $x^n$ no puede usar $h_n$). La ecuación $[x^n]G(H)=[n=1]$ da $h_1=1/g_1$ y despeja cada $h_n$ en función de los anteriores, de modo único. Ya hay $H$ con $G\circ H=x$, y $h_1=1/g_1\ne0$. Por lo mismo hay $L$ con $H\circ L=x$. Entonces $G=G\circ(H\circ L)=(G\circ H)\circ L=L$, y por tanto $H\circ G=H\circ L=x$.

∎

**Ejemplo 1.12** (la inversa de x − x² y los números de Catalan). Con $G=x-x^2$, el sistema da $h_1=1$, $h_2=1$, $h_3=2$, $h_4=5$, $h_5=14$, $h_6=42$: la inversa es $H=\sum_{n\ge1}C_{n-1}x^n$, con $C_n$ los números de Catalan. Se comprueba despejando $H-H^2=x$: $H=(1-\sqrt{1-4x})/2$, la serie de Catalan de Matemáticas discretas multiplicada por $x$. La serie $T$ de los árboles de la última sección es otra inversa: $T=x\,e^T$ equivale a $T\,e^{-T}=x$, así que $T$ es la inversa para la composición de $t\,e^{-t}$.

*Diagrama: **La inversa de $x-x^2$, paso a paso.** En cada paso se escribe $H$ con los coeficientes ya hallados más una incógnita, se calcula el coeficiente de $x^n$ de $H-H^2$ y se iguala a $0$. Salen $1,1,2,5,14$: los números de Catalan.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-6))

> **Laboratorio interactivo: La calculadora de series: escribe dos series y mira su producto, su cociente y su composición coeficiente a coeficiente**
>
> Escribe los coeficientes de $F$ y de $G$ (separados por comas; se aceptan fracciones como $1/2$) o elige una serie de la lista, y elige la operación. La tabla muestra los diez primeros coeficientes; con el deslizador eliges un $n$ y el laboratorio escribe la cuenta exacta de $[x^n]$ y marca los coeficientes que intervienen.
>
> Escribe números enteros o fracciones (por ejemplo 1, -1/2, 3); los que faltan valen 0. En verde, los coeficientes que entran en la cuenta de [xⁿ]; en azul, el coeficiente que se calcula.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-lab-1

## Derivada formal, logaritmo y exponencial sin análisis

La derivada de un polinomio no necesita límites: $x^n\mapsto nx^{n-1}$ y se extiende por linealidad. Con series pasa lo mismo.

**Definición 1.13** (derivada formal). La **derivada formal** (*formal derivative*) de $F=\sum a_nx^n$ es $F'=DF=\sum_{n\ge1}na_nx^{n-1}$.

**Proposición 1.14** (reglas de derivación). Para $F,G\in K[[x]]$: (a) $D(F+G)=F'+G'$ y $D(FG)=F'G+FG'$; (b) si $G(0)=0$, $D\big(F(G)\big)=F'(G)\,G'$; (c) si $F(0)\ne0$, $D(1/F)=-F'/F^2$; (d) $F'=0$ si y solo si $F$ es constante. Por (d), dos series con la misma derivada y el mismo término constante son iguales.

**Demostración · [Proposición 1.14](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-reglas).** (a) La suma es clara. Para el producto, en monomios $D(x^ix^j)=(i+j)x^{i+j-1}=ix^{i-1}x^j+x^i\,jx^{j-1}$; por bilinealidad vale en polinomios, y en series porque cada coeficiente de los dos lados depende de finitos coeficientes de $F$ y $G$ (truncar no cambia el coeficiente que se mira). (b) Para $F=x^k$, por inducción con (a): $D(G^k)=D(G\cdot G^{k-1})=G'G^{k-1}+G(k-1)G^{k-2}G'=kG^{k-1}G'$. Por linealidad vale para polinomios, y para series por continuidad de $D$ y de la composición. (c) Se deriva $F\cdot(1/F)=1$ con (a). (d) Si $na_n=0$ para $n\ge1$, entonces $a_n=0$, porque en característica $0$ el entero $n$ es invertible.

∎

La característica $0$ ya se usó en (d). En $\mathbb F_2[[x]]$, por ejemplo, $D(x^2)=2x=0$ y $x^2$ no es constante.

Ahora se definen la exponencial y el logaritmo como series, y se componen.

**Definición 1.15** (exponencial y logaritmo formales). Sean $E(x)=\sum_{n\ge0}x^n/n!$ y $L(x)=\sum_{n\ge1}(-1)^{n+1}x^n/n$. Para $G$ con $G(0)=0$ se define $\exp G=E(G)$ y $\log(1+G)=L(G)$.

$E$ y $L$ son las series de Taylor de $e^x$ y de $\ln(1+x)$, pero aquí nadie pregunta por su convergencia: son sucesiones de racionales. Que se comporten como la exponencial y el logaritmo hay que demostrarlo, y la herramienta es la derivada.

**Teorema 1.16** (exp y log formales). Sean $\mathcal M=xK[[x]]$ las series sin término constante y $1+\mathcal M$ las de término constante $1$. Entonces: 1. $D\exp G=G'\exp G$ y $D\log(1+G)=G'/(1+G)$. 2. $\exp\colon\mathcal M\to1+\mathcal M$ y $\log\colon1+\mathcal M\to\mathcal M$ son biyecciones inversas una de la otra. 3. $\exp(F+G)=\exp F\cdot\exp G$ y $\log(AB)=\log A+\log B$. 4. Si $G\in\mathcal M$, la única serie $Y$ con $Y'=G'Y$ y $Y(0)=1$ es $Y=\exp G$.

La idea: cada identidad se reduce a que una serie tiene derivada cero y término constante conocido, y por [Proposición 1.14](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-reglas) (d) eso la determina.

**Demostración · [Teorema 1.16](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-exp-log-teo).** (1) $E'=E$ y $L'=1-x+x^2-\cdots=1/(1+x)$ se ven término a término; se aplica la regla de la cadena. (3) Sea $Q=\exp(F+G)\exp(-F)\exp(-G)$. Por (1) y la regla del producto, $Q'=\big((F'+G')-F'-G'\big)Q=0$ y $Q(0)=1$, así que $Q=1$. Con $G=-F$ sale $\exp F\exp(-F)=1$, y entonces $\exp(F+G)=\exp F\exp G$. (2) Para $A=1+G$, sea $P=\exp(\log A)$. Por (1), $P'=(A'/A)P$, y la serie $R=P/A$ tiene $R'=(P'A-PA')/A^2=(A'P-PA')/A^2=0$ y $R(0)=1$; luego $\exp(\log A)=A$. Para $G\in\mathcal M$, $S=\log(\exp G)-G$ tiene $S'=G'\exp G/\exp G-G'=0$ y $S(0)=0$, luego $\log(\exp G)=G$. La identidad del logaritmo en (3) sale de la de $\exp$ aplicando $\log$. (4) $\exp G$ cumple la ecuación por (1). Si $Y$ también, $\big(Y\exp(-G)\big)'=G'Y\exp(-G)-YG'\exp(-G)=0$ y vale $1$ en $0$, así que $Y=\exp G$.

∎

*Diagrama: **Exponencial y logaritmo como un puente.** A la izquierda, las series sin término constante, que se suman; a la derecha, las de término constante $1$, que se multiplican. $\exp$ cruza el puente convirtiendo sumas en productos y $\log$ lo cruza de vuelta. Abajo, las dos derivadas que lo demuestran todo.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-7))

El teorema permite definir potencias con cualquier exponente: para $\alpha\in K$ y $A\in1+\mathcal M$, $A^\alpha=\exp(\alpha\log A)$. Con $\alpha=1/2$ se obtiene la raíz cuadrada $\sqrt{1-4x}=1-2x-2x^2-4x^3-10x^4-\cdots$ que usa la serie de Catalan, y $\big(A^{1/2}\big)^2=\exp(\log A)=A$ por el punto 3. Un ejemplo de logaritmo: $\log\frac1{1-x}=\sum_{n\ge1}x^n/n$, porque las dos series valen $0$ en $0$ y tienen derivada $1/(1-x)$. En el [capítulo 2](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html) el logaritmo de la serie de todos los grafos etiquetados cuenta los grafos conexos.

## La fórmula de inversión de Lagrange

Muchas clases de árboles cumplen una ecuación del tipo $T=x\,\varphi(T)$: un árbol es una raíz ($x$) con una colección de subárboles ($\varphi$ aplicada a $T$). La serie se puede calcular por **iteración de punto fijo** (*fixed-point iteration*): $T_0=0$ y $T_{j+1}=x\,\varphi(T_j)$. Cada paso fija al menos un coeficiente más, porque $T_{j+1}-T_j=x\big(\varphi(T_j)-\varphi(T_{j-1})\big)$ sube el orden en uno. Pero la iteración no da una fórmula. Joseph-Louis Lagrange la encontró en 1770, en un trabajo sobre la resolución de ecuaciones por series.

La demostración usa series con finitos exponentes negativos.

**Definición 1.17** (series de Laurent y residuo). Una **serie de Laurent formal** (*formal Laurent series*) es $F=\sum_{n\ge-m}a_nx^n$ para algún $m\ge0$. Forman un cuerpo, $K((x))$: toda $F\ne0$ es $x^{\operatorname{ord}F}U$ con $U(0)\ne0$, y su inversa es $x^{-\operatorname{ord}F}U^{-1}$. El **residuo** (*residue*) es $\operatorname{res}F=[x^{-1}]F$. La derivada se define igual que antes.

Por ejemplo, $1/(x-x^2)=x^{-1}(1-x)^{-1}=x^{-1}+1+x+x^2+\cdots$ tiene residuo $1$. En cambio $\sum_{n\ge0}x^{-n}$ no está en $K((x))$.

**Lema 1.18** (dos residuos). Para $F\in K((x))$, $\operatorname{res}(F')=0$. Si $F\ne0$, $\operatorname{res}(F'/F)=\operatorname{ord}F$.

**Demostración · [Lema 1.18](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-residuo).** La derivada de $a_nx^n$ es $na_nx^{n-1}$, y para obtener $x^{-1}$ haría falta $n=0$, cuyo término se anula: $\operatorname{res}F'=0$. Si $F=x^mU$ con $U(0)\ne0$, la regla del producto da $F'/F=m/x+U'/U$, y $U'/U$ es una serie de potencias (sin exponentes negativos), así que el residuo es $m$.

∎

**Teorema 1.19** (fórmula de inversión de Lagrange). Sea $\varphi\in K[[t]]$ con $\varphi(0)\ne0$. Existe una única $T\in K[[x]]$ con $T(0)=0$ y

$$
T=x\,\varphi(T),\tag{1.3}
$$

y para todos $n,k\ge1$,

$$
n\,[x^n]\,T^k=k\,[t^{n-k}]\,\varphi(t)^n.\tag{1.4}
$$

En particular, $[x^n]T=\frac1n[t^{n-1}]\varphi(t)^n$.

La idea: $T$ es la inversa para la composición de $\psi(t)=t/\varphi(t)$. Se sustituye $x=\psi(t)$ en el desarrollo de $T^k$, se deriva y se toma un residuo: todos los términos son derivadas, con residuo cero, salvo uno, que aísla el coeficiente buscado.

**Demostración · [Teorema 1.19](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-lagrange).** Sea $\psi(t)=t/\varphi(t)$, una serie con $\psi(0)=0$ y $[t]\psi=1/\varphi(0)\ne0$. La ecuación [(1.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#eq:c01-punto-fijo) dice $\psi(T)=x$, así que por [Teorema 1.11](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-inversa-composicion) tiene una única solución con $T(0)=0$: la inversa $T=\psi^{\langle-1\rangle}$, que cumple también $T(\psi(t))=t$.

Fija $k\ge1$ y escribe $T(x)^k=\sum_{m\ge k}c_mx^m$. Sustituyendo $x=\psi(t)$ y usando $T(\psi(t))=t$:

$$
t^k=\sum_{m\ge k}c_m\,\psi(t)^m.
$$

Se deriva respecto de $t$ (la suma converge, y $D$ es continua): $kt^{k-1}=\sum_mmc_m\psi^{m-1}\psi'$. Ahora se divide entre $\psi^n$, que es invertible en $K((t))$:

$$
\frac{kt^{k-1}}{\psi(t)^n}=\sum_mmc_m\,\psi^{m-1-n}\psi'.
$$

Se toma el residuo. Para $m\ne n$, $\psi^{m-1-n}\psi'=\frac{1}{m-n}\,D\big(\psi^{m-n}\big)$ es una derivada y su residuo es $0$ por [Lema 1.18](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-residuo). Para $m=n$ queda $nc_n\operatorname{res}(\psi'/\psi)=nc_n\operatorname{ord}\psi=nc_n$. A la izquierda, $\psi^{-n}=t^{-n}\varphi(t)^n$, así que el residuo de $kt^{k-1-n}\varphi(t)^n$ es $k[t^{n-k}]\varphi(t)^n$. Igualando, $nc_n=k[t^{n-k}]\varphi(t)^n$.

∎

*Diagrama: **La demostración de Lagrange en cinco movimientos.** Invertir: $T$ es la inversa de $\psi=t/\varphi$. Sustituir: $t^k=\sum c_m\psi^m$. Derivar. Dividir entre $\psi^n$. Tomar el residuo: todos los términos con $m\ne n$ son derivadas y se anulan, y el que queda es $nc_n$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-8))

**Corolario 1.20** (Lagrange para una función de T). Con $T$ como en [Teorema 1.19](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-lagrange) y $H\in K[[t]]$, $n\,[x^n]H(T)=[t^{n-1}]\,H'(t)\,\varphi(t)^n$ para $n\ge1$.

**Demostración · [Corolario 1.20](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-lagrange-h).** Para $H=t^k$ es [(1.4)](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#eq:c01-lagrange), porque $H'=kt^{k-1}$ y $[t^{n-1}]kt^{k-1}\varphi^n=k[t^{n-k}]\varphi^n$. Los dos lados son lineales en $H$, y para $n$ fijo solo intervienen los coeficientes $h_1,\dots,h_n$ de $H$.

∎

**Ejemplo 1.21** (tres familias de árboles). (1) $\varphi=1/(1-t)$: un **árbol plano** (*plane tree*) es una raíz con una sucesión de subárboles. Entonces $[x^n]T=\frac1n[t^{n-1}](1-t)^{-n}=\frac1n\binom{2n-2}{n-1}=C_{n-1}$: $1,1,2,5,14,42$. Es la ecuación $T=x/(1-T)$, o sea $T-T^2=x$, el ejemplo de [Ejemplo 1.12](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-ej-catalan). (2) $\varphi=(1+t)^2$: cada nodo tiene un hijo izquierdo y uno derecho, cada uno presente o no (**árboles binarios**, *binary trees*). $[x^n]T=\frac1n\binom{2n}{n-1}=C_n$: $1,2,5,14,42$. (3) $\varphi=1+t+t^2$: cada nodo tiene $0$, $1$ o $2$ hijos (árboles unario-binarios). $[x^n]T=\frac1n[t^{n-1}](1+t+t^2)^n$ da $1,1,2,4,9,21,51$, los números de Motzkin, que vuelven en el [capítulo 3](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html).

> **Laboratorio interactivo: La inversión de Lagrange en acción: elige φ(x) y mira los coeficientes de la solución de T = xφ(T) calculados de dos formas**
>
> Elige $\varphi$ y mueve el número de pasos de la iteración $T_{j+1}=x\,\varphi(T_j)$. La columna de la iteración se va fijando un coeficiente por paso; la de Lagrange, $\frac1n[t^{n-1}]\varphi^n$, sale de una vez. Toca una fila para ver la cuenta de Lagrange de ese coeficiente.
>
> La iteración empieza en T₀ = 0 y cada paso fija al menos un coeficiente más (es la convergencia x-ádica). La fórmula de Lagrange, (1/n)[tⁿ⁻¹]φ(t)ⁿ, no necesita iterar.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-lab-4

## Árboles de Cayley: $n^{n-2}$ árboles etiquetados con Lagrange

Un **árbol etiquetado** (*labeled tree*) con vértices $\{1,\dots,n\}$ es un grafo conexo sin ciclos sobre esos vértices; dos árboles son distintos si tienen aristas distintas, aunque tengan la misma forma. Un **árbol con raíz** (*rooted tree*) es un árbol con un vértice marcado. La fórmula de Cayley dice que hay $n^{n-2}$ árboles etiquetados. En [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/10-arboles.html) se probó con los códigos de Prüfer, una biyección con las sucesiones de largo $n-2$. Aquí sale del álgebra de este capítulo, sin inventar ninguna biyección.

*Diagrama: **Los 16 árboles con 4 vértices.** Hay dos formas: el camino, con $4!/2=12$ maneras de poner las etiquetas, y la estrella, con $4$ (basta elegir el centro). En total $12+4=16=4^{4-2}$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-9))

Sea $t_n$ el número de árboles con raíz sobre $\{1,\dots,n\}$ y $T(x)=\sum_{n\ge1}t_n\,x^n/n!$, su **serie exponencial** (*exponential generating function*). Se usa la exponencial porque las etiquetas se reparten entre las piezas, como se verá en el capítulo 2. Un **bosque con raíces** es un conjunto de árboles con raíz con vértices disjuntos; sea $f_m$ el número de bosques con raíces sobre $\{1,\dots,m\}$, con $f_0=1$, y $F(x)=\sum_mf_mx^m/m!$.

**Proposición 1.22** (la ecuación de los árboles). $F=\exp T$ y $T=x\,\exp T$.

La idea: quitar la raíz de un árbol deja un bosque, y en un bosque el árbol que contiene la etiqueta $1$ se separa de los demás. La segunda observación da una ecuación diferencial que, por el punto 4 de [Teorema 1.16](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-exp-log-teo), solo tiene la solución $\exp T$.

**Demostración · [Proposición 1.22](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-ecuacion-arboles).** En un bosque sobre $\{1,\dots,m\}$, $m\ge1$, sea $k$ el tamaño del árbol que contiene al $1$. Se eligen sus otros $k-1$ vértices ($\binom{m-1}{k-1}$ maneras), el árbol con raíz sobre ellos ($t_k$) y un bosque con el resto ($f_{m-k}$):

$$
f_m=\sum_{k=1}^m\binom{m-1}{k-1}t_kf_{m-k}.
$$

Dividiendo entre $(m-1)!$, el lado izquierdo es $[x^{m-1}]F'$ y el derecho es $\sum_k\frac{t_k}{(k-1)!}\frac{f_{m-k}}{(m-k)!}=[x^{m-1}](T'F)$. Así $F'=T'F$ con $F(0)=1$, y por [Teorema 1.16](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-exp-log-teo), $F=\exp T$. Por otro lado, un árbol con raíz sobre $\{1,\dots,n\}$ es una raíz ($n$ maneras) más un bosque con raíces sobre los otros $n-1$ vértices, cuyas raíces se unen a ella: $t_n=nf_{n-1}$. Entonces $t_n/n!=f_{n-1}/(n-1)!$, que es $T=xF=x\exp T$.

∎

*Diagrama: **Un árbol con raíz es una raíz y un bosque.** Al quitar la raíz $5$ quedan tres árboles con raíz, unidos a ella por sus raíces $2$, $7$ y $4$. En la ecuación $T=x\exp T$, la $x$ es la raíz y $\exp T$ es el conjunto de subárboles. Abajo, de los árboles con raíz a los árboles: cada árbol tiene $n$ maneras de elegir raíz.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-10))

**Teorema 1.23** (fórmula de Cayley). Hay $n^{n-1}$ árboles con raíz y $n^{n-2}$ árboles con vértices $\{1,\dots,n\}$.

**Demostración · [Teorema 1.23](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-cayley).** Por [Proposición 1.22](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-ecuacion-arboles), $T=x\varphi(T)$ con $\varphi(t)=e^t$, y $\varphi(0)=1\ne0$. Por [Teorema 1.19](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-lagrange),

$$
\frac{t_n}{n!}=[x^n]T=\frac1n[t^{n-1}]e^{nt}=\frac1n\cdot\frac{n^{n-1}}{(n-1)!}=\frac{n^{n-1}}{n!},
$$

así que $t_n=n^{n-1}$. Cada árbol da exactamente $n$ árboles con raíz, uno por vértice, así que hay $n^{n-1}/n=n^{n-2}$ árboles.

∎

Para $n=1,\dots,6$ son $1,2,9,64,625,7776$ árboles con raíz y $1,1,3,16,125,1296$ árboles. La serie $T(x)=x+x^2+\frac32x^3+\frac83x^4+\cdots$ se llama **función árbol** (*tree function*).

> **Laboratorio interactivo: Árboles etiquetados: para n hasta 6, recorre todos los árboles con n vértices y compara su número con nⁿ⁻²**
>
> Elige $n$. El laboratorio revisa todos los conjuntos de $n-1$ aristas del grafo completo, se queda con los que forman un árbol y los cuenta. Recórrelos con el deslizador o con los botones; la lectura da su forma, sus grados y la comparación con $n^{n-2}$ y $n^{n-1}$.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-lab-5

### Práctica (en la terminal): El punto fijo de T = x·eᵀ contra la fórmula de Lagrange

Vas a calcular la función árbol con SymPy por iteración de punto fijo, truncando en $x^8$ en cada paso, y a comparar sus coeficientes con $n^{n-1}/n!$. Necesitas Python 3.10 o más reciente. Los comandos crean la carpeta `combinatoria-algebraica`, con un entorno virtual, que usan también las prácticas de los demás capítulos.

```
# Windows
mkdir $HOME\combinatoria-algebraica
cd $HOME\combinatoria-algebraica
python -m venv .venv
.venv\Scripts\activate
pip install sympy networkx numpy

# macOS y Linux
mkdir ~/combinatoria-algebraica
cd ~/combinatoria-algebraica
python3 -m venv .venv
source .venv/bin/activate
pip install sympy networkx numpy
```

1. Guarda este programa como `arboles.py` dentro de `combinatoria-algebraica`.

```
"""T = x·e^T por punto fijo truncado, comparado con la fórmula de Lagrange n^(n-1)/n!.

Uso: python arboles.py
"""
from time import perf_counter

from sympy import Rational, exp, factorial, series, symbols

x = symbols("x")
N = 8                      # se trabaja módulo x^N: coeficientes de x^0 a x^(N-1)

inicio = perf_counter()
T = 0
for paso in range(1, N):
    # un paso de la iteración: T ← x·e^T, truncado en x^N
    T = series(x * exp(T), x, 0, N).removeO()
    coefs = [T.coeff(x, n) for n in range(1, N)]
    print(f"paso {paso}: {coefs}")

print("coeficientes de T:", [T.coeff(x, n) for n in range(1, N)])
print("Lagrange n^(n-1)/n!:", [Rational(n ** (n - 1), factorial(n)) for n in range(1, N)])
print("árboles con raíz n! [x^n] T:", [T.coeff(x, n) * factorial(n) for n in range(1, N)])
print("árboles sin raíz n^(n-2):", [n ** (n - 2) for n in range(2, N)])
print(f"tiempo: {perf_counter() - inicio:.1f} s")
```

2. Córrelo:

```
# Windows
python arboles.py

# macOS y Linux
python3 arboles.py
```

En esta máquina, la salida fue (el tiempo cambia de una computadora a otra):

```
paso 1: [1, 0, 0, 0, 0, 0, 0]
paso 2: [1, 1, 1/2, 1/6, 1/24, 1/120, 1/720]
paso 3: [1, 1, 3/2, 5/3, 41/24, 49/30, 1057/720]
paso 4: [1, 1, 3/2, 8/3, 101/24, 63/10, 6607/720]
paso 5: [1, 1, 3/2, 8/3, 125/24, 49/5, 12847/720]
paso 6: [1, 1, 3/2, 8/3, 125/24, 54/5, 16087/720]
paso 7: [1, 1, 3/2, 8/3, 125/24, 54/5, 16807/720]
coeficientes de T: [1, 1, 3/2, 8/3, 125/24, 54/5, 16807/720]
Lagrange n^(n-1)/n!: [1, 1, 3/2, 8/3, 125/24, 54/5, 16807/720]
árboles con raíz n! [x^n] T: [1, 2, 9, 64, 625, 7776, 117649]
árboles sin raíz n^(n-2): [1, 3, 16, 125, 1296, 16807]
tiempo: 2.2 s
```

**Qué observar:** en el paso $j$ quedan fijos los coeficientes de $x^1$ a $x^j$ y ya no cambian: es la convergencia $x$-ádica de la iteración. Hacen falta siete pasos, cada uno con una serie de SymPy, para llegar a $16807/720$; Lagrange da ese mismo número de una vez, $7^6/7!$, sin resolver la ecuación. Multiplicados por $n!$ salen los árboles con raíz, $n^{n-1}$, y divididos entre $n$, la fórmula de Cayley.

> **En la práctica.** **Series formales en el álgebra computacional.** Los sistemas de álgebra computacional implementan $K[[x]]$ truncado: `series` y el módulo `ring_series` de SymPy, `PowerSeriesRing` de SageMath, y las series de **FLINT** (*Fast Library for Number Theory*, biblioteca rápida de teoría de números) y de **PARI/GP**, un sistema de cálculo para teoría de números; las dos están escritas en C. No invierten una serie con el sistema triangular de [Proposición 1.4](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-invertible), que cuesta del orden de $n^2$ operaciones, sino con la **iteración de Newton** (*Newton iteration*) $B\mapsto B(2-FB)$, que duplica en cada paso los coeficientes correctos y, con multiplicación rápida, invierte, compone o toma logaritmos casi en el tiempo de una multiplicación. La función árbol aparece fuera de la combinatoria: $-T(-x)$ es la función $W$ de Lambert (`scipy.special.lambertw`), que resuelve $we^w=x$ y aparece en física, en la enumeración de árboles y en los modelos de epidemias (el tamaño final de un brote en el modelo **SIR**, *Susceptible-Infected-Recovered*, de susceptibles, infectados y recuperados). Los números $n^{n-1}$ y $n^{n-2}$ están en la **OEIS** (*On-Line Encyclopedia of Integer Sequences*, enciclopedia en línea de sucesiones de enteros) como A000169 y A000272.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Calcula los primeros seis coeficientes de $1/(1+x+x^2)$ con [(1.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#eq:c01-inversa) y explica por qué se repiten cada tres.

**Pista.** Multiplica numerador y denominador por $1-x$.

**Solución.** La recursión es $b_n=-b_{n-1}-b_{n-2}$ con $b_0=1$, $b_1=-1$: sale $1,-1,0,1,-1,0$. Como $(1-x)(1+x+x^2)=1-x^3$, la serie es $(1-x)/(1-x^3)=(1-x)(1+x^3+x^6+\cdots)$, que repite el bloque $1,-1,0$.

**Ejercicio 1.2** ★☆☆. Decide cuáles de estas series son invertibles en $\mathbb Q[[x]]$ y cuáles en $\mathbb Z[[x]]$: $1-2x$, $3+x$, $x+x^2$, $-1+x^5$.

**Pista.** Usa la última parte de [Proposición 1.4](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-invertible).

**Solución.** $1-2x$: en las dos ($a_0=1$; la inversa es $\sum2^nx^n$). $3+x$: solo en $\mathbb Q[[x]]$ (su inversa empieza con $1/3$). $x+x^2$: en ninguna ($a_0=0$). $-1+x^5$: en las dos ($a_0=-1$; la inversa es $-\sum x^{5n}$).

**Ejercicio 1.3** ★★☆. Demuestra que $\sum_{k\ge0}\big(x/(1-x)\big)^k$ converge en la topología $x$-ádica y calcula su suma. ¿Qué cuentan sus coeficientes?

**Pista.** El sumando $k$ tiene orden $k$. La suma es una serie geométrica en $u=x/(1-x)$.

**Solución.** Converge por [Proposición 1.8](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-sumable), porque $\operatorname{ord}\big(x/(1-x)\big)^k=k$. Por continuidad, $(1-u)\sum_{k\le m}u^k=1-u^{m+1}\to1$, así que la suma es $1/(1-u)=(1-x)/(1-2x)=1+\sum_{n\ge1}2^{n-1}x^n$. El coeficiente $2^{n-1}$ cuenta las composiciones de $n$: las maneras de escribir $n$ como suma ordenada de enteros positivos. Cada $(x/(1-x))^k$ cuenta las de exactamente $k$ partes.

**Ejercicio 1.4** ★★☆. Halla los primeros cinco coeficientes de la inversa para la composición de $G=x+x^2$ y compáralos con los de $x-x^2$.

**Pista.** Resuelve $H+H^2=x$ coeficiente a coeficiente, o despeja con la fórmula cuadrática.

**Solución.** $H=x-x^2+2x^3-5x^4+14x^5-\cdots$, es decir, $h_n=(-1)^{n-1}C_{n-1}$. Se ve sin cuentas: si $H_-$ es la inversa de $x-x^2$, entonces $-H_-(-x)$ cumple $(-H_-(-x))+(-H_-(-x))^2=-\big(H_-(-x)-H_-(-x)^2\big)=-(-x)=x$.

**Ejercicio 1.5** ★★☆. Para $\alpha\in K$ demuestra que $(1+x)^\alpha=\exp\big(\alpha\log(1+x)\big)$ es $\sum_n\binom\alpha nx^n$, con $\binom\alpha n=\alpha(\alpha-1)\cdots(\alpha-n+1)/n!$.

**Pista.** Las dos series $Y$ cumplen $(1+x)Y'=\alpha Y$ y $Y(0)=1$. Compara coeficientes en esa ecuación.

**Solución.** Para $Y=\exp(\alpha\log(1+x))$, [Teorema 1.16](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-exp-log-teo) da $Y'=\frac{\alpha}{1+x}Y$. Con $Y=\sum y_nx^n$, el coeficiente de $x^n$ en $(1+x)Y'=\alpha Y$ es $(n+1)y_{n+1}+ny_n=\alpha y_n$, o sea $y_{n+1}=\frac{\alpha-n}{n+1}y_n$, con $y_0=1$. Es la misma recurrencia que cumplen los $\binom\alpha n$, así que coinciden.

**Ejercicio 1.6** ★★☆. Un árbol ternario es una raíz con tres lugares para hijos (izquierdo, central, derecho), cada uno vacío u ocupado por otro árbol ternario. Con Lagrange, cuenta los árboles ternarios de $n$ nodos.

**Pista.** La serie cumple $T=x(1+T)^3$.

**Solución.** Por [Teorema 1.19](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-lagrange) con $\varphi=(1+t)^3$: $[x^n]T=\frac1n[t^{n-1}](1+t)^{3n}=\frac1n\binom{3n}{n-1}$. Para $n=1,2,3,4$ da $1,3,12,55$.

**Ejercicio 1.7** ★★★. Acepta que los bosques con raíces formados por exactamente $k$ árboles tienen serie exponencial $T^k/k!$ (se justifica en el [capítulo 2](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html)). Demuestra que hay $\binom{n-1}{k-1}n^{n-k}$ bosques con raíces sobre $\{1,\dots,n\}$ con $k$ árboles, y compruébalo para $n=3$.

**Pista.** Aplica [(1.4)](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#eq:c01-lagrange) con $\varphi=e^t$ y la potencia $k$.

**Solución.** $n[x^n]T^k=k[t^{n-k}]e^{nt}=k\,n^{n-k}/(n-k)!$. El número buscado es $\frac{n!}{k!}[x^n]T^k=\frac{n!}{k!}\cdot\frac{k\,n^{n-k}}{n\,(n-k)!}=\frac{(n-1)!}{(k-1)!\,(n-k)!}n^{n-k}=\binom{n-1}{k-1}n^{n-k}$. Para $n=3$: $k=1$ da $9$ (los árboles con raíz), $k=2$ da $6$ (una arista, $3$ maneras, por la raíz de su árbol, $2$) y $k=3$ da $1$. Con $k=1$ se recupera $n^{n-1}$.

**Ejercicio 1.8** ★★★. Demuestra que $x$ no tiene raíz cuadrada en $K[[x]]$ y que toda serie con $F(0)=1$ tiene exactamente dos raíces cuadradas.

**Pista.** Usa el orden: $\operatorname{ord}(G^2)=2\operatorname{ord}G$. Para la unicidad, factoriza $G^2-H^2$.

**Solución.** Si $G^2=x$, entonces $2\operatorname{ord}G=1$, imposible. Si $F(0)=1$, $G=F^{1/2}=\exp(\frac12\log F)$ cumple $G^2=F$, y $-G$ también. Si $H^2=F$, entonces $(G-H)(G+H)=0$ y, como $K[[x]]$ es un dominio ([Proposición 1.3](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-dominio)), $H=G$ o $H=-G$. Son dos raíces distintas porque $G(0)=1$ y $-G(0)=-1$.

## Con la IA

### Prompt para la IA: Revisa mi demostración de Lagrange

```
Voy a escribir con mis palabras la demostración de la fórmula de inversión de Lagrange $n[x^n]T^k=k[t^{n-k}]\varphi(t)^n$ para $T=x\varphi(T)$, usando series de Laurent y residuos. Revísala paso por paso: dime si cada suma infinita que uso converge en la topología $x$-ádica, dónde uso que $\varphi(0)\ne0$ y dónde uso que el cuerpo tiene característica $0$. No me reescribas la demostración: señala los huecos.
```

### Prompt para la IA: Otra ecuación de árboles

```
Propónme una familia de árboles que no sea binaria, ternaria ni de Catalan (por ejemplo, con restricciones en el número de hijos) y no me digas su serie. Guíame con preguntas a escribir su ecuación $T=x\varphi(T)$, a aplicar Lagrange y a calcular los primeros cinco términos. Después dame un programa corto en Python con SymPy para comprobarlos por iteración de punto fijo.
```

## La idea clave

Una serie formal es una sucesión con un álgebra: no hace falta que converja para operar con ella.

## Pruébate

### Pruébate

- **¿Cuándo es invertible una serie de $K[[x]]$?**
  Respuesta: Cuando su término constante no es nulo; la inversa se calcula con un sistema triangular.
- **¿Qué significa que una sucesión de series converja formalmente?**
  Respuesta: Que cada coeficiente se estabiliza; equivale a que el orden de la diferencia con el límite crezca sin cota.
- **¿Cuándo converge $\sum_kF_k$?**
  Respuesta: Si y solo si $\operatorname{ord}F_k\to\infty$.
- **¿Por qué no se define $e^{1+x}$ como serie formal?**
  Respuesta: Porque la composición pide $G(0)=0$; con $G=1+x$ el término constante sería la suma infinita $\sum1/k!$.
- **¿Qué series tienen inversa para la composición?**
  Respuesta: Las de la forma $g_1x+g_2x^2+\cdots$ con $g_1\ne0$.
- **¿Qué dice la fórmula de Lagrange para $T=x\varphi(T)$?**
  Respuesta: $[x^n]T=\frac1n[t^{n-1}]\varphi(t)^n$, y en general $n[x^n]T^k=k[t^{n-k}]\varphi^n$.
- **¿Qué ecuación cumple la serie exponencial de los árboles con raíz?**
  Respuesta: $T=x\,e^T$, y Lagrange da $t_n=n^{n-1}$; los árboles sin raíz son $n^{n-2}$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la función $W$ de Lambert, qué ramas tiene y cuál es su radio de convergencia como serie de potencias?
   Pista: busca «Lambert W function branches series radius».
2. ¿Cómo funciona la iteración de Newton para invertir una serie y por qué duplica el número de coeficientes correctos en cada paso?
   Pista: busca «Newton iteration power series inversion».
3. ¿Qué son los números $p$-ádicos y en qué se parece su distancia a la distancia $x$-ádica de este capítulo?
   Pista: busca «p-adic absolute value ultrametric».
4. ¿Qué pasa con la exponencial formal en característica $p$ y qué son las potencias divididas?
   Pista: busca «divided power structure formal exponential characteristic p».
5. ¿Para qué problema de mecánica celeste ideó Lagrange su fórmula de inversión?
   Pista: busca «Kepler equation Lagrange inversion».

## Para saber más

### Para saber más

- [Formal power series](https://en.wikipedia.org/wiki/Formal_power_series) · el anillo, su topología, la composición y la derivada formal, en inglés
- [Lagrange inversion theorem](https://en.wikipedia.org/wiki/Lagrange_inversion_theorem) · enunciados, demostraciones y aplicaciones, en inglés
- [Cayley's formula](https://en.wikipedia.org/wiki/Cayley%27s_formula) · la fórmula de Cayley y sus demostraciones, en inglés
- [Power series rings en SageMath](https://doc.sagemath.org/html/en/reference/power_series/index.html) · los anillos de series de SageMath: inversos, composición, inversa para la composición, en inglés
- [Analytic Combinatorics](https://algo.inria.fr/flajolet/Publications/book.pdf) · el libro de Flajolet y Sedgewick, con un apéndice sobre series formales, en inglés
- [A000169 en la OEIS](https://oeis.org/A000169) · la sucesión n^{n-1} con referencias y fórmulas, en inglés
