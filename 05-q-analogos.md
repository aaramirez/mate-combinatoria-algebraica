---
titulo: "q-análogos: coeficientes gaussianos y conteos con peso"
curso: "Combinatoria algebraica"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# q-análogos: coeficientes gaussianos y conteos con peso

*El número de caminos en una cuadrícula, el de diagramas de Young dentro de una caja y el de subespacios de un espacio vectorial sobre un cuerpo finito son el mismo polinomio en una variable q. Si se pone q = 1 se recupera el coeficiente binomial de siempre. Si se lee coeficiente por coeficiente, aparecen las particiones en una caja contadas por su número de cajas. Y si q es una potencia de un primo, el resultado cuenta subespacios. Este capítulo construye ese polinomio, el coeficiente gaussiano, y lo usa para contar inversiones de permutaciones, probar dos identidades clásicas y mirar de lejos las identidades de Rogers y Ramanujan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Los q-enteros, el q-factorial y los coeficientes gaussianos

El coeficiente binomial $\binom{4}{2}=6$ cuenta los caminos de la esquina inferior izquierda a la superior derecha de una cuadrícula de $2\times2$ con pasos hacia arriba y hacia la derecha. Esos seis caminos no son todos iguales: cada uno deja por encima una región de cajas, un diagrama de Young, que puede tener $0$, $1$, $2$, $3$ o $4$ cajas. Si en lugar de sumar $1$ por cada camino se suma $q^{\text{cajas}}$, el número $6$ se convierte en el polinomio $1+q+2q^2+q^3+q^4$. Ese polinomio guarda más información que el número: sabe cuántos caminos hay de cada tamaño, y en $q=1$ devuelve el $6$.

> **Imagínalo así.** Un conteo con peso es como un inventario que, además de decir cuántas cajas hay en la bodega, dice cuántas pesan uno, dos o tres kilos. Sumar todos los renglones del inventario devuelve el total; leerlo renglón por renglón dice mucho más. La variable $q$ es la etiqueta del peso.

Un **q-análogo** (*q-analog*) de una fórmula o de un número es una expresión con un parámetro $q$ que se reduce a la original cuando $q\to1$, y que suele contar algo con un peso. El primero es el del entero $n$.

**Definición 5.1** (q-entero, q-factorial y coeficiente gaussiano). Para $n\ge0$, el **q-entero** (*q-integer*) es

$$
[n]_q=1+q+q^2+\cdots+q^{n-1}=\frac{1-q^n}{1-q},
$$

con $[0]_q=0$. El **q-factorial** (*q-factorial*) es $[n]_q!=[1]_q[2]_q\cdots[n]_q$, con $[0]_q!=1$. Para $0\le k\le n$, el **coeficiente gaussiano** o **q-binomio** (*Gaussian binomial coefficient*, *q-binomial coefficient*) es

$$
\binom{n}{k}_q=\frac{[n]_q!}{[k]_q!\,[n-k]_q!},
$$

y se define $\binom{n}{k}_q=0$ si $k<0$ o $k>n$.

En $q=1$ cada $[i]_q$ vale $i$, el q-factorial vale $n!$ y el q-binomio vale $\binom nk$. Un ejemplo:

$$
\binom42_q=\frac{[4]_q[3]_q}{[2]_q[1]_q}=\frac{(1+q+q^2+q^3)(1+q+q^2)}{1+q}=(1+q^2)(1+q+q^2),
$$

que al desarrollar da $1+q+2q^2+q^3+q^4$, el polinomio de los caminos. Que el cociente sea un polinomio no es evidente: es un cociente de polinomios. Y que el cociente de los enteros sea entero no basta para garantizarlo. Un contraejemplo: $\frac{4}{2\cdot2}=1$ es entero, pero

$$
\frac{[4]_q}{[2]_q[2]_q}=\frac{1+q^2}{1+q}
$$

no es un polinomio. Y $\frac{6}{2\cdot3}=1$, pero $\frac{[6]_q}{[2]_q[3]_q}=1-q+q^2$ es un polinomio con un coeficiente negativo. El q-binomio, en cambio, siempre es un polinomio con coeficientes enteros no negativos. La recurrencia de Pascal lo demuestra.

*Diagrama: **Un polinomio, tres lecturas.** En el centro, $\binom42_q=1+q+2q^2+q^3+q^4$. A la izquierda, en $q=1$ da $6$, los caminos de la cuadrícula. Abajo, sus coeficientes $1,1,2,1,1$ cuentan los diagramas de Young dentro de una caja de $2\times2$ por su número de cajas. A la derecha, en $q=2$ da $35$, los planos de $\mathbb F_2^4$, y en $q=3$ da $130$, los de $\mathbb F_3^4$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-diagrama-1))

**Proposición 5.2** (Pascal con q). Para $1\le k\le n-1$,

$$
\binom nk_q=\binom{n-1}{k-1}_q+q^k\binom{n-1}{k}_q=q^{n-k}\binom{n-1}{k-1}_q+\binom{n-1}{k}_q.\tag{5.1}
$$

La idea: se saca factor común $\frac{[n-1]_q!}{[k]_q!\,[n-k]_q!}$ y queda comprobar una igualdad entre q-enteros, la versión con $q$ de $n=k+(n-k)$.

**Demostración · [Proposición 5.2](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-qpascal).** Sea $A=\frac{[n-1]_q!}{[k]_q!\,[n-k]_q!}$. Entonces $\binom{n-1}{k-1}_q=A\,[k]_q$ y $\binom{n-1}{k}_q=A\,[n-k]_q$, mientras que $\binom nk_q=A\,[n]_q$. La primera igualdad equivale a $[n]_q=[k]_q+q^k[n-k]_q$, que es cierta: $1+\cdots+q^{n-1}=(1+\cdots+q^{k-1})+q^k(1+\cdots+q^{n-k-1})$. La segunda equivale a $[n]_q=q^{n-k}[k]_q+[n-k]_q$, que se ve partiendo la suma en sus primeros $n-k$ términos y los últimos $k$.

∎

**Corolario 5.3** (el q-binomio es un polinomio). $\binom nk_q$ es un polinomio en $q$ con coeficientes enteros no negativos, de grado $k(n-k)$, con término constante y coeficiente principal iguales a $1$.

**Demostración · [Corolario 5.3](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-polinomio).** Por inducción sobre $n$. Para $n=0$, o si $k=0$ o $k=n$, el q-binomio vale $1$. Si $1\le k\le n-1$, la primera forma de [(5.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#eq:c05-pascal) es suma de dos polinomios con coeficientes enteros no negativos (por hipótesis de inducción) y uno de ellos multiplicado por $q^k$. El término constante viene solo de $\binom{n-1}{k-1}_q$ y vale $1$. Los grados son $(k-1)(n-k)$ y $k+k(n-1-k)=k(n-k)$; el segundo es el mayor y su coeficiente principal es $1$.

∎

Con [(5.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#eq:c05-pascal) se arma el triángulo de Pascal con $q$, fila por fila, como el de siempre. En cada fila los polinomios son **palíndromos**: sus coeficientes se leen igual al derecho y al revés.

*Diagrama: **El triángulo de Pascal con q.** Las filas $n=0$ a $5$; cada entrada se escribe como la lista de sus coeficientes (por ejemplo, $1\,1\,2\,1\,1$ es $1+q+2q^2+q^3+q^4$). Una flecha recta baja de $\binom{n-1}{k-1}_q$ tal cual y la otra baja de $\binom{n-1}{k}_q$ corrida $k$ lugares, que es multiplicar por $q^k$. Abajo, la suma de cada entrada: la fila $1,5,10,10,5,1$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-diagrama-2))

> **Laboratorio interactivo: q tiende a 1: mueve q y mira el coeficiente gaussiano convertirse en el binomial ordinario**
>
> Elige $n$ y $k$ y mueve el deslizador de $q$ entre $0$ y $1{,}6$. La curva es $\binom nk_q$ como función de $q$; la línea horizontal marca $\binom nk$. Se leen el valor de cada q-entero del cociente y del polinomio en el $q$ elegido.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-lab-4

## Las particiones dentro de una caja k × (n − k)

El polinomio de los caminos no fue casualidad. Un camino de $(0,0)$ a $(n-k,k)$ con pasos $\mathsf E$ (este) y $\mathsf N$ (norte) es una palabra de $n$ letras con $k$ letras $\mathsf N$. La región que queda entre el camino y el borde superior izquierdo de la caja es un diagrama de Young: sus filas, leídas de arriba abajo, miden lo que avanzó el camino hacia el este antes de cada paso al norte, de mayor a menor. Esa región cabe en una caja de $k$ filas y $n-k$ columnas.

**Definición 5.4** (particiones en una caja). Una partición $\lambda=(\lambda_1,\dots,\lambda_k)$, con $n-k\ge\lambda_1\ge\cdots\ge\lambda_k\ge0$, **cabe en la caja** $k\times(n-k)$: su diagrama tiene a lo sumo $k$ filas y a lo sumo $n-k$ columnas. Se escribe $\lambda\subseteq k\times(n-k)$, o $\lambda\subseteq(n-k)^k$.

Por ejemplo, en la caja $2\times2$ caben $\varnothing$, $(1)$, $(2)$, $(1,1)$, $(2,1)$ y $(2,2)$: seis particiones de tamaños $0,1,2,2,3,4$. La partición $(3)$ no cabe, porque tiene tres columnas, y $(1,1,1)$ tampoco, porque tiene tres filas. La conjugación $\lambda\mapsto\lambda'$ (el reflejo por la diagonal del [capítulo 4](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html)) lleva la caja $k\times(n-k)$ a la caja $(n-k)\times k$.

**Teorema 5.5** (el q-binomio cuenta particiones en una caja). Para $0\le k\le n$,

$$
\binom nk_q=\sum_{\lambda\subseteq k\times(n-k)}q^{|\lambda|}.\tag{5.2}
$$

Es decir, el coeficiente de $q^m$ en $\binom nk_q$ es el número de particiones de $m$ con a lo sumo $k$ partes, todas menores o iguales que $n-k$.

La idea: el lado derecho cumple la misma recurrencia [(5.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#eq:c05-pascal). Se separan las particiones de la caja según si su última fila (la $k$-ésima) está vacía o no; si no lo está, se le quita la primera columna completa.

**Demostración · [Teorema 5.5](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-particiones-caja).** Sea $G(n,k)=\sum_{\lambda\subseteq k\times(n-k)}q^{|\lambda|}$. Si $k=0$ o $k=n$, la única partición en la caja es la vacía y $G(n,k)=1=\binom nk_q$. Sea $1\le k\le n-1$ y $\lambda\subseteq k\times(n-k)$.

Si $\lambda_k=0$, $\lambda$ tiene a lo sumo $k-1$ partes, todas $\le n-k$: cabe en la caja $(k-1)\times(n-k)=(k-1)\times((n-1)-(k-1))$, y toda partición de esa caja aparece así. Estas aportan $G(n-1,k-1)$.

Si $\lambda_k\ge1$, la primera columna de $\lambda$ tiene exactamente $k$ cajas. Quitarla da $\mu=(\lambda_1-1,\dots,\lambda_k-1)$, que tiene a lo sumo $k$ partes, todas $\le n-k-1$: cabe en $k\times((n-1)-k)$. La correspondencia es biyectiva (se devuelve la columna sumando $1$ a cada parte) y $|\lambda|=|\mu|+k$. Estas aportan $q^kG(n-1,k)$.

Así $G(n,k)=G(n-1,k-1)+q^kG(n-1,k)$, la misma recurrencia y los mismos valores en los bordes que $\binom nk_q$ por [Proposición 5.2](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-qpascal). Por inducción sobre $n$, $G(n,k)=\binom nk_q$.

∎

*Diagrama: **Camino, diagrama y palabra.** Las seis particiones que caben en la caja de $2\times2$, ordenadas por su número de cajas. Cada una con su camino de $\mathsf E$ y $\mathsf N$ dibujado sobre el borde y la palabra de unos (pasos este) y ceros (pasos norte) que lo describe: sus inversiones son las cajas. Sumar $q^{|\lambda|}$ da $1+q+2q^2+q^3+q^4$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-diagrama-3))

*Diagrama: **La demostración en dos casos.** Una partición en la caja $k\times(n-k)$ tiene la última fila vacía (cabe en una caja con una fila menos: término $\binom{n-1}{k-1}_q$) o tiene la primera columna llena (se quita esa columna de $k$ cajas y cabe en una caja con una columna menos: término $q^k\binom{n-1}{k}_q$). Los ejemplos recorren $\lambda=(2)$ y $\lambda=(2,1)$ en la caja $2\times2$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-diagrama-4))

El teorema da de regalo la simetría de los coeficientes. Girar la caja media vuelta y quedarse con las cajas que $\lambda$ no ocupa produce otra partición de la caja, el **complemento**, de tamaño $k(n-k)-|\lambda|$. Esa involución empareja el coeficiente de $q^m$ con el de $q^{k(n-k)-m}$.

**Corolario 5.6** (simetría). $q^{k(n-k)}\binom nk_q(1/q)=\binom nk_q(q)$: los coeficientes de $\binom nk_q$ forman una sucesión palíndroma.

Otro regalo: dejar crecer la caja. Si $n-k\to\infty$ con $k$ fijo, la restricción de que las partes sean $\le n-k$ desaparece para cada tamaño $m$ fijo, y el coeficiente de $q^m$ se estabiliza en el número de particiones de $m$ con a lo sumo $k$ partes. Su función generatriz es el límite formal ([capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html))

$$
\lim_{n\to\infty}\binom nk_q=\frac1{(1-q)(1-q^2)\cdots(1-q^k)}.
$$

> **Laboratorio interactivo: Particiones en una caja: elige el tamaño de la caja y mira todas las escaleras que caben, agrupadas por el número de cajas**
>
> Elige el número de filas $k$ y de columnas $n-k$. Aparecen todos los diagramas de Young que caben en la caja, en columnas según su número de cajas, y el polinomio $\binom nk_q$ que suman. Toca un diagrama para ver su camino, su palabra de ceros y unos y su complemento en la caja.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-lab-1

### Práctica (en la terminal): El q-binomio con SymPy contra las particiones de la caja

Vas a calcular $\binom nk_q$ como cociente de q-factoriales, simplificarlo y comparar sus coeficientes con un conteo directo de las particiones que caben en la caja. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `combinatoria-algebraica`, con un entorno virtual. Si ya la creaste en el [capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html), entra y activa el entorno:

```
# Windows
cd $HOME\combinatoria-algebraica
.venv\Scripts\activate

# macOS y Linux
cd ~/combinatoria-algebraica
source .venv/bin/activate
```

Si no, créala con el entorno y las bibliotecas:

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

1. Guarda este programa como `qbinomio.py` en la carpeta:

```
"""El q-binomio como cociente de q-factoriales y como conteo de particiones en una caja."""
from sympy import symbols, cancel, Poly

q = symbols("q")

def qentero(n):
    return sum(q**i for i in range(n))

def qfactorial(n):
    r = 1
    for i in range(1, n + 1):
        r *= qentero(i)
    return r

def qbinomio(n, k):
    return cancel(qfactorial(n) / (qfactorial(k) * qfactorial(n - k)))

def particiones_caja(filas, columnas):
    """Las particiones con a lo sumo `filas` partes, todas <= `columnas`."""
    if filas == 0:
        return [()]
    return [(p,) + resto for p in range(columnas, -1, -1)
            for resto in particiones_caja(filas - 1, p)]

for n, k in [(4, 2), (6, 3), (8, 4)]:
    pol = qbinomio(n, k)
    coef = Poly(pol, q).all_coeffs()[::-1]
    conteo = [0] * (k * (n - k) + 1)
    for lam in particiones_caja(k, n - k):
        conteo[sum(lam)] += 1
    print(f"[{n} {k}]_q = {pol}")
    print(f"  coeficientes: {coef}")
    print(f"  conteo caja : {conteo}  coinciden: {coef == conteo}")
    print(f"  en q=1: {pol.subs(q, 1)}   en q=2: {pol.subs(q, 2)}")
```

2. Córrelo:

```
# Windows
python qbinomio.py

# macOS y Linux
python3 qbinomio.py
```

En esta máquina, la salida fue:

```
[4 2]_q = q**4 + q**3 + 2*q**2 + q + 1
  coeficientes: [1, 1, 2, 1, 1]
  conteo caja : [1, 1, 2, 1, 1]  coinciden: True
  en q=1: 6   en q=2: 35
[6 3]_q = q**9 + q**8 + 2*q**7 + 3*q**6 + 3*q**5 + 3*q**4 + 3*q**3 + 2*q**2 + q + 1
  coeficientes: [1, 1, 2, 3, 3, 3, 3, 2, 1, 1]
  conteo caja : [1, 1, 2, 3, 3, 3, 3, 2, 1, 1]  coinciden: True
  en q=1: 20   en q=2: 1395
[8 4]_q = q**16 + q**15 + 2*q**14 + 3*q**13 + 5*q**12 + 5*q**11 + 7*q**10 + 7*q**9 + 8*q**8 + 7*q**7 + 7*q**6 + 5*q**5 + 5*q**4 + 3*q**3 + 2*q**2 + q + 1
  coeficientes: [1, 1, 2, 3, 5, 5, 7, 7, 8, 7, 7, 5, 5, 3, 2, 1, 1]
  conteo caja : [1, 1, 2, 3, 5, 5, 7, 7, 8, 7, 7, 5, 5, 3, 2, 1, 1]  coinciden: True
  en q=1: 70   en q=2: 200787
```

**Qué observar:** `cancel` convierte el cociente de q-factoriales en un polinomio con coeficientes enteros positivos, siempre. Esos coeficientes son, uno por uno, los conteos de particiones en la caja. Son palíndromos (se leen igual al revés) y en $q=1$ dan el binomial de siempre. El valor en $q=2$ anticipa la próxima sección.

## Contar subespacios de dimensión k en Fqⁿ

Ahora $q$ deja de ser una variable. Sea $q$ una potencia de un primo y $\mathbb F_q$ el cuerpo finito de $q$ elementos (su construcción está en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/12-cuerpos-finitos.html)). El espacio $\mathbb F_q^n$ tiene $q^n$ vectores. ¿Cuántos subespacios de dimensión $k$ tiene? En $\mathbb F_2^3$ hay $7$ rectas por el origen y $7$ planos, la configuración del plano de Fano. La respuesta general es el q-binomio evaluado en el número $q$.

**Teorema 5.7** (subespacios sobre un cuerpo finito). El número de subespacios de dimensión $k$ de $\mathbb F_q^n$ es

$$
\binom nk_q=\frac{(q^n-1)(q^n-q)\cdots(q^n-q^{k-1})}{(q^k-1)(q^k-q)\cdots(q^k-q^{k-1})}.\tag{5.3}
$$

La idea: se cuentan de dos maneras las listas ordenadas de $k$ vectores linealmente independientes. Cada una genera un subespacio de dimensión $k$, y cada subespacio de dimensión $k$ tiene el mismo número de bases ordenadas.

**Demostración · [Teorema 5.7](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-subespacios).** Una lista $(v_1,\dots,v_k)$ de vectores independientes de $\mathbb F_q^n$ se elige así: $v_1$ es cualquiera menos el $0$ ($q^n-1$ opciones); elegidos $v_1,\dots,v_i$, el siguiente es cualquiera fuera de su generado, que tiene $q^i$ vectores ($q^n-q^i$ opciones). Hay $N_n=\prod_{i=0}^{k-1}(q^n-q^i)$ listas. Cada una genera un único subespacio de dimensión $k$, y un subespacio $W$ de dimensión $k$ es isomorfo a $\mathbb F_q^k$, así que tiene exactamente $N_k=\prod_{i=0}^{k-1}(q^k-q^i)$ bases ordenadas. El número de subespacios es $N_n/N_k$. Falta ver que ese cociente es el q-binomio: sacando $q^i$ de cada factor,

$$
\frac{N_n}{N_k}=\frac{\prod_{i}q^i(q^{n-i}-1)}{\prod_i q^i(q^{k-i}-1)}=\frac{(q^n-1)\cdots(q^{n-k+1}-1)}{(q^k-1)\cdots(q-1)}=\frac{[n]_q[n-1]_q\cdots[n-k+1]_q}{[k]_q!},
$$

que es $\binom nk_q$ (se dividieron numerador y denominador entre $(q-1)^k$).

∎

Para $q=2$, $n=4$ y $k=2$: $\frac{15\cdot14}{3\cdot2}=35$ planos en $\mathbb F_2^4$, el valor de $1+q+2q^2+q^3+q^4$ en $q=2$. El denominador $N_k$ es el orden del grupo $GL_k(\mathbb F_q)$ de matrices invertibles de $k\times k$.

Hay una segunda demostración, que explica por qué *el mismo polinomio* cuenta particiones y subespacios. Cada subespacio de dimensión $k$ es el espacio de filas de una única matriz de $k\times n$ en **forma escalonada reducida** (*reduced row echelon form*): las columnas pivote tienen un $1$ en su fila y ceros en las demás, y a la izquierda de cada pivote solo hay ceros. Se fijan las posiciones de los pivotes. Las entradas libres, las que pueden valer cualquier elemento de $\mathbb F_q$, están a la derecha de cada pivote y fuera de las columnas pivote; quitando las columnas pivote y reflejando, forman el diagrama de una partición $\lambda\subseteq k\times(n-k)$. Así, cada elección de pivotes aporta $q^{|\lambda|}$ subespacios, y sumar sobre los pivotes es sumar sobre las particiones de la caja: otra vez [(5.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#eq:c05-caja).

**Ejemplo 5.8** (los 35 planos de F₂⁴). Con $n=4$ y $k=2$ hay $\binom42=6$ elecciones de columnas pivote. Si los pivotes están en las columnas $1$ y $2$, la matriz es $\left(\begin{smallmatrix}1&0&*&*\\0&1&*&*\end{smallmatrix}\right)$, con cuatro estrellas libres: $q^4$ subespacios. Con pivotes en $\{1,3\}$ queda $\left(\begin{smallmatrix}1&*&0&*\\0&0&1&*\end{smallmatrix}\right)$: tres estrellas, $q^3$. Las demás elecciones, $\{1,4\}$, $\{2,3\}$, $\{2,4\}$ y $\{3,4\}$, dejan $2$, $2$, $1$ y $0$ estrellas. La suma es $q^4+q^3+2q^2+q+1$, y en $q=2$ da $16+8+4+4+2+1=35$.

*Diagrama: **De la forma escalonada a la caja.** Las seis formas escalonadas reducidas de $2\times4$, una por cada par de columnas pivote. Los pivotes valen $1$; las estrellas, cualquier elemento de $\mathbb F_q$. Debajo de cada matriz, las estrellas reacomodadas como diagrama de Young dentro de la caja $2\times2$ y el número de subespacios con esos pivotes.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-diagrama-5))

> **Laboratorio interactivo: Subespacios de F₂ⁿ: elige n y k y mira contar los subespacios en forma escalonada, cada uno con su diagrama de Young**
>
> Elige $n$ y $k$. Cada tarjeta es una elección de columnas pivote con su forma escalonada, sus estrellas y su diagrama de Young; el total suma $\binom nk_2$. Toca una tarjeta para listar todos los subespacios con esos pivotes, cada uno como matriz de ceros y unos.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-lab-2

### Práctica (en la terminal): Subespacios de F₂ⁿ por fuerza bruta

Vas a generar todos los subespacios de $\mathbb F_2^n$ a partir de listas de vectores y compararlos con $\binom nk_2$. Usa la carpeta y el entorno de la práctica anterior.

1. Guarda este programa como `subespacios.py`:

```
"""Subespacios de F_2^n: fuerza bruta contra el q-binomio en q = 2."""
from itertools import combinations, product

def generado(vectores, n):
    """El subespacio generado: todas las combinaciones con coeficientes 0 o 1."""
    return frozenset(
        tuple(sum(c * v[i] for c, v in zip(coef, vectores)) % 2 for i in range(n))
        for coef in product((0, 1), repeat=len(vectores)))

def subespacios(n, k):
    todos = list(product((0, 1), repeat=n))
    vistos = set()
    for lista in combinations(todos, k):
        w = generado(lista, n)
        if len(w) == 2**k:          # la lista era independiente
            vistos.add(w)
    return len(vistos)

def qbinomio_en(n, k, q):
    num = den = 1
    for i in range(k):
        num *= q**n - q**i
        den *= q**k - q**i
    return num // den

for n in range(1, 6):
    print(n, [subespacios(n, k) for k in range(n + 1)],
          [qbinomio_en(n, k, 2) for k in range(n + 1)])
```

2. Córrelo:

```
# Windows
python subespacios.py

# macOS y Linux
python3 subespacios.py
```

En esta máquina, la salida fue:

```
1 [1, 1] [1, 1]
2 [1, 3, 1] [1, 3, 1]
3 [1, 7, 7, 1] [1, 7, 7, 1]
4 [1, 15, 35, 15, 1] [1, 15, 35, 15, 1]
5 [1, 31, 155, 155, 31, 1] [1, 31, 155, 155, 31, 1]
```

**Qué observar:** las dos listas coinciden fila por fila y forman un triángulo simétrico, como el de Pascal pero con números más grandes ($35$ en lugar de $6$, $155$ en lugar de $10$). La simetría $\binom nk_2=\binom n{n-k}_2$ tiene aquí una lectura geométrica: cada subespacio de dimensión $k$ tiene un ortogonal de dimensión $n-k$. Para $n=5$ la fuerza bruta ya tarda medio minuto o más, porque recorre todas las listas de $k$ vectores entre los $32$; la fórmula es instantánea.

## Inversiones de permutaciones y el índice mayor de MacMahon: la misma distribución

La palabra de ceros y unos del camino tiene otra lectura. En una palabra, una **inversión** es un par de posiciones en que la letra mayor va antes que la menor. Si se escribe $1$ por cada paso al este y $0$ por cada paso al norte, el camino este, norte, este, norte es la palabra $\mathsf{1010}$. Tiene tres pares «$1$ antes de $0$», y la partición encima del camino, $(2,1)$, tiene tres cajas: cada caja del diagrama corresponde a un paso este que va antes de un paso norte. Contar cajas es contar inversiones, y eso lleva a las permutaciones.

**Definición 5.9** (inversiones, descensos e índice mayor). Sea $w=w_1w_2\cdots w_n$ una permutación de $\{1,\dots,n\}$ en notación de una línea (o una palabra con letras repetidas). Una **inversión** (*inversion*) es un par $i<j$ con $w_i>w_j$; $\operatorname{inv}(w)$ es su número. Un **descenso** (*descent*) es una posición $i$ con $w_i>w_{i+1}$; $\operatorname{Des}(w)$ es el conjunto de descensos. El **índice mayor** (*major index*) es la suma de las posiciones de los descensos:

$$
\operatorname{maj}(w)=\sum_{i\in\operatorname{Des}(w)}i.
$$

Para $w=3142$: las inversiones son los pares de valores $(3,1)$, $(3,2)$ y $(4,2)$, así que $\operatorname{inv}(w)=3$. Los descensos están en las posiciones $1$ ($3>1$) y $3$ ($4>2$), y $\operatorname{maj}(w)=1+3=4$. Las dos estadísticas no coinciden permutación por permutación: $2134\cdots n$ y $12\cdots(n-2)\,n\,(n-1)$ tienen una inversión cada una, pero índices mayores $1$ y $n-1$. Lo sorprendente es que, sobre todo $S_n$, tienen la misma distribución.

**Teorema 5.10** (las inversiones cuentan el q-factorial)

$$
\sum_{w\in S_n}q^{\operatorname{inv}(w)}=[n]_q!=[1]_q[2]_q\cdots[n]_q.\tag{5.4}
$$

La idea: se construye $w$ insertando $n$ en una permutación de $\{1,\dots,n-1\}$. En las $n$ posiciones posibles, la $n$ crea $0,1,\dots,n-1$ inversiones nuevas, que suman el factor $[n]_q$.

**Demostración · [Teorema 5.10](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-inv).** Por inducción sobre $n$; para $n=1$ ambos lados valen $1$. Toda $w\in S_n$ se obtiene de una única $u\in S_{n-1}$ (borrar $n$) insertando $n$ en uno de los $n$ huecos de $u$. Si $n$ queda con $j$ letras a su derecha, forma inversión exactamente con esas $j$ letras, porque es la mayor, y no cambia los pares entre las demás. Así $\operatorname{inv}(w)=\operatorname{inv}(u)+j$ con $j=0,\dots,n-1$, y

$$
\sum_{w\in S_n}q^{\operatorname{inv}(w)}=\sum_{u\in S_{n-1}}q^{\operatorname{inv}(u)}(1+q+\cdots+q^{n-1})=[n-1]_q!\,[n]_q.
$$

∎

**Teorema 5.11** (MacMahon)

$$
\sum_{w\in S_n}q^{\operatorname{maj}(w)}=[n]_q!.\tag{5.5}
$$

En consecuencia, $\operatorname{inv}$ y $\operatorname{maj}$ tienen la misma distribución en $S_n$. Una estadística con esta distribución se llama **mahoniana** (*Mahonian*).

La idea es la misma inserción, pero el efecto de la $n$ sobre $\operatorname{maj}$ depende del hueco de una manera menos obvia: hay que ordenar los huecos con una regla, y entonces los incrementos vuelven a ser $0,1,\dots,n-1$.

**Demostración · [Teorema 5.11](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-maj).** Sea $u=u_1\cdots u_{n-1}\in S_{n-1}$ con $d$ descensos y llamemos hueco $j$ ($0\le j\le n-1$) al lugar después de $u_j$ (el $0$ es el principio y el $n-1$ el final). Sea $w$ el resultado de poner $n$ en el hueco $j$.

Si $j=n-1$, la $n$ va al final, no crea descensos y $\operatorname{maj}(w)=\operatorname{maj}(u)$: incremento $0$.

Si $j<n-1$, la $n$ ocupa la posición $j+1$ y $n>u_{j+1}$, así que $j+1$ es un descenso de $w$. Los descensos de $u$ en posiciones $>j$ se corren un lugar y suman $1$ cada uno. Un descenso de $u$ en la posición $j$ desaparece, porque $u_j<n$. Con $r_j$ el número de descensos de $u$ en posiciones $>j$, el incremento es

$$
\operatorname{maj}(w)-\operatorname{maj}(u)=\begin{cases}1+r_j,&\text{si }j\in\operatorname{Des}(u),\\ j+1+r_j,&\text{si }j\notin\operatorname{Des}(u).\end{cases}
$$

Recorriendo los $d$ huecos que son descensos de derecha a izquierda, $r_j$ vale $0,1,\dots,d-1$ y los incrementos son $1,2,\dots,d$. Los otros huecos con $j<n-1$ son $n-1-d$. El primero de ellos (de izquierda a derecha) es $j=0$, con incremento $1+d$. Entre dos consecutivos $j<j'$ de ellos, los huecos intermedios $j+1,\dots,j'-1$ son descensos, de modo que $r_j=r_{j'}+(j'-j-1)$ y el incremento sube exactamente en $(j'+1+r_{j'})-(j+1+r_j)=1$. Esos huecos dan entonces $d+1,d+2,\dots,n-1$. En total, los $n$ huecos dan los incrementos $0,1,\dots,n-1$, cada uno una vez, y se concluye como en [Teorema 5.10](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-inv).

∎

*Diagrama: **Inversiones como cruces, descensos como bajadas.** A la izquierda, la permutación $3142$ dibujada con hilos que unen cada posición con su valor: cada cruce de dos hilos es una inversión (hay $3$). A la derecha, la misma permutación como perfil de alturas: las bajadas en las posiciones $1$ y $3$ son los descensos y suman $\operatorname{maj}=4$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-diagrama-6))

*Diagrama: **Insertar la n paso a paso.** La permutación $u=312$ y los cuatro huecos donde puede ir el $4$. Para cada hueco, la permutación que resulta, las inversiones nuevas ($3,2,1,0$, de izquierda a derecha) y el incremento del índice mayor con la regla de la demostración: el hueco final da $0$, el descenso da $1$ y los demás huecos, de izquierda a derecha, $2$ y $3$. Las dos columnas son $\{0,1,2,3\}$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-diagrama-7))

Las palabras con repeticiones también cumplen esto, y cierran el círculo con la sección anterior. Una palabra con $k$ unos y $n-k$ ceros es un camino en la caja, y sus inversiones son las cajas de la partición.

**Proposición 5.12** (inversiones de palabras de ceros y unos)

$$
\sum_{w}q^{\operatorname{inv}(w)}=\binom nk_q,
$$

donde $w$ recorre las palabras de longitud $n$ con $k$ ceros y $n-k$ unos, o bien las de $k$ unos y $n-k$ ceros. MacMahon probó que lo mismo vale con $\operatorname{maj}$ en lugar de $\operatorname{inv}$.

**Demostración · [Proposición 5.12](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-palabras).** Sea $w$ con $k$ ceros y $n-k$ unos, leída como camino: un $1$ es un paso al este y un $0$, un paso al norte. Sea $\lambda$ la región de la caja $k\times(n-k)$ entre el camino y el borde superior izquierdo. Cada fila de la caja es la franja de un paso norte, y cada columna, la de un paso este. La caja en la columna de un $1$ y la fila de un $0$ está en $\lambda$ si y solo si ese paso este va antes que ese paso norte, es decir, si ese $1$ va antes que ese $0$ en $w$. Así las cajas de $\lambda$ y las inversiones de $w$ se corresponden una a una, el camino determina $\lambda$ y toda $\lambda$ de la caja viene de un único camino. Por [Teorema 5.5](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-particiones-caja) la suma es $\binom nk_q$. Para las palabras con $k$ unos la suma es $\binom n{n-k}_q$, que es igual a $\binom nk_q$ porque la definición es simétrica en $k$ y $n-k$.

∎

> **Laboratorio interactivo: Inversiones e índice mayor: genera las permutaciones de n y compara los histogramas de las dos estadísticas**
>
> Elige $n$ hasta $7$. Las barras son, para cada $m$, cuántas permutaciones tienen $m$ inversiones y cuántas tienen índice mayor $m$; coinciden con los coeficientes de $[n]_q!$. Abajo, una permutación de ejemplo con sus inversiones y sus descensos marcados: cámbiala y mira cómo cambian las dos estadísticas por separado.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-lab-3

## El q-binomio de Cauchy y la q-serie de Vandermonde

El teorema del binomio dice que $(1+x)^n=\sum_k\binom nkx^k$. Su q-análogo multiplica factores distintos, cada uno con su propia potencia de $q$.

**Teorema 5.13** (q-binomio de Cauchy). Para $n\ge0$,

$$
\prod_{i=0}^{n-1}(1+q^ix)=\sum_{k=0}^nq^{\binom k2}\binom nk_q\,x^k.\tag{5.6}
$$

La idea: desarrollar el producto es elegir un subconjunto de factores. Si se eligen los índices $0\le s_1<\cdots<s_k\le n-1$, el peso es $q^{s_1+\cdots+s_k}$, y restar la escalera $0,1,\dots,k-1$ deja una partición en la caja.

**Demostración · [Teorema 5.13](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-cauchy).** Al desarrollar el producto, el coeficiente de $x^k$ es $\sum q^{s_1+\cdots+s_k}$ sobre los conjuntos $\{s_1<\cdots<s_k\}\subseteq\{0,\dots,n-1\}$. Sea $\mu_i=s_i-(i-1)$. Entonces $0\le\mu_1\le\mu_2\le\cdots\le\mu_k\le n-k$, y leídos al revés, $(\mu_k,\dots,\mu_1)$ es una partición en la caja $k\times(n-k)$. La correspondencia es biyectiva (se recupera $s_i=\mu_i+i-1$) y $s_1+\cdots+s_k=|\mu|+(0+1+\cdots+(k-1))=|\mu|+\binom k2$. Por [Teorema 5.5](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-particiones-caja) el coeficiente es $q^{\binom k2}\binom nk_q$.

∎

En $q=1$ es el binomio de siempre. Con $n\to\infty$ y la convergencia formal en $K[[q]][[x]]$, sale la versión infinita, que en el [capítulo 4](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html) cuenta particiones en partes distintas:

$$
\prod_{i\ge0}(1+q^ix)=\sum_{k\ge0}\frac{q^{\binom k2}x^k}{(1-q)(1-q^2)\cdots(1-q^k)}.
$$

Su compañera, con el mismo argumento aplicado a multiconjuntos (sin la escalera), es

$$
\prod_{i\ge0}\frac1{1-q^ix}=\sum_{k\ge0}\frac{x^k}{(1-q)(1-q^2)\cdots(1-q^k)}.
$$

El coeficiente de $x^k$ a la derecha cuenta las particiones con a lo sumo $k$ partes, y a la izquierda, las elecciones con repetición de $k$ índices $i\ge0$.

La identidad de Vandermonde, $\binom{m+n}k=\sum_j\binom mj\binom n{k-j}$, dice que elegir $k$ objetos entre $m+n$ es elegir $j$ entre los primeros $m$ y el resto entre los otros $n$. Con $q$ hay que pagar las inversiones que cruzan de un bloque al otro.

**Teorema 5.14** (q-Vandermonde). Para $m,n,k\ge0$,

$$
\binom{m+n}k_q=\sum_{j}q^{\,j(n-k+j)}\binom mj_q\binom n{k-j}_q.\tag{5.7}
$$

La idea: se parte cada palabra de ceros y unos en sus primeras $m$ letras y sus últimas $n$. Las inversiones son las de cada parte más las que cruzan, y estas solo dependen de cuántos unos quedaron a la izquierda.

**Demostración · [Teorema 5.14](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-vandermonde).** Por [Proposición 5.12](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-palabras), el lado izquierdo es $\sum q^{\operatorname{inv}(w)}$ sobre las palabras $w$ de longitud $m+n$ con $k$ unos. Se escribe $w=uv$ con $u$ de longitud $m$ y $v$ de longitud $n$. Si $u$ tiene $j$ unos, $v$ tiene $k-j$ unos y $n-k+j$ ceros. Una inversión de $w$ está dentro de $u$, dentro de $v$, o es un $1$ de $u$ antes de un $0$ de $v$; de estas últimas hay $j(n-k+j)$, sin importar el orden interno. Entonces

$$
\sum_wq^{\operatorname{inv}(w)}=\sum_jq^{\,j(n-k+j)}\Bigl(\sum_uq^{\operatorname{inv}(u)}\Bigr)\Bigl(\sum_vq^{\operatorname{inv}(v)}\Bigr),
$$

y por [Proposición 5.12](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-palabras) las dos sumas internas son $\binom mj_q$ y $\binom n{k-j}_q$.

∎

*Diagrama: **q-Vandermonde con un corte.** Una palabra de $m+n$ letras se parte en un bloque izquierdo de $m$ letras con $j$ unos y uno derecho de $n$ letras. Las inversiones de cada bloque dan $\binom mj_q$ y $\binom n{k-j}_q$; los arcos que cruzan el corte (cada $1$ de la izquierda con cada $0$ de la derecha) son $j(n-k+j)$, el exponente de $q$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-diagrama-8))

**Ejemplo 5.15** (una comprobación). Con $m=n=2$ y $k=2$: los términos son $j=0$: $q^0\binom20_q\binom22_q=1$; $j=1$: $q^{1}\binom21_q\binom21_q=q(1+q)^2$; $j=2$: $q^{4}\binom22_q\binom20_q=q^4$. La suma es $1+q+2q^2+q^3+q^4=\binom42_q$.

## Las identidades de Rogers-Ramanujan: enunciado y una interpretación con particiones

Las identidades de este capítulo tienen demostraciones de una página. Las dos siguientes, no. Las encontró Leonard Rogers en 1894; Srinivasa Ramanujan las redescubrió hacia 1913 sin demostración, y en 1917 Issai Schur las probó de forma independiente. Usan la notación $(q;q)_n=(1-q)(1-q^2)\cdots(1-q^n)$, con $(q;q)_0=1$.

**Teorema 5.16** (Rogers-Ramanujan). En $\mathbb Z[[q]]$,

$$
\sum_{n\ge0}\frac{q^{n^2}}{(q;q)_n}=\prod_{i\ge0}\frac1{(1-q^{5i+1})(1-q^{5i+4})},
$$

$$
\sum_{n\ge0}\frac{q^{n^2+n}}{(q;q)_n}=\prod_{i\ge0}\frac1{(1-q^{5i+2})(1-q^{5i+3})}.
$$

El lado derecho de la primera es fácil de leer: por el producto de Euler del [capítulo 4](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html), cuenta las particiones en partes congruentes con $1$ o $4$ módulo $5$. El lado izquierdo tiene una lectura combinatoria que sí se demuestra en pocas líneas.

**Proposición 5.17** (el lado de las diferencias). El coeficiente de $q^N$ en $\sum_n q^{n^2}/(q;q)_n$ es el número de particiones de $N$ cuyas partes difieren entre sí en al menos $2$. En la segunda identidad, el coeficiente de $q^N$ cuenta las de esas particiones que además no tienen partes iguales a $1$.

La idea: una partición con $n$ partes que difieren en al menos $2$ es la escalera $(2n-1,\dots,3,1)$, de tamaño $n^2$, más una partición con a lo sumo $n$ partes.

**Demostración · [Proposición 5.17](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-rr-izquierda).** Sea $\lambda=(\lambda_1>\cdots>\lambda_n)$ con $\lambda_i-\lambda_{i+1}\ge2$ y $\lambda_n\ge1$. Se define $\mu_i=\lambda_i-(2(n-i)+1)$. Entonces $\mu_n=\lambda_n-1\ge0$ y $\mu_i-\mu_{i+1}=\lambda_i-\lambda_{i+1}-2\ge0$: $\mu$ es una partición con a lo sumo $n$ partes, y $|\lambda|=|\mu|+(1+3+\cdots+(2n-1))=|\mu|+n^2$. Recíprocamente, toda $\mu$ con a lo sumo $n$ partes da una $\lambda$ válida. Como $1/(q;q)_n$ cuenta las particiones con a lo sumo $n$ partes (la versión infinita del q-binomio), el término $q^{n^2}/(q;q)_n$ cuenta las $\lambda$ de $n$ partes, y se suma sobre $n$. Para la segunda, se usa la escalera $(2n,\dots,4,2)$, de tamaño $n^2+n$, y la última parte queda $\ge2$.

∎

Así, la primera identidad dice: **hay tantas particiones de $N$ con partes que difieren en al menos $2$ como particiones de $N$ en partes $\equiv\pm1\pmod5$**. Es un teorema del tipo de Euler (partes impares contra partes distintas), pero no se conoce una biyección tan simple como la de Glaisher: la primera biyección, de Adriano Garsia y Stephen Milne (1981), es larga y usa un principio de involuciones.

*Diagrama: **Rogers-Ramanujan para N = 9.** A la izquierda, las cinco particiones de $9$ con partes que difieren en al menos $2$: $9$, $8+1$, $7+2$, $6+3$, $5+3+1$. A la derecha, las cinco en partes $\equiv\pm1\pmod5$: $9$, $6+1+1+1$, $4+4+1$, $4+1+\dots+1$ y $1+\dots+1$. Abajo, $5+3+1$ como la escalera $(5,3,1)$ más la partición vacía, y $8+1$ como la escalera $(3,1)$ más $(5)$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-diagrama-9))

## Unimodalidad de los coeficientes gaussianos

Los coeficientes de $\binom84_q$ son $1,1,2,3,5,5,7,7,8,7,7,5,5,3,2,1,1$: suben hasta el centro y bajan. Una sucesión $a_0,\dots,a_d$ es **unimodal** (*unimodal*) si existe un índice $m$ con $a_0\le\cdots\le a_m\ge\cdots\ge a_d$. La simetría ya se demostró; la unimodalidad es mucho más difícil.

**Teorema 5.18** (Sylvester). Para todo $0\le k\le n$, los coeficientes de $\binom nk_q$ forman una sucesión unimodal.

James Joseph Sylvester lo demostró en 1878, con la teoría de invariantes, para resolver una conjetura de Arthur Cayley. Durante un siglo las demostraciones fueron algebraicas: la de Robert Proctor (1982) construye dos operadores lineales que suben y bajan entre las particiones de la caja y los convierte en una representación del álgebra de Lie $\mathfrak{sl}_2$. La primera demostración combinatoria, de Kathleen O'Hara (1990), descompone el conjunto de particiones de la caja en «cadenas» simétricas sin usar álgebra lineal. Aquí queda como enunciado, con dos advertencias.

La primera: la unimodalidad no se hereda fácilmente. El producto de dos polinomios unimodales puede no serlo: $(1+q+5q^2)^2=1+2q+11q^2+10q^3+25q^4$ sube, baja y vuelve a subir. Lo que sí se conserva es la unimodalidad **simétrica**: el producto de dos polinomios palíndromos y unimodales con coeficientes no negativos es palíndromo y unimodal. La segunda: la recurrencia de Pascal no sirve. En $\binom nk_q=\binom{n-1}{k-1}_q+q^k\binom{n-1}k_q$, los dos sumandos son unimodales pero centrados en lugares distintos, y su suma podría tener dientes.

*Diagrama: **Unimodal y no unimodal.** Arriba, los $17$ coeficientes de $\binom84_q$ como barras: suben hasta $8$ en el centro y bajan en espejo, con escalones planos ($5,5$ y $7,7$) pero sin dientes. Abajo, $(1+q+5q^2)^2$: el $10$ entre el $11$ y el $25$ es un diente.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-diagrama-10))

> **Laboratorio interactivo: Unimodal: grafica los coeficientes de [n, k]_q como barras y mira que suben y bajan sin dientes**
>
> Elige $n$ hasta $30$ y $k$. Las barras son los coeficientes de $\binom nk_q$; la línea marca el centro de simetría. La lectura dice dónde está el máximo, si la sucesión es simétrica y unimodal, y cuál es el primer «diente» si lo hubiera. Compara con la suma de dos q-binomios corridos, que puede tenerlos.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#05-lab-5

> **En la práctica.** **Donde viven los q-análogos.** En **análisis de algoritmos**, el número de intercambios que hace el ordenamiento por inserción (o por burbuja) es exactamente $\operatorname{inv}(w)$; por [Teorema 5.10](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-inv), en promedio son $n(n-1)/4$, y $[n]_q!/n!$ es su distribución completa. En **aprendizaje de rankings**, el modelo de Mallows da a cada orden $w$ una probabilidad proporcional a $\theta^{\operatorname{inv}(w)}$ respecto de un orden central, y su constante de normalización es $[n]_\theta!$; la distancia de Kendall entre dos rankings es un número de inversiones. En **redes y códigos**, la codificación de red lineal aleatoria envía subespacios de $\mathbb F_q^n$ en lugar de vectores, y los códigos de subespacios de Ralf Koetter y Frank Kschischang (2008) se diseñan contando subespacios con [(5.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#eq:c05-subesp). En **física estadística**, Rodney Baxter resolvió en 1980 el modelo de hexágonos duros y en su solución aparecen las identidades de Rogers-Ramanujan. Para calcular, SageMath trae `q_binomial` y `q_factorial` en `sage.combinat.q_analogues` (se prueba sin instalar nada en [SageMathCell](https://sagecell.sagemath.org/)), SymPy simplifica los cocientes con `cancel`, y la OEIS guarda el triángulo mahoniano (A008302) y el de los $\binom nk_2$ (A022166).

## Ejercicios

**Ejercicio 5.1** ★☆☆. Calcula $\binom52_q$ con la recurrencia [(5.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#eq:c05-pascal) y comprueba que en $q=1$ da $10$ y en $q=2$ da $155$.

**Pista.** $\binom52_q=\binom41_q+q^2\binom42_q$, con $\binom41_q=1+q+q^2+q^3$.

**Solución.** $\binom52_q=(1+q+q^2+q^3)+q^2(1+q+2q^2+q^3+q^4)=1+q+2q^2+2q^3+2q^4+q^5+q^6$. En $q=1$: $1+1+2+2+2+1+1=10$. En $q=2$: $1+2+8+16+32+32+64=155$.

**Ejercicio 5.2** ★☆☆. Lista las particiones que caben en la caja $2\times3$ y agrúpalas por tamaño. Comprueba que dan $\binom52_q$.

**Pista.** Son las $\lambda=(\lambda_1,\lambda_2)$ con $3\ge\lambda_1\ge\lambda_2\ge0$. Deben ser $\binom52=10$.

**Solución.** Tamaño $0$: $\varnothing$. Tamaño $1$: $(1)$. Tamaño $2$: $(2)$, $(1,1)$. Tamaño $3$: $(3)$, $(2,1)$. Tamaño $4$: $(3,1)$, $(2,2)$. Tamaño $5$: $(3,2)$. Tamaño $6$: $(3,3)$. Los conteos $1,1,2,2,2,1,1$ son los coeficientes del ejercicio anterior.

**Ejercicio 5.3** ★★☆. ¿Cuántas rectas por el origen tiene $\mathbb F_q^n$? Deduce cuántos puntos tiene el plano proyectivo $\mathbb P^2(\mathbb F_q)$ y compruébalo para el plano de Fano ($q=2$).

**Pista.** Una recta es un subespacio de dimensión $1$. Usa [(5.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#eq:c05-subesp) con $k=1$.

**Solución.** $\binom n1_q=\frac{q^n-1}{q-1}=1+q+\cdots+q^{n-1}=[n]_q$: cada recta tiene $q-1$ vectores no nulos y los $q^n-1$ vectores no nulos se reparten entre ellas. Los puntos de $\mathbb P^2(\mathbb F_q)$ son las rectas de $\mathbb F_q^3$: $1+q+q^2$. Para $q=2$, $7$ puntos, los del plano de Fano.

**Ejercicio 5.4** ★★☆. Calcula $\operatorname{inv}$ y $\operatorname{maj}$ de las seis permutaciones de $S_3$ y comprueba que las dos distribuciones son $1+2q+2q^2+q^3$. Encuentra una permutación con $\operatorname{inv}\ne\operatorname{maj}$.

**Pista.** $[3]_q!=(1+q)(1+q+q^2)$. Los descensos de $w_1w_2w_3$ solo pueden estar en las posiciones $1$ y $2$.

**Solución.** $123$: $0$ y $0$. $132$: $1$ y $2$. $213$: $1$ y $1$. $231$: $2$ y $2$. $312$: $2$ y $1$. $321$: $3$ y $3$. Las inversiones dan $0,1,1,2,2,3$ y los índices mayores $0,2,1,2,1,3$: los dos multiconjuntos son $\{0,1,1,2,2,3\}$, es decir, $1+2q+2q^2+q^3=(1+q)(1+q+q^2)$. En $132$ y en $312$ las estadísticas difieren.

**Ejercicio 5.5** ★★☆. Usa [Teorema 5.10](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-inv) para probar que el número promedio de inversiones de una permutación de $S_n$ es $n(n-1)/4$.

**Pista.** El promedio es $\frac{1}{n!}\frac{d}{dq}[n]_q!\Big|_{q=1}$. Deriva el logaritmo: $\frac{d}{dq}\log[i]_q$ en $q=1$ vale $\frac{0+1+\cdots+(i-1)}{i}$.

**Solución.** Por la regla del producto, $\frac{([n]_q!)'}{[n]_q!}=\sum_{i=1}^n\frac{[i]_q'}{[i]_q}$. En $q=1$, $[i]_1=i$ y $[i]_q'\big|_{q=1}=0+1+\cdots+(i-1)=\binom i2$, así que cada término vale $(i-1)/2$. El promedio es $\sum_{i=1}^n\frac{i-1}2=\frac{n(n-1)}4$. Otra forma: cada uno de los $\binom n2$ pares es inversión en la mitad de las permutaciones.

**Ejercicio 5.6** ★★☆. Prueba combinatoriamente que $\binom nk_q=\binom n{n-k}_q$ y da la interpretación de esta igualdad para subespacios de $\mathbb F_q^n$.

**Pista.** La conjugación de particiones lleva una caja $k\times(n-k)$ a una $(n-k)\times k$. Para subespacios, piensa en el ortogonal con el producto punto.

**Solución.** $\lambda\mapsto\lambda'$ es una biyección entre las particiones de la caja $k\times(n-k)$ y las de la caja $(n-k)\times k$ que conserva el tamaño; por [(5.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#eq:c05-caja) los dos polinomios son iguales. Para subespacios, $W\mapsto W^\perp=\{v:v\cdot w=0\ \forall w\in W\}$ es una biyección entre los subespacios de dimensión $k$ y los de dimensión $n-k$: la forma bilineal es no degenerada, así que $\dim W^\perp=n-k$ y $(W^\perp)^\perp=W$, aunque $W$ y $W^\perp$ pueden cortarse.

**Ejercicio 5.7** ★★★. Prueba que $\displaystyle\sum_{k=0}^n(-1)^kq^{\binom k2}\binom nk_q=0$ para $n\ge1$.

**Pista.** Sustituye $x=-1$ en [(5.6)](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#eq:c05-cauchy).

**Solución.** Con $x=-1$, el lado izquierdo de [(5.6)](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#eq:c05-cauchy) es $\prod_{i=0}^{n-1}(1-q^i)$, que contiene el factor $1-q^0=0$ cuando $n\ge1$. El lado derecho es la suma pedida.

**Ejercicio 5.8** ★★★. Lista las particiones de $N=10$ con partes que difieren en al menos $2$ y las particiones de $10$ en partes $\equiv\pm1\pmod5$. Comprueba que hay el mismo número y escribe cada una de las primeras como escalera más partición, como en [Proposición 5.17](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html#c05-rr-izquierda).

**Pista.** Las partes permitidas a la derecha son $1,4,6,9$. A la izquierda, con tres partes la menor posible es $5+3+1=9$.

**Solución.** Diferencias $\ge2$: $10$, $9+1$, $8+2$, $7+3$, $6+4$, $6+3+1$; son $6$. Partes en $\{1,4,6,9\}$: $9+1$, $6+4$, $6+1+1+1+1$, $4+4+1+1$, $4+1^6$, $1^{10}$; también $6$. Como escalera más partición: $10=(1)+(9)$; $9+1=(3,1)+(6)$, $8+2=(3,1)+(5,1)$, $7+3=(3,1)+(4,2)$, $6+4=(3,1)+(3,3)$; $6+3+1=(5,3,1)+(1)$.

## Con la IA

### Prompt para la IA: Otra lectura del q-binomio

```
Explícame por qué el coeficiente gaussiano $\binom nk_q$ cuenta a la vez las particiones en una caja $k\times(n-k)$ y los subespacios de dimensión $k$ de $\mathbb F_q^n$. No me lo demuestres de entrada: ponme el caso $n=4$, $k=2$, $q=3$, pídeme que liste las formas escalonadas reducidas y que cuente sus estrellas, y revisa mi conteo. Al final dime si el total que obtuve, $130$, es correcto.
```

### Prompt para la IA: Revisa mi demostración con índice mayor

```
Voy a escribir la demostración de que $\operatorname{maj}$ es mahoniana insertando la $n$ en una permutación de $S_{n-1}$. Revisa cada paso: si calculé bien el incremento en cada hueco, si el orden de los huecos que propongo da $0,1,\dots,n-1$ y si hay un caso borde (la $n$ al principio o al final) que olvidé. Señala los errores sin reescribir la demostración por mí.
```

## La idea clave

Poner un peso q a cada objeto refina un conteo: en q = 1 vuelve el número y en q = potencia de primo aparecen los espacios vectoriales.

## Pruébate

### Pruébate

- **¿Qué es $[n]_q$ y cuánto vale en $q=1$?**
  Respuesta: $1+q+\cdots+q^{n-1}=\frac{1-q^n}{1-q}$; en $q=1$ vale $n$.
- **¿Qué cuentan los coeficientes de $\binom nk_q$?**
  Respuesta: Las particiones que caben en la caja $k\times(n-k)$, según su número de cajas.
- **¿Qué recurrencia cumple el q-binomio?**
  Respuesta: $\binom nk_q=\binom{n-1}{k-1}_q+q^k\binom{n-1}k_q$.
- **¿Cuántos planos tiene $\mathbb F_2^4$?**
  Respuesta: $\binom42_2=35$.
- **¿Qué tienen en común $\operatorname{inv}$ y $\operatorname{maj}$?**
  Respuesta: La misma distribución en $S_n$: las dos suman $[n]_q!$.
- **¿Qué dice la primera identidad de Rogers-Ramanujan en particiones?**
  Respuesta: Hay tantas particiones de $N$ con partes que difieren en al menos $2$ como en partes $\equiv\pm1\pmod5$.
- **¿Por qué los coeficientes de $\binom nk_q$ son palíndromos?**
  Respuesta: El complemento en la caja, girado media vuelta, lleva una partición de tamaño $m$ a una de tamaño $k(n-k)-m$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la biyección de Foata, que lleva $\operatorname{maj}$ en $\operatorname{inv}$ permutación por permutación?
   Pista: busca «Foata bijection major index inversions».
2. ¿Qué es un grassmanniano y por qué el número de puntos del grassmanniano sobre $\mathbb F_q$ es un polinomio en $q$?
   Pista: busca «Grassmannian over finite field Schubert cells».
3. ¿Qué es la q-exponencial y qué tiene que ver con el q-binomio de Cauchy?
   Pista: busca «q-exponential function Euler identities».
4. ¿Qué es el «fenómeno de tamiz cíclico» (*cyclic sieving phenomenon*) y cómo evalúa un q-binomio en raíces de la unidad?
   Pista: busca «cyclic sieving phenomenon Reiner Stanton White».
5. ¿Qué es el álgebra de Lie $\mathfrak{sl}_2$ y por qué una representación suya obliga a que una sucesión sea unimodal?
   Pista: busca «sl2 representation unimodality Proctor».

## Para saber más

### Para saber más

- [Gaussian binomial coefficient](https://en.wikipedia.org/wiki/Gaussian_binomial_coefficient) · definición, recurrencias, conteo de subespacios y el q-binomio de Cauchy, en inglés
- [Major index](https://en.wikipedia.org/wiki/Major_index) · el índice mayor, la distribución mahoniana y la biyección de Foata, en inglés
- [Rogers–Ramanujan identities](https://en.wikipedia.org/wiki/Rogers%E2%80%93Ramanujan_identities) · las dos identidades, su historia y su interpretación con particiones, en inglés
- [OEIS A008302](https://oeis.org/A008302) · el triángulo de los números mahonianos, con referencias, en inglés
- [q-análogos en SageMath](https://doc.sagemath.org/html/en/reference/combinat/sage/combinat/q_analogues.html) · q_int, q_factorial, q_binomial y más, en inglés
- [DLMF §17.2](https://dlmf.nist.gov/17.2) · la notación de las q-series y sus identidades básicas, de la biblioteca digital de funciones del NIST, en inglés
