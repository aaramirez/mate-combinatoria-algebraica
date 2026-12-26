---
titulo: "Conjuntos parcialmente ordenados y la función de Möbius"
curso: "Combinatoria algebraica"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Conjuntos parcialmente ordenados y la función de Möbius

*La inclusión-exclusión, la función de Möbius de la teoría de números y las diferencias finitas parecen tres trucos distintos. Son el mismo: en cada caso se suma una función sobre lo que está «debajo» en un orden y después se deshace la suma. Este capítulo convierte un orden parcial en un álgebra de matrices triangulares, define la función de Möbius como la inversa de la función zeta y la calcula en los subconjuntos, los divisores, las cadenas, las particiones de un conjunto y los subespacios de un espacio vectorial finito, con el teorema de Philip Hall que la lee como un conteo de cadenas con signo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Del orden a su álgebra

Los órdenes parciales, los retículos y los diagramas de Hasse están en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html): un **orden parcial** (*partial order*, y el conjunto con él, un *poset*) es una relación reflexiva, antisimétrica y transitiva, y el diagrama de Hasse dibuja solo los **cubrimientos** (*covers*), los pares $x<y$ sin nada en medio. Allí también está la inclusión-exclusión ([capítulo 3](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html)). Este capítulo toma esos objetos y les pone álgebra encima.

Tres fórmulas conocidas, en paralelo. Si $g(S)=\sum_{T\subseteq S}f(T)$ para todos los subconjuntos $S$, entonces $f(S)=\sum_{T\subseteq S}(-1)^{|S\setminus T|}g(T)$: es la inclusión-exclusión. Si $g(n)=\sum_{d\mid n}f(d)$, entonces $f(n)=\sum_{d\mid n}\mu(n/d)g(d)$ con la función de Möbius de la teoría de números. Y si $g(n)=\sum_{k\le n}f(k)$ son sumas acumuladas, entonces $f(n)=g(n)-g(n-1)$. Las tres dicen lo mismo: sumar sobre lo que está debajo en un orden se deshace con unos coeficientes que solo dependen del orden.

> **Imagínalo así.** Piensa en un organigrama donde cada jefe reporta el total de ventas de su equipo, incluido él. Para saber cuánto vendió cada persona por sí sola basta restar con cuidado: a cada jefe se le quitan los totales de sus subordinados directos, pero así se restan dos veces los que dependen de dos de ellos, y hay que devolverlos. Los coeficientes de ese ajuste son la función de Möbius del organigrama.

**Definición 10.1** (intervalo y orden localmente finito). En un orden parcial $(P,\le)$, el **intervalo** (*interval*) $[x,y]$ es $\{z: x\le z\le y\}$. El orden es **localmente finito** (*locally finite*) si todo intervalo es finito. Se escriben $\hat0$ y $\hat1$ para el mínimo y el máximo, si existen.

Los enteros positivos ordenados por divisibilidad son localmente finitos: $[d,n]$ son los divisores de $n$ que son múltiplos de $d$. Los enteros con el orden usual también. Contraejemplo: los racionales con el orden usual no lo son, porque $[0,1]$ es infinito. Todo orden finito es localmente finito, y en todo el capítulo los intervalos son finitos.

**Definición 10.2** (orden graduado y rango). Un orden finito con $\hat0$ es **graduado** (*graded*) si, para cada $x$, todas las cadenas maximales de $\hat0$ a $x$ tienen la misma longitud, el **rango** (*rank*) $r(x)$.

En $B_n$ el rango de $S$ es $|S|$; en los divisores de $n$, el número de factores primos de $d$ contados con multiplicidad; en las particiones de un conjunto que veremos al final, $n$ menos el número de bloques. Contraejemplo: el pentágono, con $\hat0<a<b<\hat1$ y $\hat0<c<\hat1$, no es graduado: de $\hat0$ a $\hat1$ hay una cadena maximal de longitud $3$ y otra de longitud $2$. Volverá varias veces como el ejemplo que rompe las reglas.

*Diagrama: **Los divisores de 12 y su función de Möbius.** El diagrama de Hasse de los seis divisores, con las aristas de cubrimiento. Junto a cada $d$, el valor $\mu(1,d)$: $1$ en el $1$, $-1$ en los primos $2$ y $3$, $1$ en $6$ y $0$ en $4$ y $12$, que tienen un cuadrado.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-diagrama-1))

## El álgebra de incidencia y la función zeta

Una función de dos variables definida solo cuando $x\le y$ es, para un orden finito, una matriz triangular: se numeran los elementos de modo que $x<y$ implique que $x$ va antes que $y$ (una **extensión lineal**, *linear extension*), y la entrada $(x,y)$ solo puede ser no nula si $x\le y$. Multiplicar esas matrices da la operación central del capítulo.

**Definición 10.3** (álgebra de incidencia). Sea $P$ localmente finito y $K$ un cuerpo. El **álgebra de incidencia** (*incidence algebra*) $I(P)$ es el conjunto de las funciones $f\colon\{(x,y)\in P^2:x\le y\}\to K$ con la suma usual y la **convolución**

$$
(f*g)(x,y)=\sum_{x\le z\le y}f(x,z)\,g(z,y).
$$

Tres elementos destacados: la **delta** $\delta(x,y)=1$ si $x=y$ y $0$ si no; la **función zeta** (*zeta function*) $\zeta(x,y)=1$ para todo $x\le y$; y $\eta=\zeta-\delta$, que vale $1$ si $x<y$ y $0$ si $x=y$.

La suma es finita porque el intervalo $[x,y]$ lo es. Un ejemplo: $\zeta*\zeta(x,y)=\sum_{x\le z\le y}1=|[x,y]|$, el número de elementos del intervalo. Otro: $\eta*\eta(x,y)$ cuenta los $z$ con $x<z<y$, es decir, las **cadenas** (*chains*) $x<z<y$ de longitud $2$. Un contraejemplo de lo que no es: $\zeta*\zeta$ no es $\zeta$ multiplicada punto a punto por sí misma (eso daría otra vez $\zeta$); la convolución es un producto de matrices, no de números.

Las potencias de $\zeta$ cuentan **multicadenas** (*multichains*): $\zeta^k(x,y)$ es el número de sucesiones $x=x_0\le x_1\le\cdots\le x_k=y$, con repeticiones permitidas. En $B_n$, una multicadena de $\varnothing$ a $\{1,\dots,n\}$ con $k$ pasos dice en qué paso entra cada elemento, así que $\zeta^k(\varnothing,\{1,\dots,n\})=k^n$. Contar con potencias de matrices es contar caminos, como en la matriz de transferencia del [capítulo 3](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html).

**Proposición 10.4** (el álgebra de incidencia). $I(P)$ con la convolución es un álgebra asociativa con unidad $\delta$. Si $P$ es finito, es isomorfa al álgebra de las matrices triangulares superiores (en una extensión lineal) cuya entrada $(x,y)$ es $0$ cuando $x\not\le y$.

**Demostración · [Proposición 10.4](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-algebra).** Asociatividad: $((f*g)*h)(x,y)$ y $(f*(g*h))(x,y)$ son, las dos, $\sum f(x,z)g(z,w)h(w,y)$ sobre los pares $x\le z\le w\le y$, solo que agrupados de otro modo. $\delta$ es la unidad: en $(\delta*f)(x,y)$ solo sobrevive $z=x$. Para el isomorfismo, la convolución es la fórmula del producto de matrices $\sum_zF_{xz}G_{zy}$ restringida a los $z$ con $x\le z\le y$, que son los únicos con $F_{xz}G_{zy}\ne0$.

∎

**Proposición 10.5** (cuándo hay inversa). $f\in I(P)$ tiene inversa si y solo si $f(x,x)\ne0$ para todo $x$. La inversa se calcula por recurrencia: $g(x,x)=1/f(x,x)$ y, para $x<y$,

$$
g(x,y)=-\frac1{f(y,y)}\sum_{x\le z<y}g(x,z)\,f(z,y).
$$

**Demostración · [Proposición 10.5](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-invertible).** Si $f*g=\delta$, en $(x,x)$ queda $f(x,x)g(x,x)=1$, así que $f(x,x)\ne0$. Recíprocamente, la recurrencia está bien definida por inducción en el tamaño de $[x,y]$ (usa solo intervalos $[x,z]$ más chicos) y equivale a $(g*f)(x,y)=\delta(x,y)$. Así $g$ es inversa por la izquierda; el mismo argumento da una inversa por la derecha $g'$, y por asociatividad $g=g*(f*g')=(g*f)*g'=g'$.

∎

## La función de Möbius y la fórmula de inversión

Como $\zeta(x,x)=1$, la función zeta es invertible. Su inversa es la protagonista del capítulo; Gian-Carlo Rota, en su artículo de 1964 *On the foundations of combinatorial theory I: Theory of Möbius functions*, la puso en el centro de la combinatoria.

**Definición 10.6** (función de Möbius). La **función de Möbius** (*Möbius function*) de $P$ es $\mu=\zeta^{-1}$ en $I(P)$. Por [Proposición 10.5](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-invertible), está dada por

$$
\mu(x,x)=1,\qquad\mu(x,y)=-\sum_{x\le z<y}\mu(x,z)\quad(x<y).\tag{10.1}
$$

La recurrencia dice que, fijo $x$, la suma de $\mu(x,z)$ sobre todo el intervalo $[x,y]$ es $0$ cuando $x<y$. Se calcula de abajo hacia arriba: en los divisores de $12$, $\mu(1,1)=1$; $\mu(1,2)=\mu(1,3)=-1$; $\mu(1,4)=-(1-1)=0$; $\mu(1,6)=-(1-1-1)=1$; $\mu(1,12)=-(1-1-1+0+1)=0$. Son los valores de la figura de los divisores.

En la práctica, $\mu$ se calcula como se invierte una matriz triangular: por sustitución hacia atrás, con un costo proporcional a la suma de los tamaños de los intervalos. Para un orden de unos cientos de elementos es instantáneo; el problema de los órdenes grandes, como $\Pi_n$, no es la inversión sino que el orden mismo tiene un número de Bell de elementos. Por eso importan los atajos de las próximas secciones: los productos, el teorema de Hall y las fórmulas cerradas.

*Diagrama: **La recurrencia, paso a paso.** En el orden de cinco elementos con $\hat0<a<b<\hat1$ y $\hat0<c<\hat1$ (el pentágono), se llena $\mu(\hat0,\cdot)$ de abajo hacia arriba: cada valor es menos la suma de los que ya están debajo. Quedan $1$, $-1$, $0$, $-1$ y $1$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-diagrama-2))

> **Laboratorio interactivo: Calcula μ en un orden que dibujas: el laboratorio llena los valores de abajo hacia arriba con la recurrencia**
>
> Elige un orden de ejemplo o dibuja el tuyo: con «Tocar dibuja aristas», toca dos puntos de niveles distintos para poner o quitar la arista entre ellos; con «Tocar elige la base», un toque toma ese punto como base $x$. Con «Paso» se llena $\mu(x,y)$ de abajo hacia arriba y la lectura muestra la suma que da cada valor.
>
> Azul claro: la base x. Naranja: el valor que se calcula ahora. Azul: los z con x ≤ z < y que entran en la suma. Gris: lo que no está por encima de x.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-lab-1

La razón de ser de $\mu$ es deshacer sumas sobre el orden.

**Teorema 10.7** (inversión de Möbius). Sea $P$ un orden en el que todo ideal principal $\{y:y\le x\}$ es finito, y sean $f,g\colon P\to K$. Entonces

$$
g(x)=\sum_{y\le x}f(y)\ \text{ para todo }x\iff f(x)=\sum_{y\le x}g(y)\,\mu(y,x)\ \text{ para todo }x.\tag{10.2}
$$

Si en cambio todo filtro $\{y:y\ge x\}$ es finito, vale la versión dual: $g(x)=\sum_{y\ge x}f(y)$ para todo $x$ si y solo si $f(x)=\sum_{y\ge x}\mu(x,y)\,g(y)$.

La idea: una función $f$ en $P$ es un vector fila; sumar sobre lo de abajo es multiplicarla por la matriz $\zeta$, y deshacerlo es multiplicar por su inversa $\mu$.

**Demostración · [Teorema 10.7](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-inversion).** Supón $g(x)=\sum_{y\le x}f(y)$. Entonces

$$
\sum_{y\le x}g(y)\mu(y,x)=\sum_{y\le x}\sum_{z\le y}f(z)\mu(y,x)=\sum_{z\le x}f(z)\sum_{z\le y\le x}\zeta(z,y)\mu(y,x)=\sum_{z\le x}f(z)\,\delta(z,x)=f(x),
$$

porque $\zeta*\mu=\delta$. Las sumas son finitas porque el ideal de $x$ lo es. El recíproco es igual, usando $\mu*\zeta=\delta$: si $f(x)=\sum_{y\le x}g(y)\mu(y,x)$, entonces $\sum_{y\le x}f(y)=\sum_{z\le x}g(z)\sum_{z\le y\le x}\mu(z,y)\zeta(y,x)=g(x)$. La versión dual se prueba igual con los filtros.

∎

*Diagrama: **La matriz zeta y su inversa.** Los divisores de $12$ en el orden $1,2,3,4,6,12$. A la izquierda, $\zeta$: un $1$ en $(x,y)$ si $x$ divide a $y$. A la derecha, $\mu$: también triangular, con ceros donde $x$ no divide a $y$. Su producto es la identidad.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-diagrama-3))

> **Laboratorio interactivo: La matriz zeta y su inversa: mira cómo la matriz triangular del orden se invierte en la matriz de μ**
>
> Elige un orden y toca una casilla de la matriz de $\mu$: se marcan la fila de $\mu$ y la columna de $\zeta$ que se multiplican, y la lectura muestra la suma que da $\delta$. El botón de producto comprueba $\mu\zeta=\zeta\mu=I$ casilla por casilla.
>
> Al tocar la casilla (x, y) de μ se marcan la fila x de μ y la columna y de ζ (en azul): su producto es la casilla (x, y) de μζ. Verde: μ > 0. Rosa: μ < 0. Gris: x ≰ y.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-lab-5

## Tres casos: subconjuntos, divisores y cadenas

**Proposición 10.8** (el álgebra de Boole). En el **álgebra de Boole** (*Boolean algebra*) $B_n$, los subconjuntos de $\{1,\dots,n\}$ ordenados por inclusión, $\mu(S,T)=(-1)^{|T\setminus S|}$ si $S\subseteq T$.

**Demostración · [Proposición 10.8](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-boole).** La función $m(S,T)=(-1)^{|T\setminus S|}$ cumple $m(S,S)=1$, y si $S\subsetneq T$ con $|T\setminus S|=k\ge1$,

$$
\sum_{S\subseteq U\subseteq T}m(S,U)=\sum_{j=0}^k\binom kj(-1)^j=(1-1)^k=0.
$$

Es la recurrencia [(10.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#eq:c10-recurrencia), que determina $\mu$; luego $m=\mu$.

∎

**Corolario 10.9** (inclusión-exclusión). Sean $A_1,\dots,A_n$ subconjuntos de un conjunto finito $X$ y, para $S\subseteq\{1,\dots,n\}$, $A_S=\bigcap_{i\in S}A_i$ (con $A_\varnothing=X$). El número de elementos que no están en ningún $A_i$ es $\sum_S(-1)^{|S|}|A_S|$.

**Demostración · [Corolario 10.9](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-inclusion-exclusion).** Para $T\subseteq\{1,\dots,n\}$ sea $f(T)$ el número de elementos que están exactamente en los $A_i$ con $i\in T$. Entonces $|A_S|=\sum_{T\supseteq S}f(T)$. Por la inversión dual y [Proposición 10.8](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-boole), $f(\varnothing)=\sum_{T\supseteq\varnothing}\mu(\varnothing,T)|A_T|=\sum_T(-1)^{|T|}|A_T|$.

∎

Con la misma cuenta salen los **desarreglos** (*derangements*), las permutaciones sin puntos fijos: si $A_i$ son las que fijan $i$, entonces $|A_S|=(n-|S|)!$ y hay $\sum_k(-1)^k\binom nk(n-k)!$ desarreglos; para $n=4$, $24-24+12-4+1=9$.

Los divisores son el segundo caso. La **función de Möbius clásica** vale $\mu(1)=1$, $\mu(m)=(-1)^k$ si $m$ es producto de $k$ primos distintos y $\mu(m)=0$ si $m$ tiene un factor cuadrado.

**Proposición 10.10** (divisores y la μ clásica). En los enteros positivos ordenados por divisibilidad, $\mu(d,n)=\mu(n/d)$, la función de Möbius clásica.

**Demostración · [Proposición 10.10](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-divisores).** El intervalo $[d,n]$ es isomorfo a $[1,n/d]$ por $e\mapsto e/d$, así que basta ver $\mu(1,m)=\mu(m)$. Ambos valen $1$ en $m=1$. Para $m>1$ con $k\ge1$ primos distintos, los divisores sin cuadrados son los productos de subconjuntos de esos primos, y $\sum_{e\mid m}\mu(e)=\sum_j\binom kj(-1)^j=0$. La función clásica cumple la recurrencia [(10.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#eq:c10-recurrencia), que determina $\mu(1,\cdot)$.

∎

**Ejemplo 10.11** (la función φ de Euler y los polinomios irreducibles). Cada entero $1\le k\le n$ tiene un $\gcd(k,n)=n/d$ para un único $d\mid n$, y hay $\varphi(d)$ con ese valor; por tanto $n=\sum_{d\mid n}\varphi(d)$. La inversión da $\varphi(n)=\sum_{d\mid n}\mu(d)\,\frac nd$; con $n=12$, $12-6-4+2=4$. Del mismo modo, en un cuerpo finito con $q$ elementos ([Álgebra abstracta](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html)) vale $q^n=\sum_{d\mid n}d\,I_d$, donde $I_d$ es el número de polinomios mónicos irreducibles de grado $d$. Invirtiendo,

$$
I_n=\frac1n\sum_{d\mid n}\mu(d)\,q^{n/d}.
$$

Con $q=2$ y $n=4$: $\frac14(16-4)=3$ polinomios irreducibles de grado $4$ sobre $\mathbb F_2$.

La misma $\mu$ aparece en el análisis. Dos enteros al azar en $\{1,\dots,N\}$ son coprimos si ningún primo los divide a ambos; la inclusión-exclusión sobre los primos, que es la inversión en los divisores, da la proporción $\sum_{d\le N}\mu(d)\lfloor N/d\rfloor^2/N^2$, que tiende a $\sum_{d\ge1}\mu(d)/d^2=1/\zeta(2)=6/\pi^2\approx0{,}608$. Aquí $\zeta(s)=\sum n^{-s}$ es la función zeta de Riemann, y no es casualidad que comparta nombre con la del álgebra de incidencia: la serie de Dirichlet de la $\zeta$ del orden de divisibilidad es justamente $\zeta(s)$, y la de $\mu$ es $1/\zeta(s)$. Ese hilo sigue en [Teoría de números analítica](https://aaramirez.github.io/mate-teoria-de-numeros-analitica/temario.html).

El tercer caso es el más sencillo. En una **cadena** (*chain*) $0<1<2<\cdots$, donde todo es comparable, $\mu(i,i)=1$, $\mu(i,i+1)=-1$ y $\mu(i,j)=0$ si $j\ge i+2$ (por la recurrencia: $\mu(i,i+2)=-(1-1)=0$, y así siguiendo). La inversión dice que si $g(n)=\sum_{k\le n}f(k)$, entonces $f(n)=g(n)-g(n-1)$: el **teorema fundamental del cálculo** de las sumas, donde $\mu$ es la diferencia finita.

*Diagrama: **Una fórmula, tres órdenes.** Tres diagramas de Hasse con los valores $\mu(\hat0,x)$: el cubo $B_3$, con signos $(-1)^{|S|}$; los divisores de $30$, que forman el mismo cubo, con la $\mu$ clásica; y una cadena, con $1,-1,0,0$. Debajo de cada uno, la fórmula de inversión que resulta: inclusión-exclusión, la inversión de la teoría de números y la diferencia finita.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-diagrama-4))

> **Laboratorio interactivo: Tres órdenes, una fórmula: compara la inversión de Möbius en el álgebra de Boole, en los divisores de n y en una cadena**
>
> Elige el orden y una función $f$. El laboratorio suma $f$ sobre lo de abajo para obtener $g$, y después recupera $f$ desde $g$ con $\mu$. Toca un elemento para ver los términos de su inversión, con sus signos.
>
> g suma f sobre todo lo que está debajo. La columna de μ da, en cada fila, el coeficiente con que su g entra en la fórmula del elemento elegido (fila naranja); toca otra fila para cambiarlo. La última columna recupera f desde g.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-lab-2

### Práctica (en la terminal): Möbius de los divisores de 360 con NetworkX

Vas a construir el orden de los divisores de $360$ como grafo dirigido, obtener su diagrama de Hasse y calcular $\mu$ solo con el orden, para compararla con la $\mu$ clásica de SymPy. Usa la carpeta `combinatoria-algebraica` con el entorno activado.

1. Guarda este programa como `moebius.py`.

```
"""Función de Möbius de un orden finito con NetworkX, contra la μ clásica de SymPy.

Uso: python moebius.py
"""
from functools import lru_cache

import networkx as nx
from sympy import divisors, factorint
from sympy.functions.combinatorial.numbers import mobius

N = 360
elementos = divisors(N)
orden = nx.DiGraph()
orden.add_nodes_from(elementos)
orden.add_edges_from((a, b) for a in elementos for b in elementos if a != b and b % a == 0)
hasse = nx.transitive_reduction(orden)  # solo las aristas de cubrimiento
print(f"divisores de {N}: {len(elementos)} elementos, {orden.number_of_edges()} pares x < y, {hasse.number_of_edges()} aristas de Hasse")

@lru_cache(maxsize=None)
def mu(x, y):
    """mu(x, x) = 1 y mu(x, y) = -suma de mu(x, z) con x <= z < y."""
    if x == y:
        return 1
    debajo = nx.ancestors(orden, y) & (nx.descendants(orden, x) | {x})
    return -sum(mu(x, z) for z in debajo)

iguales = all(mu(1, d) == mobius(d) for d in elementos)
print("mu(1, d) del orden coincide con la mu clasica en todos los divisores:", iguales)
for d in [1, 2, 6, 30, 12, 360]:
    print(f"  mu(1, {d:3d}) = {mu(1, d):2d}   factores {factorint(d)}")
print("mu(2, 60) =", mu(2, 60), " y mu(60/2) =", mobius(30))
```

2. Córrelo:

```
# Windows
python moebius.py

# macOS y Linux
python3 moebius.py
```

En esta máquina, la salida fue:

```
divisores de 360: 24 elementos, 156 pares x < y, 46 aristas de Hasse
mu(1, d) del orden coincide con la mu clasica en todos los divisores: True
  mu(1,   1) =  1   factores {}
  mu(1,   2) = -1   factores {2: 1}
  mu(1,   6) =  1   factores {2: 1, 3: 1}
  mu(1,  30) = -1   factores {2: 1, 3: 1, 5: 1}
  mu(1,  12) =  0   factores {2: 2, 3: 1}
  mu(1, 360) =  0   factores {2: 3, 3: 2, 5: 1}
mu(2, 60) = -1  y mu(60/2) = -1
```

**Qué observar:** la función `mu` no sabe nada de primos: solo usa qué divisor está debajo de cuál, y aun así coincide con la $\mu$ clásica en los $24$ divisores. El diagrama de Hasse tiene $46$ aristas, muchas menos que los $156$ pares comparables: `transitive_reduction` quita las que se deducen por transitividad. El último renglón es [Proposición 10.10](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-divisores): $\mu(2,60)=\mu(30)$.

## El teorema de Philip Hall: μ cuenta cadenas con signo

La recurrencia calcula $\mu$, pero no dice qué cuenta. Philip Hall, en 1936, dio la respuesta: cadenas con signo.

**Teorema 10.12** (Philip Hall). Para $x<y$ en un orden localmente finito, sea $c_k$ el número de cadenas $x=x_0<x_1<\cdots<x_k=y$ de longitud $k$. Entonces

$$
\mu(x,y)=-c_1+c_2-c_3+\cdots=\sum_{k\ge1}(-1)^kc_k.\tag{10.3}
$$

La idea: $\mu=\zeta^{-1}=(\delta+\eta)^{-1}$, y se desarrolla como la serie geométrica $\delta-\eta+\eta^2-\cdots$; la potencia $\eta^k$ cuenta las cadenas de longitud $k$.

**Demostración · [Teorema 10.12](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-hall).** Por la definición de la convolución, $\eta^k(x,y)$ suma $\eta(x_0,x_1)\eta(x_1,x_2)\cdots\eta(x_{k-1},x_k)$ sobre las sucesiones $x=x_0\le x_1\le\cdots\le x_k=y$, y el producto vale $1$ exactamente cuando todas las desigualdades son estrictas: $\eta^k(x,y)=c_k$. En el intervalo finito $[x,y]$ no hay cadenas más largas que $|[x,y]|$, así que $\eta^k(x,y)=0$ para $k$ grande y $\nu=\sum_{k\ge0}(-1)^k\eta^k$ está bien definida. Entonces

$$
(\delta+\eta)*\nu=\sum_{k\ge0}(-1)^k\eta^k+\sum_{k\ge0}(-1)^k\eta^{k+1}=\delta,
$$

porque los términos se cancelan de a pares (una serie telescópica). Por tanto $\nu=\zeta^{-1}=\mu$, y $\mu(x,y)=\sum_k(-1)^kc_k$ para $x<y$ (el término $k=0$ es $\delta(x,y)=0$).

∎

**Ejemplo 10.13** (las cadenas de 1 a 12). En los divisores de $12$, entre $1$ y $12$ hay una cadena de longitud $1$ ($1<12$), cuatro de longitud $2$ (pasando por $2$, $3$, $4$ o $6$) y tres de longitud $3$ ($1<2<4<12$, $1<2<6<12$, $1<3<6<12$). Hall da $-1+4-3=0=\mu(1,12)$. En $B_3$, entre $\varnothing$ y $\{1,2,3\}$ hay $1$, $6$ y $6$ cadenas de longitudes $1$, $2$ y $3$: $-1+6-6=-1=(-1)^3$.

*Diagrama: **Philip Hall en el intervalo $[1,12]$.** Las ocho cadenas de $1$ a $12$, agrupadas por longitud: una directa, cuatro con un escalón intermedio y tres con dos. Con signos $-,+,-$ suman $-1+4-3=0$, el valor de $\mu(1,12)$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-diagrama-5))

> **Laboratorio interactivo: Philip Hall: elige un intervalo y mira las cadenas pares e impares cuya diferencia da μ**
>
> Elige un intervalo. El laboratorio lista sus cadenas agrupadas por longitud y cuenta $c_1,c_2,\dots$; con «Siguiente cadena» se ilumina cada una en el diagrama. La lectura compara $\sum(-1)^kc_k$ con el valor de la recurrencia.
>
> Azul claro: el intervalo [x, y]. Naranja: la cadena actual. Verde: longitudes pares (signo +); rosa: impares (signo −).
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-lab-3

En el pentágono, entre $\hat0$ y $\hat1$ hay una cadena de longitud $1$, tres de longitud $2$ (por $a$, por $b$ o por $c$) y una de longitud $3$ ($\hat0<a<b<\hat1$): Hall da $-1+3-1=1$, el valor que dio la recurrencia. El teorema también explica una simetría: si se invierte el orden (el **orden dual**, *dual order*, donde $x\le^*y$ significa $y\le x$), las cadenas son las mismas leídas al revés, así que $\mu_{P^*}(x,y)=\mu_P(y,x)$.

Las cadenas de $(x,y)$, el intervalo sin sus extremos, forman un **complejo simplicial** (*simplicial complex*), el complejo del orden. Contando sus caras por dimensión, el teorema de Hall dice que $\mu(x,y)$ es su **característica de Euler reducida** (*reduced Euler characteristic*). Ese es el puente entre la función de Möbius y la topología: por ejemplo, si el intervalo abierto tiene un máximo o un mínimo, su complejo es un cono y $\mu=0$.

## Productos de órdenes y la multiplicatividad de μ

**Definición 10.14** (producto de órdenes). El **producto** (*product*) $P\times Q$ es el conjunto de pares con $(x,x')\le(y,y')$ si y solo si $x\le y$ en $P$ y $x'\le y'$ en $Q$.

El producto de dos cadenas es una cuadrícula. Los divisores de $12=2^2\cdot3$ son exactamente el producto de la cadena $1<2<4$ y la cadena $1<3$: el divisor $2^a3^b$ es el par $(a,b)$. Contraejemplo: el pentágono de la figura de la recurrencia no es un producto de órdenes más chicos, porque tiene $5$ elementos, un número primo, y un producto de dos órdenes de $a$ y $b$ elementos tiene $ab$.

**Proposición 10.15** (μ es multiplicativa). $\mu_{P\times Q}\bigl((x,x'),(y,y')\bigr)=\mu_P(x,y)\,\mu_Q(x',y')$.

**Demostración · [Proposición 10.15](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-producto-mu).** Sea $m$ el producto de la derecha. Vale $1$ en la diagonal. Si $(x,x')<(y,y')$,

$$
\sum_{(x,x')\le(z,z')\le(y,y')}m\bigl((x,x'),(z,z')\bigr)=\Bigl(\sum_{x\le z\le y}\mu_P(x,z)\Bigr)\Bigl(\sum_{x'\le z'\le y'}\mu_Q(x',z')\Bigr)=\delta(x,y)\,\delta(x',y')=0,
$$

porque el intervalo del producto es el producto de los intervalos y alguno de los dos factores tiene $x<y$ o $x'<y'$. Es la recurrencia de $\mu$, así que $m=\mu_{P\times Q}$.

∎

Con esto los dos primeros casos se vuelven corolarios del tercero. $B_n$ es el producto de $n$ cadenas de dos elementos, donde $\mu$ vale $1$ o $-1$: el producto da $(-1)^{|T\setminus S|}$. Los divisores de $n=p_1^{a_1}\cdots p_k^{a_k}$ son el producto de cadenas $0<1<\dots<a_i$, y el producto de valores $1$, $-1$ o $0$ da $(-1)^k$ si $n/d$ es producto de $k$ primos distintos y $0$ si algún exponente sube dos o más.

*Diagrama: **Los divisores de 12 como producto de dos cadenas.** La cadena $1<2<4$ por la cadena $1<3$ da una cuadrícula de $3\times2$, que es el diagrama de Hasse de los divisores de $12$. Cada valor $\mu(1,2^a3^b)$ es el producto de $\mu$ en las dos cadenas: $1,-1,0$ por $1,-1$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-diagrama-6))

## El retículo de las particiones y el de los subespacios

Dos órdenes que aparecen en todo el curso dan valores de $\mu$ que no son $0$ ni $\pm1$.

**Definición 10.16** (retículo de particiones). $\Pi_n$ es el conjunto de las particiones del conjunto $\{1,\dots,n\}$ en bloques no vacíos, ordenadas por **refinamiento** (*refinement*): $\pi\le\sigma$ si cada bloque de $\pi$ está dentro de un bloque de $\sigma$. Su mínimo $\hat0$ tiene $n$ bloques de un elemento y su máximo $\hat1$, un solo bloque.

$\Pi_3$ tiene $5$ elementos: $\hat0=1|2|3$, los tres $12|3$, $13|2$ y $1|23$, y $\hat1=123$. Su número de elementos es el número de Bell, y el de elementos con $k$ bloques es el número de Stirling $\left\{{n\atop k}\right\}$ del [capítulo 2](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html). Un contraejemplo: decir que $\pi\le\sigma$ cuando $\sigma$ tiene a lo sumo tantos bloques como $\pi$ no es ni siquiera un orden parcial, porque $12|3\le1|23$ y $1|23\le12|3$ sin ser iguales, y falla la antisimetría.

**Teorema 10.17** (Möbius en el retículo de particiones). En $\Pi_n$, $\mu(\hat0,\hat1)=(-1)^{n-1}(n-1)!$. Más en general, si $\pi$ tiene bloques de tamaños $b_1,\dots,b_k$, entonces $\mu(\hat0,\pi)=\prod_i(-1)^{b_i-1}(b_i-1)!$.

La idea: contar funciones de $\{1,\dots,n\}$ en un conjunto de $q$ colores según qué elementos reciben el mismo color, invertir, y comparar el coeficiente de $q$.

**Demostración · [Teorema 10.17](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-particiones).** Fija un entero $q\ge1$. Toda función $h\colon\{1,\dots,n\}\to\{1,\dots,q\}$ define una partición, su **núcleo**: $i$ y $j$ en el mismo bloque si $h(i)=h(j)$. Sea $g(\pi)$ el número de funciones con núcleo exactamente $\pi$. Las funciones constantes en cada bloque de $\sigma$ son $q^{|\sigma|}$ ($|\sigma|$ es el número de bloques) y su núcleo es alguna $\pi\ge\sigma$: $q^{|\sigma|}=\sum_{\pi\ge\sigma}g(\pi)$. La inversión dual en $\sigma=\hat0$ da

$$
g(\hat0)=\sum_\pi\mu(\hat0,\pi)\,q^{|\pi|}.
$$

Pero $g(\hat0)$ cuenta las funciones inyectivas: $q(q-1)\cdots(q-n+1)$. Las dos expresiones son polinomios en $q$ que coinciden en todos los enteros positivos, así que son iguales. El coeficiente de $q^1$ a la derecha viene solo de $\pi=\hat1$; en el producto, es $(-1)(-2)\cdots(-(n-1))=(-1)^{n-1}(n-1)!$. Para $\pi$ general, el intervalo $[\hat0,\pi]$ es el producto de los $\Pi_{b_i}$ (se refina cada bloque por separado) y se aplica [Proposición 10.15](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-producto-mu).

∎

**Ejemplo 10.18** (grafos conexos con Möbius). Para un grafo con vértices $\{1,\dots,n\}$, sus componentes conexas forman una partición. Sea $f(\pi)$ el número de grafos cuyas componentes son exactamente los bloques de $\pi$, y $g(\pi)=\sum_{\sigma\le\pi}f(\sigma)$ el de grafos con todas sus aristas dentro de los bloques de $\pi$: $g(\pi)=\prod_{B\in\pi}2^{\binom{|B|}2}$. Como el intervalo $[\pi,\hat1]$ es isomorfo a $\Pi_{|\pi|}$, la inversión da los grafos conexos:

$$
f(\hat1)=\sum_\pi(-1)^{|\pi|-1}(|\pi|-1)!\prod_{B\in\pi}2^{\binom{|B|}2}.
$$

Con $n=3$: $\hat1$ aporta $2^3=8$; las tres particiones $2+1$ aportan $3\cdot(-1)\cdot2=-6$; $\hat0$ aporta $2!\cdot1=2$. Hay $8-6+2=4$ grafos conexos con tres vértices etiquetados: el triángulo y los tres caminos. Es la misma cuenta que el logaritmo de la serie exponencial de los grafos en el [capítulo 2](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html), ahora como inversión en un orden.

*Diagrama: **El retículo $\Pi_4$.** Las $15$ particiones de $\{1,2,3,4\}$ por número de bloques ($1$, $6$, $7$ y $1$), con las aristas de refinamiento. Junto a cada una, $\mu(\hat0,\pi)$: $1$ abajo, $-1$ en las seis con un par, $1$ en las tres de tipo $2+2$, $2$ en las cuatro de tipo $3+1$ y $-6$ arriba.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-diagrama-7))

> **Laboratorio interactivo: El retículo de particiones: para n hasta 5, dibuja las particiones de un conjunto ordenadas por refinamiento y mira que μ del mínimo al máximo vale (−1)ⁿ⁻¹(n − 1)!**
>
> Elige $n$. El diagrama ordena las particiones por número de bloques. Toca una para ver su intervalo $[\hat0,\pi]$ resaltado y el valor $\mu(\hat0,\pi)$, calculado por la recurrencia y por el producto de los factoriales de sus bloques.
>
> Abajo, n bloques de un elemento; arriba, un solo bloque. Toca una partición (o elígela en la lista): se resaltan en azul las que la refinan: el intervalo que va del mínimo a π. Con n = 5 los puntos no llevan rótulo: la partición aparece en la lectura.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-lab-4

### Práctica (en la terminal): El retículo de particiones en Python

Vas a construir $\Pi_n$ con SymPy y calcular $\mu(\hat0,\hat1)$ por la recurrencia, sin usar la fórmula. Usa la carpeta `combinatoria-algebraica` del curso con el entorno activado (la práctica del [capítulo 9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html) explica cómo crearla).

1. Guarda este programa como `particiones.py`.

```
"""El retículo de las particiones de {1,...,n}: mu(0, 1) por recurrencia.

Uso: python particiones.py
"""
from functools import lru_cache
from math import factorial

from sympy.utilities.iterables import multiset_partitions

def particiones(n):
    """Las particiones de {1..n} como tuplas de bloques (frozensets)."""
    return [tuple(frozenset(b) for b in p) for p in multiset_partitions(list(range(1, n + 1)))]

def refina(p, q):
    """p <= q si cada bloque de p está dentro de algún bloque de q."""
    return all(any(b <= c for c in q) for b in p)

for n in range(1, 7):
    P = particiones(n)
    cero = max(P, key=len)  # n bloques de un elemento
    uno = min(P, key=len)  # un solo bloque

    @lru_cache(maxsize=None)
    def mu(q):
        if q == cero:
            return 1
        return -sum(mu(p) for p in P if p != q and refina(p, q))

    print(f"n={n}: {len(P):3d} particiones (Bell), mu(0,1) = {mu(uno):5d}, (-1)^(n-1)(n-1)! = {(-1) ** (n - 1) * factorial(n - 1):5d}")
```

2. Córrelo:

```
# Windows
python particiones.py

# macOS y Linux
python3 particiones.py
```

En esta máquina, la salida fue:

```
n=1:   1 particiones (Bell), mu(0,1) =     1, (-1)^(n-1)(n-1)! =     1
n=2:   2 particiones (Bell), mu(0,1) =    -1, (-1)^(n-1)(n-1)! =    -1
n=3:   5 particiones (Bell), mu(0,1) =     2, (-1)^(n-1)(n-1)! =     2
n=4:  15 particiones (Bell), mu(0,1) =    -6, (-1)^(n-1)(n-1)! =    -6
n=5:  52 particiones (Bell), mu(0,1) =    24, (-1)^(n-1)(n-1)! =    24
n=6: 203 particiones (Bell), mu(0,1) =  -120, (-1)^(n-1)(n-1)! =  -120
```

**Qué observar:** la recurrencia, que solo sabe comparar particiones, reproduce $(-1)^{n-1}(n-1)!$, y los tamaños $1,2,5,15,52,203$ son los números de Bell. El programa recorre todos los pares de particiones, así que el tiempo crece como el cuadrado del número de Bell: con $n=8$ ya son más de $17$ millones de pares.

El segundo orden vive en el álgebra lineal. Sea $L_n(q)$ el conjunto de los subespacios de $\mathbb F_q^n$ ordenados por inclusión. El intervalo $[U,W]$ es isomorfo a los subespacios de $W/U$, así que $\mu(U,W)$ solo depende de $\dim W-\dim U$. En el [capítulo 5](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html) se contaron los subespacios de dimensión $k$: son $\binom nk_q$.

**Teorema 10.19** (Möbius en los subespacios). En $L_n(q)$, $\mu(0,\mathbb F_q^n)=(-1)^nq^{\binom n2}$.

La idea: la recurrencia para $m_n=\mu(0,\mathbb F_q^n)$ es una identidad entre coeficientes gaussianos, y la solución sale del q-binomio de Cauchy.

**Demostración · [Teorema 10.19](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-subespacios).** Agrupando los subespacios por dimensión, la recurrencia [(10.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#eq:c10-recurrencia) dice $\sum_{k=0}^n\binom nk_qm_k=0$ para $n\ge1$, con $m_0=1$; esto determina los $m_k$. El q-binomio de Cauchy del [capítulo 5](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html), $\prod_{i=0}^{n-1}(1+xq^i)=\sum_k q^{\binom k2}\binom nk_qx^k$, con $x=-1$ da $\sum_k(-1)^kq^{\binom k2}\binom nk_q=0$ para $n\ge1$ (el factor $i=0$ se anula). Así $m_k=(-1)^kq^{\binom k2}$ cumple la misma recurrencia con el mismo valor inicial.

∎

Con $q=2$: $\mu=-1$ en una recta, $2$ en el plano $\mathbb F_2^2$ (que tiene $3$ rectas: $-(1-3)=2$) y $-8$ en $\mathbb F_2^3$ (con $7$ rectas y $7$ planos: $-(1-7+14)=-8$). Cuando $q\to1$ el valor tiende a $(-1)^n$, el de $B_n$: los subespacios son el q-análogo de los subconjuntos.

*Diagrama: **Los subespacios de $\mathbb F_2^2$ y de $\mathbb F_2^3$.** A la izquierda, $L_2(2)$: el cero, las tres rectas y el plano, con $\mu=1,-1,-1,-1,2$. A la derecha, los niveles de $L_3(2)$ con $1$, $7$, $7$ y $1$ subespacios y sus valores $1$, $-1$, $2$ y $-8=(-1)^3\,2^3$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-diagrama-8))

$\Pi_n$ y $L_n(q)$ son **retículos geométricos** (*geometric lattices*): todo elemento es supremo de **átomos** (los elementos que cubren a $\hat0$) y el rango cumple una desigualdad de submodularidad. Son los retículos de los planos (*flats*) de un matroide, la estructura del [capítulo 11](https://aaramirez.github.io/mate-combinatoria-algebraica/11-matroides.html). Para ellos Rota probó que $\mu(\hat0,x)$ nunca es cero y tiene signo $(-1)^{\operatorname{rango}(x)}$, como se ve en los dos ejemplos. En el [capítulo 12](https://aaramirez.github.io/mate-combinatoria-algebraica/12-polinomios-de-grafos.html), el polinomio cromático de un grafo se escribe con la $\mu$ de su retículo de enlaces.

*Diagrama: **De la suma a la inversa.** El camino de una inversión de Möbius en cuatro pasos: identificar el orden, escribir la cantidad conocida como suma sobre lo de abajo o lo de arriba, calcular $\mu$ (por recurrencia, por productos o por un teorema) e invertir. A la derecha, el ejemplo de los polinomios irreducibles sobre $\mathbb F_q$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-diagrama-9))

*Diagrama: **Una fórmula, muchos órdenes.** Tabla con cada orden del capítulo, el valor de $\mu$ y lo que da la inversión: $B_n$ e inclusión-exclusión, divisores y la $\mu$ clásica, cadenas y diferencias finitas, particiones y el factorial con signo, subespacios y la potencia de $q$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#10-diagrama-10))

> **En la práctica.** **Möbius en el software y en las ciencias.** La inversión de Möbius es la herramienta estándar para contar objetos «primitivos»: polinomios irreducibles sobre cuerpos finitos (base de los códigos correctores y de la criptografía de curvas, OEIS A001037), collares aperiódicos y palabras de Lyndon. SageMath tiene `Poset` con `moebius_function` y `order_complex`, y su catálogo `posets` trae el álgebra de Boole, los divisores y las cadenas; SymPy trae la $\mu$ clásica (`mobius`) y NetworkX construye diagramas de Hasse con `transitive_reduction`. En física estadística, la inversión en el retículo de particiones convierte **momentos** en **cumulantes** (y diagramas de Feynman en diagramas conexos); en teoría de la información, la información mutua de varias variables sale de invertir las entropías en el álgebra de Boole. Y en el análisis de bases de datos y de minería de conjuntos frecuentes, contar ítems «exactamente en estos conjuntos» desde los conteos «al menos en estos» es la inversión en el álgebra de Boole.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Calcula $\mu(1,d)$ para todos los divisores $d$ de $30$ con la recurrencia y explica por qué los valores son los de $B_3$.

**Pista.** $30=2\cdot3\cdot5$: cada divisor es un subconjunto de $\{2,3,5\}$.

**Solución.** $\mu(1,1)=1$; $\mu(1,2)=\mu(1,3)=\mu(1,5)=-1$; $\mu(1,6)=\mu(1,10)=\mu(1,15)=-(1-2)=1$; $\mu(1,30)=-(1-3+3)=-1$. La función $d\mapsto\{p\text{ primo}: p\mid d\}$ es un isomorfismo de los divisores de $30$ con $B_3$, y $\mu$ solo depende del orden: los valores son $(-1)^{|S|}$.

**Ejercicio 10.2** ★☆☆. Calcula $\mu(\hat0,\hat1)$ en el retículo $M_3$: un mínimo, tres elementos incomparables entre sí y un máximo.

**Pista.** Los tres elementos del medio valen $-1$.

**Solución.** $\mu(\hat0,\hat1)=-(1-1-1-1)=2$. Hall lo confirma: una cadena de longitud $1$ y tres de longitud $2$, $-1+3=2$. Es $\Pi_3$, y también $L_2(2)$: $(-1)^2\,2^1=2$.

**Ejercicio 10.3** ★★☆. Usa la inversión en los divisores para calcular $\varphi(36)$ y el número de polinomios mónicos irreducibles de grado $6$ sobre $\mathbb F_2$.

**Pista.** Solo cuentan los divisores sin cuadrados: $1,2,3,6$.

**Solución.** $\varphi(36)=36-18-12+6=12$. Para los polinomios, $I_6=\frac16\bigl(2^6-2^3-2^2+2^1\bigr)=\frac{54}6=9$.

**Ejercicio 10.4** ★★☆. Comprueba el teorema de Philip Hall en $\Pi_4$ con $c_1=1$, $c_2=13$ y $c_3=18$. ¿De dónde salen esos números?

**Pista.** $c_2$ es el número de elementos intermedios; $c_3$ cuenta las cadenas máximas: primero se juntan dos bloques de los cuatro, después dos de los tres.

**Solución.** $c_2=6+7=13$, los elementos de rango $1$ y $2$. Una cadena máxima elige un par de bloques que se juntan entre $4$ ($\binom42=6$ formas) y luego un par entre $3$ ($3$ formas): $c_3=18$. Hall: $-1+13-18=-6=(-1)^3\,3!$.

**Ejercicio 10.5** ★★☆. En una cadena $0<1<\cdots<n$, sea $g(k)=\sum_{j\le k}f(j)$ con $f(j)=2j+1$. Calcula $g$ y recupera $f$ con la inversión.

**Pista.** La suma de los primeros impares es un cuadrado.

**Solución.** $g(k)=1+3+\cdots+(2k+1)=(k+1)^2$. Con $\mu(j,k)=1$ si $j=k$, $-1$ si $j=k-1$ y $0$ en otro caso, $f(k)=g(k)-g(k-1)=(k+1)^2-k^2=2k+1$.

**Ejercicio 10.6** ★★☆. Calcula $\mu(\hat0,\hat1)$ en $L_2(3)$, los subespacios de $\mathbb F_3^2$, por la recurrencia y con [Teorema 10.19](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-subespacios).

**Pista.** $\mathbb F_3^2$ tiene $\binom21_3=4$ rectas.

**Solución.** Por la recurrencia, $-(1-4)=3$. Con la fórmula, $(-1)^2\,3^{1}=3$.

**Ejercicio 10.7** ★★★. Usa la inversión en $B_n$ para contar las funciones sobreyectivas de un conjunto de $m$ elementos en uno de $n$, y deduce que $\left\{{m\atop n}\right\}=\frac1{n!}\sum_k(-1)^k\binom nk(n-k)^m$.

**Pista.** Para $T\subseteq\{1,\dots,n\}$, cuenta las funciones cuya imagen está dentro de $T$ y usa la inversión hacia abajo.

**Solución.** Sea $f(T)$ el número de funciones con imagen exactamente $T$ y $g(T)=|T|^m$ el de funciones con imagen dentro de $T$: $g(T)=\sum_{S\subseteq T}f(S)$. La inversión da $f(T)=\sum_{S\subseteq T}(-1)^{|T\setminus S|}|S|^m$, y con $T=\{1,\dots,n\}$ y $k=n-|S|$ las sobreyectivas son $\sum_k(-1)^k\binom nk(n-k)^m$. Una sobreyectiva es una partición en $n$ bloques con los bloques numerados, así que se divide entre $n!$. Con $m=4$, $n=2$: $\frac12(16-2)=7=\left\{{4\atop 2}\right\}$.

**Ejercicio 10.8** ★★★. Aplica el teorema de Hall a $B_n$ y prueba la identidad $\sum_{k=1}^n(-1)^kk!\left\{{n\atop k}\right\}=(-1)^n$.

**Pista.** Una cadena $\varnothing=S_0\subsetneq S_1\subsetneq\cdots\subsetneq S_k=\{1,\dots,n\}$ queda determinada por los «saltos» $S_i\setminus S_{i-1}$.

**Solución.** Los saltos forman una partición de $\{1,\dots,n\}$ en $k$ bloques no vacíos, ordenados: hay $k!\left\{{n\atop k}\right\}$ cadenas de longitud $k$. Por Hall y [Proposición 10.8](https://aaramirez.github.io/mate-combinatoria-algebraica/10-posets-y-moebius.html#c10-boole), $\sum_k(-1)^kk!\left\{{n\atop k}\right\}=\mu(\varnothing,\{1,\dots,n\})=(-1)^n$. Con $n=3$: $-1+2\cdot3-6=-1$.

## Con la IA

### Prompt para la IA: Mi propio orden

```
Propónme un orden parcial de 6 u 8 elementos que no sea un retículo de los que vimos (ni Boole, ni divisores, ni particiones), dame sus relaciones de cubrimiento y pídeme calcular $\mu(\hat0,x)$ para cada $x$ por la recurrencia. Después pídeme comprobar uno de los valores con el teorema de Philip Hall, contando cadenas. No me des los valores hasta que te los dé.
```

### Prompt para la IA: Inversión en un problema real

```
Dame un problema de conteo que se resuelva con inversión de Möbius en un orden distinto de los subconjuntos (por ejemplo, palabras aperiódicas o grafos conexos). Pregúntame cuál es el orden, qué suma conozco y hacia dónde invierto, y corrígeme en cada paso.
```

## La idea clave

La inclusión-exclusión es la inversión de Möbius en el álgebra de Boole; en otro orden, la misma fórmula cuenta otras cosas.

## Pruébate

### Pruébate

- **¿Qué es la función zeta de un orden?**
  Respuesta: La función del álgebra de incidencia que vale $1$ en todo par $x\le y$; como matriz, la matriz triangular del orden.
- **¿Cómo se define la función de Möbius?**
  Respuesta: Como la inversa de $\zeta$ en el álgebra de incidencia: $\mu(x,x)=1$ y $\sum_{x\le z\le y}\mu(x,z)=0$ si $x<y$.
- **¿Qué dice la inversión de Möbius?**
  Respuesta: Si $g(x)=\sum_{y\le x}f(y)$, entonces $f(x)=\sum_{y\le x}g(y)\mu(y,x)$, y al revés.
- **¿Cuánto vale $\mu$ en el álgebra de Boole?**
  Respuesta: $\mu(S,T)=(-1)^{|T\setminus S|}$; la inversión es la inclusión-exclusión.
- **¿Y en una cadena?**
  Respuesta: $1$ en la diagonal, $-1$ en los pasos de uno y $0$ en lo demás; la inversión es la diferencia finita.
- **¿Qué dice el teorema de Philip Hall?**
  Respuesta: $\mu(x,y)=\sum_k(-1)^kc_k$, donde $c_k$ cuenta las cadenas de $x$ a $y$ de longitud $k$.
- **¿Cómo se calcula $\mu$ en un producto de órdenes?**
  Respuesta: Multiplicando los valores de cada factor.
- **¿Cuánto vale $\mu(\hat0,\hat1)$ en $\Pi_n$ y en $L_n(q)$?**
  Respuesta: $(-1)^{n-1}(n-1)!$ y $(-1)^nq^{\binom n2}$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la característica de Euler reducida de un complejo simplicial y por qué un cono tiene característica cero?
   Pista: busca «reduced Euler characteristic order complex cone».
2. ¿Qué es el teorema de cruce de Rota (*crosscut theorem*) y cómo simplifica el cálculo de $\mu$ en un retículo?
   Pista: busca «Rota crosscut theorem Möbius function lattice».
3. ¿Qué son los cumulantes de una variable aleatoria y cómo se escriben con la función de Möbius de $\Pi_n$?
   Pista: busca «cumulants moments partition lattice Möbius».
4. ¿Qué es un retículo semimodular y qué relación tiene con los retículos geométricos?
   Pista: busca «semimodular lattice geometric lattice atomistic».
5. ¿Qué son las palabras de Lyndon y por qué su número cuenta los polinomios irreducibles sobre $\mathbb F_q$?
   Pista: busca «Lyndon words necklace polynomial irreducible».

## Para saber más

### Para saber más

- [Incidence algebra](https://en.wikipedia.org/wiki/Incidence_algebra) · el álgebra de incidencia, la función zeta y la de Möbius, en inglés
- [Möbius inversion formula](https://en.wikipedia.org/wiki/M%C3%B6bius_inversion_formula) · la inversión clásica y su generalización a órdenes, en inglés
- [Geometric lattice](https://en.wikipedia.org/wiki/Geometric_lattice) · retículos geométricos y su relación con los matroides, en inglés
- [Posets en SageMath](https://doc.sagemath.org/html/en/reference/combinat/sage/combinat/posets/posets.html) · Poset, moebius_function y el complejo del orden, en inglés
- [transitive_reduction en NetworkX](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.dag.transitive_reduction.html) · el diagrama de Hasse de un orden dado como grafo, en inglés
- [OEIS A008683](https://oeis.org/A008683) · la función de Möbius clásica, en inglés
- [OEIS A001037](https://oeis.org/A001037) · los polinomios irreducibles de cada grado sobre el cuerpo de dos elementos, en inglés
