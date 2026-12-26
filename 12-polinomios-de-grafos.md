---
titulo: "Polinomios de grafos: cromático y de Tutte"
curso: "Combinatoria algebraica"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Polinomios de grafos: cromático y de Tutte

*¿De cuántas formas se pintan los vértices de un grafo con k colores sin que dos vecinos compartan color? La respuesta es un polinomio en k, y se calcula con un solo truco: borrar una arista o contraerla. Ese truco tiene consecuencias inesperadas: el polinomio evaluado en −1 cuenta las maneras de orientar las aristas sin crear ciclos, y todos los invariantes que obedecen el mismo truco (árboles generadores, bosques, flujos, la fiabilidad de una red, la función de partición de un imán) son evaluaciones de un único polinomio en dos variables, el de Tutte.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La coloración y el número cromático están en Matemáticas discretas; aquí, contar coloraciones con k colores

En [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html) se pregunta cuál es el **menor** número de colores con que se pueden pintar los vértices de un grafo sin que dos vecinos coincidan: el número cromático $\chi(G)$. Aquí la pregunta es más fina: con $k$ colores disponibles, **¿cuántas** coloraciones hay? El número cromático es solo el primer $k$ para el que la respuesta deja de ser cero.

> **Imagínalo así.** Piensa en un horario de exámenes: cada vértice es un examen, cada arista une dos exámenes que comparten algún estudiante y cada color es una franja horaria. Una coloración propia es un horario sin choques. Contar los horarios posibles con $k$ franjas, para cada $k$, dice mucho más que saber cuál es el mínimo de franjas.

**Definición 12.1** (coloración propia y polinomio cromático). Sea $G=(V,E)$ un grafo con $n$ vértices y $k\ge0$ un entero. Una **coloración propia** (*proper coloring*) con $k$ colores es una función $f\colon V\to\{1,\dots,k\}$ con $f(u)\neq f(v)$ para cada arista $uv$. El número de coloraciones propias se escribe $P(G,k)$; como se probará enseguida, es un polinomio en $k$, el **polinomio cromático** (*chromatic polynomial*) de $G$.

Los primeros ejemplos salen eligiendo colores de a un vértice. Sin aristas, cada vértice elige libremente: $P(\overline{K_n},k)=k^n$. En el triángulo $K_3$, el primer vértice tiene $k$ opciones, el segundo $k-1$ y el tercero $k-2$: $P(K_3,k)=k(k-1)(k-2)$. En general, $P(K_n,k)=k(k-1)\cdots(k-n+1)$, el factorial decreciente, cuyos coeficientes son los números de Stirling de primera especie con signo del [capítulo 2](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html). En un árbol de $n$ vértices, se pinta la raíz y después cada vértice solo debe evitar el color de su padre: $k(k-1)^{n-1}$.

El grafo **diamante** del [capítulo 11](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html) (vértices $1,2,3,4$ y aristas $12,13,23,24,34$) se cuenta igual: los vértices $2$ y $3$ son vecinos ($k(k-1)$ formas), y después $1$ y $4$ deben evitar esos dos colores, cada uno por su lado:

$$
P(\text{diamante},k)=k(k-1)(k-2)^2.\tag{12.1}
$$

Con $k=3$ hay $3\cdot2\cdot1\cdot1=6$ coloraciones; con $k=2$, ninguna, porque el triángulo $1,2,3$ no se deja pintar con dos colores. Así, $\chi(\text{diamante})=3$.

*Diagrama: **Contar coloraciones eligiendo de a un vértice.** En el diamante, el vértice $2$ tiene $k$ colores, el $3$ debe evitar uno ($k-1$), y el $1$ y el $4$ deben evitar dos cada uno ($k-2$). A la derecha, una de las $6$ coloraciones con $k=3$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-diagrama-1))

No todo grafo se deja contar así: en el ciclo $C_4$ el último vértice tiene dos vecinos ya pintados, que pueden tener el mismo color o no, y el número de opciones cambia. Hace falta una herramienta general.

> **Laboratorio interactivo: Contar coloraciones: mueve k y compara el polinomio cromático con el conteo exhaustivo de coloraciones propias**
>
> Elige un grafo y mueve $k$. El laboratorio recorre las $k^n$ asignaciones de colores, cuenta las propias y las compara con $P(G,k)$; dibuja una coloración propia (cambia con «otra») y las barras de $P(G,k)$ para $k=0,\dots,6$.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-lab-2

## El polinomio cromático y la recurrencia de borrar y contraer

Recuerda del [capítulo 11](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html) las dos operaciones con una arista $e=uv$: **borrar** (*delete*), $G\setminus e$, la quita; **contraer** (*contract*), $G/e$, pega $u$ y $v$ en un solo vértice. Al contraer pueden aparecer aristas paralelas, que no cambian qué coloraciones son propias (se reemplazan por una sola), y lazos, que no dejan ninguna ($P=0$).

**Teorema 12.2** (borrar y contraer). Si $e=uv$ es una arista de $G$ que no es un lazo,

$$
P(G,k)=P(G\setminus e,k)-P(G/e,k).\tag{12.2}
$$

La idea: en $G\setminus e$ los extremos de $e$ pueden quedar con colores distintos (eso es una coloración de $G$) o con el mismo (eso es una coloración de $G/e$).

**Demostración · [Teorema 12.2](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-borrar-contraer).** Las coloraciones propias de $G\setminus e$ se parten en dos clases. Las que dan a $u$ y $v$ colores distintos respetan también la arista $e$: son exactamente las coloraciones propias de $G$. Las que dan a $u$ y $v$ el mismo color $c$ corresponden, una a una, a las coloraciones propias de $G/e$: el vértice pegado recibe el color $c$ y los demás conservan el suyo; una arista de $G/e$ que sale del vértice pegado viene de una arista que salía de $u$ o de $v$, y es propia en un lado si y solo si lo es en el otro. Así, $P(G\setminus e,k)=P(G,k)+P(G/e,k)$.

∎

**Corolario 12.3** (es un polinomio). $P(G,k)$ es un polinomio en $k$ con coeficientes enteros. Si $G$ no tiene lazos, es mónico de grado $n$, el número de vértices.

**Demostración · [Corolario 12.3](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-es-polinomio).** Inducción sobre el número de aristas. Sin aristas, $P=k^n$. Si hay un lazo, $P=0$. Si no, se elige una arista $e$ y se aplica [Teorema 12.2](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-borrar-contraer): $G\setminus e$ tiene $n$ vértices y una arista menos, así que por hipótesis $P(G\setminus e,k)$ es mónico de grado $n$; $G/e$ tiene $n-1$ vértices y una arista menos, y $P(G/e,k)$ tiene grado a lo sumo $n-1$. La diferencia es un polinomio entero mónico de grado $n$.

∎

Para el ciclo $C_4$: al borrar una arista queda el camino de cuatro vértices, un árbol, y al contraerla queda el triángulo. Por tanto

$$
P(C_4,k)=k(k-1)^3-k(k-1)(k-2)=k(k-1)(k^2-3k+3).
$$

Y el diamante se obtiene borrando y contrayendo su arista central $c=23$: $G\setminus c=C_4$ y $G/c$ es, tras fundir las paralelas, el camino de tres vértices, con $P=k(k-1)^2$. La diferencia $k(k-1)(k^2-3k+3)-k(k-1)^2=k(k-1)(k-2)^2$ confirma [(12.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-diamante).

*Diagrama: **El árbol de borrar y contraer del diamante.** Cada nodo es un grafo; la rama de la izquierda borra la arista marcada y la de la derecha la contrae. Las hojas son árboles y un triángulo, cuyos polinomios se conocen; subiendo, cada nodo resta el de la derecha al de la izquierda.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-diagrama-2))

> **Laboratorio interactivo: Borrar y contraer: elige una arista de un grafo que dibujas y mira el árbol de recursión hasta grafos sin aristas**
>
> Dibuja un grafo (toca dos vértices para poner o quitar una arista) y elige la arista con la que empieza la recursión. El laboratorio despliega el árbol: cada nodo muestra su grafo y su polinomio, y la raíz suma con signo las hojas. Con «parar en bosques» las hojas son bosques; sin esa opción, la recursión llega a grafos sin aristas.
>
> Toca una arista para que la recursión empiece por ella.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-lab-1

## Propiedades: grado, coeficientes que alternan y el teorema de Whitney

La recurrencia da propiedades que valen para todo grafo.

**Proposición 12.4** (los coeficientes alternan). Sea $G$ un grafo simple con $n$ vértices y $m$ aristas. Entonces

$$
P(G,k)=\sum_{i=0}^{n}(-1)^i a_i\,k^{n-i},\qquad a_0=1,\quad a_1=m,\quad a_i\ge0,
$$

y $k$ divide a $P(G,k)$ si $n\ge1$.

La idea: borrar conserva el patrón de signos, y contraer lo corre un lugar, de modo que restar lo vuelve a alinear.

**Demostración · [Proposición 12.4](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-coeficientes).** Inducción sobre $m$. Sin aristas, $P=k^n$, con $a_0=1$ y los demás nulos. Si $m\ge1$, toma una arista $e$. $G\setminus e$ es simple con $m-1$ aristas: $P(G\setminus e,k)=\sum(-1)^ib_ik^{n-i}$ con $b_0=1$, $b_1=m-1$ y $b_i\ge0$. $G/e$, tras fundir sus aristas paralelas, es simple con $n-1$ vértices: $P(G/e,k)=\sum(-1)^jc_jk^{n-1-j}$ con $c_0=1$ y $c_j\ge0$. Entonces

$$
-P(G/e,k)=\sum_j(-1)^{j+1}c_jk^{n-(j+1)},
$$

que tiene el mismo patrón de signos que $P(G\setminus e,k)$. Sumando, $a_i=b_i+c_{i-1}\ge0$, $a_0=1$ y $a_1=(m-1)+1=m$. Por último, $P(G,0)=0$ si hay al menos un vértice (no hay funciones a un conjunto vacío de colores), así que el término constante es cero.

∎

Así, por ejemplo, $k^4-3k^3+3k^2$ no es el polinomio cromático de ningún grafo: tendría $3$ aristas, y un grafo con aristas tiene $P(G,1)=0$ (con un color no hay coloración propia), pero $1-3+3=1$.

Hassler Whitney dio en 1932 una fórmula cerrada para los coeficientes. La primera versión es la inclusión-exclusión del [capítulo 10](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html) en el álgebra de Boole de los conjuntos de aristas. Escribe $c(A)$ para el número de componentes del grafo con todos los vértices y solo las aristas de $A$.

**Teorema 12.5** (expansión de Whitney)

$$
P(G,k)=\sum_{A\subseteq E}(-1)^{|A|}\,k^{c(A)}.\tag{12.3}
$$

**Demostración · [Teorema 12.5](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-whitney).** Entre las $k^n$ funciones $f\colon V\to\{1,\dots,k\}$, sea $B_e$ el conjunto de las que dan el mismo color a los dos extremos de la arista $e$. Las coloraciones propias son las que no están en ningún $B_e$. Por inclusión-exclusión ([Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html)), su número es $\sum_{A\subseteq E}(-1)^{|A|}\bigl|\bigcap_{e\in A}B_e\bigr|$. Una función está en todos los $B_e$ con $e\in A$ si y solo si es constante en cada componente de $(V,A)$, y hay $k^{c(A)}$ de esas.

∎

En el triángulo: el vacío aporta $k^3$; cada una de las tres aristas, $-k^2$; cada uno de los tres pares, $+k$; y las tres juntas, $-k$. Suma: $k^3-3k^2+2k$.

*Diagrama: **La expansión de Whitney del triángulo.** Los ocho subconjuntos de aristas, cada uno con su signo $(-1)^{|A|}$ y su término $k^{c(A)}$. Los dos pares y el triple, que tienen una sola componente, aportan $+k,+k,+k$ y $-k$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-diagrama-4))

Muchos subconjuntos dan el mismo término: lo único que importa de $A$ es la partición de los vértices en las componentes de $(V,A)$. Esas particiones, cuyos bloques inducen subgrafos conexos, forman el **retículo de enlaces** (*bond lattice*) $L_G$, ordenado por refinamiento: es el retículo de los cerrados del matroide gráfico del [capítulo 11](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html). La segunda versión del teorema agrupa los términos con la función de Möbius de ese retículo.

**Teorema 12.6** (Whitney por la función de Möbius). Sea $\hat0$ la partición de $V$ en vértices sueltos y $|\pi|$ el número de bloques de $\pi$. Entonces

$$
P(G,k)=\sum_{\pi\in L_G}\mu(\hat0,\pi)\,k^{|\pi|}.\tag{12.4}
$$

La idea: cada función $f$ (propia o no) define la partición de los vértices en «manchas» del mismo color conectadas por aristas; contar funciones por su mancha y despejar con la inversión de Möbius deja las que no tienen manchas.

**Demostración · [Teorema 12.6](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-whitney-moebius).** Para $f\colon V\to\{1,\dots,k\}$, sea $\pi_f\in L_G$ la partición en las componentes del grafo cuyas aristas son las de $G$ con extremos del mismo color. Para $\sigma\in L_G$, sea $g(\sigma)$ el número de $f$ con $\pi_f=\sigma$. Una $f$ cumple $\pi_f\ge\sigma$ (cada bloque de $\sigma$ dentro de un bloque de $\pi_f$) si y solo si es constante en cada bloque de $\sigma$: los bloques son conexos, y sus aristas internas quedan monocromáticas. Por tanto

$$
\sum_{\pi\ge\sigma}g(\pi)=k^{|\sigma|}\quad\text{para todo }\sigma\in L_G.
$$

La inversión de Möbius «desde arriba» en $L_G$ ([capítulo 10](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html)) da $g(\sigma)=\sum_{\pi\ge\sigma}\mu(\sigma,\pi)k^{|\pi|}$. Las coloraciones propias son las $f$ sin aristas monocromáticas, es decir, con $\pi_f=\hat0$: su número es $g(\hat0)$.

∎

Para $K_n$, todo bloque es conexo y $L_{K_n}$ es el retículo de todas las particiones de $\{1,\dots,n\}$. Comparando [(12.4)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-moebius) con $k(k-1)\cdots(k-n+1)$, el coeficiente de $k^1$ es $\mu(\hat0,\hat1)=(-1)^{n-1}(n-1)!$, el valor que el capítulo 10 calculó en el retículo de particiones. Hay además una lectura de los $a_i$ sin signos, también de Whitney: con un orden fijo de las aristas, un **circuito roto** (*broken circuit*) es un ciclo sin su arista menor, y $a_i$ cuenta los conjuntos de $i$ aristas que no contienen ningún circuito roto.

*Diagrama: **Dos retículos de enlaces.** A la izquierda, el camino $1$–$2$–$3$: sus enlaces son $\hat0$, $\{12\mid3\}$, $\{1\mid23\}$ y $\hat1$ ($\{13\mid2\}$ no, porque $1$ y $3$ no son vecinos), con $\mu=1,-1,-1,1$ y $P=k^3-2k^2+k$. A la derecha, el triángulo, cuyo retículo es el de todas las particiones de tres elementos, con $\mu=1,-1,-1,-1,2$ y $P=k^3-3k^2+2k$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-diagrama-5))

*Diagrama: **Polinomios cromáticos de familias conocidas.** Sin aristas, árboles, ciclos, completos, el diamante y el grafo de Petersen: la fórmula, el número cromático y el número de coloraciones con $3$ colores.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-diagrama-3))

## El teorema de Stanley: P(−1) cuenta las orientaciones acíclicas

Un polinomio se puede evaluar donde el conteo no tiene sentido. ¿Qué significa «colorear con $-1$ colores»? Richard Stanley (1973) encontró la respuesta.

**Definición 12.7** (orientación acíclica). Una **orientación** (*orientation*) de $G$ elige una dirección para cada arista. Es **acíclica** (*acyclic*) si no tiene ciclos dirigidos. Se escribe $a(G)$ para el número de orientaciones acíclicas.

El triángulo tiene $2^3=8$ orientaciones; exactamente dos (los dos sentidos de giro) son ciclos dirigidos, así que $a(K_3)=6$. Y $P(K_3,-1)=(-1)(-2)(-3)=-6$.

**Teorema 12.8** (Stanley). Para todo grafo $G$ con $n$ vértices, $a(G)=(-1)^n\,P(G,-1)=|P(G,-1)|$.

La idea: el número de orientaciones acíclicas cumple la recurrencia de borrar y contraer, pero con un signo $+$, y $(-1)^nP(G,-1)$ cumple exactamente esa misma recurrencia.

**Demostración · [Teorema 12.8](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-stanley).** Se prueba para multigrafos, por inducción sobre el número de aristas. Sin aristas, $a=1$ (la orientación vacía) y $(-1)^nP=(-1)^n(-1)^n=1$. Si hay un lazo, no hay orientaciones acíclicas y $P=0$. Si no, sea $e=uv$ una arista.

*Paso 1: $a(G)=a(G\setminus e)+a(G/e)$.* Toda orientación acíclica de $G$ se restringe a una de $G\setminus e$. Recíprocamente, una orientación acíclica $O$ de $G\setminus e$ se puede completar al menos de una manera: si orientar $u\to v$ cerrara un ciclo, habría un camino dirigido $v\leadsto u$ en $O$; si orientar $v\to u$ también lo cerrara, habría $u\leadsto v$; juntos darían un ciclo dirigido en $O$. Se completa de las dos maneras si y solo si $O$ no tiene camino dirigido entre $u$ y $v$ en ningún sentido. Esas $O$ son exactamente las que siguen siendo acíclicas al pegar $u$ con $v$, es decir, las orientaciones acíclicas de $G/e$: un ciclo dirigido de $G/e$ que pasa por el vértice pegado es, en $G\setminus e$, un ciclo o un camino dirigido entre $u$ y $v$. Contando, $a(G)=a(G\setminus e)+a(G/e)$.

*Paso 2: la misma recurrencia.* Por [Teorema 12.2](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-borrar-contraer) en $k=-1$, y como $G/e$ tiene $n-1$ vértices,

$$
(-1)^nP(G,-1)=(-1)^nP(G\setminus e,-1)+(-1)^{n-1}P(G/e,-1).
$$

Por hipótesis de inducción los dos sumandos son $a(G\setminus e)$ y $a(G/e)$, y el paso 1 da $a(G)$.

∎

Dos consecuencias. En $K_n$, una orientación acíclica es un orden total de los vértices, y en efecto $|P(K_n,-1)|=n!$. En el diamante, $|P(-1)|=1\cdot2\cdot9=18$ orientaciones acíclicas de $32$. Stanley probó más: $(-1)^nP(G,-k)$ cuenta los pares $(O,f)$ formados por una orientación acíclica $O$ y una función $f\colon V\to\{1,\dots,k\}$ con $f(u)\ge f(v)$ para cada arista orientada $u\to v$. Este fenómeno, evaluar en negativos y obtener otro conteo, se llama **reciprocidad combinatoria** (*combinatorial reciprocity*).

*Diagrama: **Las ocho orientaciones del triángulo.** Seis son acíclicas (cada una es un orden de los tres vértices, de la fuente al sumidero) y dos son ciclos dirigidos, en rojo. $P(K_3,-1)=(-1)(-2)(-3)=-6$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-diagrama-6))

> **Laboratorio interactivo: Orientaciones acíclicas: genera todas las orientaciones de un grafo pequeño y cuenta las acíclicas junto a |P(−1)|**
>
> Elige un grafo. Toca sus aristas para invertirlas: el laboratorio dice si tu orientación es acíclica o señala un ciclo dirigido. Abajo están todas las $2^m$ orientaciones, con las que tienen ciclo atenuadas, y la comparación con $|P(G,-1)|$.
>
> Toca una arista para invertirla. Abajo, toca una miniatura para cargar esa orientación.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-lab-3

## El polinomio de Tutte y su universalidad

El polinomio cromático no es el único invariante que obedece una recurrencia de borrar y contraer. El número de árboles generadores $\tau(G)$ cumple $\tau(G)=\tau(G\setminus e)+\tau(G/e)$ (los que no usan $e$ y los que la usan), y lo mismo los bosques, las orientaciones acíclicas y la probabilidad de que una red siga conexa. W. T. Tutte (1954) encontró el polinomio que los contiene a todos. Usa el rango $r(A)=n-c(A)$ del matroide gráfico.

**Definición 12.9** (polinomio de Tutte). El **polinomio de Tutte** (*Tutte polynomial*) de un grafo $G=(V,E)$ es

$$
T(G;x,y)=\sum_{A\subseteq E}(x-1)^{r(E)-r(A)}\,(y-1)^{|A|-r(A)}.\tag{12.5}
$$

El exponente de $x-1$ es el **corango** de $A$ (cuántas componentes le sobran respecto de $E$) y el de $y-1$ su **nulidad** (cuántos ciclos independientes tiene). La definición vale igual para cualquier matroide.

Para el triángulo: $A=\varnothing$ tiene corango $2$ y nulidad $0$; las tres aristas sueltas, corango $1$; los tres pares, $0$ y $0$; las tres aristas juntas, corango $0$ y nulidad $1$. Así, $T(K_3)=(x-1)^2+3(x-1)+3+(y-1)=x^2+x+y$. Del mismo modo, el diamante tiene $T=x^3+2x^2+x+2xy+y^2+y$.

**Proposición 12.10** (la recurrencia de Tutte). Si $G$ no tiene aristas, $T(G)=1$. Si $e$ es una arista:

- si no es puente ni lazo, $T(G)=T(G\setminus e)+T(G/e)$;
- si es un **puente** (*bridge*, su eliminación desconecta), $T(G)=x\,T(G/e)$;
- si es un lazo, $T(G)=y\,T(G\setminus e)$.

**Demostración · [Proposición 12.10](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-tutte-bc).** Separa la suma [(12.5)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-tutte) según $e\notin A$ o $e\in A$. Si $e\notin A$, $A$ es un conjunto de aristas de $G\setminus e$ con el mismo rango; si $e$ no es puente, $r(E)=r(E\setminus e)$ y el término es el de $A$ en $T(G\setminus e)$. Si $e\in A$ y $e$ no es lazo, escribe $A=A'\cup\{e\}$: contraer $e$ baja en uno el número de vértices sin cambiar componentes, así que $r_G(A)=r_{G/e}(A')+1$ y $r_G(E)=r_{G/e}(E\setminus e)+1$; corango y nulidad no cambian, y el término es el de $A'$ en $T(G/e)$. Eso da el primer caso. Si $e$ es puente, los $A$ sin $e$ tienen un corango más que en $G\setminus e$, y $G\setminus e$ y $G/e$ tienen el mismo polinomio (sus bosques se corresponden); queda $(x-1)T(G/e)+T(G/e)=xT(G/e)$. Si $e$ es lazo, los $A$ con $e$ tienen una nulidad más, y $G/e=G\setminus e$; queda $T(G\setminus e)+(y-1)T(G\setminus e)$.

∎

La recurrencia muestra que los coeficientes de $T$ son enteros no negativos, porque solo suma y multiplica por $x$ o $y$. También muestra su costo: cada arista que no es puente ni lazo duplica el trabajo, así que el árbol de la recursión puede tener del orden de $2^{|E|}$ hojas. En la práctica se poda: se detiene en árboles, ciclos y grafos completos, cuyos polinomios se conocen, y se reconocen los grafos isomorfos que reaparecen en distintas ramas. Ahora el resultado central: el polinomio de Tutte es **universal**.

**Teorema 12.11** (universalidad del polinomio de Tutte). Sea $f$ una función de los grafos (con aristas múltiples y lazos) en un anillo conmutativo, igual en grafos isomorfos, con $f=1$ en los grafos sin aristas, y tal que para constantes $a,b$ invertibles y $x_0,y_0$:

- $f(G)=a\,f(G\setminus e)+b\,f(G/e)$ si $e$ no es puente ni lazo;
- $f(G)=x_0\,f(G/e)$ si $e$ es puente; $f(G)=y_0\,f(G\setminus e)$ si $e$ es lazo.

Entonces

$$
f(G)=a^{|E|-r(E)}\,b^{r(E)}\;T\!\left(G;\frac{x_0}{b},\frac{y_0}{a}\right).\tag{12.6}
$$

La idea: las dos funciones cumplen la misma recurrencia con los mismos valores iniciales, y los factores $a$ y $b$ llevan la cuenta de cuántas veces se borró y cuántas se contrajo.

**Demostración · [Teorema 12.11](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-universal).** Inducción sobre $|E|$. Sin aristas, ambos lados valen $1$. Si $e$ no es puente ni lazo, $G\setminus e$ tiene el mismo rango $r$ y $G/e$ rango $r-1$, ambos con $|E|-1$ aristas. Por hipótesis de inducción, abreviando $T(\cdot)=T(\cdot\,;x_0/b,y_0/a)$,

$$
f(G)=a\cdot a^{|E|-1-r}b^{r}\,T(G\setminus e)+b\cdot a^{|E|-r}b^{r-1}\,T(G/e)=a^{|E|-r}b^{r}\bigl(T(G\setminus e)+T(G/e)\bigr),
$$

que es el lado derecho por [Proposición 12.10](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-tutte-bc). Si $e$ es puente, $G/e$ tiene rango $r-1$ y $f(G)=x_0\,a^{|E|-r}b^{r-1}T(G/e)=a^{|E|-r}b^{r}\,\tfrac{x_0}{b}T(G/e)$. Si es lazo, $G\setminus e$ tiene rango $r$ y $f(G)=y_0\,a^{|E|-1-r}b^{r}T(G\setminus e)=a^{|E|-r}b^r\,\tfrac{y_0}{a}T(G\setminus e)$.

∎

**Ejemplo 12.12** (dos invariantes como prueba). El número de bases del matroide gráfico (los árboles generadores, si $G$ es conexo) cumple $\tau(G)=\tau(G\setminus e)+\tau(G/e)$ para una arista normal, porque cada base usa $e$ o no la usa; un puente está en todas las bases, $\tau(G)=\tau(G/e)$, y un lazo en ninguna, $\tau(G)=\tau(G\setminus e)$. Así $a=b=x_0=y_0=1$ y [(12.6)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-universal) da $\tau(G)=T(G;1,1)$. Con $f(G)=2^{|E|}$, cada arista duplica: $2^{|E|}=2^{|E|-1}+2^{|E|-1}$, con $a=b=1$ y $x_0=y_0=2$; la fórmula da $2^{|E|}=T(G;2,2)$.

**Corolario 12.13** (el cromático dentro de Tutte). Si $G$ tiene $c(G)$ componentes y rango $r(E)=n-c(G)$, entonces

$$
P(G,k)=(-1)^{r(E)}\,k^{c(G)}\,T(G;1-k,0).\tag{12.7}
$$

**Demostración · [Corolario 12.13](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-cromatico-tutte).** Sea $f(G)=P(G,k)/k^{c(G)}$, que vale $1$ sin aristas. Para $e$ normal, borrar y contraer no cambian el número de componentes, y [Teorema 12.2](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-borrar-contraer) da $f(G)=f(G\setminus e)-f(G/e)$: $a=1$, $b=-1$. Si $e$ es un puente, sus dos lados se pintan por separado y $e$ solo prohíbe que sus extremos coincidan: $P(G)=\tfrac{k-1}{k}P(G\setminus e)$ y $P(G/e)=\tfrac1kP(G\setminus e)$, así que $P(G)=(k-1)P(G/e)$, y como $c(G/e)=c(G)$, $x_0=k-1$. Con un lazo, $P=0$: $y_0=0$. Por [Teorema 12.11](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-universal), $f(G)=(-1)^{r(E)}T(G;1-k,0)$.

∎

Con $K_3$: $(-1)^2k\,T(K_3;1-k,0)=k\bigl((1-k)^2+(1-k)\bigr)=k(k-1)(k-2)$. Hay además una simetría notable: si $G$ es plano y conexo, $T(G^*;x,y)=T(G;y,x)$, porque el dual intercambia corango y nulidad (es la dualidad de matroides del [capítulo 11](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html)). $K_4$, que es su propio dual, tiene un polinomio simétrico: $T(K_4)=x^3+3x^2+2x+4xy+2y+3y^2+y^3$.

*Diagrama: **El plano de Tutte.** Los puntos y las rectas donde $T(G;x,y)$ cuenta algo: $(1,1)$ árboles, $(2,1)$ bosques, $(1,2)$ subgrafos conexos, $(2,2)$ todos los subconjuntos, $(2,0)$ orientaciones acíclicas, $(0,2)$ orientaciones totalmente cíclicas; la recta $y=0$ lleva al polinomio cromático, la recta $x=0$ al de flujos, la recta $x=1$ a la fiabilidad y la hipérbola $(x-1)(y-1)=q$ al modelo de Potts.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-diagrama-7))

## Evaluaciones: árboles, bosques, flujos y fiabilidad

En [(12.5)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-tutte), poner $x=1$ anula todo término con corango positivo, y poner $y=1$ anula todo término con nulidad positiva ($0^0=1$). De ahí salen los conteos más simples. Sea $G$ conexo.

**Proposición 12.14** (evaluaciones que cuentan). $T(G;1,1)$ es el número de árboles generadores; $T(G;2,1)$, el de bosques (subconjuntos de aristas sin ciclos); $T(G;1,2)$, el de subconjuntos de aristas que conectan todos los vértices; $T(G;2,2)=2^{|E|}$; y $T(G;2,0)$ es el número de orientaciones acíclicas.

**Demostración · [Proposición 12.14](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-evaluaciones).** En $(1,1)$ solo sobreviven los $A$ con corango y nulidad cero: conectan todo y no tienen ciclos, es decir, son árboles generadores. En $(2,1)$ cada $A$ sin ciclos aporta $1^{\text{corango}}=1$ y los demás $0$. En $(1,2)$, igual con los $A$ de corango cero. En $(2,2)$ cada $A$ aporta $1$. Para $(2,0)$, [(12.7)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-cromatico-tutte) con $k=-1$ y $c(G)=1$ da $P(G,-1)=(-1)^{n-1}(-1)\,T(G;2,0)=(-1)^nT(G;2,0)$, y [Teorema 12.8](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-stanley) dice que eso es $a(G)$.

∎

El número de árboles generadores también lo da el teorema de la matriz-árbol de Kirchhoff, un determinante del laplaciano ([Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/10-arboles.html)); que coincida con $T(1,1)$ es una buena prueba de cualquier programa. Para el grafo de Petersen, ambos dan $2000$.

Hay una evaluación dual de la cromática. Fija una orientación de las aristas. Un **flujo nunca nulo** (*nowhere-zero flow*) con valores en $\mathbb Z/k\mathbb Z$ asigna a cada arista un elemento no nulo de modo que, en cada vértice, lo que entra es igual a lo que sale. Su número no depende de la orientación elegida y es el **polinomio de flujos** (*flow polynomial*):

$$
F(G,k)=(-1)^{|E|-r(E)}\,T(G;0,1-k).\tag{12.8}
$$

Si $G$ es plano y conexo, la dualidad da $P(G^*,k)=k\,F(G,k)$: colorear las caras es lo mismo que hacer circular un flujo. Para $K_4$, $F(K_4,k)=(k-1)(k-2)(k-3)$, que se anula en $k=3$: $K_4$ no admite un flujo nunca nulo con tres valores, igual que su dual, $K_4$ otra vez, no se colorea con tres colores.

*Diagrama: **Una tabla de evaluaciones.** Para el triángulo, el ciclo $C_4$, el diamante, $K_4$ y el grafo de Petersen: árboles $T(1,1)$, bosques $T(2,1)$, subgrafos conexos $T(1,2)$, orientaciones acíclicas $T(2,0)$, totalmente cíclicas $T(0,2)$ y subconjuntos $T(2,2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-diagrama-8))

La última evaluación viene de las redes de comunicación. Si cada arista funciona con probabilidad $p$, de forma independiente, la **fiabilidad** (*all-terminal reliability*) $R(G;p)$ es la probabilidad de que los enlaces que funcionan sigan conectando a todos los vértices:

$$
R(G;p)=\sum_{A\text{ conecta todo}}p^{|A|}(1-p)^{|E|-|A|}=(1-p)^{|E|-r(E)}\,p^{\,r(E)}\;T\!\left(G;1,\frac1{1-p}\right).\tag{12.9}
$$

La segunda igualdad es [Teorema 12.11](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-universal) con $f=R$: una arista normal falla (y se borra) o funciona (y se contrae), así que $a=1-p$ y $b=p$; un puente tiene que funcionar, $x_0=p$; un lazo no importa, $y_0=1$. (Para que $f$ valga $1$ sin aristas, en un grafo no conexo se toma $R$ como la probabilidad de que cada componente siga conexa.) Para el triángulo, $R=3p^2-2p^3$: con $p=0{,}9$, la red de tres nodos en anillo sigue conectada con probabilidad $0{,}972$, mientras que una cadena de tres enlaces, un árbol, solo con $p^3=0{,}729$.

*Diagrama: **Fiabilidad de cuatro redes de cuatro nodos.** La probabilidad $R(p)$ de seguir conectada en función de la probabilidad $p$ de que cada enlace funcione: la cadena (un árbol, $p^3$), el anillo $C_4$, el diamante y la malla completa $K_4$. Con $p=0{,}9$: $0{,}729$, $0{,}948$, $0{,}977$ y $0{,}996$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-diagrama-9))

> **Laboratorio interactivo: El plano de Tutte: evalúa T(x, y) en distintos puntos y mira aparecer árboles, bosques, subgrafos conexos y orientaciones**
>
> Elige un grafo y toca un punto del plano (o usa los botones de los puntos especiales). El laboratorio muestra $T(G;x,y)$ como polinomio, su valor en el punto y, si el punto es especial, lo que cuenta, comparado con un conteo directo.
>
> Toca el plano para evaluar T(G; x, y) en ese punto; cerca de un punto entero, el punto se ajusta a él.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-lab-4

> **Laboratorio interactivo: Fiabilidad de una red: asigna a cada arista una probabilidad de fallar y mira la probabilidad de que la red siga conexa**
>
> Elige una red, toca un enlace y mueve su probabilidad de fallar (o mueve todas a la vez). El laboratorio calcula la fiabilidad exacta recorriendo los $2^m$ estados de los enlaces y dibuja la curva de la fiabilidad cuando todos fallan con la misma probabilidad.
>
> Toca un enlace para elegirlo y mover solo su probabilidad de fallar.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-lab-5

### Práctica (en la terminal): Los polinomios del grafo de Petersen con NetworkX

Vas a calcular el polinomio de Tutte y el cromático del grafo de Petersen, evaluarlos y comparar $T(1,1)$ con la fórmula de Kirchhoff. Usa la carpeta `combinatoria-algebraica` y su entorno virtual de la práctica del [capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html); si no la tienes, créala como allí y activa el entorno:

```
# Windows
cd $HOME\combinatoria-algebraica
.venv\Scripts\activate

# macOS y Linux
cd ~/combinatoria-algebraica
source .venv/bin/activate
```

1. Guarda este programa como `petersen.py`:

```
"""Polinomios de Tutte y cromático del grafo de Petersen con NetworkX.

Uso: python petersen.py
"""
import networkx as nx
import numpy as np
import sympy as sp

G = nx.petersen_graph()
T = sp.expand(nx.tutte_polynomial(G))
P = sp.expand(nx.chromatic_polynomial(G))
x, y = sorted(T.free_symbols, key=str)
(z,) = P.free_symbols
k = sp.Symbol("k")
P = P.subs(z, k)

print("vértices", G.number_of_nodes(), "aristas", G.number_of_edges())
print("P(k) =", sp.factor(P))
print("coloraciones con 3 y 4 colores:", P.subs(k, 3), P.subs(k, 4))
print("|P(-1)| = orientaciones acíclicas:", abs(P.subs(k, -1)))

for punto, que in [((1, 1), "árboles generadores"), ((2, 1), "bosques"),
                   ((1, 2), "subgrafos conexos"), ((2, 0), "orientaciones acíclicas"),
                   ((2, 2), "2^15 subconjuntos")]:
    print(f"T{punto} = {T.subs({x: punto[0], y: punto[1]})}  ({que})")

# Kirchhoff: cualquier menor principal del laplaciano
L = np.diag([d for _, d in G.degree()]) - nx.to_numpy_array(G)
print("Kirchhoff:", round(np.linalg.det(L[1:, 1:])))

# El cromático dentro de Tutte: P(k) = (-1)^(n-1) k T(1-k, 0)
n = G.number_of_nodes()
print("P = (-1)^(n-1) k T(1-k, 0):", sp.expand((-1) ** (n - 1) * k * T.subs({x: 1 - k, y: 0}) - P) == 0)
```

2. Córrelo:

```
# Windows
python petersen.py

# macOS y Linux
python3 petersen.py
```

En esta máquina, la salida fue:

```
vértices 10 aristas 15
P(k) = k*(k - 2)*(k - 1)*(k**7 - 12*k**6 + 67*k**5 - 230*k**4 + 529*k**3 - 814*k**2 + 775*k - 352)
coloraciones con 3 y 4 colores: 120 12960
|P(-1)| = orientaciones acíclicas: 16680
T(1, 1) = 2000  (árboles generadores)
T(2, 1) = 22292  (bosques)
T(1, 2) = 5968  (subgrafos conexos)
T(2, 0) = 16680  (orientaciones acíclicas)
T(2, 2) = 32768  (2^15 subconjuntos)
Kirchhoff: 2000
P = (-1)^(n-1) k T(1-k, 0): True
```

**Qué observar:** que $T(1,1)=2000$, el número de árboles generadores, igual al determinante de Kirchhoff, y que $T(2,0)$ coincide con $|P(-1)|$, como dicen [Teorema 12.8](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-stanley) y [Proposición 12.14](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-evaluaciones). El grafo de Petersen tiene $120$ coloraciones con tres colores, así que $\chi=3$, y la última línea comprueba [(12.7)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-cromatico-tutte) con álgebra simbólica. NetworkX calcula $T$ con borrar y contraer: cambia el grafo por `nx.complete_graph(7)`, con $21$ aristas, y mira cuánto más tarda (en esta máquina, unos $15$ segundos contra $3$).

## Del polinomio de Tutte al modelo de Potts y al polinomio de Jones, en una mirada

El polinomio de Tutte apareció también, por su cuenta, en física estadística y en teoría de nudos.

**El modelo de Potts.** Cada vértice de $G$ es un átomo con un «espín» que toma $q$ valores, y cada arista cuyos extremos coinciden aporta una energía $-J$. La **función de partición** (*partition function*) es $Z=\sum_\sigma\exp\bigl(\beta J\cdot\#\{uv\in E:\sigma_u=\sigma_v\}\bigr)$, sumando sobre las $q^n$ asignaciones de espines, donde $\beta$ es el inverso de la temperatura. Escribiendo $e^{\beta J}=1+v$ y desarrollando el producto, Fortuin y Kasteleyn (1972) obtuvieron

$$
Z(G;q,v)=\sum_{A\subseteq E}q^{c(A)}\,v^{|A|}=q^{c(G)}\,v^{r(E)}\;T\!\left(G;1+\frac qv,\,1+v\right).\tag{12.10}
$$

Con $q=2$ es el modelo de Ising de los imanes. Si $J>0$, los vecinos prefieren alinearse (un ferromagneto) y, en redes grandes, al bajar la temperatura aparece una transición de fase: el imán se magnetiza de golpe. Toda esa física está guardada en una evaluación del polinomio de Tutte sobre una hipérbola del plano. Con $v=-1$ (un antiferromagneto a temperatura cero), [(12.10)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-potts) es exactamente la expansión de Whitney [(12.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-whitney): $Z=P(G,q)$.

**El polinomio de Jones.** Un nudo alternante se dibuja como un diagrama cuyas regiones, pintadas como un tablero de ajedrez, definen un grafo plano, su **grafo de Tait**. Morwen Thistlethwaite (1987) probó que el polinomio de Jones del nudo es, salvo un signo y una potencia de $t$, el polinomio de Tutte de ese grafo evaluado en $x=-t$, $y=-1/t$.

Una advertencia: calcular $T(G;x,y)$ es en general #P-difícil (tan difícil como contar las soluciones de cualquier problema de la clase NP). Solo unos pocos puntos y la hipérbola $(x-1)(y-1)=1$ se calculan en tiempo polinomial; el resto exige algoritmos exponenciales, como el de borrar y contraer.

*Diagrama: **Todo lo que guarda el polinomio de Tutte.** Al centro $T(G;x,y)$; alrededor, sus especializaciones con el punto o la curva donde se evalúa: el cromático, el de flujos, la fiabilidad, el modelo de Potts, el polinomio de Jones de los nudos alternantes, los conteos de árboles, bosques y orientaciones y, para el matroide de un código lineal, su enumerador de pesos (teorema de Greene, [capítulo 11](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html)).* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#12-diagrama-10))

> **En la práctica.** **Polinomios de grafos en el software.** NetworkX trae `tutte_polynomial` y `chromatic_polynomial`, que devuelven expresiones de SymPy calculadas con borrar y contraer; SageMath ofrece los mismos métodos sobre `Graph` y el polinomio de Tutte de cualquier matroide. La fiabilidad de una red se usa en el diseño de redes de comunicaciones y de energía para comparar topologías (un anillo contra una malla), y como su cálculo exacto es difícil, en la práctica se combina con cotas y simulación de Monte Carlo. En física estadística, la expansión de Fortuin-Kasteleyn es la base del algoritmo de Swendsen-Wang, que simula el modelo de Potts volteando grupos enteros de espines. Y la coloración de grafos está dentro de los compiladores: asignar registros a variables es colorear el grafo de interferencias, la idea de Gregory Chaitin (1982).

## Ejercicios

**Ejercicio 12.1** ★☆☆. Calcula el polinomio cromático de la estrella $K_{1,3}$ y del camino de cuatro vértices, y explica por qué todos los árboles de $n$ vértices tienen el mismo, $k(k-1)^{n-1}$.

**Pista.** Pinta primero un vértice y recorre el árbol desde él.

**Solución.** En un árbol, al recorrerlo desde un vértice (por ejemplo, en anchura), cada vértice nuevo tiene un único vecino ya pintado, su padre, y debe evitar solo ese color. Así, $P=k(k-1)^{n-1}$ para todo árbol. Para $K_{1,3}$ y para el camino de cuatro vértices sale $k(k-1)^3$.

**Ejercicio 12.2** ★☆☆. Demuestra que $P(C_n,k)=(k-1)^n+(-1)^n(k-1)$ para $n\ge3$.

**Pista.** Borra una arista de $C_n$ y contráela; usa inducción con $C_3=K_3$.

**Solución.** Borrar una arista deja un camino, un árbol: $k(k-1)^{n-1}$. Contraerla deja $C_{n-1}$. Por inducción, $P(C_n)=k(k-1)^{n-1}-(k-1)^{n-1}-(-1)^{n-1}(k-1)=(k-1)^{n-1}(k-1)+(-1)^n(k-1)$, que es la fórmula. Para $n=3$, $(k-1)^3-(k-1)=k(k-1)(k-2)$.

**Ejercicio 12.3** ★★☆. ¿Puede ser $k^4-4k^3+3k^2$ el polinomio cromático de un grafo? ¿Y $k^4-3k^3+3k^2-k$?

**Pista.** Mira el número de aristas que dice $a_1$, el valor en $k=1$ y el término de menor grado.

**Solución.** El primero tendría $4$ aristas, y $P(1)=1-4+3=0$, lo que es compatible; pero $P(2)=16-32+12=-4<0$, y un conteo no es negativo: no lo es. El segundo es $k(k-1)^3$, el de cualquier árbol de cuatro vértices.

**Ejercicio 12.4** ★★☆. Calcula $P$ del camino $1$–$2$–$3$ con la expansión de Whitney [(12.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-whitney) y con el retículo de enlaces [(12.4)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-moebius).

**Pista.** El camino tiene dos aristas y cuatro subconjuntos; su retículo de enlaces tiene cuatro elementos.

**Solución.** Whitney: $k^3-k^2-k^2+k=k^3-2k^2+k$. Möbius: el retículo es $\hat0<\{12\mid3\},\{1\mid23\}<\hat1$, un álgebra de Boole de dos átomos, con $\mu=1,-1,-1,1$: $k^3-k^2-k^2+k$. Ambos dan $k(k-1)^2$.

**Ejercicio 12.5** ★★☆. Cuenta las orientaciones acíclicas de $C_n$ directamente y con [Teorema 12.8](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#c12-stanley).

**Pista.** Una orientación de un ciclo tiene un ciclo dirigido solo si todas las aristas giran en el mismo sentido.

**Solución.** De las $2^n$ orientaciones, solo las dos «circulares» tienen un ciclo dirigido: $a(C_n)=2^n-2$. Con el ejercicio 2, $P(C_n,-1)=(-2)^n+(-1)^n(-2)=(-1)^n(2^n-2)$, y $(-1)^nP(C_n,-1)=2^n-2$.

**Ejercicio 12.6** ★★☆. Demuestra que $T(C_n;x,y)=x^{n-1}+x^{n-2}+\dots+x+y$ y comprueba que $T(C_n;1,1)=n$.

**Pista.** Usa la recurrencia de Tutte: en $C_n$ ninguna arista es puente; al borrar una queda un camino, todo puentes.

**Solución.** Un camino con $n-1$ aristas tiene todas sus aristas puente: $T=x^{n-1}$. Contraer una arista de $C_n$ da $C_{n-1}$, y $C_1$ es un lazo, con $T=y$. Por inducción, $T(C_n)=x^{n-1}+T(C_{n-1})=x^{n-1}+x^{n-2}+\dots+x+y$. En $(1,1)$ vale $n$: los $n$ caminos que quedan al quitar una arista.

**Ejercicio 12.7** ★★★. Sea $G$ plano y conexo, con dual $G^*$. Usa $T(G^*;x,y)=T(G;y,x)$, [(12.7)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-cromatico-tutte) y [(12.8)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-flujos) para probar que $P(G^*,k)=k\,F(G,k)$.

**Pista.** El rango de $M(G^*)$ es $|E|-r(E)$, la nulidad de $G$.

**Solución.** $G^*$ es conexo, así que $P(G^*,k)=(-1)^{r^*}k\,T(G^*;1-k,0)$ con $r^*=|E|-r(E)$. Por la dualidad, $T(G^*;1-k,0)=T(G;0,1-k)$. Y $F(G,k)=(-1)^{|E|-r(E)}T(G;0,1-k)$. Comparando, $P(G^*,k)=k\,F(G,k)$.

**Ejercicio 12.8** ★★★. Calcula la fiabilidad del diamante con [(12.9)](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html#eq:c12-fiabilidad) a partir de $T=x^3+2x^2+x+2xy+y^2+y$, y evalúala en $p=0{,}9$.

**Pista.** $|E|=5$ y $r(E)=3$. Evalúa $T(1,y)$ y sustituye $y=1/q$ con $q=1-p$.

**Solución.** $T(1,y)=1+2+1+2y+y^2+y=4+3y+y^2$. Entonces $R=q^2p^3\bigl(4+3/q+1/q^2\bigr)=p^3(4q^2+3q+1)$. Con $q=1-p$: $R=p^3(4p^2-11p+8)=4p^5-11p^4+8p^3$. En $p=0{,}9$: $R\approx0{,}977$.

## Con la IA

### Prompt para la IA: Borrar y contraer a mano

```
Dame un grafo de cinco vértices y siete aristas, sin decirme su polinomio cromático. Guíame a calcularlo con borrar y contraer: pregúntame qué arista elijo en cada paso, revisa los grafos que obtengo (y si fundí bien las aristas paralelas) y detente en árboles y grafos completos. Al final compara mi resultado con la expansión de Whitney y dime si el número de aristas y el signo de los coeficientes cuadran.
```

### Prompt para la IA: Otro invariante de Tutte

```
Quiero entender el teorema de universalidad. Propónme un invariante de grafos que cumpla una recurrencia de borrar y contraer (por ejemplo, el número de subgrafos generadores con un número par de aristas, o la fiabilidad con probabilidades distintas en puentes) y pídeme que identifique las constantes a, b, x₀ e y₀. Después ayúdame a escribirlo como evaluación del polinomio de Tutte y a comprobarlo en el triángulo.
```

## La idea clave

Todo invariante de grafos que se calcula borrando y contrayendo es una evaluación del polinomio de Tutte.

## Pruébate

### Pruébate

- **¿Qué cuenta el polinomio cromático $P(G,k)$?**
  Respuesta: El número de coloraciones propias de los vértices con $k$ colores disponibles.
- **¿Cuál es la recurrencia de borrar y contraer?**
  Respuesta: $P(G,k)=P(G\setminus e,k)-P(G/e,k)$: en $G\setminus e$ los extremos de $e$ tienen colores distintos (coloraciones de $G$) o iguales (coloraciones de $G/e$).
- **¿Qué dicen el grado y los dos primeros coeficientes de $P(G,k)$?**
  Respuesta: El grado es el número de vértices, el coeficiente principal es $1$ y el siguiente es menos el número de aristas; los signos alternan.
- **¿Qué cuenta $|P(G,-1)|$?**
  Respuesta: Las orientaciones acíclicas de $G$ (teorema de Stanley).
- **¿Cómo se define el polinomio de Tutte?**
  Respuesta: $T(G;x,y)=\sum_{A\subseteq E}(x-1)^{r(E)-r(A)}(y-1)^{|A|-r(A)}$, con $r(A)=n-c(A)$.
- **¿Qué dice la universalidad de Tutte?**
  Respuesta: Que todo invariante que cumple una recurrencia de borrar y contraer (con valores dados en puentes y lazos) es un múltiplo de una evaluación de $T$.
- **¿Qué cuentan $T(1,1)$ y $T(2,1)$ en un grafo conexo?**
  Respuesta: Los árboles generadores y los bosques.
- **¿Qué tiene que ver el modelo de Potts con el polinomio cromático?**
  Respuesta: Su función de partición es una evaluación de $T$, y a temperatura cero en el caso antiferromagnético ($v=-1$) es $P(G,q)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice la conjetura de los 5 flujos de Tutte y qué demostró Paul Seymour con su teorema de los 6 flujos?
   Pista: busca «Tutte 5-flow conjecture Seymour 6-flow theorem».
2. ¿Por qué las raíces reales de un polinomio cromático nunca están en el intervalo $(0,1)$, y qué se sabe de la cota $32/27$ de Jackson?
   Pista: busca «chromatic roots zero-free interval 32/27 Jackson».
3. ¿Qué probaron Jaeger, Vertigan y Welsh sobre la complejidad de evaluar el polinomio de Tutte en cada punto del plano?
   Pista: busca «Jaeger Vertigan Welsh complexity Tutte polynomial».
4. ¿Qué dice la conjetura de Read sobre los coeficientes del polinomio cromático y cómo la demostró June Huh con geometría algebraica?
   Pista: busca «Read's conjecture log-concave chromatic polynomial June Huh».
5. ¿Qué es el teorema de Birkhoff-Lewis y por qué Birkhoff introdujo el polinomio cromático en 1912 buscando demostrar el teorema de los cuatro colores?
   Pista: busca «Birkhoff 1912 chromatic polynomial four color theorem».

## Para saber más

### Para saber más

- [Chromatic polynomial](https://en.wikipedia.org/wiki/Chromatic_polynomial) · definición, borrar y contraer, propiedades y ejemplos, en inglés
- [Tutte polynomial](https://en.wikipedia.org/wiki/Tutte_polynomial) · definición, especializaciones, dualidad y complejidad, en inglés
- [tutte_polynomial en NetworkX](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.polynomials.tutte_polynomial.html) · la función, su algoritmo y ejemplos, en inglés
- [Potts model](https://en.wikipedia.org/wiki/Potts_model) · el modelo de física estadística y su relación con el polinomio de Tutte, en inglés
- [Acyclic orientation](https://en.wikipedia.org/wiki/Acyclic_orientation) · orientaciones acíclicas y el teorema de Stanley, en inglés
