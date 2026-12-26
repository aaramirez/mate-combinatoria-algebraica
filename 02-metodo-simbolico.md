---
titulo: "El método simbólico: clases combinatorias y funciones generatrices"
curso: "Combinatoria algebraica"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El método simbólico: clases combinatorias y funciones generatrices

*Para contar las composiciones de un número, las particiones, los collares, las permutaciones o los grafos conexos no hace falta inventar un argumento distinto cada vez. Basta describir cómo se arma cada objeto con piezas más simples: una sucesión de partes, un conjunto de ciclos, un conjunto de componentes conexas. Cada construcción tiene su operación de series, y la descripción se traduce sola en una ecuación. Este capítulo arma ese diccionario, con etiquetas y sin ellas, y lo usa para contar permutaciones por ciclos, particiones de conjuntos y grafos conexos con un logaritmo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Clases combinatorias: objetos con tamaño

El [capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html) construyó el anillo de las series formales. Este capítulo responde a la pregunta de cómo se llega a la serie desde los objetos. En Matemáticas discretas cada función generadora salía de un argumento propio: una recurrencia, un producto de monedas, una ecuación para Catalan. El **método simbólico** (*symbolic method*), sistematizado por Philippe Flajolet y Robert Sedgewick en *Analytic Combinatorics* (2009) a partir de ideas de Pólya, Joyal y la escuela francesa, cambia el orden: primero se describe **cómo está hecho** cada objeto y después la descripción se traduce en una ecuación, sin pensar.

> **Imagínalo así.** Una especificación es una receta escrita con pocos verbos: «una sucesión de», «un conjunto de», «un ciclo de», «una cosa o la otra», «una cosa y luego la otra». Cada verbo tiene su equivalente en el álgebra de series, como cada palabra de un idioma tiene su traducción en un diccionario. Quien escribe la receta en el idioma de los objetos obtiene, palabra por palabra, la ecuación en el idioma de las series.

**Definición 2.1** (clase combinatoria). Una **clase combinatoria** (*combinatorial class*) es un conjunto $\mathcal A$ con una función **tamaño** (*size*) $|\cdot|\colon\mathcal A\to\mathbb N$ tal que, para cada $n$, el conjunto $\mathcal A_n$ de objetos de tamaño $n$ es finito. Su **sucesión de conteo** es $a_n=|\mathcal A_n|$ y su **función generatriz ordinaria** (*ordinary generating function*, OGF) es

$$
A(x)=\sum_{\alpha\in\mathcal A}x^{|\alpha|}=\sum_{n\ge0}a_nx^n.\tag{2.1}
$$

Dos clases con la misma sucesión de conteo son **combinatoriamente isomorfas** (*combinatorially isomorphic*), $\mathcal A\cong\mathcal B$.

La primera forma de la serie, la suma sobre los objetos, es la que hace funcionar el método: cada objeto aporta un monomio, y las operaciones sobre objetos se vuelven operaciones sobre monomios.

Ejemplos: las palabras binarias con tamaño igual a su longitud ($a_n=2^n$); las **composiciones** (*compositions*) de $n$, sumas ordenadas de enteros positivos como $3=2+1=1+2=1+1+1$, con tamaño igual a la suma ($a_n=2^{n-1}$ para $n\ge1$); los árboles planos con tamaño igual al número de nodos. Contraejemplo: los grafos finitos con tamaño igual al número de aristas no forman una clase, porque hay infinitos grafos sin aristas (uno por cada número de vértices). Las dos clases mínimas son la **clase neutra** $\mathcal E$, un solo objeto de tamaño $0$ ($E(x)=1$), y la **clase atómica** $\mathcal Z$, un solo objeto de tamaño $1$ ($Z(x)=x$).

*Diagrama: **Una clase es una estantería por tamaños.** Las composiciones de $1$, $2$, $3$ y $4$ dibujadas como filas de bloques: cada estante guarda los objetos de un tamaño y su número es el coeficiente de la serie, $1+x+2x^2+4x^3+8x^4+\cdots$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-diagrama-1))

## Construcciones sin etiquetas: suma, producto, sucesión, multiconjunto y conjunto

Una **construcción** (*construction*) arma una clase nueva a partir de otras. Las cinco básicas, más los ciclos, son estas. Si $\mathcal A$ y $\mathcal B$ son clases:

- **Suma** $\mathcal A+\mathcal B$: la unión disjunta, cada objeto con su tamaño. (Si comparten objetos, se colorean: una copia de cada.)
- **Producto** $\mathcal A\times\mathcal B$: los pares $(\alpha,\beta)$ con tamaño $|\alpha|+|\beta|$.
- **Sucesión** $\operatorname{SEQ}(\mathcal A)$ (SEQ, de *sequence*): las sucesiones finitas $(\alpha_1,\dots,\alpha_k)$, $k\ge0$, con tamaño $\sum|\alpha_i|$. Se pide $\mathcal A_0=\varnothing$; si no, habría infinitas sucesiones de tamaño $0$.
- **Multiconjunto** $\operatorname{MSET}(\mathcal A)$ (MSET, de *multiset*): las colecciones finitas sin orden en las que un objeto puede repetirse.
- **Conjunto** $\operatorname{PSET}(\mathcal A)$ (PSET, de *powerset*): las colecciones finitas sin orden y sin repeticiones.
- **Ciclo** $\operatorname{CYC}(\mathcal A)$: las sucesiones no vacías salvo rotación.

**Teorema 2.2** (el diccionario sin etiquetas). Sean $\mathcal A,\mathcal B$ clases con series $A(x),B(x)$, y $A(0)=0$ en las construcciones $\operatorname{SEQ}$, $\operatorname{MSET}$, $\operatorname{PSET}$ y $\operatorname{CYC}$. Entonces:

$$
\begin{aligned}
\mathcal A+\mathcal B&\ \mapsto\ A+B,\qquad \mathcal A\times\mathcal B\ \mapsto\ A\cdot B,\qquad \operatorname{SEQ}(\mathcal A)\ \mapsto\ \frac1{1-A},\\
\operatorname{MSET}(\mathcal A)&\ \mapsto\ \prod_{n\ge1}(1-x^n)^{-a_n}=\exp\Big(\sum_{k\ge1}\frac{A(x^k)}k\Big),\\
\operatorname{PSET}(\mathcal A)&\ \mapsto\ \prod_{n\ge1}(1+x^n)^{a_n}=\exp\Big(\sum_{k\ge1}\frac{(-1)^{k-1}A(x^k)}k\Big),
\end{aligned}
$$

$$
\operatorname{CYC}(\mathcal A)\ \mapsto\ \sum_{k\ge1}\frac{\varphi(k)}k\log\frac1{1-A(x^k)},\tag{2.2}
$$

donde $\varphi$ es la función de Euler ([Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html)).

La idea: la serie es la suma de $x^{|\alpha|}$ sobre los objetos, y el tamaño de un par es la suma de los tamaños, así que $x^{|\alpha|+|\beta|}=x^{|\alpha|}x^{|\beta|}$ convierte pares en productos. Todo lo demás se arma con sumas y productos, y los ciclos con el lema de Burnside.

**Demostración · [Teorema 2.2](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-dicc-sin).** *Suma y producto.* $\sum_{\gamma\in\mathcal A+\mathcal B}x^{|\gamma|}=\sum_\alpha x^{|\alpha|}+\sum_\beta x^{|\beta|}$, y $\sum_{(\alpha,\beta)}x^{|\alpha|+|\beta|}=\big(\sum_\alpha x^{|\alpha|}\big)\big(\sum_\beta x^{|\beta|}\big)$.

*Sucesión.* $\operatorname{SEQ}(\mathcal A)=\mathcal E+\mathcal A+\mathcal A^2+\cdots$, una unión disjunta según el número de componentes, con serie $\sum_kA^k$. Como $\operatorname{ord}A^k\ge k$, la suma converge ([capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html)) y vale $1/(1-A)$.

*Multiconjunto.* Un multiconjunto queda determinado por la multiplicidad $m_\alpha\ge0$ de cada $\alpha\in\mathcal A$, con finitas no nulas. Elegir la multiplicidad de un objeto de tamaño $n$ tiene serie $1+x^n+x^{2n}+\cdots=1/(1-x^n)$, y las elecciones son independientes, así que la serie es el producto (convergente, porque los factores de los objetos de tamaño $n$ empiezan en $x^n$) $\prod_\alpha(1-x^{|\alpha|})^{-1}=\prod_n(1-x^n)^{-a_n}$. Su logaritmo es $\sum_na_n\log\frac1{1-x^n}=\sum_na_n\sum_k\frac{x^{nk}}k=\sum_k\frac{A(x^k)}k$.

*Conjunto.* Igual, con multiplicidad $0$ o $1$: factor $1+x^n$, y $\log(1+x^n)=\sum_k(-1)^{k-1}x^{nk}/k$.

*Ciclo.* Los ciclos de $k$ componentes son las órbitas de las sucesiones de largo $k$ bajo el grupo de rotaciones $\mathbb Z/k\mathbb Z$. Por el lema de Burnside ([Álgebra abstracta](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html)), contado con el peso $x^{\text{tamaño}}$, que las rotaciones conservan, su serie es el promedio de las series de puntos fijos. La rotación de $j$ lugares, con $g=\operatorname{mcd}(j,k)$, fija exactamente las sucesiones que repiten $k/g$ veces un bloque de $g$ componentes; si $d=k/g$, esas sucesiones tienen serie $A(x^d)^{k/d}$, y hay $\varphi(d)$ valores de $j$ con $k/\operatorname{mcd}(j,k)=d$. Así, los ciclos de $k$ componentes tienen serie $\frac1k\sum_{d\mid k}\varphi(d)A(x^d)^{k/d}$. Sumando sobre $k$ y escribiendo $k=dm$:

$$
\sum_{d\ge1}\varphi(d)\sum_{m\ge1}\frac{A(x^d)^m}{dm}=\sum_{d\ge1}\frac{\varphi(d)}d\log\frac1{1-A(x^d)}.
$$

∎

*Diagrama: **El diccionario sin etiquetas.** Una fila por construcción: qué arma, su operación de series y un ejemplo con $\mathcal I=\operatorname{SEQ}_{\ge1}(\mathcal Z)$, los enteros positivos, de serie $x/(1-x)$. Las sucesiones de enteros son las composiciones; los multiconjuntos, las particiones; los conjuntos, las particiones en partes distintas; los ciclos, las composiciones salvo rotación.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-diagrama-2))

**Ejemplo 2.3** (cuatro clases con las mismas piezas). Sea $\mathcal I=\operatorname{SEQ}_{\ge1}(\mathcal Z)$, los enteros positivos ($k$ es una fila de $k$ átomos), con $I(x)=x/(1-x)$. Entonces:

1. Composiciones: $\operatorname{SEQ}(\mathcal I)\mapsto\frac1{1-x/(1-x)}=\frac{1-x}{1-2x}$, es decir, $2^{n-1}$ para $n\ge1$.
2. Particiones de enteros: $\operatorname{MSET}(\mathcal I)\mapsto\prod_{k\ge1}\frac1{1-x^k}$: $1,1,2,3,5,7,11,15,22,30$, el tema del [capítulo 4](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html).
3. Particiones en partes distintas: $\operatorname{PSET}(\mathcal I)\mapsto\prod_k(1+x^k)$: $1,1,1,2,2,3,4,5,6,8$.
4. Composiciones cíclicas: $\operatorname{CYC}(\mathcal I)$ da $1,2,3,5,7,13,19,35$ para $n=1,\dots,8$.

Con dos átomos de colores, $2\mathcal Z$, las sucesiones son las palabras binarias ($2^n$) y los ciclos son los collares de dos colores: $2,3,4,6,8,14,20$. Ese conteo, con Burnside, está en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html), y su versión con pesos es el [capítulo 6](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html).

> **Laboratorio interactivo: El traductor de construcciones: arma una especificación con Seq, Set y Cyc y mira la serie que le corresponde**
>
> Elige las piezas (un átomo, dos átomos de colores, enteros positivos o piezas de tamaño 1 y 2) y la construcción. El laboratorio escribe la serie con el diccionario, calcula sus coeficientes y, para el tamaño que elijas, lista los objetos uno por uno como filas de bloques, para que compares el conteo con el coeficiente.
>
> Cada bloque es una pieza de B y su ancho es su tamaño. En los multiconjuntos y los conjuntos el orden no importa, así que se dibujan ordenados; en los ciclos, la flecha ↻ recuerda que las rotaciones son el mismo objeto.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-lab-1

Las especificaciones pueden ser **recursivas** (*recursive*): una clase definida en términos de sí misma. El ejemplo clásico son los **árboles planos** (*plane trees*): un árbol es una raíz con una sucesión, posiblemente vacía, de árboles hijos,

$$
\mathcal G=\mathcal Z\times\operatorname{SEQ}(\mathcal G)\quad\Longrightarrow\quad G(x)=\frac x{1-G(x)}.\tag{2.3}
$$

La ecuación es $G-G^2=x$, cuya única solución con $G(0)=0$ es la inversa para la composición de $x-x^2$: $G=\sum_{n\ge1}C_{n-1}x^n$, con $C_n$ los números de Catalan ([capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html)). Las especificaciones recursivas bien fundadas (cada objeto se arma en finitos pasos) siempre dan una ecuación con solución única en $K[[x]]$, por el mismo argumento de punto fijo del capítulo anterior. Las ecuaciones algebraicas que salen así, y las recurrencias que implican, son el [capítulo 3](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html).

> **Laboratorio interactivo: Árboles planos: especifica los árboles por su raíz y su sucesión de hijos y mira aparecer los números de Catalan como solución**
>
> Elige el número de nodos y recorre todos los árboles planos de ese tamaño. Cada árbol se dibuja con su raíz y sus subárboles de colores; la lectura muestra la descomposición $\mathcal Z\times\operatorname{SEQ}(\mathcal G)$ de ese árbol, su palabra de paréntesis y la comparación del total con el número de Catalan.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-lab-2

## Construcciones con etiquetas y la función generatriz exponencial

En muchas clases los átomos llevan nombre: los elementos de una permutación, los vértices de un grafo etiquetado, los puntos de una partición de $\{1,\dots,n\}$. Combinar dos objetos etiquetados no es formar un par: hay que **repartir las etiquetas**.

**Definición 2.4** (clase etiquetada). Una **clase etiquetada** (*labelled class*) es una clase en la que cada objeto de tamaño $n$ tiene sus $n$ átomos marcados con las etiquetas $1,\dots,n$, sin repetir. Su **función generatriz exponencial** (*exponential generating function*, EGF) es

$$
\hat A(x)=\sum_{n\ge0}a_n\frac{x^n}{n!}.\tag{2.4}
$$

El **producto etiquetado** (*labelled product*) $\mathcal A\star\mathcal B$ son los pares $(\alpha,\beta)$ **reetiquetados** de todas las formas que respetan el orden de las etiquetas dentro de cada uno: si $|\alpha|=k$ y $|\beta|=n-k$, se elige qué $k$ etiquetas de $\{1,\dots,n\}$ van a $\alpha$.

Ejemplo: el átomo etiquetado $\mathcal Z$ tiene $\hat Z=x$, y $\mathcal Z\star\mathcal Z$ son los dos pares $(1,2)$ y $(2,1)$: dos objetos de tamaño $2$, serie $2\cdot x^2/2!=x^2$. Contraejemplo: el producto cartesiano sin reetiquetar no sirve, porque $(\alpha,\beta)$ tendría dos átomos con la etiqueta $1$.

*Diagrama: **Repartir las etiquetas.** Un camino de $2$ vértices y un triángulo de $3$, cada uno con sus etiquetas propias. Su producto etiquetado elige cuáles de las etiquetas $1,\dots,5$ van al camino: $\binom52=10$ maneras, cada una conservando el orden relativo. Por eso la serie exponencial multiplica bien: $\binom nk=\frac{n!}{k!(n-k)!}$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-diagrama-3))

Las construcciones etiquetadas son $\mathcal A+\mathcal B$, $\mathcal A\star\mathcal B$, $\operatorname{SEQ}(\mathcal A)$ (sucesiones con producto etiquetado), $\operatorname{SET}(\mathcal A)$ (conjuntos de componentes, que con etiquetas nunca se repiten) y $\operatorname{CYC}(\mathcal A)$.

**Teorema 2.5** (el diccionario con etiquetas). Sean $\mathcal A,\mathcal B$ clases etiquetadas con series exponenciales $\hat A,\hat B$, y $\hat A(0)=0$ en las tres últimas construcciones. Entonces

$$
\begin{gathered}\mathcal A+\mathcal B\mapsto\hat A+\hat B,\qquad\mathcal A\star\mathcal B\mapsto\hat A\hat B,\qquad\operatorname{SEQ}(\mathcal A)\mapsto\frac1{1-\hat A},\\ \operatorname{SET}(\mathcal A)\mapsto\exp\hat A,\qquad\operatorname{CYC}(\mathcal A)\mapsto\log\frac1{1-\hat A}.\end{gathered}
$$

Las versiones con exactamente $k$ componentes son $\hat A^k$, $\hat A^k/k!$ y $\hat A^k/k$.

La idea: el reparto de etiquetas aporta un coeficiente binomial, que es justo lo que el $n!$ del denominador convierte en un producto. En un conjunto de $k$ componentes, las $k!$ maneras de ordenarlas dan $k!$ sucesiones distintas, porque las etiquetas distinguen a las componentes; en un ciclo, las $k$ rotaciones.

**Demostración · [Teorema 2.5](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-dicc-con).** *Producto.* Los objetos de tamaño $n$ de $\mathcal A\star\mathcal B$ son $\sum_k\binom nka_kb_{n-k}$, y dividiendo entre $n!$ queda $\sum_k\frac{a_k}{k!}\frac{b_{n-k}}{(n-k)!}=[x^n]\hat A\hat B$. La suma es inmediata y la sucesión sale como en [Teorema 2.2](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-dicc-sin), con $\mathcal A^{\star k}\mapsto\hat A^k$. *Conjunto.* Las componentes de un conjunto de objetos etiquetados son distintas (tienen etiquetas disjuntas), así que cada conjunto de $k$ componentes corresponde a exactamente $k!$ sucesiones: $\operatorname{SET}_k(\mathcal A)\mapsto\hat A^k/k!$, y sumando, $\exp\hat A$. *Ciclo.* Las $k$ rotaciones de una sucesión de $k$ componentes son distintas por la misma razón: $\operatorname{CYC}_k(\mathcal A)\mapsto\hat A^k/k$, y $\sum_k\hat A^k/k=\log\frac1{1-\hat A}$.

∎

**Observación 2.6** (por qué sin etiquetas el conjunto no es la exponencial). Sin etiquetas, el argumento de las $k!$ ordenaciones falla. Con $\mathcal I$, el multiconjunto $\{1,1\}$ (la partición $2=1+1$) tiene una sola ordenación, no $2!$, porque sus dos componentes son iguales; en cambio $\{1,2\}$ tiene dos. Por eso $A^2/2$ no cuenta los multiconjuntos de dos componentes: $[x^2]\,I^2/2=\tfrac12$, que ni siquiera es entero. Las sustituciones $A(x^k)$ del [Teorema 2.2](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-dicc-sin) corrigen justo las repeticiones. Con etiquetas, dos componentes nunca son iguales, porque sus etiquetas son disjuntas, y el problema desaparece.

*Diagrama: **Con etiquetas y sin ellas.** Las mismas construcciones en dos columnas. Sin etiquetas, la sucesión y el producto se traducen igual, pero el conjunto y el ciclo piden las sustituciones $A(x^k)$; con etiquetas, el conjunto es la exponencial y el ciclo el logaritmo, sin más. Abajo, tres ejemplos etiquetados: permutaciones, particiones de conjuntos y permutaciones cíclicas.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-diagrama-4))

**Ejemplo 2.7** (cuatro clases etiquetadas). (1) Permutaciones como sucesiones de átomos: $\operatorname{SEQ}(\mathcal Z)\mapsto\frac1{1-x}=\sum n!\frac{x^n}{n!}$. (2) Las «urnas», conjuntos de átomos: $\operatorname{SET}(\mathcal Z)\mapsto e^x$, un objeto por tamaño. (3) Permutaciones cíclicas: $\operatorname{CYC}(\mathcal Z)\mapsto\log\frac1{1-x}=\sum(n-1)!\frac{x^n}{n!}$. (4) Las **sobreyecciones** (*surjections*), sucesiones de urnas no vacías: $\operatorname{SEQ}(\operatorname{SET}_{\ge1}(\mathcal Z))\mapsto\frac1{2-e^x}$, que da $1,1,3,13,75,541$, los **números de Fubini** (*ordered Bell numbers*): las maneras de ordenar a $n$ corredores con empates permitidos.

## La fórmula exponencial: de los objetos conexos a todos

Muchas clases etiquetadas se descomponen de manera única en piezas «conexas»: una permutación en sus ciclos, un grafo en sus componentes conexas, un bosque en sus árboles, una partición de un conjunto en sus bloques. El diccionario lo dice en una línea.

**Teorema 2.8** (fórmula exponencial). Sea $\mathcal C$ una clase etiquetada con $\hat C(0)=0$ y $\mathcal A=\operatorname{SET}(\mathcal C)$: cada objeto de $\mathcal A$ es, de manera única, un conjunto de objetos de $\mathcal C$ con etiquetas que se reparten. Entonces

$$
\hat A(x)=\exp\hat C(x),\qquad \hat C(x)=\log\hat A(x).\tag{2.5}
$$

Más aún, si $a_{n,k}$ cuenta los objetos de tamaño $n$ con $k$ componentes, $\sum_{n,k}a_{n,k}u^k\frac{x^n}{n!}=\exp\big(u\,\hat C(x)\big)$.

**Demostración · [Teorema 2.8](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-formula-exp).** La primera igualdad es [Teorema 2.5](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-dicc-con), y la segunda sale de que $\exp$ y $\log$ son inversas ([capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html)). Para la versión con $u$, los objetos con $k$ componentes son $\operatorname{SET}_k(\mathcal C)$, con serie $\hat C^k/k!$; multiplicar por $u^k$ y sumar da $\sum_ku^k\hat C^k/k!=\exp(u\hat C)$, una serie en $x$ con coeficientes polinomios en $u$.

∎

La fórmula funciona en los dos sentidos. Hacia adelante, cuenta todos los objetos a partir de los conexos; hacia atrás, el logaritmo cuenta los conexos a partir de todos, que suelen ser fáciles. La versión con $u$ guarda además el número de componentes: el coeficiente de $u^k$ responde «¿cuántos objetos tienen exactamente $k$ piezas?».

*Diagrama: **La fórmula exponencial como un ida y vuelta.** Arriba, un objeto etiquetado (un grafo de $8$ vértices) se parte en sus componentes conexas, cada una con su subconjunto de etiquetas. La flecha $\exp$ va de los conexos a todos y la flecha $\log$ vuelve. Abajo, cuatro parejas «conexo / todos»: ciclos y permutaciones, bloques y particiones, árboles con raíz y bosques, grafos conexos y grafos.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-diagrama-5))

**Ejemplo 2.9** (bosques con raíces). En el [capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html), los árboles con raíz tenían serie $T$ con $T=xe^T$. Los bosques con raíces son $\operatorname{SET}(\mathcal T)$, con serie $e^T=T/x$. Así $f_n=n!\,[x^{n+1}]T=n!\,\frac{(n+1)^n}{(n+1)!}=(n+1)^{n-1}$: $1,1,3,16,125$. Es el número de árboles con $n+1$ vértices, y no por casualidad: agregar un vértice nuevo unido a todas las raíces convierte el bosque en un árbol.

> **Laboratorio interactivo: La fórmula exponencial: elige una clase de conexos (ciclos, árboles) y mira cómo sus conjuntos dan permutaciones o bosques**
>
> Elige la clase de conexos. La tabla da, para cada $n$, el número de conexos, el de todos ($\exp$) y su reparto según el número de componentes $k$, que se dibuja como una barra partida. Con el deslizador eliges $n$ y la lectura escribe la suma por componentes.
>
> Colores de los tramos: k = 1 componente, k = 2, k = 3, … de izquierda a derecha. Los números salen de exp(u·Ĉ(x)), calculado con fracciones exactas.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-lab-3

## Permutaciones por ciclos e involuciones; los números de Stirling de primera especie

Toda permutación $\sigma$ de $\{1,\dots,n\}$ se descompone en ciclos disjuntos ([Álgebra abstracta](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html)): se sigue $i\to\sigma(i)\to\sigma^2(i)\to\cdots$ hasta volver a $i$. Como especificación etiquetada,

$$
\mathcal P=\operatorname{SET}(\operatorname{CYC}(\mathcal Z))\ \mapsto\ \exp\Big(\log\frac1{1-x}\Big)=\frac1{1-x},
$$

que vuelve a dar $n!$. Lo interesante sale al marcar los ciclos con $u$.

**Definición 2.10** (números de Stirling de primera especie). El **número de Stirling de primera especie** (sin signo) (*unsigned Stirling number of the first kind*) $\left[{n\atop k}\right]$ es el número de permutaciones de $\{1,\dots,n\}$ con exactamente $k$ ciclos. Por convención $\left[{0\atop0}\right]=1$.

Por ejemplo, $\left[{3\atop2}\right]=3$: las permutaciones de $\{1,2,3\}$ con dos ciclos son las tres transposiciones, $(1\,2)(3)$, $(1\,3)(2)$ y $(2\,3)(1)$. Y $\left[{n\atop1}\right]=(n-1)!$, las permutaciones cíclicas. No hay que confundirlos con los de segunda especie, $\left\{{n\atop k}\right\}$, que cuentan particiones en bloques.

**Teorema 2.11** (la serie de los ciclos)

$$
\sum_{n,k}\left[{n\atop k}\right]u^k\frac{x^n}{n!}=(1-x)^{-u},\qquad \sum_k\left[{n\atop k}\right]u^k=u(u+1)\cdots(u+n-1).\tag{2.6}
$$

En consecuencia, $\left[{n\atop k}\right]=(n-1)\left[{n-1\atop k}\right]+\left[{n-1\atop k-1}\right]$ para $n\ge1$.

La idea: la fórmula exponencial con $u$ da $\exp\big(u\log\frac1{1-x}\big)=(1-x)^{-u}$, y la serie binomial del capítulo 1 tiene el coeficiente que se busca.

**Demostración · [Teorema 2.11](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-stirling-gf).** Por [Teorema 2.8](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-formula-exp) con $\hat C=\log\frac1{1-x}$, la serie es $\exp\big(-u\log(1-x)\big)=(1-x)^{-u}$, una potencia en el sentido del capítulo 1 con coeficientes en $K(u)$, el cuerpo de las fracciones en $u$, que también tiene característica $0$. Por la serie binomial (ejercicio 5 del [capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html)), $[x^n](1-x)^{-u}=\binom{-u}n(-1)^n=\frac{u(u+1)\cdots(u+n-1)}{n!}$; multiplicando por $n!$ sale la segunda igualdad. Para la recurrencia, $u(u+1)\cdots(u+n-1)=\big(u(u+1)\cdots(u+n-2)\big)\cdot\big((n-1)+u\big)$, y el coeficiente de $u^k$ de los dos lados es la recurrencia.

∎

La recurrencia tiene también una lectura directa: el elemento $n$ o forma un ciclo solo ($\left[{n-1\atop k-1}\right]$ maneras) o se inserta detrás de alguno de los $n-1$ elementos de una permutación de $\{1,\dots,n-1\}$ con $k$ ciclos.

*Diagrama: **Una permutación es un conjunto de ciclos.** La permutación $\sigma=(1\,4\,7)(2\,5)(3)(6\,8)$ de $\{1,\dots,8\}$ dibujada como flechas $i\to\sigma(i)$: cuatro ciclos, de largos $3$, $2$, $1$ y $2$. En la serie $\exp\big(u\log\frac1{1-x}\big)$ aporta el término $u^4\,x^8/8!$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-diagrama-6))

*Diagrama: **El triángulo de Stirling de primera especie.** Las filas $n=1,\dots,6$; cada fila suma $n!$. La flecha muestra la recurrencia en un caso: $\left[{5\atop3}\right]=4\left[{4\atop3}\right]+\left[{4\atop2}\right]=4\cdot6+11=35$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-diagrama-7))

Las **involuciones** (*involutions*), las permutaciones con $\sigma^2=\mathrm{id}$, son las que solo tienen ciclos de largo $1$ o $2$. Su especificación restringe los ciclos: $\operatorname{SET}(\operatorname{CYC}_{1}(\mathcal Z)+\operatorname{CYC}_{2}(\mathcal Z))$, con serie $I(x)=\exp\big(x+\tfrac{x^2}2\big)$.

**Proposición 2.12** (involuciones). El número $I_n$ de involuciones de $\{1,\dots,n\}$ cumple $I_0=I_1=1$ e $I_n=I_{n-1}+(n-1)I_{n-2}$ para $n\ge2$: $1,1,2,4,10,26,76,232$.

**Demostración · [Proposición 2.12](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-involuciones).** Derivando, $I'=(1+x)I$. El coeficiente de $x^{n-1}$ de la izquierda es $I_n/(n-1)!$ y el de la derecha es $I_{n-1}/(n-1)!+I_{n-2}/(n-2)!$. Multiplicando por $(n-1)!$ sale la recurrencia.

∎

*Diagrama: **Las 10 involuciones de $\{1,2,3,4\}$ como emparejamientos.** Cuatro puntos en fila y un arco por cada transposición: la identidad (sin arcos), las seis transposiciones (un arco) y los tres productos de dos transposiciones disjuntas (dos arcos). $1+6+3=10$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-diagrama-8))

> **Laboratorio interactivo: Permutaciones por ciclos: genera una permutación al azar y mira su descomposición en ciclos y el término de la serie que la cuenta**
>
> Elige $n$ y genera permutaciones al azar (o solo involuciones). Se dibujan las flechas $i\to\sigma(i)$ agrupadas por ciclos y un histograma con los números de Stirling $\left[{n\atop k}\right]$, con la barra de tu permutación resaltada; la lectura da su tipo de ciclos y el término $u^kx^n/n!$ que la cuenta.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-lab-4

## Particiones de conjuntos y los números de Bell

Una **partición de un conjunto** (*set partition*) de $\{1,\dots,n\}$ es un conjunto de bloques no vacíos y disjuntos que lo cubren. Los números de Stirling de segunda especie $\left\{{n\atop k}\right\}$, que cuentan las particiones en $k$ bloques, y su recurrencia están en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html). Aquí salen de la fórmula exponencial: un bloque es una urna no vacía, $\operatorname{SET}_{\ge1}(\mathcal Z)\mapsto e^x-1$, y

$$
\operatorname{SET}(\operatorname{SET}_{\ge1}(\mathcal Z))\ \mapsto\ \exp(e^x-1),\qquad \sum_{n,k}\left\{{n\atop k}\right\}u^k\frac{x^n}{n!}=\exp\big(u(e^x-1)\big).\tag{2.7}
$$

El **número de Bell** (*Bell number*) $B_n$ es el total de particiones de $\{1,\dots,n\}$.

**Proposición 2.13** (la recurrencia de Bell). $B_0=1$ y $B_{n+1}=\sum_{k=0}^n\binom nkB_k$: $1,1,2,5,15,52,203,877,4140$.

**Demostración · [Proposición 2.13](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-bell-rec).** Con $B(x)=\exp(e^x-1)$, la derivada es $B'=e^xB$. El coeficiente de $x^n$ de la izquierda es $B_{n+1}/n!$ y el de la derecha es $\sum_k\frac1{(n-k)!}\frac{B_k}{k!}$. Multiplicando por $n!$ sale la recurrencia. Se lee también sin series: el bloque que contiene a $n+1$ tiene además $n-k$ elementos de $\{1,\dots,n\}$, y los otros $k$ forman una partición cualquiera.

∎

*Diagrama: **Las 15 particiones de $\{1,2,3,4\}$ por número de bloques.** Una columna por $k$: $1$ partición en un bloque, $7$ en dos, $6$ en tres y $1$ en cuatro. Son los números de Stirling $\left\{{4\atop k}\right\}$, que suman $B_4=15$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-diagrama-9))

Variaciones con la misma receta: las particiones sin bloques de un elemento son $\exp(e^x-1-x)$, con $1,0,1,1,4,11,41$; las particiones en bloques de tamaño par son $\exp(\cosh x-1)$. En cada caso se cambia la clase de los bloques y la fórmula exponencial hace el resto.

## Grafos conexos etiquetados a partir de todos los grafos

Contar los grafos con vértices $\{1,\dots,n\}$ es fácil: cada una de las $\binom n2$ aristas posibles está o no, así que hay $g_n=2^{\binom n2}$ ([grafos en Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/08-grafos.html)). Contar los conexos directamente es difícil. Pero todo grafo es, de manera única, el conjunto de sus componentes conexas, y por la fórmula exponencial:

**Teorema 2.14** (grafos conexos). Sea $G(x)=\sum_{n\ge0}2^{\binom n2}\frac{x^n}{n!}$ y $c_n$ el número de grafos conexos con vértices $\{1,\dots,n\}$. Entonces $\sum_{n\ge1}c_n\frac{x^n}{n!}=\log G(x)$, y

$$
c_n=2^{\binom n2}-\sum_{k=1}^{n-1}\binom{n-1}{k-1}c_k\,2^{\binom{n-k}2}.\tag{2.8}
$$

**Demostración · [Teorema 2.14](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-conexos).** La primera parte es [Teorema 2.8](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-formula-exp) con $\mathcal A$ los grafos y $\mathcal C$ los conexos. Para la recurrencia, se cuentan los grafos según la componente del vértice $1$: tiene $k$ vértices, se eligen los otros $k-1$ ($\binom{n-1}{k-1}$ maneras), la componente es un grafo conexo sobre ellos ($c_k$) y el resto es un grafo cualquiera sobre los $n-k$ vértices que quedan ($2^{\binom{n-k}2}$). Así $2^{\binom n2}=\sum_{k=1}^n\binom{n-1}{k-1}c_k2^{\binom{n-k}2}$, y el término $k=n$ es $c_n$. Es la misma recurrencia que la derivada $G'=C'G$ escribe en coeficientes.

∎

Con la recurrencia: $c_1=1$, $c_2=2-1=1$, $c_3=8-(1\cdot1\cdot2+2\cdot1\cdot1)=4$, $c_4=64-(1\cdot1\cdot8+3\cdot1\cdot2+3\cdot4\cdot1)=38$, y siguen $728$, $26\,704$, $1\,866\,256$, $251\,548\,592$, $66\,296\,291\,072$ y $34\,496\,488\,594\,816$ para $n=5,\dots,10$. La proporción de grafos conexos, $c_n/2^{\binom n2}$, pasa de $0{,}5$ en $n=3$ a $0{,}98$ en $n=10$: casi todos los grafos grandes son conexos.

Hay una lección del capítulo 1 escondida aquí. La serie $G(x)$ no converge para ningún $x\ne0$: sus coeficientes $2^{\binom n2}/n!$ crecen más rápido que cualquier exponencial. Como función, $\log G(x)$ no tiene sentido; como serie formal, sí, y cuenta exactamente lo que se quiere.

*Diagrama: **Los conexos, paso a paso.** La recurrencia para $n=1,\dots,4$: en cada paso se restan de $2^{\binom n2}$ los grafos cuya componente del vértice $1$ tiene $k<n$ vértices. A la derecha, los $8$ grafos con $3$ vértices: $4$ conexos (tres caminos y el triángulo) y $4$ que no lo son.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-diagrama-10))

> **Laboratorio interactivo: Grafos conexos: compara para n hasta 7 el número de grafos etiquetados, el de conexos y el logaritmo de la serie**
>
> Elige $n$ y genera grafos al azar: se dibujan con sus componentes de colores. La tabla compara, para $n=1,\dots,7$, el total $2^{\binom n2}$, los conexos por la recurrencia del logaritmo y, hasta $n=6$, los conexos contados uno por uno.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#02-lab-5

### Práctica (en la terminal): El logaritmo de la serie de todos los grafos

Vas a calcular con SymPy el logaritmo de $\sum 2^{\binom n2}x^n/n!$ hasta $x^{10}$ y a multiplicar cada coeficiente por $n!$, y con NetworkX vas a contar los conexos uno por uno hasta $n=5$. Usa la carpeta `combinatoria-algebraica` y el entorno virtual del capítulo 1: entra y actívalo.

```
# Windows
cd $HOME\combinatoria-algebraica
.venv\Scripts\activate

# macOS y Linux
cd ~/combinatoria-algebraica
source .venv/bin/activate
```

1. Guarda este programa como `conexos.py` dentro de `combinatoria-algebraica`.

```
"""Grafos conexos etiquetados como logaritmo de la serie de todos los grafos.

Uso: python conexos.py
"""
from itertools import combinations

import networkx as nx
from sympy import binomial, factorial, log, series, symbols

x = symbols("x")
N = 10

# Todos los grafos con vértices 1..n: 2^C(n,2), uno por cada subconjunto de aristas
G = sum(2 ** binomial(n, 2) * x ** n / factorial(n) for n in range(N + 1))

# La fórmula exponencial al revés: los conexos son el logaritmo
C = series(log(G), x, 0, N + 1).removeO()
conexos = [C.coeff(x, n) * factorial(n) for n in range(1, N + 1)]
print("conexos (log):", conexos)

def contar_conexos(n):
    """Fuerza bruta: recorre los 2^C(n,2) grafos y cuenta los conexos."""
    aristas = list(combinations(range(n), 2))
    total = 0
    for mascara in range(2 ** len(aristas)):
        g = nx.Graph()
        g.add_nodes_from(range(n))
        g.add_edges_from(a for i, a in enumerate(aristas) if mascara >> i & 1)
        total += nx.is_connected(g)
    return total

print("conexos (fuerza bruta, n <= 5):", [contar_conexos(n) for n in range(1, 6)])
print("proporción de conexos:", [f"{float(c / 2 ** binomial(n, 2)):.3f}" for n, c in enumerate(conexos, 1)])
```

2. Córrelo:

```
# Windows
python conexos.py

# macOS y Linux
python3 conexos.py
```

En esta máquina, la salida fue:

```
conexos (log): [1, 1, 4, 38, 728, 26704, 1866256, 251548592, 66296291072, 34496488594816]
conexos (fuerza bruta, n <= 5): [1, 1, 4, 38, 728]
proporción de conexos: ['1.000', '0.500', '0.500', '0.594', '0.711', '0.815', '0.890', '0.937', '0.965', '0.980']
```

3. Abre la [sucesión A001187 en la Enciclopedia en línea de sucesiones de enteros (OEIS, *On-Line Encyclopedia of Integer Sequences*)](https://oeis.org/A001187) y compara sus primeros términos con la primera línea.

**Qué observar:** los números del logaritmo coinciden con los de la OEIS (A001187, *number of connected labeled graphs with n nodes*) y con la fuerza bruta hasta $n=5$, donde NetworkX ya revisa $2^{10}=1024$ grafos. Para $n=10$ la fuerza bruta tendría que revisar $2^{45}\approx3{,}5\cdot10^{13}$ grafos; el logaritmo de una serie da el número en un instante. La última línea muestra que la proporción de conexos sube hacia $1$.

> **En la práctica.** **Especificar en vez de contar.** El método simbólico está programado. En SageMath, el módulo de **especies combinatorias** (*combinatorial species*) y las clases de `sage.combinat` traducen especificaciones en series y generan los objetos. El sistema `combstruct` de Maple, escrito por el grupo de Flajolet en el instituto francés de investigación en informática (INRIA, *Institut national de recherche en sciences et technologies du numérique*), recibe una gramática con `Union`, `Prod`, `Sequence`, `Set` y `Cycle`, devuelve la serie y además **genera objetos al azar con distribución uniforme**: el muestreador de Boltzmann (*Boltzmann sampler*), de Duchon, Flajolet, Louchard y Schaeffer (2004), usa la misma especificación para producir estructuras grandes en tiempo casi lineal, y se usa para generar casos de prueba de programas que manipulan árboles, expresiones o términos. La biblioteca `boltzmann-brain` lo implementa para especificaciones escritas en un lenguaje propio. En física estadística, la fórmula exponencial es la relación entre los diagramas de Feynman conexos y todos (el logaritmo de la función de partición), y en química cuenta moléculas acíclicas por sus componentes.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Escribe una especificación para las palabras sobre $\{a,b\}$ en las que todo bloque de letras $b$ tiene longitud par, y calcula su serie.

**Pista.** Cada palabra es una sucesión de piezas $a$ y $bb$.

**Solución.** $\operatorname{SEQ}(\mathcal Z_a+\mathcal Z_b\times\mathcal Z_b)\mapsto\frac1{1-x-x^2}$: los números de Fibonacci $1,1,2,3,5,8,\dots$ Una palabra así se corta de manera única en las piezas $a$ y $bb$.

**Ejercicio 2.2** ★☆☆. Con [Teorema 2.2](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#c02-dicc-sin), cuenta las composiciones de $n$ en partes impares.

**Pista.** Las partes son $\operatorname{SEQ}$ de algo: los impares tienen serie $x+x^3+x^5+\cdots=x/(1-x^2)$.

**Solución.** $\frac1{1-x/(1-x^2)}=\frac{1-x^2}{1-x-x^2}$. Sus coeficientes son $1,1,1,2,3,5,8$: para $n\ge1$, el número de Fibonacci $F_n$ (con $F_1=F_2=1$).

**Ejercicio 2.3** ★★☆. Un **desarreglo** (*derangement*) es una permutación sin puntos fijos. Escribe su especificación, su serie exponencial y deduce $D_n=nD_{n-1}+(-1)^n$.

**Pista.** Son conjuntos de ciclos de largo al menos $2$. Multiplica la serie por $1-x$ y compara coeficientes.

**Solución.** $\operatorname{SET}(\operatorname{CYC}_{\ge2}(\mathcal Z))\mapsto\exp\big(\log\frac1{1-x}-x\big)=\frac{e^{-x}}{1-x}$. Entonces $(1-x)D(x)=e^{-x}$, y el coeficiente de $x^n$ da $\frac{D_n}{n!}-\frac{D_{n-1}}{(n-1)!}=\frac{(-1)^n}{n!}$, o sea $D_n=nD_{n-1}+(-1)^n$: $1,0,1,2,9,44,265$. La inclusión-exclusión de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html) da el mismo resultado.

**Ejercicio 2.4** ★★☆. Cuenta las permutaciones de $\{1,\dots,n\}$ cuyos ciclos tienen todos largo impar, para $n\le6$.

**Pista.** $\sum_{k\text{ impar}}x^k/k=\frac12\log\frac{1+x}{1-x}$.

**Solución.** La serie es $\exp\big(\frac12\log\frac{1+x}{1-x}\big)=\sqrt{\frac{1+x}{1-x}}$. Sus coeficientes por $n!$ son $1,1,1,3,9,45,225$ para $n=0,\dots,6$. Se ve la regla $a_n=(n-1)\,a_{n-1}$ si $n$ es par y $a_n=n\,a_{n-1}$ si $n$ es impar: por ejemplo, $a_6=5\cdot45=225$.

**Ejercicio 2.5** ★★☆. Cuenta las particiones de $\{1,\dots,n\}$ sin bloques de un solo elemento para $n\le6$ y comprueba el valor de $n=4$ listándolas.

**Pista.** La clase de los bloques es $\operatorname{SET}_{\ge2}(\mathcal Z)\mapsto e^x-1-x$.

**Solución.** $\exp(e^x-1-x)$ da $1,0,1,1,4,11,41$. Para $n=4$: el bloque único $\{1,2,3,4\}$ y las tres particiones en dos pares, $\{12,34\}$, $\{13,24\}$, $\{14,23\}$: $4$.

**Ejercicio 2.6** ★★★. Usa [(2.6)](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#eq:c02-st1) para probar que $\sum_k\left[{n\atop k}\right]=n!$ y que $\sum_k(-1)^k\left[{n\atop k}\right]=0$ para $n\ge2$. ¿Qué dice la segunda identidad sobre las permutaciones pares e impares?

**Pista.** Evalúa en $u=1$ y en $u=-1$. El signo de una permutación con $k$ ciclos es $(-1)^{n-k}$.

**Solución.** En $u=1$, $1\cdot2\cdots n=n!$. En $u=-1$, el producto $(-1)(0)(1)\cdots$ contiene el factor $u+1=0$ si $n\ge2$. Como el signo de $\sigma$ es $(-1)^{n-k}$, la suma $\sum_k(-1)^{n-k}\left[{n\atop k}\right]$ es el número de permutaciones pares menos el de impares, y vale $0$: hay tantas pares como impares, $n!/2$ de cada una.

**Ejercicio 2.7** ★★☆. Calcula $c_5$, el número de grafos conexos con $5$ vértices, con [(2.8)](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#eq:c02-conexos) y los valores $c_1,\dots,c_4$ del texto.

**Pista.** $c_5=2^{10}-\big(\binom40c_1\,2^{6}+\binom41c_2\,2^{3}+\binom42c_3\,2^{1}+\binom43c_4\,2^{0}\big)$.

**Solución.** $1024-(1\cdot1\cdot64+4\cdot1\cdot8+6\cdot4\cdot2+4\cdot38\cdot1)=1024-(64+32+48+152)=1024-296=728$.

**Ejercicio 2.8** ★★★. Los árboles etiquetados sin raíz tienen serie $U(x)=\sum_{n\ge1}n^{n-2}x^n/n!$. Escribe la serie de los bosques sin raíces y calcula sus primeros términos. Comprueba que $U=T-T^2/2$, con $T$ la función árbol.

**Pista.** Un bosque es un conjunto de árboles. Para la identidad, deriva: $T'=T/\big(x(1-T)\big)$ sale de derivar $T=xe^T$.

**Solución.** Los bosques son $\operatorname{SET}(\mathcal U)\mapsto e^{U}$, con $1,1,2,7,38,291$. Para la identidad: $D(T-T^2/2)=T'(1-T)=T/x$, y $D\,U=\sum n^{n-2}x^{n-1}/(n-1)!=\frac1x\sum n^{n-1}x^n/n!=T/x$. Las dos series valen $0$ en $0$, así que son iguales. La interpretación: $T$ cuenta árboles con un vértice marcado y $T^2/2$ los que tienen una arista marcada; en un árbol, vértices menos aristas es $1$.

**Ejercicio 2.9** ★★☆. Usa [(2.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html#eq:c02-cyc) con $A(x)=2x$ para escribir el número de collares de $n$ cuentas de dos colores (salvo rotación) como una suma sobre los divisores de $n$, y calcúlalo para $n=1,\dots,6$.

**Pista.** $\log\frac1{1-2x^k}=\sum_m\frac{2^mx^{km}}m$. Busca el coeficiente de $x^n$: hace falta $km=n$.

**Solución.** $[x^n]\sum_k\frac{\varphi(k)}k\sum_m\frac{2^mx^{km}}m=\sum_{k\mid n}\frac{\varphi(k)}k\cdot\frac{2^{n/k}}{n/k}=\frac1n\sum_{k\mid n}\varphi(k)\,2^{n/k}$. Para $n=1,\dots,6$: $2,3,4,6,8,14$. Por ejemplo, $n=4$: $\frac14(2^4+2^2+2\cdot2)=6$. Es la fórmula que el lema de Burnside da en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html).

## Con la IA

### Prompt para la IA: Traduce mi especificación

```
Voy a describirte en palabras una familia de objetos (por ejemplo, «palabras sin dos vocales seguidas» o «particiones de un conjunto en bloques de tamaño a lo sumo 3»). No me des la serie: pregúntame si los objetos llevan etiquetas o no, ayúdame a escribir la especificación con Seq, Set, MSet, Cyc, + y ×, y después déjame traducirla con el diccionario. Al final revisa mi serie con los primeros cinco términos contados a mano.
```

### Prompt para la IA: ¿Con etiquetas o sin ellas?

```
Dame cinco problemas de conteo mezclados, algunos con objetos etiquetados y otros sin etiquetas, sin decirme cuáles. Para cada uno, yo diré qué tipo de función generatriz usar y por qué. Corrígeme y explícame, en los que me equivoque, qué cambia en el conteo si las etiquetas importan.
```

## La idea clave

Cada construcción combinatoria tiene su operación de series: especificar la clase ya es resolverla.

## Pruébate

### Pruébate

- **¿Qué es una clase combinatoria?**
  Respuesta: Un conjunto con una función tamaño que deja finitos objetos de cada tamaño; su serie es $\sum_\alpha x^{|\alpha|}$.
- **¿Qué serie tiene $\operatorname{SEQ}(\mathcal A)$ sin etiquetas? ¿Y $\operatorname{MSET}(\mathcal A)$?**
  Respuesta: $1/(1-A)$, y $\prod_n(1-x^n)^{-a_n}=\exp\big(\sum_kA(x^k)/k\big)$.
- **¿Por qué con etiquetas se usa la serie exponencial?**
  Respuesta: Porque el producto etiquetado reparte las etiquetas con un binomial, y el $n!$ del denominador lo convierte en un producto de series.
- **¿Qué dice la fórmula exponencial?**
  Respuesta: Si cada objeto es un conjunto de componentes conexas, la serie de todos es la exponencial de la de los conexos, y la de los conexos es el logaritmo de la de todos.
- **¿Qué cuenta $\left[{n\atop k}\right]$ y cuál es su serie?**
  Respuesta: Las permutaciones de $n$ elementos con $k$ ciclos; $\sum_k\left[{n\atop k}\right]u^k=u(u+1)\cdots(u+n-1)$.
- **¿Cuál es la serie de los números de Bell?**
  Respuesta: $\exp(e^x-1)$, con $B_{n+1}=\sum_k\binom nkB_k$.
- **¿Cuántos grafos conexos etiquetados hay con $4$ vértices y cómo se obtienen?**
  Respuesta: $38$, como $4!\,[x^4]\log\sum2^{\binom n2}x^n/n!$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una especie combinatoria en el sentido de André Joyal y cómo formaliza las construcciones etiquetadas con funtores?
   Pista: busca «Joyal combinatorial species functor».
2. ¿Qué es un muestreador de Boltzmann y cómo elige el parámetro $x$ para generar objetos de un tamaño aproximado?
   Pista: busca «Boltzmann sampler Duchon Flajolet tuning».
3. ¿Qué es el teorema de Erdős y Rényi sobre el umbral de conexidad de los grafos aleatorios $G(n,p)$?
   Pista: busca «Erdős–Rényi connectivity threshold log n / n».
4. ¿Qué es la fórmula de Dobinski para los números de Bell y por qué no es una identidad de series formales?
   Pista: busca «Dobinski formula Bell numbers».
5. ¿Qué cuenta la sucesión de los grafos no etiquetados conexos y por qué ahí no sirve la fórmula exponencial?
   Pista: busca «unlabeled connected graphs Euler transform OEIS A001349».

## Para saber más

### Para saber más

- [Analytic Combinatorics](https://algo.inria.fr/flajolet/Publications/book.pdf) · el libro de Flajolet y Sedgewick; la parte A es el método simbólico, en inglés
- [Symbolic method (combinatorics)](https://en.wikipedia.org/wiki/Symbolic_method_%28combinatorics%29) · resumen de las construcciones y sus traducciones, en inglés
- [Exponential formula](https://en.wikipedia.org/wiki/Exponential_formula) · la fórmula exponencial con ejemplos, en inglés
- [Stirling numbers of the first kind](https://en.wikipedia.org/wiki/Stirling_numbers_of_the_first_kind) · definición, recurrencias y series, en inglés
- [A001187 en la OEIS](https://oeis.org/A001187) · los grafos conexos etiquetados, con referencias, en inglés
- [Analytic Combinatorics en Princeton](https://ac.cs.princeton.edu/home/) · el sitio del libro y del curso en línea de Sedgewick, en inglés
