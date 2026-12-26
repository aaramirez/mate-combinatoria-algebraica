---
titulo: "Tablas de Young y funciones de Schur"
curso: "Combinatoria algebraica"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tablas de Young y funciones de Schur

*El diagrama de Young se llena de números: en cada fila no bajan y en cada columna suben. Sumar un monomio por cada forma de llenarlo da la función de Schur, la base más importante del anillo de funciones simétricas. Que sea simétrica no es obvio y lo prueba una involución que intercambia números. Un determinante de funciones completas la calcula, y la razón es un lema sobre caminos en una cuadrícula: el determinante cuenta familias de caminos que no se cruzan, porque las que se cruzan se cancelan de a pares. Al final, las reglas de Pieri y de Littlewood-Richardson multiplican funciones de Schur agregando cajas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Tablas de Young estándar y semiestándar

En el [capítulo 7](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html) el anillo $\Lambda$ tuvo cuatro bases, cada una con un defecto: las monomiales no se multiplican bien, las elementales y las completas no son ortogonales y las potencias necesitan fracciones. Falta una base que tenga todo a la vez: coeficientes enteros, ortonormal para el producto de Hall, estable por $\omega$ y con productos de coeficientes positivos. Esa base sale de llenar el diagrama de Young con números.

> **Imagínalo así.** Una tabla semiestándar es como acomodar personas por estatura en unas gradas: en cada fila nadie es más bajo que el de su izquierda, y en cada columna el de atrás es estrictamente más alto, para que todos vean.

Se usa la notación inglesa del [capítulo 4](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html): las filas del diagrama de $\lambda$ van de arriba abajo, con $\lambda_i$ cajas la fila $i$, justificadas a la izquierda. La caja de la fila $i$ y la columna $j$ es $(i,j)$.

**Definición 8.1** (tablas de Young). Una **tabla semiestándar** (*semistandard Young tableau*) de forma $\lambda$ es un llenado $T$ de las cajas de $\lambda$ con enteros positivos que **no bajan** a lo largo de cada fila y **suben estrictamente** a lo largo de cada columna. Su **contenido** (*content* o *weight*) es $\alpha=(\alpha_1,\alpha_2,\dots)$, donde $\alpha_i$ es el número de entradas iguales a $i$, y su monomio es $x^T=x_1^{\alpha_1}x_2^{\alpha_2}\cdots$. Una **tabla estándar** (*standard Young tableau*) de forma $\lambda\vdash n$ usa cada número $1,\dots,n$ una sola vez; $f^\lambda$ es el número de tablas estándar de forma $\lambda$. El **número de Kostka** $K_{\lambda\alpha}$ es el número de tablas semiestándar de forma $\lambda$ y contenido $\alpha$.

Con $\lambda=(3,2)$, la tabla de filas $1\,1\,2$ y $2\,3$ es semiestándar con contenido $(2,2,1)$ y monomio $x_1^2x_2^2x_3$. La de filas $1\,2\,4$ y $3\,5$ es estándar. En cambio, el llenado de filas $1\,2\,2$ y $2\,2$ no es semiestándar: en la segunda columna hay un $2$ sobre otro $2$, y las columnas deben subir estrictamente.

Las tablas estándar son un caso particular: con contenido $(1,1,\dots,1)$, filas y columnas suben estrictamente. Hay $f^{(3,2)}=5$: sus primeras filas son $123$, $124$, $125$, $134$ y $135$. En el [capítulo 9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html) se cuentan con la fórmula del gancho.

*Diagrama: **Qué es y qué no es una tabla.** Tres llenados de la forma $(3,2)$. El primero es semiestándar: las filas no bajan y las columnas suben. El segundo es estándar: usa $1,\dots,5$ una vez. El tercero falla en la segunda columna, donde un $2$ queda sobre otro $2$: las cajas rojas marcan la columna que no sube.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-1))

> **Laboratorio interactivo: Llena una tabla: elige la forma y el contenido y el laboratorio comprueba filas que no bajan y columnas que suben**
>
> Elige la forma y la entrada máxima $n$, y toca las cajas para cambiar sus números. Las cajas que rompen una regla se marcan en rojo. La lectura da el contenido y el monomio de tu tabla, dice si es estándar y compara el total de tablas de esa forma con la fórmula del contenido y los ganchos.
>
> Toca una caja para subir su número (después de n vuelve a 1).
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-lab-1

## La función de Schur como suma sobre tablas

**Definición 8.2** (función de Schur). La **función de Schur** (*Schur function*) de la partición $\lambda$ es

$$
s_\lambda=\sum_Tx^T,
$$

donde la suma recorre todas las tablas semiestándar $T$ de forma $\lambda$. Con $n$ variables, $s_\lambda(x_1,\dots,x_n)$ suma solo las tablas con entradas $\le n$, y es $0$ si $\ell(\lambda)>n$, porque una columna de $\ell(\lambda)$ cajas necesita $\ell(\lambda)$ números distintos.

Los casos extremos ya son conocidos. Una sola fila, $\lambda=(k)$, es una sucesión que no baja, es decir, un multiconjunto: $s_{(k)}=h_k$. Una sola columna es una sucesión que sube estrictamente, un subconjunto: $s_{(1^k)}=e_k$. Las Schur interpolan entre las completas y las elementales.

**Ejemplo 8.3** (s₂₁ en tres variables). Las tablas de forma $(2,1)$ con entradas $\le3$ son ocho. Las de contenido con un número repetido, como $1\,1$ sobre $2$ o $1\,2$ sobre $2$, dan los seis monomios de $m_{21}$, una tabla cada uno. Las de contenido $(1,1,1)$ son dos, $1\,2$ sobre $3$ y $1\,3$ sobre $2$. Por tanto

$$
s_{21}(x_1,x_2,x_3)=m_{21}+2m_{111}=e_1e_2-e_3.
$$

*Diagrama: **Las ocho tablas de $s_{21}(x_1,x_2,x_3)$.** Agrupadas por monomio: seis monomios del tipo $x_i^2x_j$ con una tabla cada uno, y el monomio $x_1x_2x_3$ con dos tablas. Debajo, la suma: $m_{21}+2m_{111}$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-2))

Si $\lambda\vdash n$, el coeficiente de $x_1x_2\cdots x_n$ en $s_\lambda$ cuenta las tablas con contenido $(1,\dots,1)$: es $f^\lambda$. Así las tablas estándar quedan dentro de la función de Schur como un coeficiente.

## Las Schur son simétricas: la involución de Bender-Knuth

La definición privilegia el orden $1<2<3<\cdots$: los números chicos van arriba a la izquierda. Por eso sorprende que $s_\lambda$ sea simétrica, es decir, que el número de tablas de contenido $(2,1,0)$ sea igual al de contenido $(0,1,2)$. Basta poder intercambiar el número de $i$ y de $i+1$, porque las transposiciones adyacentes generan $S_n$.

**Teorema 8.4** (Bender-Knuth). Para todo $i\ge1$ hay una involución $\beta_i$ del conjunto de tablas semiestándar de forma $\lambda$ que conserva la cantidad de cada número distinto de $i$ e $i+1$ e intercambia la cantidad de $i$ con la de $i+1$. En consecuencia, $K_{\lambda\alpha}=K_{\lambda\sigma\alpha}$ para toda permutación $\sigma$ del contenido, y $s_\lambda\in\Lambda$.

La idea: en cada columna, un $i$ con un $i+1$ debajo forman una pareja fija que no se toca. Lo que queda libre en cada fila es un bloque de $i$ seguido de un bloque de $i+1$, y se invierten sus tamaños.

**Demostración · [Teorema 8.4](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-bk).** Solo intervienen las cajas con $i$ o $i+1$. Una columna tiene a lo sumo un $i$ y un $i+1$, y si tiene los dos están uno sobre otro: a esa pareja se la llama **fija**. Las demás cajas con $i$ o $i+1$ son **libres**.

*En cada fila, las libres forman un bloque contiguo.* Los $i$ de una fila ocupan columnas consecutivas $a,\dots,b$, y los $i+1$ las siguientes $b+1,\dots,d$. Debajo de los $i$ hay números $>i$ que no bajan, así que los que valen $i+1$ forman un tramo inicial: los $i$ fijos están a la izquierda. Encima de los $i+1$ hay números $<i+1$ que no bajan, así que los que valen $i$ forman un tramo final: los $i+1$ fijos están a la derecha. Lo libre es un bloque del medio: $r$ cajas con $i$ seguidas de $s$ cajas con $i+1$.

*La regla.* $\beta_i$ cambia ese bloque por $s$ cajas con $i$ seguidas de $r$ con $i+1$, en cada fila. Las filas siguen sin bajar. En las columnas: si una caja libre pasa de $i$ a $i+1$, debajo no había un $i+1$ (si no, sería fija), así que había algo $\ge i+2$ o nada; arriba había algo $<i$. Si pasa de $i+1$ a $i$, arriba no había un $i$, así que había algo $<i$, y debajo algo $>i+1$. Las columnas siguen subiendo.

*Es una involución.* Las parejas fijas no cambian y las cajas libres siguen libres, porque una libre está sola en su columna entre los valores $i$, $i+1$. Aplicar $\beta_i$ dos veces devuelve $r$ y $s$ a su lugar.

*El contenido.* Cada pareja fija aporta un $i$ y un $i+1$; cada fila libre cambia $r$ $i$ y $s$ $(i+1)$ por $s$ y $r$. Así el número total de $i$ y el de $i+1$ se intercambian. Como $\beta_i$ es una biyección, $K_{\lambda\alpha}=K_{\lambda s_i\alpha}$, con $s_i$ la transposición de $i$ e $i+1$, y como las transposiciones adyacentes generan $S_n$ ([Álgebra abstracta](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html)), $K_{\lambda\alpha}$ solo depende de $\alpha$ ordenada.

∎

*Diagrama: **La involución de Bender-Knuth con $i=1$, paso a paso.** Una tabla de forma $(6,4,1)$. Primero se marcan las parejas fijas, un $1$ sobre un $2$. En la primera fila quedan libres tres $1$ y un $2$; se invierten los tamaños del bloque y quedan un $1$ y tres $2$. El contenido pasa de $(5,3,3)$ a $(3,5,3)$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-3))

> **Laboratorio interactivo: Bender-Knuth: aplica la involución a una tabla y mira cómo intercambia el número de 1 y de 2**
>
> Elige la forma, pide una tabla al azar y elige $i$. Las parejas fijas se ven en gris y los bloques libres en color. Al aplicar $\beta_i$ cambia cada bloque libre; la lectura compara el contenido antes y después y comprueba que aplicar dos veces devuelve la tabla.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-lab-2

Ahora que $s_\lambda$ es simétrica, su coeficiente en $m_\mu$ es $K_{\lambda\mu}$, y la matriz de Kostka tiene la misma forma triangular que la de las elementales en el capítulo 7, con el orden de dominancia.

**Proposición 8.5** (la matriz de Kostka es unitriangular)

$$
s_\lambda=m_\lambda+\sum_{\mu\triangleleft\lambda}K_{\lambda\mu}m_\mu.
$$

Es decir, $K_{\lambda\lambda}=1$ y $K_{\lambda\mu}\ne0$ solo si $\mu\trianglelefteq\lambda$. En consecuencia, las $s_\lambda$ con $\lambda\vdash n$ forman una base de $\Lambda^n$ sobre cualquier anillo.

**Demostración · [Proposición 8.5](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-kostka).** Sea $T$ de forma $\lambda$ y contenido $\mu$, con $\mu$ una partición. Las entradas $\le k$ forman un diagrama de Young dentro de $\lambda$ (filas que no bajan y columnas que suben), y como cada columna sube estrictamente, ese diagrama tiene a lo sumo $k$ filas. Por tanto $\mu_1+\cdots+\mu_k\le\lambda_1+\cdots+\lambda_k$, que es $\mu\trianglelefteq\lambda$. Si $\mu=\lambda$, las cotas son igualdades para todo $k$: los $1$ llenan la fila 1, los $2$ la fila 2, y así; hay una sola tabla. Una matriz unitriangular con entradas enteras tiene inversa entera.

∎

*Diagrama: **La matriz de Kostka en grado 4.** Filas $s_\lambda$ y columnas $m_\mu$, con las particiones de 4 ordenadas de $(4)$ a $(1^4)$. La diagonal es de unos y los ceros llenan el triángulo de abajo a la izquierda. A la derecha, las dos tablas de forma $(3,1)$ y contenido $(2,1,1)$ que dan $K_{31,211}=2$. La última columna es $f^\lambda$: $1,3,2,3,1$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-4))

Hay dos propiedades más que convierten a las Schur en la base central, y conviene conocerlas ya. Con el producto de Hall del capítulo 7 son **ortonormales**, $\langle s_\lambda,s_\mu\rangle=\delta_{\lambda\mu}$, y la involución las transpone, $\omega(s_\lambda)=s_{\lambda'}$. La segunda se prueba en la sección de Jacobi-Trudi; la primera equivale a la identidad de Cauchy $\sum_\lambda s_\lambda(x)s_\lambda(y)=\prod_{i,j}(1-x_iy_j)^{-1}$, que el [capítulo 9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html) demuestra con la correspondencia RSK.

## El cociente de alternantes de Jacobi

Antes de las tablas, las funciones de Schur se definieron como cocientes de determinantes. Un polinomio es **alternante** (*alternating*) si cambia de signo al intercambiar dos variables. El ejemplo básico es un determinante.

**Definición 8.6** (alternantes). Para un vector $\alpha=(\alpha_1,\dots,\alpha_n)$ de enteros $\ge0$, $a_\alpha(x_1,\dots,x_n)=\det\bigl(x_i^{\alpha_j}\bigr)_{1\le i,j\le n}$. Con $\delta=(n-1,n-2,\dots,1,0)$, $a_\delta=\prod_{i<j}(x_i-x_j)$ es el **determinante de Vandermonde** (*Vandermonde determinant*).

Intercambiar $x_i$ y $x_j$ intercambia dos filas del determinante, así que $a_\alpha$ cambia de signo; si $\alpha$ tiene dos coordenadas iguales, $a_\alpha=0$.

**Teorema 8.7** (Jacobi). Si $\ell(\lambda)\le n$,

$$
s_\lambda(x_1,\dots,x_n)=\frac{a_{\lambda+\delta}}{a_\delta}.
$$

Que el cociente sea un polinomio simétrico se ve directamente: $a_{\lambda+\delta}$ se anula al poner $x_i=x_j$, así que es divisible por cada $x_i-x_j$, que son primos entre sí en $K[x_1,\dots,x_n]$, y por tanto por $a_\delta$; el cociente de dos alternantes es simétrico. La igualdad con las tablas es más profunda: se obtiene de Jacobi-Trudi, que se prueba abajo, junto con una identidad de determinantes, o con una involución que cancela signos, como la del lema de la sección siguiente.

**Ejemplo 8.8** (dos variables). Con $n=2$, $\delta=(1,0)$. Para $\lambda=(k)$: $a_{(k+1,0)}/a_{(1,0)}=(x^{k+1}-y^{k+1})/(x-y)=x^k+x^{k-1}y+\cdots+y^k=h_k(x,y)$. Para $\lambda=(2,1)$: $a_{(3,1)}=x^3y-xy^3=xy(x-y)(x+y)$, y el cociente es $xy(x+y)=x^2y+xy^2$, que son las tablas $1\,1$ sobre $2$ y $1\,2$ sobre $2$.

*Diagrama: **El cociente de alternantes con $\lambda=(2,1)$ y dos variables.** Arriba, $\lambda+\delta=(3,1)$ y el determinante $a_{(3,1)}=x^3y-xy^3$; abajo, el de Vandermonde $a_{(1,0)}=x-y$. Su cociente es $x^2y+xy^2$, y a la derecha están las dos tablas de forma $(2,1)$ con entradas $\le2$ que dan esos dos monomios.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-5))

Esta es la forma en que Jacobi escribió estos cocientes en 1841, y la forma en que Issai Schur los usó en 1901 para describir los caracteres de las representaciones irreducibles del grupo $GL_n(\mathbb C)$: $s_\lambda(x_1,\dots,x_n)$ es la traza de una matriz diagonal con autovalores $x_i$ en la representación de tipo $\lambda$. Hermann Weyl generalizó la fórmula a todos los grupos de Lie compactos.

## El lema de Lindström-Gessel-Viennot

El lema de esta sección es una herramienta general: interpreta un determinante como un conteo de caminos que no se tocan. Bernt Lindström lo publicó en 1973 en el contexto de los matroides, e Ira Gessel y Gérard Viennot lo aplicaron en 1985 a tablas y particiones planas.

**Definición 8.9** (caminos con peso). Sea $G$ un grafo dirigido finito y **acíclico** (*acyclic*: sin ciclos dirigidos), con un peso $w(a)$ en cada arista $a$, tomado en un anillo conmutativo. El peso de un camino es el producto de los pesos de sus aristas, y $e(A,B)$ es la suma de los pesos de los caminos de $A$ a $B$ (con $e(A,A)=1$). Una familia de caminos es **sin cruces** (*non-intersecting*) si sus caminos no comparten ningún vértice.

**Lema 8.10** (Lindström-Gessel-Viennot). Sean $A_1,\dots,A_k$ y $B_1,\dots,B_k$ vértices de $G$. Entonces

$$
\det\bigl(e(A_i,B_j)\bigr)_{1\le i,j\le k}=\sum_{(\sigma,P)}\operatorname{sgn}(\sigma)\prod_{i=1}^kw(P_i),
$$

donde la suma recorre las permutaciones $\sigma\in S_k$ y las familias sin cruces $P=(P_1,\dots,P_k)$ con $P_i$ de $A_i$ a $B_{\sigma(i)}$. En particular, si la única $\sigma$ que admite familias sin cruces es la identidad, el determinante es la suma de los pesos de las familias sin cruces con $P_i$ de $A_i$ a $B_i$.

La idea: al expandir el determinante aparecen todas las familias, se crucen o no, cada una con el signo de su permutación. Las que se cruzan se emparejan intercambiando las colas en el primer cruce, que cambia el signo sin cambiar el peso, y se cancelan.

**Demostración · [Lema 8.10](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-lgv).** Por la fórmula de Leibniz, $\det=\sum_\sigma\operatorname{sgn}(\sigma)\prod_ie(A_i,B_{\sigma(i)})$, y al expandir cada $e(A_i,B_{\sigma(i)})$ queda la suma de $\operatorname{sgn}(\sigma)\prod_iw(P_i)$ sobre **todas** las familias $(\sigma,P)$, con cruces o sin ellos. Hay que ver que las familias con cruces suman $0$.

Para una familia con cruces, sea $i$ el menor índice tal que $P_i$ comparte un vértice con otro camino; sea $v$ el primer vértice de $P_i$ que está en otro camino, y sea $j$ el menor índice distinto de $i$ con $v\in P_j$. Se define la familia nueva cambiando las colas: $P_i'$ es $P_i$ hasta $v$ seguido de $P_j$ desde $v$, y $P_j'$ es $P_j$ hasta $v$ seguido de $P_i$ desde $v$. Los demás caminos no cambian.

*Mismo peso.* Las dos familias usan las mismas aristas, repartidas de otra manera.

*Signo opuesto.* Ahora $P_i'$ termina en $B_{\sigma(j)}$ y $P_j'$ en $B_{\sigma(i)}$: la permutación nueva es $\sigma\circ(i\ j)$, de signo opuesto.

*Es una involución.* El conjunto de vértices cubiertos por los caminos distintos de los de índice $i$ y $j$ no cambió, y los caminos de índice menor que $i$ siguen sin tocar a nadie. El tramo de $P_i'$ antes de $v$ es el de $P_i$, cuyos vértices no estaban en otros caminos; tampoco están en la cola nueva, porque en un grafo acíclico un camino no repite vértices. Así, en la familia nueva se eligen los mismos $i$, $v$ y $j$, y cambiar las colas otra vez devuelve la familia original.

Las familias con cruces quedan emparejadas con pesos iguales y signos opuestos, y su suma es $0$.

∎

**Ejemplo 8.11** (dos caminos en la cuadrícula). En la cuadrícula con pasos al este y al norte, sean $A_1=(0,0)$, $A_2=(2,0)$, $B_1=(2,3)$ y $B_2=(4,3)$. El número de caminos de $(a,b)$ a $(c,d)$ es $\binom{(c-a)+(d-b)}{c-a}$, así que la matriz es $\begin{pmatrix}10&35\\1&10\end{pmatrix}$ y su determinante, $100-35=65$. Un par de caminos que no se tocan va siempre de $A_1$ a $B_1$ y de $A_2$ a $B_2$, porque en el plano dos caminos que se cruzan comparten un vértice. Hay $10\cdot10=100$ pares de esa forma, $35$ de ellos se tocan, y esos $35$ se emparejan con los $35\cdot1$ pares que van de $A_1$ a $B_2$ y de $A_2$ a $B_1$. Quedan $65$ pares sin cruces.

*Diagrama: **Contar con un determinante.** La cuadrícula de $(0,0)$ a $(4,3)$ con $A_1$, $A_2$ abajo y $B_1$, $B_2$ arriba, y un par de caminos sin cruces. A la derecha, la matriz de conteos $e(A_i,B_j)$ y su determinante, $10\cdot10-35\cdot1=65$, que es el número de pares sin cruces.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-6))

*Diagrama: **El intercambio de colas en el primer cruce.** A la izquierda, un par que va de $A_1$ a $B_1$ y de $A_2$ a $B_2$ y se toca en el vértice $v=(2,1)$. A la derecha, el mismo par con las colas cambiadas desde $v$: ahora va de $A_1$ a $B_2$ y de $A_2$ a $B_1$. Las aristas son las mismas, el signo de la permutación cambia y los dos términos se cancelan en el determinante.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-7))

> **Laboratorio interactivo: Caminos sin cruces: elige puntos de partida y llegada en la red y mira el determinante contar exactamente las familias que no se tocan**
>
> Elige el tamaño de la cuadrícula, el número de caminos y dónde empieza y termina cada uno. El laboratorio calcula la matriz de conteos y su determinante, cuenta por fuerza bruta las familias sin cruces y dibuja una; con «Otra familia» las recorres.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-lab-3

> **Laboratorio interactivo: La cancelación de LGV: toma una familia de caminos que se cruzan y mira cómo el intercambio en el primer cruce la empareja con otra de signo opuesto**
>
> Pide un par de caminos que se toquen. Se marca el primer vértice compartido del camino 1; al tocar «Intercambiar las colas» los dos caminos cambian de destino y la permutación cambia de signo. La lectura comprueba con los conteos que los pares con cruce de los dos tipos son la misma cantidad.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-lab-4

## La identidad de Jacobi-Trudi como corolario

Ahora el lema se aplica a una red donde los caminos son filas de tablas.

**Corolario 8.12** (Jacobi-Trudi). Para $\lambda$ con $\ell$ partes, con $h_0=1$ y $h_k=0$ si $k<0$,

$$
s_\lambda=\det\bigl(h_{\lambda_i-i+j}\bigr)_{1\le i,j\le\ell}.\tag{8.1}
$$

La idea: un camino en la cuadrícula que sube de la altura $1$ a la $n$ y da $m$ pasos al este anota $m$ alturas que no bajan, como una fila de una tabla; varios caminos que no se tocan son filas cuyas columnas suben.

**Demostración · [Corolario 8.12](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-jt).** Basta probarlo con $n$ variables, para todo $n$. Sea $G$ la cuadrícula $\mathbb Z\times\{1,\dots,n\}$ con pasos al norte de peso $1$ y pasos al este de peso $x_y$, donde $y$ es la altura del paso. Un camino de $(a,1)$ a $(b,n)$ da $b-a$ pasos al este a alturas $1\le y_1\le\cdots\le y_{b-a}\le n$, y cada sucesión así sale de un solo camino; por tanto $e\bigl((a,1),(b,n)\bigr)=h_{b-a}(x_1,\dots,x_n)$.

Sean $A_i=(-i,1)$ y $B_j=(\lambda_j-j,n)$ para $1\le i,j\le\ell$. Entonces $e(A_i,B_j)=h_{\lambda_j-j+i}$, y la matriz es la traspuesta de la de [(8.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#eq:c08-jt), con el mismo determinante. Los $A_i$ están en la recta de abajo, de derecha a izquierda, y los $B_j$ en la de arriba en el mismo orden; si $\sigma\ne\mathrm{id}$, hay $i<j$ con $\sigma(i)>\sigma(j)$ y los caminos de $A_i$ y $A_j$ se cruzan en el plano, así que comparten un vértice. Por [Lema 8.10](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-lgv), el determinante es la suma de los pesos de las familias sin cruces con $P_i$ de $A_i$ a $B_i$.

A una familia así se le asocia el llenado $T$ de $\lambda$ cuya fila $i$ son las alturas de los $\lambda_i$ pasos al este de $P_i$, de izquierda a derecha. Las filas no bajan. El $k$-ésimo paso al este de $P_i$ termina en la columna $x=k-i$, desde donde $P_i$ sube hasta la altura de su paso siguiente; el $k$-ésimo paso al este de $P_{i+1}$ llega a la columna $x=k-i-1$, la misma en la que $P_i$ subía desde $T(i,k-1)$ hasta $T(i,k)$. Comparando columna por columna, de izquierda a derecha, $P_i$ y $P_{i+1}$ no se tocan si y solo si $T(i+1,k)>T(i,k)$ para todo $k\le\lambda_{i+1}$: el camino de abajo entra en cada columna por encima de donde la deja el de arriba. Los caminos no consecutivos quedan separados por los intermedios. Así las familias sin cruces corresponden a las tablas semiestándar de forma $\lambda$ con entradas $\le n$, y el peso de la familia es $x^T$. El determinante es $s_\lambda(x_1,\dots,x_n)$.

∎

*Diagrama: **Una tabla son caminos que no se cruzan.** La tabla de forma $(3,2)$ con filas $1\,1\,3$ y $2\,3$, con $n=3$. La fila 1 es el camino de $A_1=(-1,1)$ a $B_1=(2,3)$, con pasos al este a alturas $1,1,3$; la fila 2 es el camino de $A_2=(-2,1)$ a $B_2=(0,3)$, con pasos al este a alturas $2,3$. Los caminos no se tocan porque cada columna de la tabla sube.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-8))

Con $\lambda=(2,1)$ la identidad da $s_{21}=\det\begin{pmatrix}h_2&h_3\\h_0&h_1\end{pmatrix}=h_2h_1-h_3$; en tres variables, $h_{21}-h_3=(m_3+2m_{21}+3m_{111})-(m_3+m_{21}+m_{111})=m_{21}+2m_{111}$, como en el ejemplo de $s_{21}$. Con $\lambda=(2,2)$, $s_{22}=h_2^2-h_1h_3$.

La misma red con otra regla de pesos (pasos al este que no pueden repetir altura) da la versión dual, que se enuncia sin demostración: $s_{\lambda'}=\det\bigl(e_{\lambda_i-i+j}\bigr)$. Aplicando $\omega$ a [(8.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#eq:c08-jt), que cambia cada $h$ por la $e$ del mismo índice, se obtiene el determinante de la versión dual.

**Corolario 8.13** (ω transpone). $\omega(s_\lambda)=s_{\lambda'}$ para toda partición $\lambda$.

**Demostración · [Corolario 8.13](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-omega).** $\omega(s_\lambda)=\det\bigl(\omega(h_{\lambda_i-i+j})\bigr)=\det\bigl(e_{\lambda_i-i+j}\bigr)=s_{\lambda'}$, por [(8.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#eq:c08-jt), porque $\omega$ es un homomorfismo de anillos con $\omega(h_k)=e_k$, y por la versión dual.

∎

Con una fila y una columna se recupera lo conocido: $\omega(h_k)=\omega(s_{(k)})=s_{(1^k)}=e_k$.

## La regla de Pieri y la de Littlewood-Richardson

Como las Schur son una base, el producto de dos de ellas es una combinación de Schur. Lo notable es que los coeficientes son enteros $\ge0$ que cuentan algo. El caso más sencillo es multiplicar por una completa.

**Definición 8.14** (formas sesgadas y franjas). Si el diagrama de $\mu$ está contenido en el de $\lambda$, la **forma sesgada** (*skew shape*) $\lambda/\mu$ son las cajas de $\lambda$ que no están en $\mu$. Es una **franja horizontal** (*horizontal strip*) si no tiene dos cajas en una misma columna, y una **franja vertical** si no tiene dos en una misma fila.

**Teorema 8.15** (regla de Pieri)

$$
s_\mu\,h_k=\sum_\lambda s_\lambda,\qquad s_\mu\,e_k=\sum_\nu s_\nu,
$$

donde $\lambda$ recorre las particiones tales que $\lambda/\mu$ es una franja horizontal de $k$ cajas, y $\nu$ aquellas tales que $\nu/\mu$ es una franja vertical de $k$ cajas.

La segunda igualdad sale de la primera aplicando $\omega$ y el corolario anterior, porque transponer cambia franjas horizontales por verticales. La primera se prueba con la inserción de Schensted del [capítulo 9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html), o con el lema de las secciones anteriores; aquí se usa.

**Ejemplo 8.16** (s₂₁ por h₂). A $(2,1)$ se le pueden agregar dos cajas sin poner dos en una misma columna de cuatro maneras: las dos en la fila 1, que da $(4,1)$; una en la fila 1 y otra en la 2, que da $(3,2)$; una en la fila 1 y otra en una fila nueva, $(3,1,1)$; o una en la fila 2 y otra en una fila nueva, $(2,2,1)$. Agregar las dos en la columna 1, para formar $(2,1,1,1)$, no vale. Por tanto

$$
s_{21}h_2=s_{41}+s_{32}+s_{311}+s_{221}.
$$

*Diagrama: **La regla de Pieri con $s_{21}h_2$.** El diagrama de $(2,1)$ en gris y, a su lado, las cuatro formas que salen de agregar una franja horizontal de dos cajas, con las cajas nuevas en color. Abajo, la forma $(2,1,1,1)$ tachada: sus dos cajas nuevas están en la misma columna.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-9))

> **Laboratorio interactivo: La regla de Pieri: agrega una franja horizontal de cajas a un diagrama y mira todas las formas que salen**
>
> Elige la forma $\mu$, el número $k$ de cajas y si la franja es horizontal (producto por $h_k$) o vertical (producto por $e_k$). El laboratorio dibuja todas las formas que salen, con las cajas nuevas en color, y comprueba la regla evaluando las dos sumas con la fórmula del contenido y los ganchos.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-lab-5

Aplicar Pieri una y otra vez explica los números de Kostka desde el otro lado.

**Corolario 8.17** (las completas en las Schur). $h_\mu=\sum_\lambda K_{\lambda\mu}\,s_\lambda$ para toda partición $\mu$.

**Demostración · [Corolario 8.17](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-h-en-s).** $h_\mu=1\cdot h_{\mu_1}h_{\mu_2}\cdots$. Por [Teorema 8.15](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-pieri), multiplicar por $h_{\mu_1}$, luego por $h_{\mu_2}$, y así, agrega franjas horizontales de $\mu_1$, $\mu_2$, … cajas. Escribir $1$ en las cajas de la primera franja, $2$ en las de la segunda, etc., da una tabla semiestándar de contenido $\mu$: las filas no bajan porque cada franja se agrega a la derecha, y las columnas suben porque una franja no tiene dos cajas en una columna. Recíprocamente, en una tabla semiestándar las cajas con $i$ forman una franja horizontal sobre las cajas con números menores. Así el coeficiente de $s_\lambda$ cuenta las tablas de forma $\lambda$ y contenido $\mu$.

∎

Juntando con $s_\lambda=\sum_\mu K_{\lambda\mu}m_\mu$ y con $\langle h_\mu,m_\nu\rangle=\delta_{\mu\nu}$, se obtiene $\langle h_\mu,s_\lambda\rangle=K_{\lambda\mu}$ de dos maneras, que es lo que se espera de una base ortonormal.

El producto de dos Schur cualesquiera tiene una regla del mismo tipo, más difícil de enunciar. Una palabra es **de retícula** (*lattice word* o *Yamanouchi word*) si cada uno de sus prefijos tiene al menos tantos $1$ como $2$, al menos tantos $2$ como $3$, y así.

**Teorema 8.18** (regla de Littlewood-Richardson). $s_\mu\,s_\nu=\sum_\lambda c^\lambda_{\mu\nu}\,s_\lambda$, donde el **coeficiente de Littlewood-Richardson** (*Littlewood-Richardson coefficient*) $c^\lambda_{\mu\nu}$ es el número de tablas semiestándar de forma sesgada $\lambda/\mu$ y contenido $\nu$ cuya lectura de derecha a izquierda, fila por fila de arriba abajo, es una palabra de retícula.

La regla la enunciaron Dudley Littlewood y Archibald Richardson en 1934; las primeras demostraciones completas, de Schützenberger y de Thomas, llegaron en los años setenta.

**Ejemplo 8.19** (s₂₁ al cuadrado)

$$
s_{21}\,s_{21}=s_{42}+s_{411}+s_{33}+2s_{321}+s_{3111}+s_{222}+s_{2211}.
$$

El coeficiente $2$ de $s_{321}$: la forma sesgada $(3,2,1)/(2,1)$ tiene tres cajas sueltas, una por fila, y hay que llenarlas con dos $1$ y un $2$. La lectura es la caja de la fila 1, luego la de la fila 2 y luego la de la fila 3; las lecturas $112$ y $121$ son de retícula y $211$ no. Una comprobación: con $\lambda\vdash6$, $f^{21}\cdot f^{21}\cdot\binom63=2\cdot2\cdot20=80$ debe ser $\sum c^\lambda f^\lambda=9+10+5+2\cdot16+10+5+9=80$.

*Diagrama: **Littlewood-Richardson con $s_{21}s_{21}$.** Las siete formas que aparecen, cada una con $(2,1)$ en gris y la parte sesgada llenada con tablas de Littlewood-Richardson. Solo $(3,2,1)$ admite dos llenados, con lecturas $1\,1\,2$ y $1\,2\,1$; por eso su coeficiente es $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-10))

La comprobación del ejemplo usa la dimensión: el coeficiente de $x_1\cdots x_6$ en $s_\mu s_\nu$ es $\binom63f^\mu f^\nu$, porque se eligen qué tres índices van al primer factor. Los coeficientes $c^\lambda_{\mu\nu}$ aparecen en muchas partes: son las multiplicidades al descomponer el producto tensorial de dos representaciones irreducibles de $GL_n$, los números de intersección de las variedades de Schubert en la grassmanniana y las condiciones de la conjetura de Horn sobre autovalores de sumas de matrices hermitianas, que Allen Knutson y Terence Tao probaron en 1999 con un modelo de «panales».

### Práctica (en la terminal): Contar tablas y comparar con la fórmula del contenido y los ganchos

Vas a generar todas las tablas semiestándar de una forma con entradas $\le n$, contarlas y comparar con la fórmula de Stanley $s_\lambda(1,\dots,1)=\prod_{u}\frac{n+c(u)}{h(u)}$, donde $c(u)=j-i$ es el contenido de la caja $u=(i,j)$ y $h(u)$ su gancho (las cajas a su derecha, debajo y ella misma). Usa la carpeta `combinatoria-algebraica` del capítulo 7; si no la tienes, créala como allí.

```
# Windows
cd $HOME\combinatoria-algebraica
.venv\Scripts\activate

# macOS y Linux
cd ~/combinatoria-algebraica
source .venv/bin/activate
```

1. Guarda este programa como `schur.py`.

```
"""Funciones de Schur: tablas semiestándar contadas una por una y con la fórmula del contenido y los ganchos."""
from fractions import Fraction
from math import prod

from sympy import expand, symbols
from sympy.polys.polyfuncs import symmetrize

def tablas(forma, n):
    """Genera las tablas semiestándar de la forma dada con entradas 1..n (filas que no bajan, columnas que suben)."""
    casillas = [(i, j) for i, fila in enumerate(forma) for j in range(fila)]
    T = {}

    def llenar(k):
        if k == len(casillas):
            yield [[T[(i, j)] for j in range(fila)] for i, fila in enumerate(forma)]
            return
        i, j = casillas[k]
        minimo = max(T[(i, j - 1)] if j else 1, T[(i - 1, j)] + 1 if i else 1)
        for v in range(minimo, n + 1):
            T[(i, j)] = v
            yield from llenar(k + 1)

    yield from llenar(0)

def contenido_y_ganchos(forma, n):
    """La fórmula de Stanley: producto de (n + contenido) / gancho sobre las casillas."""
    conj = [sum(1 for f in forma if f > j) for j in range(forma[0])]
    r = Fraction(1)
    for i, fila in enumerate(forma):
        for j in range(fila):
            gancho = (fila - j) + (conj[j] - i) - 1
            r *= Fraction(n + j - i, gancho)
    return r

for forma in [(2, 1), (3, 2), (3, 2, 1), (4, 2, 1), (2, 2, 2)]:
    fila = []
    for n in (2, 3, 4, 5):
        directo = sum(1 for _ in tablas(forma, n))
        fila.append(f"n={n}: {directo} = {contenido_y_ganchos(forma, n)}")
    print(forma, "  ".join(fila))

x = symbols("x1:4")
s21 = expand(sum(prod(x[v - 1] for fila in T for v in fila) for T in tablas((2, 1), 3)))
print("s_21(x1, x2, x3) =", s21)
print("en las elementales:", symmetrize(s21, formal=True)[:2])
```

2. Córrelo:

```
# Windows
python schur.py

# macOS y Linux
python3 schur.py
```

En esta máquina, la salida fue:

```
(2, 1) n=2: 2 = 2  n=3: 8 = 8  n=4: 20 = 20  n=5: 40 = 40
(3, 2) n=2: 2 = 2  n=3: 15 = 15  n=4: 60 = 60  n=5: 175 = 175
(3, 2, 1) n=2: 0 = 0  n=3: 8 = 8  n=4: 64 = 64  n=5: 280 = 280
(4, 2, 1) n=2: 0 = 0  n=3: 15 = 15  n=4: 140 = 140  n=5: 700 = 700
(2, 2, 2) n=2: 0 = 0  n=3: 1 = 1  n=4: 10 = 10  n=5: 50 = 50
s_21(x1, x2, x3) = x1**2*x2 + x1**2*x3 + x1*x2**2 + 2*x1*x2*x3 + x1*x3**2 + x2**2*x3 + x2*x3**2
en las elementales: (s1*s2 - s3, 0)
```

**Qué observar:** el conteo directo y la fórmula coinciden siempre, también cuando dan $0$: con $n=2$ no caben columnas de tres cajas, y la fórmula lo detecta porque la caja $(3,1)$ tiene contenido $-2$ y $n+c=0$. La última línea muestra que $s_{21}(x_1,x_2,x_3)$ es simétrico (resto $0$, como garantiza Bender-Knuth) y que vale $e_1e_2-e_3$.

> **En la práctica.** **Las funciones de Schur en el software, la física y la computación cuántica.** SageMath trae la base de Schur en `SymmetricFunctions(QQ).schur()`, con productos, $\omega$ y cambios de base; los coeficientes de Littlewood-Richardson se calculan con la biblioteca `lrcalc` de Anders Buch, que tiene interfaz para Python. En física, $s_\lambda(x_1,\dots,x_n)$ es el carácter de una representación de $U(n)$ o $GL_n$, y la regla de Littlewood-Richardson dice cómo se descompone el producto de dos sistemas con esas simetrías; la dualidad de Schur-Weyl la conecta con el grupo simétrico. En información cuántica, la **transformada de Schur** (*Schur transform*), con circuitos eficientes desde el trabajo de Bacon, Chuang y Harrow (2006), separa un estado de $n$ qubits según esa dualidad y se usa en estimación de espectros y compresión. En probabilidad, la **medida de Schur** de Okounkov (2001) asigna a cada $\lambda$ un peso proporcional a $s_\lambda(x)s_\lambda(y)$ y aparece en modelos de crecimiento aleatorio de superficies y en las fluctuaciones de la subsucesión creciente más larga del [capítulo 9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html). Y el lema de Lindström-Gessel-Viennot se usa en física estadística para contar teselados por rombos y particiones planas como familias de caminos.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Lista las tablas semiestándar de forma $(2,2)$ con entradas $\le3$ y escribe $s_{22}(x_1,x_2,x_3)$ en la base monomial.

**Pista.** La primera fila no puede tener un $3$ en la segunda caja si la de abajo debe ser mayor. Son seis tablas.

**Solución.** Las tablas (fila de arriba / fila de abajo) son $11/22$, $11/23$, $11/33$, $12/23$, $12/33$ y $22/33$. Las de contenido de tipo $(2,2)$ son $11/22$, $11/33$, $22/33$; las de tipo $(2,1,1)$, una por monomio: $11/23$ da $x_1^2x_2x_3$, $12/23$ da $x_1x_2^2x_3$ y $12/33$ da $x_1x_2x_3^2$. Así $s_{22}(x_1,x_2,x_3)=m_{22}+m_{211}$; la $m_{1111}$ no aparece porque con tres variables es $0$.

**Ejercicio 8.2** ★☆☆. Calcula $f^\lambda$ para las cinco particiones de $4$ y comprueba que $\sum_{\lambda\vdash4}(f^\lambda)^2=24$.

**Pista.** Es la última columna de la matriz de Kostka en grado 4. Para $(2,2)$, el $1$ va arriba a la izquierda y el $4$ abajo a la derecha.

**Solución.** $f^{(4)}=1$, $f^{(3,1)}=3$ (el número debajo del $1$ es $2$, $3$ o $4$), $f^{(2,2)}=2$ ($12/34$ y $13/24$), $f^{(2,1,1)}=3$ y $f^{(1^4)}=1$. Y $1+9+4+9+1=24=4!$. El [capítulo 9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html) explica por qué con RSK.

**Ejercicio 8.3** ★★☆. Aplica $\beta_1$ y $\beta_2$ a la tabla de filas $1\,1\,2$ y $2\,3$ y comprueba qué pasa con el contenido.

**Pista.** Para $\beta_1$, el $1$ de la caja $(1,1)$ tiene un $2$ debajo. Para $\beta_2$, mira qué hay encima del $3$ de la segunda fila.

**Solución.** Contenido inicial $(2,2,1)$. Con $\beta_1$: la pareja fija es la columna 1; en la fila 1 quedan libres un $1$ (columna 2, con un $3$ debajo) y un $2$ (columna 3), y $r=s=1$: la tabla no cambia, lo que cuadra con que el contenido ya tiene tantos $1$ como $2$. Con $\beta_2$: no hay parejas fijas (encima del $3$ hay un $1$). En la fila 1 hay un $2$ libre y ningún $3$: pasa a ser $3$. En la fila 2 hay un $2$ y un $3$ libres: no cambian. Queda $1\,1\,3$ sobre $2\,3$, con contenido $(2,1,2)$.

**Ejercicio 8.4** ★★☆. Comprueba la identidad de Jacobi-Trudi para $\lambda=(2,2)$ con las expansiones en monomiales de grado 4 del capítulo 7: $h_{22}=m_4+2m_{31}+3m_{22}+4m_{211}+6m_{1111}$ y $h_{31}=m_4+2m_{31}+2m_{22}+3m_{211}+4m_{1111}$.

**Pista.** La identidad dice $s_{22}=h_2^2-h_1h_3=h_{22}-h_{31}$. Compara con la fila de $(2,2)$ de la matriz de Kostka.

**Solución.** $h_{22}-h_{31}=m_{22}+m_{211}+2m_{1111}$. La fila de $(2,2)$ en la matriz de Kostka es $0,0,1,1,2$: coincide, y $K_{22,1111}=f^{22}=2$.

**Ejercicio 8.5** ★★☆. Con dos variables, prueba que $s_{(a,b)}(x,y)=(xy)^b\,h_{a-b}(x,y)$ de dos maneras: con las tablas y con el cociente de alternantes.

**Pista.** En una tabla de dos filas con entradas $1$ y $2$, la segunda fila solo puede tener $2$, y encima de cada uno debe haber un $1$.

**Solución.** *Tablas:* la fila 2 tiene $b$ cajas con $2$; encima, las primeras $b$ cajas de la fila 1 tienen $1$. Las otras $a-b$ cajas de la fila 1 forman una sucesión que no baja de $1$ y $2$: un monomio de $h_{a-b}(x,y)$. El peso total es $(xy)^b$ por ese monomio. *Alternantes:* $a_{(a+1,b)}=x^{a+1}y^b-x^by^{a+1}=(xy)^b(x^{a-b+1}-y^{a-b+1})$, y al dividir entre $x-y$ queda $(xy)^bh_{a-b}(x,y)$.

**Ejercicio 8.6** ★★☆. Usa la regla de Pieri para escribir $s_1^3=h_1^3$ en la base de Schur y deduce que el coeficiente de $s_\lambda$ en $s_1^n$ es $f^\lambda$.

**Pista.** Cada multiplicación por $h_1$ agrega una caja en cualquier esquina posible. Una sucesión de formas que crecen de a una caja es una tabla estándar.

**Solución.** $s_1h_1=s_2+s_{11}$; $s_2h_1=s_3+s_{21}$ y $s_{11}h_1=s_{21}+s_{111}$, así que $s_1^3=s_3+2s_{21}+s_{111}$. En general, el coeficiente de $s_\lambda$ en $s_1^n$ cuenta las maneras de construir $\lambda$ agregando una caja a la vez; numerar las cajas en el orden en que se agregan da una tabla estándar, y al revés. Es $f^\lambda$, y en grado 3 da $1,2,1$.

**Ejercicio 8.7** ★★★. Demuestra que $f^{(n,n)}$ es el número de Catalan $C_n=\frac1{n+1}\binom{2n}n$.

**Pista.** Lee los números $1,2,\dots,2n$ en orden: si el número está en la fila 1, da un paso hacia arriba; si está en la fila 2, uno hacia abajo.

**Solución.** La regla de la pista da un camino de $2n$ pasos, $n$ arriba y $n$ abajo. La condición de columnas que suben dice que el $k$-ésimo número de la fila 2 es mayor que el $k$-ésimo de la fila 1: en cada momento se han leído al menos tantos números de la fila 1 como de la fila 2, es decir, el camino nunca baja del eje. Esos son los caminos de Dyck, contados por $C_n$ ([capítulo 3](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html)), y la correspondencia es biyectiva porque el camino dice en qué fila está cada número.

**Ejercicio 8.8** ★★★. Prueba que $h_k(1,q,q^2,\dots,q^{n-1})$ es el coeficiente gaussiano $\binom{n+k-1}{k}_q$.

**Pista.** Un monomio de $h_k$ evaluado en $x_i=q^{i-1}$ es $q^{a_1+\cdots+a_k}$ con $0\le a_1\le\cdots\le a_k\le n-1$. Usa las particiones en una caja del [capítulo 5](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html).

**Solución.** $h_k(1,q,\dots,q^{n-1})=\sum q^{a_1+\cdots+a_k}$ sobre las sucesiones $0\le a_1\le\cdots\le a_k\le n-1$. Leídas de mayor a menor, son las particiones con a lo sumo $k$ partes, cada una $\le n-1$: las que caben en una caja de $k\times(n-1)$. Su función generatriz es $\binom{k+n-1}{k}_q$.

## Con la IA

### Prompt para la IA: Bender-Knuth con mis tablas

```
Dame una tabla semiestándar de forma $(5,3,2)$ con entradas hasta $4$ y pídeme aplicar $\beta_2$. No me des el resultado: pregúntame primero cuáles son las parejas fijas, después cuáles son los bloques libres de cada fila, y al final revisa mi tabla resultante, sus columnas y su contenido.
```

### Prompt para la IA: Jacobi-Trudi con una forma nueva

```
Quiero comprobar la identidad de Jacobi-Trudi para $\lambda=(3,1,1)$. Ayúdame a armar la matriz de $3\times3$ de funciones completas, a expandir su determinante y a escribir el resultado en la base monomial con tres variables. Luego pídeme contar a mano las tablas de esa forma con entradas $\le3$ para comparar, sin darme la lista.
```

## La idea clave

Un determinante con signos alternos cuenta configuraciones que no se cruzan: los cruces se cancelan de a pares.

## Pruébate

### Pruébate

- **¿Qué condiciones cumple una tabla semiestándar?**
  Respuesta: Las entradas no bajan a lo largo de cada fila y suben estrictamente a lo largo de cada columna.
- **¿Qué son $s_{(k)}$ y $s_{(1^k)}$?**
  Respuesta: $h_k$ y $e_k$: una fila es un multiconjunto y una columna, un subconjunto.
- **¿Qué hace la involución de Bender-Knuth $\beta_i$?**
  Respuesta: Deja fijas las parejas de $i$ sobre $i+1$ e invierte, en cada fila, los tamaños del bloque libre de $i$ y del de $i+1$; así intercambia el número de $i$ y de $i+1$.
- **¿Por qué las $s_\lambda$ son una base de $\Lambda^n$?**
  Respuesta: Porque $s_\lambda=m_\lambda+\sum_{\mu\triangleleft\lambda}K_{\lambda\mu}m_\mu$: la matriz de Kostka es unitriangular.
- **¿Qué dice el lema de Lindström-Gessel-Viennot?**
  Respuesta: Que $\det(e(A_i,B_j))$ es la suma con signo de las familias de caminos sin vértices comunes; si solo la identidad las admite, las cuenta.
- **¿Qué dice la identidad de Jacobi-Trudi?**
  Respuesta: $s_\lambda=\det(h_{\lambda_i-i+j})$.
- **¿Qué formas aparecen en $s_\mu h_k$?**
  Respuesta: Las $\lambda$ tales que $\lambda/\mu$ es una franja horizontal de $k$ cajas, cada una con coeficiente $1$.
- **¿Cuánto vale el coeficiente de $s_{321}$ en $s_{21}^2$?**
  Respuesta: $2$, por las dos tablas de Littlewood-Richardson de forma $(3,2,1)/(2,1)$ y contenido $(2,1)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el cálculo de Schubert y por qué el anillo de cohomología de la grassmanniana es un cociente de $\Lambda$ en el que las clases de Schubert son funciones de Schur?
   Pista: busca «Schubert calculus Grassmannian cohomology Schur functions».
2. ¿Qué es el *jeu de taquin* de Schützenberger y cómo convierte una tabla de forma sesgada en una de forma normal?
   Pista: busca «jeu de taquin rectification».
3. ¿Qué dice la fórmula de caracteres de Weyl para un grupo de Lie compacto y por qué el cociente de alternantes es su caso para $U(n)$?
   Pista: busca «Weyl character formula unitary group».
4. ¿Qué son las particiones planas y cómo se cuentan con familias de caminos sin cruces, hasta llegar a la fórmula de MacMahon?
   Pista: busca «plane partitions MacMahon formula Lindström Gessel Viennot».
5. ¿Qué probaron Knutson y Tao sobre los coeficientes de Littlewood-Richardson con su modelo de panales (*honeycombs*), y qué es la propiedad de saturación?
   Pista: busca «Knutson Tao saturation honeycomb».

## Para saber más

### Para saber más

- [Schur polynomial](https://en.wikipedia.org/wiki/Schur_polynomial) · definiciones por tablas y por alternantes, Jacobi-Trudi y propiedades, en inglés
- [Lindström–Gessel–Viennot lemma](https://en.wikipedia.org/wiki/Lindstr%C3%B6m%E2%80%93Gessel%E2%80%93Viennot_lemma) · el enunciado, la demostración y aplicaciones, en inglés
- [Littlewood–Richardson rule](https://en.wikipedia.org/wiki/Littlewood%E2%80%93Richardson_rule) · la regla, ejemplos e historia, en inglés
- [Young tableau](https://en.wikipedia.org/wiki/Young_tableau) · tablas estándar y semiestándar, la fórmula del gancho y sus usos, en inglés
- [lrcalc](https://pypi.org/project/lrcalc/) · la biblioteca de Anders Buch para coeficientes de Littlewood-Richardson, con interfaz para Python, en inglés
