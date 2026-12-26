---
titulo: "Particiones y diagramas de Young"
curso: "Combinatoria algebraica"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Particiones y diagramas de Young

*¿De cuántas maneras se escribe un número como suma de enteros positivos, sin importar el orden? La pregunta parece de aritmética escolar y abre uno de los temas más ricos de la matemática. Su herramienta es un dibujo: el diagrama de Young, una escalera de cajas que convierte cada partición en una figura que se puede reflejar, recortar y deslizar. Con esas maniobras, las identidades de Euler, Franklin y Jacobi entre productos infinitos y series dejan de ser cuentas y se vuelven biyecciones que se ven. El diagrama de Young acompaña el resto del curso: aquí cuenta particiones, después guardará simetrías, se llenará de números y será un orden parcial.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Particiones y la función generatriz ∏ 1/(1 − xᵏ)

¿De cuántas maneras se paga $5$ con monedas de $1,2,3,4$ y $5$, si solo importa cuántas monedas de cada valor se usan? Hay siete: $5$, $4+1$, $3+2$, $3+1+1$, $2+2+1$, $2+1+1+1$ y $1+1+1+1+1$. El producto de las «monedas» como funciones generadoras ya está en Matemáticas discretas ([funciones generadoras](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html)); este capítulo lo toma como punto de partida y lo lleva a las identidades que solo se ven con dibujos.

> **Imagínalo así.** Una partición es un montón de monedas sobre la mesa: importa cuántas hay de cada valor, no en qué orden se pusieron. Para no contar dos veces el mismo montón, se ordenan siempre de la más grande a la más chica.

**Definición 4.1** (partición de un entero). Una **partición** (*partition*) de un entero $n\ge0$ es una sucesión finita $\lambda=(\lambda_1,\lambda_2,\dots,\lambda_\ell)$ de enteros positivos con $\lambda_1\ge\lambda_2\ge\cdots\ge\lambda_\ell$ y $\lambda_1+\cdots+\lambda_\ell=n$. Los $\lambda_i$ son las **partes** (*parts*), $\ell=\ell(\lambda)$ es la **longitud** (*length*) y $|\lambda|=n$ es el **tamaño**; se escribe $\lambda\vdash n$. El número de particiones de $n$ es $p(n)$, con $p(0)=1$ por la partición vacía. A veces se usa la notación con multiplicidades: $(3,3,1)=3^21^1$.

Ejemplo: $(3,1,1)\vdash5$, con $\ell=3$. Contraejemplo: $(1,3,1)$ no es una partición, porque sus partes no están en orden decreciente; es una **composición** (*composition*), una suma donde el orden importa. Hay $2^{n-1}$ composiciones de $n$ y muchísimas menos particiones: $p(1),\dots,p(10)$ son $1,2,3,5,7,11,15,22,30,42$.

**Teorema 4.2** (la función generatriz de las particiones). En $K[[x]]$,

$$
\sum_{n\ge0}p(n)\,x^n=\prod_{k\ge1}\frac{1}{1-x^k}.\tag{4.1}
$$

La idea: el factor $k$ decide cuántas veces aparece la parte $k$.

**Demostración · [Teorema 4.2](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-euler-producto).** El factor $\frac{1}{1-x^k}=\sum_{m\ge0}x^{km}$ tiene término constante $1$ y empieza a aportar en grado $k$, así que el producto infinito converge en $K[[x]]$: el coeficiente de $x^n$ solo depende de los factores con $k\le n$ ([capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html)). Ese coeficiente es el número de maneras de elegir un término $x^{km_k}$ en cada factor con $\sum_kkm_k=n$, es decir, de sucesiones $(m_1,m_2,\dots)$ de enteros no negativos con $\sum km_k=n$. Cada una es la partición $k^{m_k}\cdots2^{m_2}1^{m_1}$, y cada partición sale de una sola.

∎

*Diagrama: **Una partición es una elección en cada factor.** Para $(4,2,2,1)\vdash9$ se toma $x^4$ del factor $k=4$, $1$ del factor $k=3$, $x^{2\cdot2}$ del factor $k=2$ y $x^1$ del factor $k=1$; el producto es $x^9$. Cada término así elegido es una partición, y cada partición sale una sola vez.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-diagrama-1))

Con la misma idea se cuentan particiones restringidas cambiando los factores: con partes en un conjunto $S$, $\prod_{k\in S}(1-x^k)^{-1}$; con **partes distintas** (*distinct parts*), $\prod_k(1+x^k)$, porque cada parte se usa cero o una vez; y con un peso $y$ por cada parte, $\prod_k(1-yx^k)^{-1}$ cuenta por tamaño y longitud a la vez. En el [capítulo 3](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html) vimos que el producto [(4.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#eq:c04-producto) no es D-finita: tiene una singularidad en cada raíz de la unidad.

## Diagramas de Young y de Ferrers; la conjugación

El objeto que acompaña todo el curso es un dibujo de la partición.

**Definición 4.3** (diagrama de Young). El **diagrama de Young** (*Young diagram*) de $\lambda\vdash n$ es el conjunto de cajas $\{(i,j):1\le i\le\ell(\lambda),\ 1\le j\le\lambda_i\}$, dibujado con la fila $i$ de $\lambda_i$ cajas, las filas de arriba abajo de mayor a menor y todas justificadas a la izquierda. Es la **notación inglesa** (*English notation*), la del curso: la caja $(i,j)$ está en la fila $i$ contando desde arriba y en la columna $j$ contando desde la izquierda. Si las cajas se cambian por puntos, es el **diagrama de Ferrers** (*Ferrers diagram*).

Ejemplo: el diagrama de $(5,3,3,1)$ tiene una fila de $5$ cajas arriba, dos de $3$ y una de $1$ abajo, $12$ cajas en total. Contraejemplo: una figura con filas de $2$, $3$ y $1$ cajas no es un diagrama de Young, porque la segunda fila sobresale de la primera. En la **notación francesa** (*French notation*) el mismo diagrama se dibuja reflejado de arriba abajo, con la fila más larga en el piso; es la misma partición, con otro dibujo.

*Diagrama: **Anatomía de un diagrama de Young.** La partición $\lambda=(5,3,3,1)\vdash12$ en notación inglesa: filas, columnas, la caja $(2,3)$, la longitud $\ell(\lambda)=4$ y la parte mayor $\lambda_1=5$. A la derecha, la misma partición en notación francesa y como diagrama de Ferrers de puntos.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-diagrama-2))

**Definición 4.4** (partición conjugada). La **conjugada** (*conjugate*) de $\lambda$ es la partición $\lambda'$ cuyo diagrama es el de $\lambda$ reflejado por la diagonal principal: $\lambda'_j=\#\{i:\lambda_i\ge j\}$ es la longitud de la columna $j$ de $\lambda$. Si $\lambda'=\lambda$, la partición es **autoconjugada** (*self-conjugate*).

Ejemplo: $(5,3,3,1)'=(4,3,3,1,1)$, porque las columnas de $(5,3,3,1)$ miden $4,3,3,1,1$. Contraejemplo de autoconjugada: $(2)$, cuya conjugada es $(1,1)$; en cambio, $(3,2,1)$ es autoconjugada.

**Proposición 4.5** (la conjugación). La conjugación es una involución de las particiones de $n$ que intercambia la longitud con la parte mayor: $\ell(\lambda')=\lambda_1$ y $\lambda'_1=\ell(\lambda)$. En consecuencia, hay tantas particiones de $n$ con a lo sumo $m$ partes como con todas las partes $\le m$, y su función generatriz es $\prod_{k=1}^m(1-x^k)^{-1}$.

**Demostración · [Proposición 4.5](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-conjugacion).** Reflejar por la diagonal manda la caja $(i,j)$ a $(j,i)$; el conjunto reflejado sigue siendo un diagrama de Young, conserva el número de cajas y reflejar dos veces es la identidad. Las filas de $\lambda'$ son las columnas de $\lambda$: hay $\lambda_1$ columnas, la más larga de largo $\ell(\lambda)$. Por tanto $\lambda\mapsto\lambda'$ es una biyección entre las particiones con $\ell(\lambda)\le m$ y las con $\lambda_1\le m$, y estas últimas tienen la función generatriz del producto restringido a $k\le m$, como en [Teorema 4.2](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-euler-producto).

∎

El cuadrado más grande que cabe en la esquina superior izquierda del diagrama es el **cuadrado de Durfee** (*Durfee square*); su lado es $d(\lambda)=\max\{i:\lambda_i\ge i\}$. En $(5,3,3,1)$ es $d=3$. Las cajas de la diagonal, $(i,i)$ con $i\le d$, organizan una biyección muy limpia.

**Proposición 4.6** (autoconjugadas y partes impares distintas). El número de particiones autoconjugadas de $n$ es igual al número de particiones de $n$ en partes impares y distintas.

**Demostración · [Proposición 4.6](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-autoconjugadas).** Para cada caja $(i,i)$ de la diagonal, su **gancho** (*hook*) diagonal es la caja, las de su fila a la derecha y las de su columna hacia abajo, sin contar las de ganchos anteriores. Si $\lambda=\lambda'$, el gancho $i$ tiene tantas cajas a la derecha como abajo, $\lambda_i-i$, y mide $2(\lambda_i-i)+1$: un número impar. Como $\lambda_i-i$ decrece estrictamente con $i$, las longitudes son impares distintas y suman $n$. Al revés, dadas partes impares distintas $h_1>h_2>\cdots>h_d$, se dobla cada $h_i=2a_i+1$ por la mitad en un gancho con brazo y pierna de largo $a_i$, y se encajan uno dentro de otro sobre la diagonal; como $a_1>a_2>\cdots$, la figura es un diagrama de Young autoconjugado. Las dos construcciones son inversas.

∎

*Diagrama: **Conjugar es reflejar por la diagonal.** $\lambda=(5,3,3,1)$ y $\lambda'=(4,3,3,1,1)$, con el cuadrado de Durfee de lado $3$ sombreado. Abajo, la autoconjugada $(5,3,3,1,1)$ partida en sus ganchos diagonales de $9$, $3$ y $1$ cajas, que dan la partición $(9,3,1)$ en partes impares distintas.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-diagrama-3))

> **Laboratorio interactivo: El diagrama de Young: escribe una partición y mira su diagrama, su conjugada (reflejada por la diagonal) y su cuadrado de Durfee**
>
> Escribe las partes separadas por comas (o pide una al azar). El laboratorio ordena las partes, dibuja el diagrama en notación inglesa junto a su conjugada, marca el cuadrado de Durfee y los ganchos diagonales y lee el tamaño, la longitud, la parte mayor y si la partición es autoconjugada.
>
> El diagrama va en notación inglesa: la fila 1 arriba y todas justificadas a la izquierda. La línea punteada es la diagonal por la que se refleja.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-lab-1

## Particiones en partes impares y en partes distintas: Euler, con la biyección de Glaisher

En 1748 Euler observó que $6$ tiene cuatro particiones en partes impares, $(5,1)$, $(3,3)$, $(3,1,1,1)$ y $(1^6)$, y cuatro en partes distintas, $(6)$, $(5,1)$, $(4,2)$ y $(3,2,1)$, y que eso no era casualidad.

**Teorema 4.7** (Euler: impares y distintas). Para todo $n\ge0$, el número de particiones de $n$ en partes impares es igual al número de particiones de $n$ en partes distintas.

La primera demostración es una cuenta con series; la segunda, debida a Glaisher (1883), es la biyección que esa cuenta esconde.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-euler-impares).** **Con funciones generatrices.** En $K[[x]]$, $1+x^k=\frac{1-x^{2k}}{1-x^k}$. Multiplicando sobre $k\ge1$ (todos los productos convergen), el numerador $\prod_k(1-x^{2k})$ cancela los factores pares del denominador y queda

$$
\prod_{k\ge1}(1+x^k)=\prod_{k\ge1}\frac{1-x^{2k}}{1-x^k}=\prod_{k\ge1}\frac{1}{1-x^{2k-1}}.
$$

El lado izquierdo cuenta particiones en partes distintas y el derecho, en partes impares.

**Con la biyección de Glaisher.** Todo entero positivo se escribe de una sola manera como $c=k\cdot2^e$ con $k$ impar y $e\ge0$. Dada una partición en partes impares, para cada parte $k$ con multiplicidad $m$ se escribe $m$ en binario, $m=2^{e_1}+2^{e_2}+\cdots$ con exponentes distintos, y las $m$ copias de $k$ se cambian por las partes $k2^{e_1},k2^{e_2},\dots$. Las partes resultantes son distintas: dos de la misma base impar $k$ tienen exponentes distintos, y dos de bases distintas no pueden coincidir por la unicidad de $c=k2^e$. La suma no cambia. La inversa toma cada parte distinta $c=k2^e$ y la parte en $2^e$ copias de $k$; agrupar luego por $k$ y leer las multiplicidades en binario devuelve la partición original.

∎

En la práctica la biyección es un proceso: mientras haya dos partes iguales, se funden en una de valor doble. Con $(5,5,5,3,1,1,1,1)\vdash22$: los dos primeros $5$ se funden en $10$, los cuatro $1$ en dos $2$ y estos en un $4$; queda $(10,5,4,3)$, en partes distintas. El orden de las fusiones no importa, porque una fusión nunca mezcla bases impares distintas.

*Diagrama: **Glaisher paso a paso.** De $(5,5,5,3,1,1,1,1)$ a $(10,5,4,3)$ fundiendo pares de partes iguales: cada fusión duplica una parte y conserva su base impar. A la derecha, la cuenta en binario de cada multiplicidad: $3=2+1$ para el $5$ y $4=4$ para el $1$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-diagrama-4))

*Diagrama: **Las cuatro parejas de $n=6$.** Cada partición de $6$ en partes impares junto a su imagen por Glaisher: $(5,1)\mapsto(5,1)$, $(3,3)\mapsto(6)$, $(3,1,1,1)\mapsto(3,2,1)$ y $(1^6)\mapsto(4,2)$, con la escritura binaria de cada multiplicidad.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-diagrama-5))

> **Laboratorio interactivo: La biyección de Glaisher: elige una partición en partes impares y mira cómo se funden las partes iguales hasta quedar distintas**
>
> Elige $n$ y una partición en partes impares (o una en partes distintas). Cada clic en «Fundir un par» junta dos partes iguales en una del doble; «Partir» hace el camino inverso desde una partición en partes distintas. La tabla muestra cada base impar con su multiplicidad en binario.
>
> Cada parte es k·2^e con k impar: el color es la base k. Fundir nunca mezcla colores, por eso el resultado no depende del orden.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-lab-2

### Práctica (en la terminal): Impares contra distintas hasta n = 40

Vas a generar todas las particiones de $n$ con SymPy, contar las de partes impares y las de partes distintas y medir cuánto tarda. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una carpeta `combinatoria-algebraica` con un entorno virtual. Si aún no la tienes, créala con estas líneas; la última instala SymPy, NetworkX y NumPy:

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

Si ya la tienes, solo entra y activa el entorno.

1. Guarda este programa como `impares_distintas.py`. La función `partitions` de SymPy entrega cada partición como un diccionario `{parte: multiplicidad}`.

```
"""Euler: particiones en partes impares contra particiones en partes distintas.

Uso: python impares_distintas.py
"""
from time import perf_counter

from sympy.utilities.iterables import partitions

print(" n   impares  distintas   p(n)   segundos")
for n in range(5, 41, 5):
    t0 = perf_counter()
    impares = distintas = total = 0
    for p in partitions(n):  # p es un diccionario {parte: multiplicidad}
        total += 1
        if all(parte % 2 == 1 for parte in p):
            impares += 1
        if all(m == 1 for m in p.values()):
            distintas += 1
    dt = perf_counter() - t0
    print(f"{n:2d} {impares:9d} {distintas:10d} {total:6d}   {dt:.3f}")
```

2. Córrelo:

```
# Windows
python impares_distintas.py

# macOS y Linux
python3 impares_distintas.py
```

En esta máquina, la salida fue (los segundos cambian de una computadora a otra):

```
 n   impares  distintas   p(n)   segundos
 5         3          3      7   0.000
10        10         10     42   0.000
15        27         27    176   0.000
20        64         64    627   0.001
25       142        142   1958   0.003
30       296        296   5604   0.010
35       585        585  14883   0.027
40      1113       1113  37338   0.075
```

**Qué observar:** las columnas de impares y distintas coinciden en todas las filas, como dice [Teorema 4.7](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-euler-impares). El tiempo crece al ritmo de la columna $p(n)$, que se multiplica por casi $2{,}5$ cada cinco pasos: generar todas las particiones es caro, y por eso la siguiente sección calcula $p(n)$ sin generarlas.

## El teorema del número pentagonal de Euler, con la involución de Franklin

Si en lugar de $\prod(1+x^k)$ se expande $\prod(1-x^k)$, cada partición en partes distintas aporta $(-1)^{\ell(\lambda)}$, y casi todo se cancela. Euler demostró hacia 1750 que solo sobreviven los exponentes **pentagonales** (*pentagonal numbers*) $\frac{j(3j-1)}{2}$, con $j\in\mathbb Z$: $0,1,2,5,7,12,15,22,26,\dots$

**Teorema 4.8** (teorema del número pentagonal). En $K[[x]]$,

$$
\prod_{k\ge1}(1-x^k)=\sum_{j\in\mathbb Z}(-1)^jx^{j(3j-1)/2}=1-x-x^2+x^5+x^7-x^{12}-x^{15}+\cdots\tag{4.2}
$$

El coeficiente de $x^n$ a la izquierda es $D_{\text{par}}(n)-D_{\text{impar}}(n)$, la diferencia entre las particiones de $n$ en partes distintas con un número par y con un número impar de partes. La demostración de Franklin (1881) es una involución que empareja casi todas esas particiones con otra de paridad opuesta. Sea $\lambda$ en partes distintas con $\ell$ partes. Su **base** es la última fila, de $s(\lambda)=\lambda_\ell$ cajas. Su **pendiente** es la diagonal de cajas finales de las filas $1,2,\dots,\sigma$ mientras las partes bajan de a uno: $\sigma(\lambda)$ es el mayor $j$ con $\lambda_j=\lambda_1-j+1$.

- **Operación A** (bajar la base a la pendiente): se borra la última fila y se agrega una caja al final de cada una de las primeras $s$ filas.
- **Operación B** (subir la pendiente a la base): se quita la última caja de cada una de las primeras $\sigma$ filas y con esas $\sigma$ cajas se forma una nueva última fila.

*Diagrama: **La involución de Franklin.** A la izquierda, $(7,6,4)$: la base tiene $s=4$ cajas y la pendiente $\sigma=2$; como $s>\sigma$, la pendiente baja y forma la nueva base, y queda $(6,5,4,2)$. A la derecha, el camino inverso: en $(6,5,4,2)$, $s=2\le\sigma=3$, y la base sube a la pendiente. Una partición tiene $3$ partes y la otra $4$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-diagrama-6))

**Lema 4.9** (la involución de Franklin). Sea $\lambda$ una partición de $n$ en partes distintas. Se aplica A si $s\le\sigma$ y B si $s>\sigma$, salvo en dos casos en que la pendiente toca la base ($\sigma=\ell$): si $s=\sigma=\ell$, es decir $\lambda=(2\ell-1,\dots,\ell)$, o si $s=\sigma+1$ con $\sigma=\ell$, es decir $\lambda=(2\ell,\dots,\ell+1)$. Fuera de esos dos casos, el resultado es una partición de $n$ en partes distintas, con una parte más o una menos, y aplicar la regla otra vez devuelve $\lambda$.

La idea: A y B son operaciones inversas, y la condición $s\le\sigma$ o $s>\sigma$ decide cuál se puede hacer sin romper el orden estricto de las partes.

**Demostración · [Lema 4.9](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-franklin).** Caso A con $s\le\sigma$, sin excepción. Si $\sigma<\ell$, la última fila no está en la pendiente; al borrarla y sumar $1$ a las primeras $s\le\sigma$ filas, esas filas siguen estrictamente decrecientes (eran consecutivas y todas suben uno) y la fila $s$ sigue mayor que la $s+1$. Si $\sigma=\ell$, borrar la última fila acorta la pendiente a $\ell-1$, y la regla exige $s\le\ell-1$, que es justo lo que excluye la excepción $s=\sigma=\ell$. En el resultado $\mu$, la nueva base es la antigua fila $\ell-1$, de más de $s$ cajas, y la nueva pendiente tiene exactamente $s$ cajas: si $s<\sigma$, las filas $s$ y $s+1$ de $\mu$ difieren en $2$; si $s=\sigma$, la pendiente ya terminaba en la fila $\sigma$. Así $s(\mu)>\sigma(\mu)=s$ y a $\mu$ le toca B, que quita esas $s$ cajas y rehace la fila de $s$: vuelve $\lambda$. ($\mu$ no es una excepción: las excepciones son justo los casos en que la operación rompe el orden estricto, y aquí B produce $\lambda$, que no lo rompe.)

Caso B con $s>\sigma$, sin excepción. Quitar una caja de las primeras $\sigma$ filas las deja estrictamente decrecientes, y la nueva última fila de $\sigma$ cajas es menor que la anterior base, que tenía $s>\sigma$ cajas (o $s-1>\sigma$ si la base estaba en la pendiente, que es donde entra la excepción $s=\sigma+1$, $\sigma=\ell$). En el resultado $\mu$, $s(\mu)=\sigma$ y la pendiente tiene al menos $\sigma$ cajas, así que a $\mu$ le toca A, que devuelve las cajas: vuelve $\lambda$.

∎

**Demostración · [Teorema 4.8](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-pentagonal).** La involución de [Lema 4.9](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-franklin) cambia la paridad del número de partes, así que las particiones que no son excepcionales se cancelan de a pares en $D_{\text{par}}(n)-D_{\text{impar}}(n)$. Quedan las excepciones: $(2\ell-1,\dots,\ell)$, de tamaño $\frac{\ell(3\ell-1)}{2}$, y $(2\ell,\dots,\ell+1)$, de tamaño $\frac{\ell(3\ell+1)}{2}$, ambas con $\ell$ partes y signo $(-1)^\ell$, más la partición vacía para $n=0$. Con $j=\ell$ y $j=-\ell$ esos tamaños son $\frac{j(3j-1)}{2}$, y el coeficiente de $x^n$ es $(-1)^j$ si $n=\frac{j(3j-1)}{2}$ y $0$ si no.

∎

*Diagrama: **Las excepciones son pentágonos.** Las particiones que Franklin no puede mover: $(1)$, $(2)$, $(3,2)$, $(4,3)$, $(5,4,3)$ y $(6,5,4)$, de tamaños $1,2,5,7,12,15$. La base y la pendiente se tocan en la última caja. Dibujadas como puntos, son los números pentagonales.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-diagrama-7))

> **Laboratorio interactivo: La involución de Franklin: mueve la última fila a la diagonal (o al revés) y mira cómo se cancelan las particiones de signos opuestos**
>
> Elige $n$ y recorre sus particiones en partes distintas. El laboratorio marca la base y la pendiente, dice qué operación toca y dibuja el resultado. Abajo, todas las parejas que forma la involución y la cuenta $D_{\text{par}}(n)-D_{\text{impar}}(n)$, que da $\pm1$ en los números pentagonales y $0$ en los demás.
>
> En naranja, las excepciones: solo existen cuando n es pentagonal (1, 2, 5, 7, 12, 15, 22, 26, …).
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-lab-3

## La recurrencia de Euler para p(n)

Multiplicar [(4.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#eq:c04-producto) por [(4.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#eq:c04-pentagonal) da $1$: las dos series son inversas. Leer esa igualdad coeficiente a coeficiente es un algoritmo.

**Corolario 4.10** (la recurrencia de Euler). Para $n\ge1$, con $p(m)=0$ si $m<0$,

$$
p(n)=\sum_{j\ge1}(-1)^{j+1}\Bigl[p\bigl(n-\tfrac{j(3j-1)}{2}\bigr)+p\bigl(n-\tfrac{j(3j+1)}{2}\bigr)\Bigr],
$$

es decir, $p(n)=p(n-1)+p(n-2)-p(n-5)-p(n-7)+p(n-12)+p(n-15)-\cdots$

**Demostración · [Corolario 4.10](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-recurrencia).** Por [Teorema 4.2](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-euler-producto) y [Teorema 4.8](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-pentagonal), $\bigl(\sum_mp(m)x^m\bigr)\bigl(\sum_j(-1)^jx^{j(3j-1)/2}\bigr)=\prod_k\frac{1}{1-x^k}\prod_k(1-x^k)=1$. Para $n\ge1$ el coeficiente de $x^n$ del producto es $0$: $\sum_j(-1)^jp\bigl(n-\frac{j(3j-1)}{2}\bigr)=0$. El término $j=0$ es $p(n)$; se despeja y se juntan los términos $j$ y $-j$, cuyos exponentes son $\frac{j(3j-1)}{2}$ y $\frac{j(3j+1)}{2}$.

∎

Ejemplo: $p(12)=p(11)+p(10)-p(7)-p(5)=56+42-15-7=77$. Como los números pentagonales crecen como $\frac32j^2$, la suma tiene unos $2\sqrt{2n/3}$ términos, y calcular $p(1),\dots,p(n)$ cuesta del orden de $n^{3/2}$ sumas. Con esta recurrencia MacMahon calculó a mano en 1918 la tabla hasta $p(200)=3\,972\,999\,029\,388$ que usaron Hardy y Ramanujan para probar su fórmula asintótica. Es una recurrencia lineal con coeficientes constantes pero de orden que crece con $n$: no contradice que $p(n)$ no sea P-recursiva.

*Diagrama: **La recurrencia en acción para $p(12)$.** Las barras de $p(0),\dots,p(11)$, con las que usa la recurrencia marcadas: suman $p(11)$ y $p(10)$, restan $p(7)$ y $p(5)$. La cuenta $56+42-15-7=77$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-diagrama-8))

> **Laboratorio interactivo: Todas las particiones de n: elige n hasta 20 y recórrelas ordenadas, con p(n) calculado por la recurrencia pentagonal**
>
> Mueve $n$. El laboratorio genera todas las particiones de $n$ en orden lexicográfico inverso, dibuja sus diagramas (o las lista, si son muchas), las agrupa por longitud y calcula $p(n)$ con la recurrencia, término a término y con sus signos.
>
> Orden lexicográfico inverso: primero la de parte mayor más grande; a igual primera parte, decide la segunda, y así. Toca un diagrama para ver sus datos.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-lab-4

## El producto triple de Jacobi, con demostración combinatoria

El teorema pentagonal es un caso de una identidad de dos variables que Jacobi publicó en 1829. Trabajamos en el anillo $K[z,z^{-1}][[q]]$ de series en $q$ cuyos coeficientes son polinomios de Laurent en $z$.

**Teorema 4.11** (producto triple de Jacobi)

$$
\prod_{n\ge1}\bigl(1-q^{2n}\bigr)\bigl(1+zq^{2n-1}\bigr)\bigl(1+z^{-1}q^{2n-1}\bigr)=\sum_{m\in\mathbb Z}z^mq^{m^2}.\tag{4.3}
$$

Basta probar la forma equivalente

$$
\prod_{n\ge1}\bigl(1+zq^{2n-1}\bigr)\bigl(1+z^{-1}q^{2n-1}\bigr)=\sum_{m\in\mathbb Z}z^mq^{m^2}\cdot\prod_{n\ge1}\frac{1}{1-q^{2n}},
$$

y leerla como un conteo. A la izquierda, un término es un par $(A,B)$ de conjuntos finitos de impares positivos, con peso $z^{|A|-|B|}q^{\sum A+\sum B}$. A la derecha, un par $(m,\lambda)$ con $m\in\mathbb Z$ y $\lambda$ una partición, con peso $z^mq^{m^2+2|\lambda|}$. La idea es un **diagrama de Maya** (*Maya diagram*): una fila infinita de posiciones impares $\dots,-3,-1,1,3,\dots$ con cuentas que llenan casi todas las negativas y unas pocas positivas, como los electrones del mar de Dirac.

**Demostración · [Teorema 4.11](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-jacobi).** Dado $(A,B)$, sea $S$ el conjunto de impares formado por $A$ y por los negativos $-b$ con $b$ impar positivo que **no** está en $B$. $S$ contiene todos los impares menores que algún $-(2K+1)$, y llamamos **carga** a $m=|A|-|B|$. Se ordena $S$ de mayor a menor, $s_1>s_2>\cdots$, y se define

$$
\lambda_i=\frac{s_i-(2m-2i+1)}{2}.
$$

Es un entero porque $s_i$ y $2m-2i+1$ son impares, y $\lambda_i-\lambda_{i+1}=\frac{s_i-s_{i+1}-2}{2}\ge0$ porque dos impares distintos difieren en al menos $2$. Tomemos $K$ tan grande que $B\subset\{1,3,\dots,2K-1\}$. Por encima de $-(2K+1)$, $S$ tiene $|A|+(K-|B|)=K+m$ elementos, así que $s_{K+m+1}=-(2K+1)=2m-2(K+m+1)+1$ y desde ahí los $s_i$ son impares consecutivos: $\lambda_i=0$ para $i>K+m$, y como la sucesión decrece, todos los $\lambda_i\ge0$. Entonces $\lambda$ es una partición. Su tamaño: $\sum_{i\le K+m}s_i=\sum A-\bigl(K^2-\sum B\bigr)$, porque los negativos de $-1$ a $-(2K-1)$ suman $-K^2$, y $\sum_{i\le K+m}(2m-2i+1)=m^2-K^2$. Restando y dividiendo por $2$, $|\lambda|=\frac{\sum A+\sum B-m^2}{2}$, es decir, $q^{\sum A+\sum B}=q^{m^2+2|\lambda|}$.

La construcción se invierte: dados $m$ y $\lambda$, los $s_i=2\lambda_i+2m-2i+1$ son impares estrictamente decrecientes que coinciden con $2m-2i+1$ para $i$ grande; $A$ son los $s_i$ positivos y $B$ los impares positivos $b$ con $-b$ fuera de la lista. Así $(A,B)\mapsto(m,\lambda)$ es una biyección que respeta los pesos, las dos series son iguales y, multiplicando por $\prod(1-q^{2n})$, sale [(4.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#eq:c04-jacobi).

∎

*Diagrama: **El diagrama de Maya de un par $(A,B)$.** Con $A=\{1,5\}$ y $B=\{3\}$, la carga es $m=1$. Las cuentas negras son el conjunto $S$; la fila de abajo es el estado de menor energía de carga $1$ (todas las posiciones menores que $2$). La cuenta $i$ quedó $2\lambda_i$ lugares a la derecha de su posición base, y eso da $\lambda=(2,1,1)$: $\sum A+\sum B=9=1^2+2\cdot4$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-diagrama-9))

**Corolario 4.12** (Euler como caso de Jacobi). El teorema del número pentagonal sale de [(4.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#eq:c04-jacobi) con $q=x^{3/2}$ y $z=-x^{1/2}$.

**Demostración · [Corolario 4.12](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-pentagonal-jacobi).** Los factores quedan $(1-x^{3n})(1-x^{3n-1})(1-x^{3n-2})$, que juntos recorren todos los $1-x^k$; y el término $m$ es $(-1)^mx^{m/2}x^{3m^2/2}=(-1)^mx^{m(3m+1)/2}$. Cambiar $m$ por $-m$ da [(4.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#eq:c04-pentagonal). Las potencias fraccionarias son solo una sustitución: todos los exponentes que quedan son enteros.

∎

Con $z=1$ sale la serie theta de Jacobi, $\sum_mq^{m^2}=\prod(1-q^{2n})(1+q^{2n-1})^2$, que cuenta las representaciones de un número como suma de cuadrados cuando se eleva a potencias; con otras sustituciones salen identidades de Gauss (ejercicios).

## Las congruencias de Ramanujan y el rango de Dyson

Mirando la tabla de $p(n)$ de MacMahon, Ramanujan notó en 1919 que $p(4)=5$, $p(9)=30$, $p(14)=135$, $p(19)=490$ y $p(24)=1575$ son todos múltiplos de $5$.

**Teorema 4.13** (congruencias de Ramanujan). Para todo $k\ge0$:

$$
p(5k+4)\equiv0\pmod5,\qquad p(7k+5)\equiv0\pmod7,\qquad p(11k+6)\equiv0\pmod{11}.
$$

Ramanujan dio demostraciones con funciones modulares y series como las de este capítulo; aquí lo enunciamos y lo comprobamos con los números. Ejemplos: $p(5)=7$, $p(12)=77=7\cdot11$, $p(19)=490=7\cdot70$; $p(6)=11$, $p(17)=297=11\cdot27$, $p(28)=3718=11\cdot338$. Las demostraciones explican que $5\mid p(5k+4)$, pero no dicen cómo repartir las particiones de $5k+4$ en cinco montones iguales. Freeman Dyson, todavía estudiante, propuso en 1944 una estadística para hacerlo.

**Definición 4.14** (rango de Dyson). El **rango** (*rank*) de una partición $\lambda$ es $\operatorname{rango}(\lambda)=\lambda_1-\ell(\lambda)$, la parte mayor menos el número de partes.

Ejemplo: las cinco particiones de $4$ tienen rangos $3,1,0,-1,-3$, es decir, $3,1,0,4,2$ módulo $5$: una en cada clase. Como $\lambda'_1=\ell(\lambda)$ y $\ell(\lambda')=\lambda_1$, la conjugación cambia el signo del rango; en el diagrama, el rango es el ancho menos la altura.

**Teorema 4.15** (Atkin y Swinnerton-Dyer). Las particiones de $5k+4$ se reparten en cinco clases del mismo tamaño según su rango módulo $5$, y las de $7k+5$ en siete clases iguales según su rango módulo $7$.

Dyson lo conjeturó y Atkin y Swinnerton-Dyer lo demostraron en 1954. Con $n=9$ hay $6$ particiones en cada clase; con $n=24$, $315$. Para el módulo $11$ el rango no sirve: con $n=6$ las clases tienen tamaños distintos. Dyson pidió entonces una estadística hipotética, la **manivela** (*crank*), que Andrews y Garvan encontraron en 1988 y que reparte las tres congruencias a la vez. La forma de crecer de $p(n)$, $p(n)\sim\frac{1}{4n\sqrt3}e^{\pi\sqrt{2n/3}}$ (Hardy y Ramanujan, 1918), es un tema de análisis y está en [Teoría de números analítica](https://aaramirez.github.io/mate-teoria-de-numeros-analitica/temario.html).

*Diagrama: **Ramanujan módulo 5 y el rango.** Arriba, $p(0),\dots,p(34)$ en cinco columnas según $n$ módulo $5$; la columna $n\equiv4$ es toda múltiplo de $5$. Abajo, las cinco particiones de $4$ con su rango, una en cada clase módulo $5$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-diagrama-10))

> **Laboratorio interactivo: Ramanujan módulo 5: pon p(n) en columnas según n módulo 5 y mira la columna de múltiplos en n ≡ 4**
>
> Elige el módulo ($5$, $7$ u $11$) y hasta qué $n$ mirar. La tabla pone $p(n)$ en tantas columnas como el módulo, con su resto, y marca en verde los múltiplos; la columna de Ramanujan sale toda verde. Abajo, elige un $n$ de esa columna y mira las particiones repartidas por su rango.
>
> Cada celda muestra p(n) y, abajo, su resto módulo m. El rango de Dyson es la parte mayor menos el número de partes.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#04-lab-5

### Práctica (en la terminal): Las congruencias y el rango, con números

Vas a calcular $p(n)$ hasta $1000$ con la recurrencia de Euler, comprobar las tres congruencias y contar las particiones por su rango módulo $5$. Usa la carpeta `combinatoria-algebraica` y su entorno.

1. Guarda este programa como `ramanujan.py`:

```
"""p(n) con la recurrencia pentagonal de Euler, las congruencias de Ramanujan y el rango de Dyson.

Uso: python ramanujan.py
"""
from collections import Counter

from sympy.utilities.iterables import partitions

N = 1000
p = [1] + [0] * N
for n in range(1, N + 1):
    j, s = 1, 0
    while j * (3 * j - 1) // 2 <= n:
        signo = 1 if j % 2 else -1
        s += signo * p[n - j * (3 * j - 1) // 2]
        if j * (3 * j + 1) // 2 <= n:
            s += signo * p[n - j * (3 * j + 1) // 2]
        j += 1
    p[n] = s

print("p(100) =", p[100])
print("p(1000) =", p[1000])
for m, r in [(5, 4), (7, 5), (11, 6)]:
    ok = all(p[n] % m == 0 for n in range(r, N + 1, m))
    print(f"p({m}k + {r}) divisible entre {m} para todo {m}k + {r} <= {N}: {ok}")

# El rango de Dyson: parte mayor menos número de partes, módulo 5
for n in (4, 9, 14, 19, 24):
    rangos = Counter()
    for q in partitions(n):
        mayor, partes = max(q), sum(q.values())
        rangos[(mayor - partes) % 5] += 1
    print(f"n = {n}: p(n) = {p[n]}, rangos mod 5 ->", [rangos[i] for i in range(5)])
```

2. Córrelo:

```
# Windows
python ramanujan.py

# macOS y Linux
python3 ramanujan.py
```

En esta máquina, la salida fue:

```
p(100) = 190569292
p(1000) = 24061467864032622473692149727991
p(5k + 4) divisible entre 5 para todo 5k + 4 <= 1000: True
p(7k + 5) divisible entre 7 para todo 7k + 5 <= 1000: True
p(11k + 6) divisible entre 11 para todo 11k + 6 <= 1000: True
n = 4: p(n) = 5, rangos mod 5 -> [1, 1, 1, 1, 1]
n = 9: p(n) = 30, rangos mod 5 -> [6, 6, 6, 6, 6]
n = 14: p(n) = 135, rangos mod 5 -> [27, 27, 27, 27, 27]
n = 19: p(n) = 490, rangos mod 5 -> [98, 98, 98, 98, 98]
n = 24: p(n) = 1575, rangos mod 5 -> [315, 315, 315, 315, 315]
```

**Qué observar:** la recurrencia calcula $p(1000)$, un número de $32$ cifras, en un instante, sin generar ninguna partición. Las congruencias se cumplen en los $200$, $143$ y $91$ casos revisados, y en cada $n\equiv4\pmod5$ las cinco clases de rango tienen exactamente $p(n)/5$ particiones. Cambia el `5` del rango por `7` y prueba con $n=5,12,19,26$.

> **En la práctica.** **Particiones en el software y en la física.** SymPy genera particiones con `partitions` y calcula $p(n)$ con `sympy.functions.combinatorial.numbers.partition`, que usa la fórmula de Hardy-Ramanujan-Rademacher; SageMath tiene `Partitions(n)` con diagramas, conjugadas y rangos; y la biblioteca **FLINT** (*Fast Library for Number Theory*) implementa esa fórmula de modo que Fredrik Johansson (2012) calculó $p(n)$ para $n=10^{19}$ y encontró una enorme cantidad de congruencias nuevas. La sucesión es la A000041 de la **OEIS** (*On-Line Encyclopedia of Integer Sequences*). En física, $p(n)$ cuenta los estados de energía $n$ de un oscilador cuántico con infinitos modos (el gas de bosones en una dimensión y la cuerda bosónica), y la fórmula asintótica da su entropía. Y los diagramas de Young son los índices de las representaciones irreducibles del grupo simétrico, que en el [capítulo 9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html) se cuentan con tablas, y de las funciones de Schur del [capítulo 8](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html).

## Ejercicios

**Ejercicio 4.1** ★☆☆. Escribe las $11$ particiones de $6$, calcula la conjugada de cada una y encuentra las autoconjugadas. Comprueba [Proposición 4.6](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-autoconjugadas).

**Pista.** Ordénalas de mayor a menor parte. La conjugada se lee por columnas.

**Solución.** $(6)\leftrightarrow(1^6)$, $(5,1)\leftrightarrow(2,1^4)$, $(4,2)\leftrightarrow(2,2,1,1)$, $(4,1,1)\leftrightarrow(3,1,1,1)$, $(3,3)\leftrightarrow(2,2,2)$ y $(3,2,1)$, que es la única autoconjugada. Las particiones de $6$ en partes impares distintas son solo $(5,1)$, y los ganchos diagonales de $(3,2,1)$ miden $5$ y $1$.

**Ejercicio 4.2** ★☆☆. Aplica la biyección de Glaisher a $(7,3,3,3,1,1)$ y la inversa a $(12,6,5)$.

**Pista.** El $3$ aparece $3=2+1$ veces; $12=3\cdot2^2$ y $6=3\cdot2$.

**Solución.** $(7,3,3,3,1,1)\mapsto(7,6,3,2)$: el $7$ queda, los tres $3$ dan $6$ y $3$, los dos $1$ dan $2$; ambas suman $18$. La inversa de $(12,6,5)$ parte $12$ en cuatro $3$ y $6$ en dos $3$: $(5,3,3,3,3,3,3)$, que suma $23$.

**Ejercicio 4.3** ★★☆. Con la recurrencia de [Corolario 4.10](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-recurrencia) y los valores $p(0),\dots,p(10)$, calcula $p(11),\dots,p(15)$.

**Pista.** Para $n\le15$ intervienen los pentagonales $1,2,5,7,12,15$.

**Solución.** $p(11)=42+30-11-5=56$; $p(12)=56+42-15-7=77$, como en el texto; $p(13)=77+56-22-11+1=101$; $p(14)=101+77-30-15+2=135$; $p(15)=135+101-42-22+3+1=176$.

**Ejercicio 4.4** ★★☆. Generaliza a Glaisher: demuestra con funciones generatrices que, para $d\ge2$, hay tantas particiones de $n$ en las que ninguna parte se repite $d$ o más veces como particiones de $n$ sin partes divisibles entre $d$. ¿Qué da $d=2$?

**Pista.** Una parte $k$ usada a lo sumo $d-1$ veces aporta $1+x^k+\cdots+x^{(d-1)k}=\frac{1-x^{dk}}{1-x^k}$.

**Solución.** $\prod_k\frac{1-x^{dk}}{1-x^k}$: el numerador cancela en el denominador los factores con $k$ múltiplo de $d$, y queda $\prod_{d\nmid k}\frac{1}{1-x^k}$, que cuenta las particiones sin partes divisibles entre $d$. Con $d=2$ es [Teorema 4.7](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-euler-impares).

**Ejercicio 4.5** ★★☆. Cuenta las particiones de $10$ con a lo sumo $3$ partes y comprueba el resultado con el coeficiente de $x^{10}$ en $\frac{1}{(1-x)(1-x^2)(1-x^3)}$.

**Pista.** Por [Proposición 4.5](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-conjugacion), también son las particiones de $10$ con partes $1$, $2$ y $3$.

**Solución.** Son $14$: $(10)$, $(9,1)$, $(8,2)$, $(7,3)$, $(6,4)$, $(5,5)$, $(8,1,1)$, $(7,2,1)$, $(6,3,1)$, $(5,4,1)$, $(6,2,2)$, $(5,3,2)$, $(4,4,2)$ y $(4,3,3)$. Las soluciones de $a+2b+3c=10$ con $c=0,1,2,3$ son $6+4+3+1=14$.

**Ejercicio 4.6** ★★☆. Usa el cuadrado de Durfee para demostrar que $\displaystyle\sum_{n\ge0}p(n)x^n=\sum_{d\ge0}\frac{x^{d^2}}{(1-x)^2(1-x^2)^2\cdots(1-x^d)^2}$.

**Pista.** Quita el cuadrado de lado $d$: a su derecha queda una partición con a lo sumo $d$ partes y debajo, una con partes $\le d$.

**Solución.** Si $d=d(\lambda)$, el diagrama es el cuadrado de $d^2$ cajas, la partición $(\lambda_1-d,\dots,\lambda_d-d)$ a la derecha, con a lo sumo $d$ partes, y la partición $(\lambda_{d+1},\lambda_{d+2},\dots)$ debajo, con partes $\le d$ porque $\lambda_{d+1}\le d$. Al revés, cualquier par así, pegado al cuadrado, da una partición con cuadrado de Durfee de lado exactamente $d$. Por [Proposición 4.5](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-conjugacion) cada una de las dos piezas tiene función generatriz $\prod_{k\le d}(1-x^k)^{-1}$; se suma sobre $d$.

**Ejercicio 4.7** ★★★. Pon $z=-1$ en [(4.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#eq:c04-jacobi) y deduce la identidad de Gauss $\displaystyle\sum_{m\in\mathbb Z}(-1)^mq^{m^2}=\prod_{n\ge1}\frac{1-q^n}{1+q^n}$.

**Pista.** $\prod(1-q^{2n})(1-q^{2n-1})=\prod(1-q^n)$, y por Euler $\prod(1-q^{2n-1})=\prod(1+q^n)^{-1}$.

**Solución.** Con $z=-1$ el lado izquierdo es $\prod(1-q^{2n})(1-q^{2n-1})^2=\prod(1-q^n)\cdot\prod(1-q^{2n-1})$. La identidad de [Teorema 4.7](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#c04-euler-impares) en forma de series, $\prod(1+q^n)=\prod(1-q^{2n-1})^{-1}$, da $\prod(1-q^{2n-1})=\prod(1+q^n)^{-1}$, y queda $\prod\frac{1-q^n}{1+q^n}$.

**Ejercicio 4.8** ★★★. Pon $z=q$ en [(4.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html#eq:c04-jacobi) y, con $x=q^2$, deduce la otra identidad de Gauss: $\displaystyle\sum_{m\ge0}x^{m(m+1)/2}=\prod_{n\ge1}\frac{1-x^{2n}}{1-x^{2n-1}}$.

**Pista.** Con $z=q$, el factor $1+z^{-1}q^{2n-1}$ es $1+q^{2n-2}$, que vale $2$ para $n=1$. Del otro lado, $m^2+m$ toma cada valor dos veces ($m$ y $-1-m$).

**Solución.** El lado derecho es $\sum_mq^{m^2+m}=2\sum_{m\ge0}x^{m(m+1)/2}$. El izquierdo es $\prod(1-q^{2n})(1+q^{2n})(1+q^{2n-2})=2\prod_{n\ge1}(1-x^n)(1+x^n)^2=2\prod(1-x^{2n})(1+x^n)$. Dividiendo por $2$ y usando $\prod(1+x^n)=\prod(1-x^{2n-1})^{-1}$ queda $\sum_{m\ge0}x^{m(m+1)/2}=\prod\frac{1-x^{2n}}{1-x^{2n-1}}$.

## Con la IA

### Prompt para la IA: Una biyección para dibujar

```
Dame una identidad de particiones parecida a la de Euler (por ejemplo, una de Glaisher con $d=3$, o una sobre partes que difieren en al menos $2$) sin la demostración. Pídeme que encuentre una biyección dibujando diagramas de Young y revisa mi propuesta con un ejemplo de $n$ entre $8$ y $12$: dime si mi función es inyectiva y sobreyectiva y, si falla, muéstrame la partición donde se rompe.
```

### Prompt para la IA: Franklin a mano

```
Elige una partición de $n$ entre $15$ y $25$ en partes distintas y pídeme aplicarle la involución de Franklin. No me digas el resultado: pregúntame primero cuánto miden la base y la pendiente, qué operación toca y por qué, y corrígeme en cada paso.
```

## La idea clave

Una identidad entre funciones generatrices es, casi siempre, una biyección esperando ser dibujada.

## Pruébate

### Pruébate

- **¿Qué es una partición de $n$ y en qué se distingue de una composición?**
  Respuesta: Una suma de enteros positivos en orden decreciente; en una composición el orden importa.
- **¿Cuál es la función generatriz de $p(n)$?**
  Respuesta: $\prod_{k\ge1}(1-x^k)^{-1}$, porque el factor $k$ elige cuántas veces aparece la parte $k$.
- **¿Qué hace la conjugación en el diagrama de Young?**
  Respuesta: Lo refleja por la diagonal; intercambia la longitud con la parte mayor.
- **¿Qué hace la biyección de Glaisher?**
  Respuesta: Escribe la multiplicidad de cada parte impar en binario y funde las copias en partes $k2^e$ distintas.
- **¿Qué exponentes sobreviven en $\prod(1-x^k)$ y por qué?**
  Respuesta: Los pentagonales $j(3j-1)/2$: la involución de Franklin cancela el resto de a pares.
- **¿Cuánto vale $p(12)$ por la recurrencia de Euler?**
  Respuesta: $p(11)+p(10)-p(7)-p(5)=56+42-15-7=77$.
- **¿Qué es el rango de Dyson y qué explica?**
  Respuesta: La parte mayor menos el número de partes; reparte las particiones de $5k+4$ y $7k+5$ en clases iguales.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dicen las identidades de Rogers-Ramanujan y por qué sus demostraciones biyectivas fueron tan difíciles de encontrar?
   Pista: busca «Rogers–Ramanujan identities bijective proof Garsia Milne».
2. ¿Qué es la fórmula de Hardy-Ramanujan-Rademacher y cómo una serie convergente da el valor exacto de $p(n)$?
   Pista: busca «Rademacher formula partition function exact».
3. ¿Qué es la manivela (*crank*) de Andrews y Garvan y cómo explica la congruencia módulo $11$?
   Pista: busca «Andrews Garvan crank partitions».
4. ¿Qué probaron Ono y sus colaboradores sobre la existencia de infinitas congruencias de Ramanujan para todo primo mayor que $3$?
   Pista: busca «Ono distribution of the partition function modulo m».
5. ¿Qué son las particiones planas y por qué MacMahon encontró para ellas el producto $\prod_k(1-x^k)^{-k}$?
   Pista: busca «plane partitions MacMahon generating function».

## Para saber más

### Para saber más

- [Partition (number theory)](https://en.wikipedia.org/wiki/Partition_(number_theory)) · diagramas de Young y de Ferrers, conjugación, funciones generatrices y congruencias, en inglés
- [Pentagonal number theorem](https://en.wikipedia.org/wiki/Pentagonal_number_theorem) · el teorema de Euler, la demostración de Franklin y la recurrencia para p(n), en inglés
- [Jacobi triple product](https://en.wikipedia.org/wiki/Jacobi_triple_product) · enunciado, demostraciones y consecuencias, en inglés
- [A000041: el número de particiones](https://oeis.org/A000041) · p(n), fórmulas y referencias en la OEIS, en inglés
- [Particiones en SageMath](https://doc.sagemath.org/html/en/reference/combinat/sage/combinat/partition.html) · la clase Partition, con diagramas, conjugadas, ganchos y rangos, en inglés
