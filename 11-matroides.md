---
titulo: "Matroides"
curso: "Combinatoria algebraica"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Matroides

*Unos vectores son linealmente independientes; unas aristas forman un bosque. Parecen dos mundos, pero obedecen las mismas tres reglas, y esas tres reglas bastan para probar que el algoritmo voraz acierta, para hablar de un dual que convierte árboles en coárboles y para borrar y contraer como se hace en un grafo. Esa estructura común es un matroide. Este capítulo la presenta con sus axiomas equivalentes, el teorema del algoritmo voraz con demostración, la dualidad de los grafos planos, los menores y el plano de Fano, el matroide que solo se deja dibujar con vectores cuando 1 + 1 = 0.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Lo que tienen en común los vectores independientes y los bosques de un grafo

Toma el grafo **diamante**: cuatro vértices $1,2,3,4$ y cinco aristas, $a=12$, $b=13$, $c=23$, $d=24$ y $e=34$. Un conjunto de aristas es un **bosque** si no contiene ciclos: $\{a,b,d\}$ lo es, $\{a,b,c\}$ no, porque cierra el triángulo $1,2,3$. Ahora toma cinco vectores de $\mathbb R^4$, uno por arista: a la arista $ij$ le toca $e_i-e_j$, la columna de la **matriz de incidencia orientada** (*oriented incidence matrix*) del grafo. Las columnas de $a$, $b$ y $c$ son dependientes, porque $(e_1-e_2)+(e_2-e_3)-(e_1-e_3)=0$; las de $a$, $b$ y $d$ son independientes.

No es casualidad: en el diamante, un conjunto de aristas es un bosque **exactamente** cuando sus columnas son linealmente independientes. Los dos mundos tienen los mismos conjuntos «buenos», los mismos conjuntos buenos máximos (los árboles generadores, ocho en total, o las bases del espacio de columnas) y los mismos conjuntos «malos» mínimos (los tres ciclos $\{a,b,c\}$, $\{c,d,e\}$ y $\{a,b,d,e\}$, o las dependencias mínimas entre columnas).

> **Imagínalo así.** Un matroide es como un juego de construcción del que solo se conoce el reglamento: qué combinaciones de piezas «se sostienen». No importa si las piezas son vectores, aristas o puntos de un plano; lo que importa es que, cuando un montaje que se sostiene es más chico que otro, siempre se le puede agregar una pieza del grande sin que se caiga.

*Diagrama: **Dos mundos, una independencia.** A la izquierda, el diamante con sus cinco aristas; a la derecha, las cinco columnas de su matriz de incidencia orientada. Los bosques $\{a,b,d\}$ y las columnas independientes coinciden, y el ciclo $\{a,b,c\}$ es la dependencia $a+c-b=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-diagrama-1))

Hassler Whitney notó esta coincidencia en 1935, en el artículo «On the abstract properties of linear dependence», y llamó **matroide** (*matroid*) a la estructura que queda cuando se olvida de dónde salieron las piezas. Takeo Nakasawa llegó por su cuenta a la misma idea en esos años. Desde entonces el matroide es la manera de hablar de independencia sin vectores: en grafos, en códigos, en optimización y, como se verá en el [capítulo 12](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html), en los polinomios que se calculan borrando y contrayendo aristas.

## Los axiomas: independientes, bases, circuitos y rango

**Definición 11.1** (matroide). Un **matroide** $M$ es un par $(E,\mathcal I)$ formado por un conjunto finito $E$, el **conjunto base** (*ground set*), y una familia $\mathcal I$ de subconjuntos de $E$, los **independientes** (*independent sets*), que cumple:

1. (I1) $\varnothing\in\mathcal I$.
2. (I2) Si $J\in\mathcal I$ e $I\subseteq J$, entonces $I\in\mathcal I$ (la familia es **hereditaria**, *hereditary*).
3. (I3) Si $I,J\in\mathcal I$ y $|I|<|J|$, existe $x\in J\setminus I$ tal que $I\cup\{x\}\in\mathcal I$ (el **axioma de aumento**, *augmentation axiom*).

Un subconjunto de $E$ que no es independiente es **dependiente** (*dependent*).

El ejemplo más simple es el **matroide uniforme** (*uniform matroid*) $U_{k,n}$: $E=\{1,\dots,n\}$ y los independientes son los subconjuntos de a lo sumo $k$ elementos. (I1) e (I2) son inmediatos, y si $|I|<|J|\le k$, cualquier $x\in J\setminus I$ sirve. El contraejemplo clásico viene de los **emparejamientos** (*matchings*), los conjuntos de aristas sin vértices en común. En el camino $p$–$q$–$r$–$s$ con aristas $pq$, $qr$ y $rs$, los emparejamientos son hereditarios, pero $I=\{qr\}$ y $J=\{pq,rs\}$ violan (I3): las dos aristas de $J$ tocan a $qr$. Ese mismo camino reaparece en la sección del algoritmo voraz.

*Diagrama: **El axioma de aumento en el diamante.** El bosque $I=\{a,e\}$ tiene dos aristas y el árbol $J=\{b,c,d\}$ tiene tres. Las aristas de $J$ que se pueden agregar a $I$ sin cerrar un ciclo son $b$, $c$ y $d$. En el camino de emparejamientos, en cambio, ninguna arista de $J=\{pq,rs\}$ se puede agregar a $I=\{qr\}$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-diagrama-3))

De los independientes salen tres nociones más.

**Definición 11.2** (bases, circuitos y rango). Sea $M=(E,\mathcal I)$ un matroide. Una **base** (*basis*) es un independiente maximal. Un **circuito** (*circuit*) es un dependiente minimal: todos sus subconjuntos propios son independientes. El **rango** (*rank*) de $A\subseteq E$ es $r(A)=\max\{|I|: I\in\mathcal I,\ I\subseteq A\}$, y el rango del matroide es $r(E)$. Un elemento $x$ con $\{x\}$ dependiente es un **lazo** (*loop*); uno que está en todas las bases es un **colazo** (*coloop*).

En el diamante, las bases son los ocho árboles generadores, los circuitos son los tres ciclos y $r(A)=4-c(A)$, donde $c(A)$ es el número de componentes del grafo con los cuatro vértices y las aristas de $A$. En $U_{k,n}$, las bases son los $\binom nk$ subconjuntos de tamaño $k$ y los circuitos, los $\binom n{k+1}$ de tamaño $k+1$.

**Proposición 11.3** (los independientes maximales de un conjunto tienen el mismo tamaño). Para todo $A\subseteq E$, todos los independientes maximales contenidos en $A$ tienen $r(A)$ elementos. En particular, todas las bases tienen el mismo tamaño $r(E)$.

La idea: si uno fuera más chico, el axioma de aumento le agregaría un elemento del otro, y dejaría de ser maximal.

**Demostración · [Proposición 11.3](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-maximales).** Sean $J_1,J_2\subseteq A$ independientes maximales dentro de $A$ con $|J_1|<|J_2|$. Por (I3) hay $x\in J_2\setminus J_1$ con $J_1\cup\{x\}$ independiente, y $J_1\cup\{x\}\subseteq A$. Eso contradice que $J_1$ sea maximal en $A$. Así, todos los maximales de $A$ tienen el mismo tamaño, que es el máximo, $r(A)$. Con $A=E$ se obtiene el caso de las bases.

∎

Los circuitos tienen una propiedad que en un grafo es evidente: dos ciclos que comparten una arista, unidos y sin esa arista, contienen otro ciclo.

**Lema 11.4** (eliminación de circuitos). Si $C_1\neq C_2$ son circuitos y $e\in C_1\cap C_2$, existe un circuito $C_3\subseteq(C_1\cup C_2)\setminus\{e\}$.

La idea: si $(C_1\cup C_2)\setminus\{e\}$ fuera independiente, tendría un elemento más que cualquier independiente maximal de $C_1\cup C_2$ que se arme alrededor de $C_1$ menos un punto.

**Demostración · [Lema 11.4](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-eliminacion).** Ningún circuito contiene a otro distinto (por minimalidad), así que existe $f\in C_1\setminus C_2$. Sea $U=C_1\cup C_2$ y supón que $U\setminus\{e\}$ es independiente. El conjunto $C_1\setminus\{f\}$ es independiente; extiéndelo, agregando elementos de $U$ mientras se pueda, a un independiente $J\subseteq U$ maximal en $U$. Como $C_1$ es dependiente, $f\notin J$. Como $C_2$ es dependiente, $C_2\not\subseteq J$: falta algún $g\in C_2$, y $g\neq f$ porque $f\notin C_2$. Entonces $|J|\le|U|-2$. Pero $U\setminus\{e\}$ es un independiente de tamaño $|U|-1$ dentro de $U$, y por [Proposición 11.3](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-maximales) todos los maximales de $U$ tienen el mismo tamaño $r(U)\ge|U|-1$. Contradicción: $U\setminus\{e\}$ es dependiente y contiene un circuito $C_3$, que no contiene a $e$.

∎

**Corolario 11.5** (circuito fundamental). Si $I$ es independiente e $I\cup\{e\}$ es dependiente, entonces $I\cup\{e\}$ contiene un único circuito, $C(e,I)$, y este contiene a $e$.

**Demostración · [Corolario 11.5](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-circuito-fundamental).** Un conjunto dependiente contiene un dependiente minimal, es decir, un circuito. Todo circuito dentro de $I\cup\{e\}$ contiene a $e$, porque $I$ es independiente. Si hubiera dos distintos, $C_1$ y $C_2$, [Lema 11.4](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-eliminacion) daría un circuito dentro de $(C_1\cup C_2)\setminus\{e\}\subseteq I$, imposible.

∎

En un grafo, $C(e,T)$ es el ciclo que se cierra al agregar la arista $e$ a un árbol generador $T$: el **ciclo fundamental** que usa la fórmula de Kirchhoff. Con estas piezas se puede describir un matroide de cuatro maneras.

**Teorema 11.6** (los axiomas equivalentes). Un matroide sobre $E$ queda determinado por cualquiera de estas familias, y cada una se caracteriza por sus axiomas:

- **Bases** $\mathcal B$: (B1) $\mathcal B\ne\varnothing$; (B2) si $B_1,B_2\in\mathcal B$ y $x\in B_1\setminus B_2$, existe $y\in B_2\setminus B_1$ con $(B_1\setminus\{x\})\cup\{y\}\in\mathcal B$.
- **Circuitos** $\mathcal C$: (C1) $\varnothing\notin\mathcal C$; (C2) ningún circuito contiene a otro; (C3) la eliminación de [Lema 11.4](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-eliminacion).
- **Rango** $r\colon 2^E\to\mathbb Z$: (R1) $0\le r(A)\le|A|$; (R2) si $A\subseteq B$, $r(A)\le r(B)$; (R3) $r(A\cup B)+r(A\cap B)\le r(A)+r(B)$ (**submodularidad**, *submodularity*).

Las traducciones son: los independientes son los subconjuntos de las bases, los conjuntos que no contienen circuitos y los $A$ con $r(A)=|A|$.

Arriba se demostraron las piezas que se usan en el capítulo: que las bases tienen un mismo tamaño, la eliminación de circuitos y el circuito fundamental. Las demás implicaciones son del mismo estilo y están completas en el libro *Matroid Theory* de James Oxley. Que una estructura admita axiomas tan distintos se llama **criptomorfismo** (*cryptomorphism*): cada área encuentra los matroides por una puerta distinta.

*Diagrama: **Cuatro puertas al mismo matroide.** Independientes, bases, circuitos y rango, con la fórmula que lleva de cada uno a los otros: las bases son los independientes maximales, los circuitos los dependientes minimales y el rango el tamaño del mayor independiente dentro de un conjunto.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-diagrama-2))

Una quinta puerta conecta con el [capítulo 10](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html). Un **plano** o **cerrado** (*flat*) es un $F\subseteq E$ al que no se le puede agregar ningún elemento sin subir el rango. Ordenados por inclusión, los cerrados forman un retículo geométrico, y todo retículo geométrico finito sale así. En un grafo, los cerrados corresponden a las particiones de los vértices en bloques conexos; ese retículo es el que usa el teorema de Whitney del capítulo siguiente.

## Matroides vectoriales y gráficos

Los dos ejemplos de la primera sección son las dos familias más importantes.

**Definición 11.7** (matroide vectorial). Sea $A$ una matriz con entradas en un cuerpo $K$ y columnas indexadas por $E$. El **matroide vectorial** (*vector matroid*) $M[A]$ tiene por independientes los conjuntos de columnas linealmente independientes sobre $K$. Su rango es $r(X)=\operatorname{rango}$ de las columnas de $X$.

**Proposición 11.8** (las columnas forman un matroide). $M[A]$ es un matroide.

**Demostración · [Proposición 11.8](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-vectorial-es-matroide).** (I1) e (I2) son inmediatos: el vacío es independiente y un subconjunto de columnas independientes es independiente. Para (I3), sean $I,J$ independientes con $|I|<|J|$. Si toda columna de $J$ estuviera en el subespacio generado por $I$, de dimensión $|I|$, ese subespacio contendría $|J|>|I|$ vectores independientes, imposible ([Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html)). Entonces alguna $x\in J$ no está en el generado de $I$; en particular $x\notin I$, e $I\cup\{x\}$ es independiente.

∎

Un ejemplo con dependencias de varios tamaños: sobre $\mathbb R$, las columnas $a=(1,0)$, $b=(0,1)$, $c=(1,1)$ y $d=(2,2)$. Como $c$ y $d$ son paralelas, $\{c,d\}$ es un circuito de dos elementos; los otros circuitos son $\{a,b,c\}$ y $\{a,b,d\}$, y hay cinco bases (todos los pares salvo $\{c,d\}$).

**Definición 11.9** (matroide gráfico). Sea $G$ un grafo (se permiten aristas múltiples y lazos) con conjunto de aristas $E$. El **matroide gráfico** (*graphic matroid* o *cycle matroid*) $M(G)$ tiene por independientes los conjuntos de aristas que no contienen ciclos, es decir, los **bosques** (*forests*).

Los árboles y los árboles generadores están en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/10-arboles.html); aquí solo hace falta un hecho: un bosque con $k$ aristas sobre $n$ vértices tiene $n-k$ componentes, porque cada arista sin ciclo une dos componentes en una.

**Proposición 11.10** (los bosques forman un matroide). $M(G)$ es un matroide. Su rango es $r(A)=n-c(A)$, donde $n$ es el número de vértices y $c(A)$ el de componentes del subgrafo generador con aristas $A$. Sus circuitos son los ciclos de $G$ (un lazo es un ciclo de una arista) y, si $G$ es conexo, sus bases son los árboles generadores.

La idea: un bosque más grande tiene menos componentes, así que alguna de sus aristas une dos componentes del bosque chico.

**Demostración · [Proposición 11.10](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-grafico-es-matroide).** (I1) e (I2): el vacío no tiene ciclos y quitar aristas no crea ciclos. Para (I3), sean $I,J$ bosques con $|I|<|J|$. Por el hecho anterior, $I$ tiene $n-|I|$ componentes y $J$ tiene $n-|J|<n-|I|$. Si cada arista de $J$ tuviera sus dos extremos en una misma componente de $I$, cada componente de $J$ estaría contenida en una de $I$, y $J$ tendría al menos tantas componentes como $I$. Luego hay $x\in J$ cuyos extremos están en componentes distintas de $I$; esa arista no está en $I$ y no cierra ciclo, así que $I\cup\{x\}$ es un bosque. Un bosque maximal dentro de $A$ es un bosque generador de cada componente de $A$, con $n-c(A)$ aristas: ese es $r(A)$. Un dependiente minimal es un conjunto con un ciclo cuyos subconjuntos propios no tienen ciclos: un ciclo.

∎

**Ejemplo 11.11** (el matroide de K₄). $M(K_4)$ tiene seis elementos y rango $3$. Sus bases son los $4^{4-2}=16$ árboles generadores de $K_4$ (la fórmula de Cayley del [capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html)). Sus circuitos son siete: los cuatro triángulos y los tres ciclos de cuatro aristas. Tiene $38$ independientes: $1+6+15+16$, el vacío, las seis aristas sueltas, los quince pares (dos aristas nunca forman ciclo) y los dieciséis árboles.

Todo matroide gráfico es vectorial, y sobre cualquier cuerpo: es lo que mostró el diamante.

**Proposición 11.12** (los grafos son vectoriales). Sea $D$ la matriz de incidencia orientada de $G$ (cada arista $ij$ que no es lazo da la columna $e_i-e_j$ para una orientación cualquiera, y cada lazo, la columna cero) sobre un cuerpo $K$. Entonces $M(G)=M[D]$.

**Demostración · [Proposición 11.12](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-grafico-es-vectorial).** Si un conjunto de aristas contiene un ciclo, recorriéndolo y sumando cada columna con signo $+$ o $-$ según si la arista se recorre a favor o en contra de su orientación, se obtiene $0$: las columnas son dependientes. Si es un bosque no vacío, tiene una hoja $v$, un vértice tocado por una sola arista $x$ del bosque. En una combinación lineal nula, la coordenada $v$ solo recibe aporte de la columna de $x$, así que su coeficiente es $0$; se quita $x$ y se repite con el bosque más chico. Todos los coeficientes son cero.

∎

> **Laboratorio interactivo: Matroide vectorial: elige vectores en el plano o el espacio y mira los independientes, las bases y los circuitos**
>
> Elige una configuración o escribe las coordenadas enteras de sus vectores (hasta siete). Toca los vectores para armar un subconjunto: el laboratorio dice si es independiente, base, circuito o dependiente, y lista todas las bases y todos los circuitos del matroide.
>
> Un subconjunto es independiente si su rango es igual a su tamaño; una base es un independiente con r(E) vectores; un circuito es dependiente pero deja de serlo al quitarle cualquier vector.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-lab-1

> **Laboratorio interactivo: Matroide gráfico: dibuja un grafo y mira cómo los bosques son los independientes y los ciclos los circuitos**
>
> Toca dos vértices para poner o quitar una arista. Después, en el modo «elegir aristas», toca aristas para armar un subconjunto: el laboratorio dice si es un bosque, su rango $n-c(A)$ y, si es un ciclo, que es un circuito. Abajo, el número de bosques, de árboles generadores y de ciclos.
>
> Modo «elegir aristas»: toca una arista para agregarla o quitarla del subconjunto A.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-lab-2

*Diagrama: **Un pequeño zoológico de matroides.** Para $U_{2,4}$, el diamante, $M(K_4)$, el plano de Fano y el no-Fano: cuántos elementos tienen, su rango, cuántas bases y cuántos circuitos, y sobre qué cuerpos se dejan representar con vectores.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-diagrama-4))

**Observación 11.13** (matroides y diagramas de Young). Las bases de $U_{k,n}$ son los subconjuntos $S=\{s_1<\dots<s_k\}$ de $\{1,\dots,n\}$, y cada uno es un camino en la caja $k\times(n-k)$ del [capítulo 5](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html): el diagrama de Young con filas $\lambda_i=s_{k+1-i}-(k+1-i)$. Si se fija $T$ y se toman como bases solo los $S$ que dominan a $T$ coordenada a coordenada ($s_i\ge t_i$), se obtiene otro matroide, el **matroide de Schubert** (*Schubert matroid*): sus bases son los diagramas de la caja que contienen al diagrama de $T$. Con $n=5$, $k=2$ y $T=\{2,4\}$ hay cinco bases, $\{2,4\},\{2,5\},\{3,4\},\{3,5\},\{4,5\}$, y el axioma de intercambio se cumple en todos los pares.

## El algoritmo voraz es óptimo exactamente en los matroides

Para conectar los $n$ nodos de una red al menor costo, Joseph Kruskal (1956) propuso la receta más ingenua: ordenar los enlaces del más barato al más caro y tomar cada uno salvo que cierre un ciclo. Funciona siempre, y la razón caracteriza a los matroides.

**Definición 11.14** (algoritmo voraz). Sea $(E,\mathcal I)$ un **sistema de independencia** (*independence system*), una familia que cumple (I1) e (I2), y $w\colon E\to\mathbb R_{\ge0}$ un peso. El **algoritmo voraz** (*greedy algorithm*) ordena $E$ de mayor a menor peso, empieza con $X=\varnothing$ y recorre los elementos en ese orden: agrega $x$ a $X$ si $X\cup\{x\}\in\mathcal I$. Devuelve $X$.

Para un árbol generador de costo mínimo, se toma $w(x)=W-\text{costo}(x)$ con $W$ mayor que todos los costos: maximizar el peso de una base es minimizar su costo, porque todas las bases tienen el mismo tamaño.

*Diagrama: **Kruskal paso a paso.** Un grafo de cinco vértices con siete aristas de costos $2,3,4,5,7,8,10$. El voraz toma $2$, $3$ y $4$, descarta $5$ porque cierra el triángulo $A,B,C$, toma $7$ y descarta $8$ y $10$. El árbol cuesta $16$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-diagrama-5))

**Teorema 11.15** (Rado-Edmonds). Sea $(E,\mathcal I)$ un sistema de independencia. El algoritmo voraz devuelve un independiente de peso máximo para **todo** peso $w\colon E\to\mathbb R_{\ge0}$ si y solo si $(E,\mathcal I)$ cumple el axioma de aumento (I3), es decir, si y solo si es un matroide.

La idea de la ida: se comparan, posición a posición, los elementos que eligió el voraz con los de una solución óptima; si el voraz se quedara atrás en alguna posición, el aumento le daría un elemento mejor que él mismo habría tomado. La idea de la vuelta: si el aumento falla en $I$ y $J$, un peso que premia un poco más a $I$ engaña al voraz.

**Demostración · [Teorema 11.15](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-voraz).** **Si es un matroide, el voraz acierta.** El voraz devuelve un independiente maximal, una base $G=\{g_1,\dots,g_r\}$, numerada en el orden en que la eligió, de modo que $w(g_1)\ge\cdots\ge w(g_r)$. Sea $J$ un independiente de peso máximo; como los pesos son no negativos, se puede extender a una base sin perder peso, y todas las bases tienen $r$ elementos ([Proposición 11.3](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-maximales)). Escribe $J=\{j_1,\dots,j_r\}$ con $w(j_1)\ge\cdots\ge w(j_r)$. Basta ver que $w(g_i)\ge w(j_i)$ para cada $i$. Si no, sea $i$ el primer índice con $w(g_i)<w(j_i)$. Aplica (I3) a $I=\{g_1,\dots,g_{i-1}\}$ y $J_i=\{j_1,\dots,j_i\}$: hay $j_t\in J_i\setminus I$ con $I\cup\{j_t\}$ independiente, y $w(j_t)\ge w(j_i)>w(g_i)$. El voraz examinó $j_t$ antes que $g_i$. En ese momento su conjunto era un subconjunto $I'\subseteq I$, e $I'\cup\{j_t\}\subseteq I\cup\{j_t\}$ era independiente por (I2), así que lo habría tomado: $j_t\in I$, contradicción. Por tanto $w(G)\ge w(J)$.

**Si falla el aumento, hay un peso que engaña al voraz.** Sean $I,J\in\mathcal I$ con $|I|<|J|$ tales que $I\cup\{x\}\notin\mathcal I$ para todo $x\in J\setminus I$. Sea $p=|I|$ y define $w(x)=p+2$ si $x\in I$, $w(x)=p+1$ si $x\in J\setminus I$ y $w(x)=0$ en otro caso. El voraz toma primero todo $I$ (cada subconjunto de $I$ es independiente), después no puede agregar ningún elemento de $J\setminus I$, porque ya contiene a $I$, y lo demás pesa $0$: su resultado pesa $p(p+2)=p^2+2p$. Pero $J$ pesa al menos $(p+1)|J|\ge(p+1)^2=p^2+2p+1$. El voraz no encontró el óptimo.

∎

El teorema se atribuye a Richard Rado (1957), David Gale (1968) y Jack Edmonds (1971), que lo usó para fundar la optimización combinatoria sobre matroides. Leído al revés, es una definición: **un matroide es una familia hereditaria donde la codicia nunca se arrepiente**.

**Ejemplo 11.16** (el voraz que falla). En el camino $p$–$q$–$r$–$s$, pon pesos $w(qr)=3$ y $w(pq)=w(rs)=2$, y busca el emparejamiento más pesado. El voraz toma $qr$ (el más pesado) y ya no puede agregar nada: obtiene $3$. El emparejamiento $\{pq,rs\}$ pesa $4$. Es el peso de la demostración con $I=\{qr\}$, $J=\{pq,rs\}$ y $p=1$, salvo una escala.

*Diagrama: **El voraz que acierta y el que falla.** Arriba, en el matroide gráfico, el voraz llega al bosque de peso máximo. Abajo, en los emparejamientos del camino, toma la arista central de peso $3$ y se queda sin opciones, mientras que las dos de los extremos suman $4$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-diagrama-6))

> **Laboratorio interactivo: El voraz que acierta y el que falla: compara el algoritmo voraz en un matroide y en un sistema que no lo es, con el contraejemplo**
>
> Elige los pesos (al azar, con una semilla, o el contraejemplo) y avanza el voraz paso a paso sobre el mismo grafo con dos reglas: bosques (un matroide) y emparejamientos (no lo es). El laboratorio compara cada resultado con el óptimo calculado por fuerza bruta.
>
> Las dos reglas recorren las aristas en el mismo orden, de mayor a menor peso. Los bosques forman un matroide; los emparejamientos, no.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-lab-3

## El matroide dual y la dualidad de grafos planos

Si $B$ es una base de un matroide, ¿qué estructura tienen los complementos $E\setminus B$? En un grafo plano la respuesta es visible: el complemento de un árbol generador es un árbol del grafo dual.

**Teorema 11.17** (el matroide dual). Si $\mathcal B$ es la familia de bases de un matroide $M$ sobre $E$, la familia $\mathcal B^*=\{E\setminus B: B\in\mathcal B\}$ es la familia de bases de un matroide $M^*$, el **dual** (*dual matroid*) de $M$. Su rango es

$$
r^*(A)=|A|-r(E)+r(E\setminus A),\tag{11.1}
$$

y $(M^*)^*=M$.

La idea: el intercambio entre complementos es el intercambio entre bases leído al revés, y el circuito fundamental dice qué elemento sale.

**Demostración · [Teorema 11.17](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-dual).** Por [Teorema 11.6](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-criptomorfismo) basta comprobar (B1) y (B2) para $\mathcal B^*$. (B1) es claro. Para (B2), sean $B_1^*=E\setminus B_1$, $B_2^*=E\setminus B_2$ y $x\in B_1^*\setminus B_2^*$, es decir, $x\in B_2\setminus B_1$. Hay que hallar $y\in B_2^*\setminus B_1^*=B_1\setminus B_2$ tal que $(B_1^*\setminus\{x\})\cup\{y\}$ sea complemento de una base, o sea, tal que $(B_1\cup\{x\})\setminus\{y\}$ sea base. Como $B_1$ es base, $B_1\cup\{x\}$ es dependiente y contiene el circuito fundamental $C=C(x,B_1)$ ([Corolario 11.5](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-circuito-fundamental)). $C$ no cabe en la base $B_2$, así que tiene un elemento $y\notin B_2$; como $x\in B_2$, $y\neq x$, e $y\in B_1\setminus B_2$. Al quitar $y$ se rompe el único circuito de $B_1\cup\{x\}$, así que $(B_1\cup\{x\})\setminus\{y\}$ es independiente y tiene $r(E)$ elementos: es base.

Para el rango, $r^*(A)$ es el máximo de $|A\cap(E\setminus B)|=|A|-|A\cap B|$ sobre las bases $B$, así que hay que minimizar $|A\cap B|$. Un independiente maximal $I$ de $E\setminus A$ tiene $r(E\setminus A)$ elementos y se extiende a una base $B$ agregando solo elementos de $A$, porque ningún elemento de $E\setminus A$ se le puede agregar. Esa base tiene $|A\cap B|=r(E)-r(E\setminus A)$, y ninguna base tiene menos, porque $B\cap(E\setminus A)$ es independiente y tiene a lo sumo $r(E\setminus A)$ elementos. Finalmente, $E\setminus(E\setminus B)=B$ da $(M^*)^*=M$.

∎

Los circuitos de $M^*$ se llaman **cocircuitos** (*cocircuits*) de $M$: son los conjuntos minimales que cortan a todas las bases. En un grafo conexo, son los **cortes minimales** (*bonds*), los conjuntos minimales de aristas cuya eliminación desconecta el grafo. Los lazos de $M^*$ son los colazos de $M$: en un grafo, los puentes. El dual de $U_{k,n}$ es $U_{n-k,n}$, porque los complementos de los $k$-subconjuntos son los $(n-k)$-subconjuntos.

Un grafo **plano** (*plane graph*) es un grafo dibujado en el plano sin cruces; la planaridad está en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html). Su **dual geométrico** $G^*$ tiene un vértice por cada cara de $G$ (incluida la exterior) y, por cada arista $x$ de $G$, una arista $x^*$ que une las dos caras que $x$ separa.

**Teorema 11.18** (el dual de un grafo plano). Si $G$ es un grafo plano conexo y $G^*$ su dual geométrico, entonces $M(G^*)=M(G)^*$: un conjunto $T$ de aristas es un árbol generador de $G$ si y solo si $\{x^*: x\notin T\}$ es un árbol generador de $G^*$. Los ciclos de $G$ corresponden a los cortes minimales de $G^*$.

La razón geométrica es el teorema de la curva de Jordan: un ciclo de $G$ es una curva cerrada que separa las caras de adentro de las de afuera, y las aristas duales que lo cruzan son exactamente las que hay que cortar para separar esas dos regiones de $G^*$. Whitney probó en esos mismos años el recíproco: un grafo es plano si y solo si el dual de su matroide es también gráfico. Por ejemplo, $K_4$ es su propio dual: sus cuatro caras forman otro $K_4$, y sus $16$ árboles se corresponden uno a uno con los $16$ del dual.

*Diagrama: **Árboles y coárboles.** El diamante (trazo continuo) y su dual (trazo punteado, con un vértice por cada cara: dos triángulos interiores y la cara exterior). Las aristas de un árbol generador del diamante, en color; las aristas duales de las que **no** están en el árbol forman un árbol generador del dual.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-diagrama-7))

> **Laboratorio interactivo: El dual de un grafo plano: dibuja un grafo plano y su dual, y mira cómo los árboles de uno son complementos de los del otro**
>
> Elige un grafo plano y toca sus aristas para armar un conjunto $T$. El laboratorio dibuja el dual y resalta las aristas duales de $E\setminus T$, y comprueba si $T$ es árbol de $G$ y si su complemento es árbol de $G^*$. Con «siguiente árbol» recorres todos los árboles generadores.
>
> Toca una arista del grafo (trazo continuo) para agregarla o quitarla de T. Las aristas duales en rojo son las que cruzan las aristas que no están en T.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-lab-4

## Menores: borrar y contraer

En un grafo se puede **borrar** una arista (quitarla) o **contraerla** (pegar sus extremos en un solo vértice). Las dos operaciones existen en todo matroide.

**Definición 11.19** (borrado, contracción y menores). Sea $M=(E,\mathcal I)$ y $e\in E$. El **borrado** (*deletion*) $M\setminus e$ es el matroide sobre $E\setminus\{e\}$ cuyos independientes son los de $M$ que no contienen a $e$. Si $e$ no es un lazo, la **contracción** (*contraction*) $M/e$ es el matroide sobre $E\setminus\{e\}$ cuyos independientes son los $I$ con $I\cup\{e\}\in\mathcal I$; si $e$ es un lazo, $M/e=M\setminus e$. Un **menor** (*minor*) de $M$ es un matroide que se obtiene con una sucesión de borrados y contracciones.

Los rangos son $r_{M\setminus e}(A)=r(A)$ y $r_{M/e}(A)=r(A\cup\{e\})-r(\{e\})$. Para un grafo, $M(G)\setminus e=M(G\setminus e)$ y $M(G)/e=M(G/e)$: un bosque de $G/e$ es, al despegar el vértice, un bosque de $G$ que sigue siéndolo con $e$. Contraer una arista paralela a otra convierte a la otra en lazo, igual que en el matroide. Además, el orden no importa: borrar $e$ y contraer $f$ da lo mismo en cualquier orden, así que un menor se escribe $M\setminus X/Y$.

**Proposición 11.20** (borrar y contraer son duales). $(M\setminus e)^*=M^*/e$ y $(M/e)^*=M^*\setminus e$.

**Demostración · [Proposición 11.20](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-menores-duales).** Supón primero que $e$ no es un colazo de $M$. Las bases de $M\setminus e$ son las bases de $M$ que no contienen a $e$, y sus complementos en $E\setminus\{e\}$ son los conjuntos $(E\setminus B)\setminus\{e\}$ con $e\in E\setminus B$, es decir, las bases de $M^*$ que contienen a $e$, sin $e$. Como $e$ no es un lazo de $M^*$, esas son exactamente las bases de $M^*/e$. Si $e$ es colazo de $M$, es lazo de $M^*$, y las dos familias son las bases de $M$ sin $e$, complementadas. La segunda igualdad sale de aplicar la primera a $M^*$ y dualizar, usando $(M^*)^*=M$.

∎

*Diagrama: **Borrar y contraer en el diamante.** Al centro, el diamante con la arista $c=23$ marcada. A la izquierda, $G\setminus c$, el ciclo de cuatro aristas. A la derecha, $G/c$, donde los vértices $2$ y $3$ se funden y las aristas $a,b$ (y también $d,e$) quedan paralelas. Debajo, el rango y el número de bases de cada uno: $8=4+4$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-diagrama-8))

El número de bases cumple la recurrencia que se ve en la figura: si $e$ no es lazo ni colazo, $b(M)=b(M\setminus e)+b(M/e)$, porque cada base contiene a $e$ o no la contiene. Esa recurrencia, y todas las que se le parecen, son el tema del [capítulo 12](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html): el polinomio de Tutte las reúne a todas.

Los menores también clasifican. Así como un grafo es plano si y solo si no tiene a $K_5$ ni a $K_{3,3}$ como menores (el teorema de Wagner), muchas clases de matroides cerradas por menores se describen por sus **menores excluidos** (*excluded minors*).

**Teorema 11.21** (menores excluidos de Tutte). Un matroide es **binario** (representable sobre $\mathbb F_2$) si y solo si no tiene a $U_{2,4}$ como menor. Es **regular** (representable sobre todo cuerpo) si y solo si no tiene como menores a $U_{2,4}$, al plano de Fano $F_7$ ni a su dual $F_7^*$. Es gráfico si y solo si no tiene como menores a $U_{2,4}$, $F_7$, $F_7^*$, $M(K_5)^*$ ni $M(K_{3,3})^*$.

Los tres resultados son de W. T. Tutte (1958 y 1959) y se enuncian sin demostración: sus pruebas ocupan artículos enteros.

*Diagrama: **Las clases de matroides, una dentro de otra.** Gráficos dentro de regulares, regulares dentro de binarios y de representables, con los menores excluidos que marcan cada frontera: $U_{2,4}$ separa los binarios, $F_7$ y $F_7^*$ los regulares, $M(K_5)^*$ y $M(K_{3,3})^*$ los gráficos.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-diagrama-10))

## Matroides representables y el de Fano

**Definición 11.22** (matroide representable). Un matroide $M$ es **representable** (*representable*) sobre un cuerpo $K$ si existe una matriz $A$ sobre $K$ con $M\cong M[A]$. Si $K=\mathbb F_2$ se dice **binario** (*binary*); si $K=\mathbb F_3$, **ternario** (*ternary*).

Cambiar de base el espacio, o multiplicar una columna por un escalar no nulo, no cambia el matroide. Por eso una representación se puede normalizar, y esa libertad tiene un límite que el siguiente resultado muestra.

**Proposición 11.23** (U₂,₄ no es binario). $U_{2,4}$ es representable sobre todo cuerpo con al menos tres elementos, pero no sobre $\mathbb F_2$.

**Demostración · [Proposición 11.23](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-u24).** En $U_{2,4}$ todo par es independiente y el rango es $2$, así que una representación consiste en cuatro vectores no nulos de un plano $K^2$, dos a dos no paralelos. Sobre $\mathbb F_q$ hay $q+1$ rectas por el origen en el plano, de modo que hacen falta $q+1\ge4$. En $\mathbb F_2$ solo hay tres vectores no nulos, $(1,0)$, $(0,1)$ y $(1,1)$: no alcanza. Sobre $\mathbb F_3$ sirven $(1,0),(0,1),(1,1),(1,2)$, y sobre un cuerpo infinito, $(1,0),(0,1),(1,1),(1,t)$ con $t\ne0,1$.

∎

El **plano de Fano** (*Fano plane*) es el plano proyectivo sobre $\mathbb F_2$: siete puntos, siete rectas, tres puntos por recta y tres rectas por punto. Como matroide, $F_7$ tiene rango $3$ sobre los puntos $1,\dots,7$, y sus circuitos de tres elementos son las siete rectas

$$
\{1,2,4\},\ \{1,3,5\},\ \{1,6,7\},\ \{2,3,6\},\ \{2,5,7\},\ \{3,4,7\},\ \{4,5,6\}.
$$

Una representación binaria es la matriz cuyas columnas son los siete vectores no nulos de $\mathbb F_2^3$:

$$
A=\begin{pmatrix}1&0&0&1&1&0&1\\0&1&0&1&0&1&1\\0&0&1&0&1&1&1\end{pmatrix}.\tag{11.2}
$$

Tres columnas son dependientes sobre $\mathbb F_2$ exactamente cuando suman cero, y eso pasa en las siete rectas. $F_7$ tiene $\binom73-7=28$ bases y $14$ circuitos: las siete rectas y sus siete complementos.

*Diagrama: **El plano de Fano con coordenadas.** Los siete puntos con su vector de $\mathbb F_2^3$; seis rectas son segmentos y la séptima, $\{4,5,6\}$, es el círculo. Sobre $\mathbb R$, ese círculo no cierra: $(1,1,0)$, $(1,0,1)$ y $(0,1,1)$ tienen determinante $-2$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-diagrama-9))

**Teorema 11.24** (Fano solo en característica 2). El matroide de Fano $F_7$ es representable sobre un cuerpo $K$ si y solo si $K$ tiene característica $2$.

La idea: tres puntos fijan una base y el punto $7$ fija la escala; desde ahí, las rectas obligan a los puntos $4,5,6$ a ser $(1,1,0),(1,0,1),(0,1,1)$, y la recta que falta pide que $2=0$.

**Demostración · [Teorema 11.24](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-fano).** Si $K$ tiene característica $2$, contiene a $\mathbb F_2$, y la matriz [(11.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#eq:c11-fano) leída en $K$ tiene los mismos menores de $3\times3$ que se anulan: cada uno es un entero (un determinante de ceros y unos) visto en $K$, y se anula en $K$ si y solo si es par.

Recíprocamente, sean $v_1,\dots,v_7$ vectores de $K^3$ que representan $F_7$ (el rango es $3$, así que se puede tomar el espacio generado como $K^3$). El triple $\{1,2,3\}$ no es una recta, así que es una base; tras un cambio de base, $v_1=e_1$, $v_2=e_2$, $v_3=e_3$. Escribe $v_7=(a,b,c)$. Si $c=0$, el triple $\{1,2,7\}$ sería dependiente, y no es una recta; igual con $a$ y $b$. Así que $a,b,c\ne0$, y cambiando la base por $ae_1,be_2,ce_3$ (lo que reescala $v_1,v_2,v_3$ sin cambiar el matroide) queda $v_7=(1,1,1)$. Ahora, $v_4$ está en el plano de $\{e_1,e_2\}$ (recta $\{1,2,4\}$) y en el de $\{e_3,v_7\}$ (recta $\{3,4,7\}$). Un vector $(s,t,0)=\alpha e_3+\beta(1,1,1)$ tiene $s=t=\beta$, así que $v_4$ es múltiplo de $(1,1,0)$, y reescalándolo, $v_4=(1,1,0)$. Igual, las rectas $\{1,3,5\}$ y $\{2,5,7\}$ dan $v_5=(1,0,1)$, y $\{2,3,6\}$ y $\{1,6,7\}$ dan $v_6=(0,1,1)$. Falta la recta $\{4,5,6\}$, que exige

$$
\det\begin{pmatrix}1&1&0\\1&0&1\\0&1&1\end{pmatrix}=-2=0\quad\text{en }K.
$$

Eso es $2=0$: la característica de $K$ es $2$.

∎

Sobre $\mathbb R$, los mismos siete vectores dan otro matroide, el **no-Fano** $F_7^-$: las seis primeras rectas siguen siendo circuitos, pero $\{4,5,6\}$ pasa a ser una base. Tiene $29$ bases y es representable justo sobre los cuerpos de característica distinta de $2$. La independencia abstracta sabe algo de aritmética: hay matroides que «saben» que $1+1=0$, y otros, como el de Vámos (ocho elementos), que no se representan sobre ningún cuerpo.

> **Laboratorio interactivo: El plano de Fano: intenta representarlo con vectores en R³ y mira la recta que no cierra; en F₂ sí cierra**
>
> Elige el cuerpo ($\mathbb R$, $\mathbb F_2$ o $\mathbb F_3$) y cambia las coordenadas de los siete puntos. El laboratorio calcula el determinante de cada recta en ese cuerpo, la dibuja cerrada si se anula y abierta si no, y avisa si aparece una dependencia que no es recta.
>
> Una recta «cierra» cuando el determinante de sus tres vectores es cero en el cuerpo elegido. Para representar F₇ tienen que cerrar las siete rectas y ningún otro triple.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#11-lab-5

### Práctica (en la terminal): El matroide de una matriz, sobre los reales y sobre F₂

Vas a construir el matroide de las columnas de la matriz de Fano con dos aritméticas, verificar el axioma de intercambio en todos los pares de bases y ver qué triple cambia. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una carpeta `combinatoria-algebraica` con un entorno virtual; si aún no la tienes, créala e instala las bibliotecas:

```
# Windows
mkdir $HOME\combinatoria-algebraica
cd $HOME\combinatoria-algebraica
python -m venv .venv
.venv\Scripts\activate
pip install sympy networkx numpy

# macOS y Linux
mkdir -p ~/combinatoria-algebraica
cd ~/combinatoria-algebraica
python3 -m venv .venv
source .venv/bin/activate
pip install sympy networkx numpy
```

Si ya la tienes, entra a la carpeta y activa el entorno (`.venv\Scripts\activate` en Windows, `source .venv/bin/activate` en macOS y Linux).

1. Guarda este programa como `matroide.py`:

```
"""El matroide de las columnas de una matriz, sobre los reales y sobre F2.

Uso: python matroide.py
"""
from itertools import combinations

import numpy as np

def rango_real(M):
    return int(np.linalg.matrix_rank(M)) if M.size else 0

def rango_f2(M):
    """Rango con aritmética módulo 2 (eliminación gaussiana sobre F2)."""
    A = (np.array(M, dtype=int) % 2).copy()
    filas, cols = A.shape
    r = 0
    for c in range(cols):
        piv = next((i for i in range(r, filas) if A[i, c]), None)
        if piv is None:
            continue
        A[[r, piv]] = A[[piv, r]]
        for i in range(filas):
            if i != r and A[i, c]:
                A[i] = (A[i] + A[r]) % 2
        r += 1
    return r

def matroide(A, rango):
    """Rango, bases y circuitos del matroide de las columnas de A."""
    n = A.shape[1]
    rk = lambda S: rango(A[:, list(S)]) if S else 0
    r = rk(range(n))
    bases = [set(S) for S in combinations(range(n), r) if rk(S) == r]
    circuitos = [set(S) for k in range(1, n + 1) for S in combinations(range(n), k)
                 if rk(S) == k - 1 and all(rk(T) == k - 1 for T in combinations(S, k - 1))]
    return r, bases, circuitos

def intercambio(bases):
    """Para B1, B2 y x en B1 - B2 hay y en B2 - B1 con B1 - x + y base."""
    for B1 in bases:
        for B2 in bases:
            for x in B1 - B2:
                if not any((B1 - {x}) | {y} in bases for y in B2 - B1):
                    return False
    return True

# Las siete columnas son los vectores no nulos de F2^3 (puntos 0 a 6)
FANO = np.array([[1, 0, 0, 1, 1, 0, 1],
                 [0, 1, 0, 1, 0, 1, 1],
                 [0, 0, 1, 0, 1, 1, 1]])

for nombre, rango in [("reales", rango_real), ("F2", rango_f2)]:
    r, bases, circ = matroide(FANO, rango)
    rectas = [sorted(c) for c in circ if len(c) == 3]
    print(f"Sobre {nombre}: rango {r}, {len(bases)} bases, {len(circ)} circuitos, "
          f"intercambio {'se cumple' if intercambio(bases) else 'FALLA'}")
    print(f"  circuitos de 3 elementos (rectas): {rectas}")

trio = [3, 4, 5]
print("columnas 3, 4, 5:", FANO[:, trio].T.tolist(),
      "| det real =", round(np.linalg.det(FANO[:, trio])),
      "| rango en F2 =", rango_f2(FANO[:, trio]))
```

2. Córrelo:

```
# Windows
python matroide.py

# macOS y Linux
python3 matroide.py
```

En esta máquina, la salida fue:

```
Sobre reales: rango 3, 29 bases, 17 circuitos, intercambio se cumple
  circuitos de 3 elementos (rectas): [[0, 1, 3], [0, 2, 4], [0, 5, 6], [1, 2, 5], [1, 4, 6], [2, 3, 6]]
Sobre F2: rango 3, 28 bases, 14 circuitos, intercambio se cumple
  circuitos de 3 elementos (rectas): [[0, 1, 3], [0, 2, 4], [0, 5, 6], [1, 2, 5], [1, 4, 6], [2, 3, 6], [3, 4, 5]]
columnas 3, 4, 5: [[1, 1, 0], [1, 0, 1], [0, 1, 1]] | det real = -2 | rango en F2 = 2
```

**Qué observar:** las dos aritméticas dan matroides, porque el intercambio se cumple en todos los pares de bases, pero no el mismo. Sobre $\mathbb F_2$ aparecen las siete rectas de Fano (numeradas desde $0$) y $28$ bases; sobre los reales falta la recta $[3,4,5]$, que se vuelve una base más ($29$) y deja $17$ circuitos: es el no-Fano. La última línea muestra la causa: el determinante real de esas tres columnas es $-2$, que es cero solo módulo $2$.

> **En la práctica.** **Matroides en el software y en los códigos.** SageMath trae un módulo completo de matroides: `Matroid(matrix=A, field=GF(2))` construye un matroide vectorial, `matroids.catalog.Fano()` da el de Fano, y hay métodos para el dual, los menores (`has_minor`), el isomorfismo, la representabilidad binaria o ternaria y el polinomio de Tutte. En NetworkX, `minimum_spanning_tree(G, algorithm="kruskal")` es el voraz sobre el matroide gráfico. En teoría de códigos, la matriz [(11.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#eq:c11-fano) es la matriz de control de paridad del código de Hamming $[7,4]$: sus palabras de código son las dependencias entre las columnas, y un teorema de Curtis Greene (1976) dice que el enumerador de pesos de un código lineal es una evaluación del polinomio de Tutte de su matroide. En aprendizaje automático, el rango submodular es el modelo de las funciones submodulares que se maximizan con algoritmos voraces, por ejemplo para elegir resúmenes o sensores.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Sobre $\mathbb R$, toma $a=(1,0)$, $b=(0,1)$, $c=(1,1)$ y $d=(2,2)$. Halla todas las bases y todos los circuitos de $M[a\,b\,c\,d]$.

**Pista.** El rango es $2$. Busca primero los pares dependientes.

**Solución.** El único par dependiente es $\{c,d\}$ (son paralelos), así que es un circuito y las bases son los otros cinco pares: $ab$, $ac$, $ad$, $bc$, $bd$. Los triples $\{a,b,c\}$ y $\{a,b,d\}$ son dependientes con todos sus pares independientes: son circuitos. Los triples que contienen a $\{c,d\}$ no son minimales. Hay tres circuitos: $\{c,d\}$, $\{a,b,c\}$, $\{a,b,d\}$.

**Ejercicio 11.2** ★☆☆. Demuestra que el matroide gráfico del ciclo $C_n$ es el uniforme $U_{n-1,n}$ y que el de un árbol con $m$ aristas es $U_{m,m}$.

**Pista.** En $C_n$, ¿qué conjuntos de aristas contienen un ciclo?

**Solución.** El único ciclo de $C_n$ son sus $n$ aristas, así que los independientes son todos los conjuntos de a lo sumo $n-1$ aristas: eso es $U_{n-1,n}$. Un árbol no tiene ciclos, así que todo conjunto de aristas es independiente: $U_{m,m}$, el matroide libre.

**Ejercicio 11.3** ★★☆. Demuestra que $U_{k,n}^*=U_{n-k,n}$ y comprueba [(11.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#eq:c11-rango-dual) para $U_{2,4}$ y $A=\{1\}$.

**Pista.** Las bases de $U_{k,n}$ son todos los $k$-subconjuntos.

**Solución.** Los complementos de los $k$-subconjuntos de un conjunto de $n$ elementos son todos los $(n-k)$-subconjuntos, que son las bases de $U_{n-k,n}$. Para $U_{2,4}$ y $A=\{1\}$: $r^*(A)=1-2+r(\{2,3,4\})=1-2+2=1$, y en efecto $\{1\}$ es independiente en $U_{2,4}^*=U_{2,4}$.

**Ejercicio 11.4** ★★☆. Sea $E=E_1\cup\dots\cup E_m$ una partición y $\mathcal I$ la familia de conjuntos con a lo sumo un elemento de cada bloque. Demuestra que es un matroide (un **matroide de partición**, *partition matroid*) y describe qué hace el voraz con él.

**Pista.** Para (I3), un independiente más grande toca más bloques.

**Solución.** (I1) e (I2) son claros. Si $|I|<|J|$, $J$ toca $|J|$ bloques e $I$ solo $|I|$, así que hay un bloque tocado por $J$ y no por $I$; su elemento $x\in J$ se puede agregar a $I$. El voraz toma, en cada bloque, el elemento más pesado (el primero que encuentra de ese bloque), y por [Teorema 11.15](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html#c11-voraz) eso es óptimo, lo que aquí también es evidente.

**Ejercicio 11.5** ★★☆. En un grafo $G$, ¿qué aristas son lazos de $M(G)$ y cuáles son colazos? Deduce cuáles son los lazos de $M(G)^*$.

**Pista.** Un colazo está en todas las bases: en todo árbol generador (o bosque generador maximal).

**Solución.** Los lazos de $M(G)$ son los lazos del grafo (ciclos de una arista). Los colazos son los **puentes**, las aristas cuya eliminación aumenta el número de componentes: están en todo bosque generador maximal. Como los lazos de $M^*$ son los colazos de $M$, los lazos de $M(G)^*$ son los puentes de $G$. En un grafo plano eso se ve: el dual de un puente es un lazo, porque la arista tiene la misma cara a ambos lados.

**Ejercicio 11.6** ★★☆. En el diamante ($a=12$, $b=13$, $c=23$, $d=24$, $e=34$), toma el árbol $T=\{a,b,d\}$. Halla el circuito fundamental $C(x,T)$ para $x=c$ y para $x=e$, y comprueba que $b(M)=b(M\setminus c)+b(M/c)$.

**Pista.** $G\setminus c$ es un ciclo de cuatro aristas; $G/c$ tiene tres vértices y dos pares de aristas paralelas.

**Solución.** $T\cup\{c\}$ contiene el triángulo $\{a,b,c\}$; $T\cup\{e\}$ contiene el ciclo $1$–$3$–$4$–$2$–$1$, es decir, $\{b,e,d,a\}$. El diamante tiene $8$ árboles; $G\setminus c=C_4$ tiene $4$; en $G/c$ hay que elegir una arista de $\{a,b\}$ y una de $\{d,e\}$: $2\cdot2=4$. Y $8=4+4$.

**Ejercicio 11.7** ★★★. El **no-Fano** $F_7^-$ es el matroide de rango $3$ sobre siete puntos cuyas dependencias de tres elementos son las seis primeras rectas de Fano (todas salvo $\{4,5,6\}$). Demuestra que no es binario.

**Pista.** En $F_7^-$ todo par es independiente. ¿Cuántos vectores no nulos distintos hay en $\mathbb F_2^3$?

**Solución.** En una representación binaria de rango $3$, los vectores viven en $\mathbb F_2^3$ (tras cambiar de base). Como no hay lazos, son no nulos, y como todo par es independiente, son distintos (sobre $\mathbb F_2$, dos vectores no nulos son paralelos solo si son iguales). Hay exactamente siete vectores no nulos, así que la representación usa todos, y entonces tres de ellos suman cero en cada una de las siete rectas de Fano, también en $\{4,5,6\}$: el matroide sería $F_7$, no $F_7^-$.

**Ejercicio 11.8** ★★★. Demuestra que el rango de un matroide gráfico es submodular: $r(A\cup B)+r(A\cap B)\le r(A)+r(B)$, usando $r(A)=n-c(A)$.

**Pista.** Equivale a $c(A)+c(B)\le c(A\cup B)+c(A\cap B)$. Agrega a $A\cap B$ las aristas de $A\setminus(A\cap B)$ una por una, y luego a $B$, y compara cuánto baja el número de componentes en cada caso.

**Solución.** Agregar una arista baja el número de componentes en $1$ o en $0$, y baja en $1$ si y solo si une dos componentes distintas. Agrega las aristas de $A\setminus B$, en el mismo orden, a $A\cap B$ y a $B$. Si una arista une dos componentes distintas del grafo con $B$ más las anteriores, también une dos componentes distintas del grafo más chico con $A\cap B$ más las anteriores, porque sus componentes refinan a las del grande. Así, la caída total desde $A\cap B$ hasta $A$, que es $c(A\cap B)-c(A)$, es al menos la caída desde $B$ hasta $A\cup B$, que es $c(B)-c(A\cup B)$. Reordenando, $c(A)+c(B)\le c(A\cup B)+c(A\cap B)$, y con $r=n-c$ sale la submodularidad.

## Con la IA

### Prompt para la IA: ¿Es un matroide?

```
Voy a darte familias de conjuntos y quiero decidir si son los independientes de un matroide. No me des la respuesta: pregúntame primero si la familia es hereditaria y después guíame a buscar un par I, J que viole el axioma de aumento. Empieza con estas tres: los emparejamientos de un triángulo, los subconjuntos de aristas de un grafo con a lo sumo un ciclo, y los subconjuntos de un conjunto de vectores que generan un subespacio de dimensión igual a su tamaño. Al final dime cuáles eran matroides.
```

### Prompt para la IA: Mi demostración del voraz

```
Te voy a escribir con mis palabras la demostración de que el algoritmo voraz encuentra una base de peso máximo en un matroide. Revísala como un profesor exigente: señala dónde uso el axioma de aumento, dónde uso que la familia es hereditaria, si trato bien los empates de pesos y si mi argumento sirve también para pesos negativos. No la reescribas entera: dime qué paso falta o sobra.
```

## La idea clave

Un matroide es la independencia sin vectores: donde vale el axioma de intercambio, el algoritmo voraz siempre acierta.

## Pruébate

### Pruébate

- **¿Cuáles son los tres axiomas de los independientes de un matroide?**
  Respuesta: El vacío es independiente; un subconjunto de un independiente es independiente; y si $|I|<|J|$, algún $x\in J\setminus I$ se puede agregar a $I$ (aumento).
- **¿Qué son las bases, los circuitos y el rango?**
  Respuesta: Las bases son los independientes maximales; los circuitos, los dependientes minimales; el rango de $A$, el tamaño del mayor independiente dentro de $A$.
- **¿Por qué todas las bases tienen el mismo tamaño?**
  Respuesta: Si una fuera más chica que otra, el axioma de aumento le agregaría un elemento y no sería maximal.
- **En un grafo, ¿qué son los independientes, las bases y los circuitos del matroide gráfico?**
  Respuesta: Los bosques, los árboles generadores (si el grafo es conexo) y los ciclos.
- **¿Qué dice el teorema de Rado-Edmonds?**
  Respuesta: Que en una familia hereditaria el algoritmo voraz da el óptimo para todo peso no negativo si y solo si la familia es un matroide.
- **¿Cuáles son las bases del dual?**
  Respuesta: Los complementos de las bases; en un grafo plano conexo, los complementos de los árboles son los árboles del grafo dual.
- **¿Qué son borrar y contraer en un matroide?**
  Respuesta: Borrar $e$ deja los independientes sin $e$; contraer $e$ deja los $I$ tales que $I\cup\{e\}$ es independiente. Son duales entre sí.
- **¿Sobre qué cuerpos es representable el plano de Fano?**
  Respuesta: Solo sobre los de característica $2$: la séptima recta exige $2=0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice la conjetura de Rota sobre los menores excluidos de los matroides representables sobre un cuerpo finito, y en qué estado está su demostración?
   Pista: busca «Rota's conjecture excluded minors Geelen Gerards Whittle».
2. ¿Qué es la intersección de dos matroides, por qué el emparejamiento máximo en un grafo bipartito es un caso particular y qué dice el teorema minimax de Edmonds?
   Pista: busca «matroid intersection theorem Edmonds bipartite matching».
3. ¿Por qué el algoritmo voraz garantiza al menos una fracción $1-1/e$ del óptimo al maximizar una función submodular monótona con restricción de cardinalidad?
   Pista: busca «Nemhauser Wolsey Fisher submodular greedy 1-1/e».
4. ¿Qué es un matroide orientado y cómo describe las configuraciones de vectores reales con signos, por ejemplo en programación lineal?
   Pista: busca «oriented matroid chirotope linear programming».
5. ¿Qué es el matroide de Vámos y por qué no es representable sobre ningún cuerpo?
   Pista: busca «Vámos matroid non-representable».

## Para saber más

### Para saber más

- [Matroid](https://en.wikipedia.org/wiki/Matroid) · definiciones equivalentes, ejemplos, dualidad, menores y el algoritmo voraz, en inglés
- [What is a matroid?](https://www.math.lsu.edu/~oxley/survey4.pdf) · el panorama de James Oxley, autor del libro de referencia Matroid Theory, en inglés
- [Matroid theory en SageMath](https://doc.sagemath.org/html/en/reference/matroids/index.html) · construcción de matroides, menores, dualidad y polinomio de Tutte, en inglés
- [Fano plane](https://en.wikipedia.org/wiki/Fano_plane) · el plano de Fano, sus coordenadas y su relación con el código de Hamming, en inglés
- [Kruskal's algorithm](https://en.wikipedia.org/wiki/Kruskal%27s_algorithm) · el algoritmo voraz para el árbol generador mínimo, con su complejidad, en inglés
