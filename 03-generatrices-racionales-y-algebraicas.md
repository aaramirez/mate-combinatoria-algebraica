---
titulo: "Funciones generatrices racionales, algebraicas y D-finitas"
curso: "Combinatoria algebraica"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funciones generatrices racionales, algebraicas y D-finitas

*El método simbólico convierte cada clase combinatoria en una ecuación. Este capítulo mira la forma de esa ecuación. Si la serie es un cociente de polinomios, sus coeficientes cumplen una recurrencia lineal con coeficientes constantes y la cuenta un autómata finito. Si la serie resuelve una ecuación polinomial, como la de Catalan, detrás hay árboles y caminos que no bajan del suelo. Si solo cumple una ecuación diferencial lineal, sus coeficientes siguen una recurrencia con coeficientes polinomiales. Las tres clases están encajadas una dentro de otra, y el tipo de la serie anuncia cómo crecen sus números: la singularidad más cercana al origen fija la base exponencial y su forma fija la corrección, como el famoso n elevado a menos tres medios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Las racionales y las recurrencias lineales con coeficientes constantes

En el [capítulo 2](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html) cada especificación combinatoria se tradujo en una ecuación para su serie. Las sucesiones dieron $1/(1-A(x))$, los árboles dieron ecuaciones cuadráticas, las permutaciones dieron exponenciales. Este capítulo clasifica las series por la clase de ecuación que cumplen, y la clasificación dice qué recurrencia cumplen los coeficientes y cómo crecen.

> **Imagínalo así.** Clasificar una serie se parece a clasificar un número. $\tfrac{3}{7}$ es un cociente de enteros; $\sqrt2$ no lo es, pero es raíz del polinomio $y^2-2$; $\pi$ no es raíz de ningún polinomio con coeficientes enteros. Con las series pasa lo mismo, con polinomios en $x$ en lugar de enteros, y en el último escalón aparecen las ecuaciones diferenciales.

En todo el capítulo $K$ es un cuerpo de característica cero ($\mathbb Q$, $\mathbb R$ o $\mathbb C$), $F(x)=\sum_{n\ge0}a_nx^n$ es una serie de $K[[x]]$ y $[x^n]F=a_n$ es su coeficiente. Resolver recurrencias lineales con coeficientes constantes por funciones generadoras y fracciones parciales ya está en Matemáticas discretas ([recurrencias](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html) y [funciones generadoras](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html)). Aquí interesa la misma idea vista como una propiedad del anillo.

**Definición 3.1** (serie racional). Una serie $F\in K[[x]]$ es **racional** (*rational*) si existen polinomios $P,Q\in K[x]$ con $Q(0)\ne0$ y $F=P/Q$, es decir, $QF=P$ en $K[[x]]$.

La condición $Q(0)\ne0$ es la que hace a $Q$ invertible en $K[[x]]$ ([capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html)); dividiendo por $Q(0)$ se puede suponer $Q(0)=1$. Ejemplo: $\frac{1}{1-x-x^2}=1+x+2x^2+3x^3+5x^4+\cdots$, los números de Fibonacci. Contraejemplo: $\sqrt{1-4x}$, que tiene sentido en $K[[x]]$ por la serie binomial, no es racional; lo probamos en [Proposición 3.12](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-raiz-no-racional).

**Teorema 3.2** (racional equivale a recurrencia lineal). Sean $Q(x)=1-c_1x-\cdots-c_dx^d\in K[x]$, $F=\sum a_nx^n\in K[[x]]$ y $m\ge0$. Con la convención $a_k=0$ para $k<0$, son equivalentes:

1. $QF$ es un polinomio de grado menor que $m$;
2. $a_n=c_1a_{n-1}+c_2a_{n-2}+\cdots+c_da_{n-d}$ para todo $n\ge m$.

En particular, $F$ es racional si y solo si sus coeficientes cumplen, a partir de algún lugar, una recurrencia lineal con coeficientes constantes.

La idea: el coeficiente $n$ del producto $QF$ es exactamente el lado izquierdo de la recurrencia menos el derecho.

**Demostración · [Teorema 3.2](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-racional-recurrencia).** Por la regla del producto, $[x^n](QF)=a_n-c_1a_{n-1}-\cdots-c_da_{n-d}$ para todo $n\ge0$, usando $a_k=0$ si $k<0$. Que $QF$ sea un polinomio de grado menor que $m$ es que esos coeficientes se anulen para todo $n\ge m$, y eso es la recurrencia. Para la última frase: si $F=P/Q$ con $Q(0)=1$, se toma $m=\deg P+1$; y si vale la recurrencia desde $m$, $QF$ es un polinomio $P$ y $F=P/Q$.

∎

De la factorización del denominador sale la forma de los coeficientes. Es el resultado de Matemáticas discretas, que aquí solo se enuncia.

**Proposición 3.3** (la forma de los coeficientes de una serie racional). Si $F=P/Q$ con $Q(x)=\prod_{i=1}^{s}(1-\alpha_ix)^{m_i}$ y los $\alpha_i\in\mathbb C$ distintos, existen polinomios $P_i$ con $\deg P_i<m_i$ tales que $a_n=\sum_{i=1}^sP_i(n)\,\alpha_i^n$ para todo $n>\deg P-\deg Q$.

Los $\alpha_i$ son los inversos de las raíces de $Q$. Para $\frac{1}{1-x-x^2}$ son $\varphi=\frac{1+\sqrt5}{2}$ y $-1/\varphi$, y sale la fórmula de Binet. Las series racionales aparecen cuando un objeto se arma con una memoria finita: palabras de un lenguaje regular, teselados de una tira de ancho fijo. La siguiente sección lo vuelve un método.

## El método de la matriz de transferencia

¿Cuántas palabras de longitud $n$ en el alfabeto $\{0,1\}$ no tienen dos $1$ seguidos? Para escribir una palabra así, letra por letra, basta recordar una cosa: si la última letra fue un $1$. Eso da un **autómata** (*automaton*) con dos estados, $a$ («la última no fue $1$», o la palabra está vacía) y $b$ («la última fue $1$»). Desde $a$ se puede escribir $0$ y quedarse en $a$, o escribir $1$ y pasar a $b$; desde $b$ solo se puede escribir $0$ y volver a $a$. Cada palabra válida es un camino en ese grafo que sale de $a$.

*Diagrama: **Palabras sin «11» como caminos.** El autómata de dos estados, su matriz de adyacencia $A$ y las potencias $A^n$: la suma de la fila de $a$ cuenta las palabras de longitud $n$ y da los números de Fibonacci. A la derecha, las cinco palabras de longitud $3$ como caminos.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-diagrama-1))

**Teorema 3.4** (método de la matriz de transferencia). Sea $D$ un grafo dirigido finito con vértices $1,\dots,k$ (se permiten lazos y aristas repetidas) y $A$ su **matriz de adyacencia** (*adjacency matrix*): $A_{ij}$ es el número de aristas de $i$ a $j$. El número de caminos de longitud $n$ de $i$ a $j$ es $(A^n)_{ij}$, y

$$
\sum_{n\ge0}(A^n)_{ij}\,x^n=\bigl[(I-xA)^{-1}\bigr]_{ij}=(-1)^{i+j}\,\frac{\det(I-xA\,;\,j,i)}{\det(I-xA)},\tag{3.1}
$$

donde $\det(M;j,i)$ es el determinante de $M$ sin la fila $j$ y la columna $i$. En particular, la serie es racional y su denominador divide a $\det(I-xA)$.

La idea: un camino de longitud $n$ es uno de longitud $n-1$ más una arista, que es justo cómo se multiplican matrices; y la serie geométrica de matrices se suma como la de números.

**Demostración · [Teorema 3.4](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-transferencia).** Por inducción en $n$: hay un camino de longitud $0$ de $i$ a $i$ y ninguno a otro vértice, que es $I=A^0$. Un camino de longitud $n$ de $i$ a $j$ se parte en un camino de longitud $n-1$ de $i$ a algún $l$ y una arista de $l$ a $j$, así que su número es $\sum_l(A^{n-1})_{il}A_{lj}=(A^n)_{ij}$.

Ahora en el anillo de matrices $k\times k$ con entradas en $K[[x]]$, la suma $S=\sum_{n\ge0}x^nA^n$ tiene sentido, porque $x^nA^n$ solo aporta a los coeficientes de grado $n$ (convergencia formal, [capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html)). Se cumple $(I-xA)S=S-xAS=I$, porque todos los términos de grado $n\ge1$ se cancelan. El determinante $\det(I-xA)$ tiene término constante $\det I=1$, así que es invertible en $K[[x]]$, la matriz $I-xA$ también lo es y $S=(I-xA)^{-1}$. La fórmula de la entrada $(i,j)$ es la de la matriz adjunta (regla de Cramer).

∎

Para las palabras sin «11», con los estados en el orden $a,b$,

$$
A=\begin{pmatrix}1&1\\1&0\end{pmatrix},\qquad \det(I-xA)=1-x-x^2,\qquad \sum_{n\ge0}\bigl((A^n)_{aa}+(A^n)_{ab}\bigr)x^n=\frac{1+x}{1-x-x^2}.
$$

Los coeficientes son $1,2,3,5,8,13,\dots$: hay $F_{n+2}$ palabras de longitud $n$, con $F_0=0,F_1=1$. El método no depende de que el patrón prohibido sea «11»: para cualquier patrón se construye el autómata que recuerda el prefijo más largo del patrón que la palabra acaba de escribir.

> **Laboratorio interactivo: La matriz de transferencia: dibuja un autómata de palabras sin «11» y mira la matriz, su potencia y los números de Fibonacci**
>
> Escribe el patrón prohibido (de una a cuatro letras $0$ y $1$) y mueve $n$. El laboratorio arma el autómata que recuerda el prefijo del patrón ya escrito, muestra su matriz $A$ y la potencia $A^n$, cuenta las palabras de dos maneras (con la matriz y recorriendo las $2^n$ palabras) y calcula la función generatriz con $\det(I-xA)$.
>
> El estado guarda el prefijo más largo del patrón con que termina la palabra. Una letra que completaría el patrón no tiene flecha: esa palabra se descarta.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-lab-1

Como $\det(I-xA)=x^k\chi_A(1/x)$, con $\chi_A$ el polinomio característico, las raíces del denominador son los inversos de los valores propios, y el crecimiento lo decide el valor propio más grande, real y positivo si $A$ no tiene entradas negativas (Perron-Frobenius, en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html)). Para las palabras sin «11» es $\varphi\approx1{,}618$.

*Diagrama: **El método en cuatro pasos.** De los objetos a los estados (lo que hay que recordar), de los estados a la matriz, de la matriz a $(I-xA)^{-1}$ y de ahí a una función racional. A la derecha, cada paso para los teselados de una tira de $3\times n$ con dominós.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-diagrama-2))

El segundo ejemplo clásico es teselar un rectángulo de $3\times n$ con dominós de $1\times2$, columna por columna. Una columna solo necesita saber qué celdas ya le ocupan los dominós acostados que vienen de atrás: un subconjunto de las tres filas, ocho estados. Completar las celdas libres con dominós de pie o acostados (que asoman a la siguiente) da la matriz de transferencia $T$ de $8\times8$. Los teselados son los caminos de longitud $n$ del estado vacío al vacío, y la entrada $(\varnothing,\varnothing)$ de $(I-xT)^{-1}$ es

$$
\sum_{n\ge0}t_nx^n=\frac{1-x^2}{1-4x^2+x^4}=1+3x^2+11x^4+41x^6+153x^8+571x^{10}+\cdots\tag{3.2}
$$

Los coeficientes impares son cero (el área $3n$ debe ser par) y los pares cumplen $t_n=4t_{n-2}-t_{n-4}$.

*Diagrama: **Los 11 teselados de $3\times4$.** Cada uno es un camino de longitud $4$ del estado vacío al estado vacío en el grafo de los ocho perfiles. Los dominós de pie van en un color y los acostados en otro; la línea punteada marca el único corte vertical por donde algunos teselados se parten en dos de $3\times2$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-diagrama-3))

> **Laboratorio interactivo: Teselar una tira: elige fichas (dominós, monominós, L) y mira la función generatriz racional del número de teselados**
>
> Elige la altura de la tira ($2$ o $3$), las fichas permitidas y el largo $n$. El laboratorio dibuja los teselados uno por uno, los cuenta columna por columna con la matriz de transferencia y muestra la función generatriz racional junto con sus primeros coeficientes.
>
> La fila «matriz» cuenta con la potencia de la matriz de transferencia entre perfiles de columna; la fila «serie» son los coeficientes de la función racional. El resaltado es el n elegido.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-lab-2

### Práctica (en la terminal): La matriz de transferencia de los dominós con SymPy

Vas a construir la matriz $T$ de los ocho perfiles de una columna de altura $3$ y a obtener la función generatriz de los teselados con dominós. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una carpeta `combinatoria-algebraica` con un entorno virtual. Si aún no la tienes, créala con estas líneas; la última instala SymPy, NetworkX y NumPy:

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

1. Guarda este programa como `domino3.py` dentro de `combinatoria-algebraica`. Cada estado es un número de tres bits: el bit $i$ dice si la fila $i$ de la columna ya viene ocupada.

```
"""Teselados de una tira de 3 x n con dominós, por el método de la matriz de transferencia.

Uso: python domino3.py
"""
from sympy import Matrix, eye, factor, series, symbols

x = symbols("x")
ALTO = 3
ESTADOS = 2**ALTO  # qué celdas de la columna ya vienen ocupadas por dominós acostados

def transiciones(ocupadas):
    """Llena una columna que empieza con `ocupadas` y devuelve las columnas siguientes posibles."""
    salidas = []

    def llenar(fila, col, sig):
        if fila == ALTO:
            salidas.append(sig)
        elif col >> fila & 1:
            llenar(fila + 1, col, sig)
        else:
            llenar(fila + 1, col | 1 << fila, sig | 1 << fila)  # dominó acostado
            if fila + 1 < ALTO and not col >> (fila + 1) & 1:  # dominó de pie
                llenar(fila + 2, col | 3 << fila, sig)

    llenar(0, ocupadas, 0)
    return salidas

T = Matrix.zeros(ESTADOS, ESTADOS)
for s in range(ESTADOS):
    for t in transiciones(s):
        T[s, t] += 1
print(T)
print("teselados de 3 x n:", [(T**n)[0, 0] for n in range(11)])
F = factor(((eye(ESTADOS) - x * T).inv())[0, 0])
print("generatriz:", F)
print(series(F, x, 0, 13))
```

2. Córrelo:

```
# Windows
python domino3.py

# macOS y Linux
python3 domino3.py
```

En esta máquina, la salida fue:

```
Matrix([[0, 1, 0, 0, 1, 0, 0, 1], [1, 0, 0, 0, 0, 0, 1, 0], [0, 0, 0, 0, 0, 1, 0, 0], [0, 0, 0, 0, 1, 0, 0, 0], [1, 0, 0, 1, 0, 0, 0, 0], [0, 0, 1, 0, 0, 0, 0, 0], [0, 1, 0, 0, 0, 0, 0, 0], [1, 0, 0, 0, 0, 0, 0, 0]])
teselados de 3 x n: [1, 0, 3, 0, 11, 0, 41, 0, 153, 0, 571]
generatriz: -(x - 1)*(x + 1)/(x**4 - 4*x**2 + 1)
1 + 3*x**2 + 11*x**4 + 41*x**6 + 153*x**8 + 571*x**10 + 2131*x**12 + O(x**13)
```

**Qué observar:** la entrada $(0,0)$ de $T^n$ cuenta los teselados, y la de $(I-xT)^{-1}$ es la función racional $\frac{1-x^2}{1-4x^2+x^4}$ de [(3.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#eq:c03-domino3), aunque $T$ sea de $8\times8$: muchos estados no se alcanzan desde el vacío y los factores sobrantes se cancelan. Cambia `ALTO = 3` por `ALTO = 2` y aparecerá $\frac{1}{1-x-x^2}$, Fibonacci otra vez.

## Funciones algebraicas: Catalan, Motzkin y los caminos de Dyck

Cuando un objeto se arma con otros del mismo tipo, como un árbol con subárboles, la memoria deja de ser finita y la ecuación deja de ser lineal.

**Definición 3.5** (serie algebraica). Una serie $F\in K[[x]]$ es **algebraica** (*algebraic*) si existe un polinomio no nulo $P(x,y)\in K[x,y]$ con $P(x,F(x))=0$. El menor grado en $y$ de un tal $P$ es el **grado** de $F$. Una serie que no es algebraica es **trascendente** (*transcendental*).

Ejemplo: $\sqrt{1-4x}$ es algebraica de grado $2$, porque anula a $y^2-(1-4x)$. Contraejemplo: $e^x=\sum x^n/n!$ es trascendente ([Proposición 3.13](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-exp-no-algebraica)).

Un **camino de Dyck** (*Dyck path*) de semilongitud $n$ es una sucesión de $n$ pasos de subida $U=(1,1)$ y $n$ de bajada $D=(1,-1)$ que va de $(0,0)$ a $(2n,0)$ sin pasar nunca por debajo del eje. Sea $C(x)=\sum C_nx^n$ su serie, con $C_0=1$ por el camino vacío. Un camino no vacío vuelve al eje por primera vez en algún momento; antes de esa **primera vuelta** (*first return*) es $U$, un camino de Dyck levantado un piso, y $D$; después, otro camino de Dyck cualquiera.

*Diagrama: **La descomposición por la primera vuelta.** Todo camino de Dyck no vacío se escribe de una sola manera como $U\,P_1\,D\,P_2$, con $P_1$ y $P_2$ caminos de Dyck. El par $U\ldots D$ aporta un $x$ y cada pieza aporta un factor $C$: de ahí $C=1+xC^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-diagrama-4))

**Proposición 3.6** (la serie de Catalan). La serie de los caminos de Dyck cumple $C=1+xC^2$, así que es algebraica de grado $2$, y

$$
C(x)=\frac{1-\sqrt{1-4x}}{2x},\qquad C_n=\frac{1}{n+1}\binom{2n}{n}.\tag{3.3}
$$

La idea: la descomposición de la figura es una biyección, y la ecuación se resuelve con la fórmula de la cuadrática o, para los coeficientes, con la inversión de Lagrange del capítulo 1.

**Demostración · [Proposición 3.6](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-catalan).** La función $(P_1,P_2)\mapsto U\,P_1\,D\,P_2$ es una biyección entre pares de caminos de Dyck y caminos no vacíos: es inyectiva porque $P_1$ se recupera como lo que hay entre el primer paso y la primera vuelta al eje, y sobreyectiva por la descomposición. La semilongitud aumenta en $1$, así que $C=1+xC\cdot C$.

De $xC^2-C+1=0$ salen dos candidatas, $\frac{1\pm\sqrt{1-4x}}{2x}$. Con el signo $+$ el numerador tiene término constante $2$ y la división por $x$ no da una serie; con el signo $-$ el numerador es $1-(1-2x-\cdots)=2x+\cdots$, divisible por $x$. Para los coeficientes, $B=C-1$ cumple $B=x(1+B)^2$, que es la forma $B=x\varphi(B)$ con $\varphi(t)=(1+t)^2$. La inversión de Lagrange ([capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html)) da, para $n\ge1$,

$$
[x^n]B=\frac1n[t^{n-1}](1+t)^{2n}=\frac1n\binom{2n}{n-1}=\frac{1}{n+1}\binom{2n}{n}.
$$

∎

Los números $1,1,2,5,14,42,132,429,1430,\dots$ son los **números de Catalan** (*Catalan numbers*). También cuentan árboles binarios con $n$ nodos internos, paréntesis balanceados y triangulaciones de un polígono de $n+2$ lados, siempre con la misma ecuación.

Si además se permite un paso plano $H=(1,0)$, salen los **caminos de Motzkin** (*Motzkin paths*) de longitud $n$: de $(0,0)$ a $(n,0)$ con pasos $U$, $D$, $H$, sin bajar del eje. Ahora se mira el primer paso. Si es $H$, lo que sigue es un camino de Motzkin de longitud $n-1$; si es $U$, el camino es $U\,P_1\,D\,P_2$ como antes. Con $M(x)=\sum M_nx^n$,

$$
M=1+xM+x^2M^2,\qquad M(x)=\frac{1-x-\sqrt{1-2x-3x^2}}{2x^2},\tag{3.4}
$$

y los **números de Motzkin** (*Motzkin numbers*) son $1,1,2,4,9,21,51,127,323,835,\dots$ (la sucesión A001006 de la enciclopedia de sucesiones en línea, la **OEIS**, *On-Line Encyclopedia of Integer Sequences*).

*Diagrama: **Los 9 caminos de Motzkin de longitud 4, por su primer paso.** Los $4$ que empiezan con un paso plano son el término $xM$: tras el paso queda un camino de longitud $3$, y hay $M_3=4$. Los $5$ que empiezan subiendo son el término $x^2M^2$: $M_0M_2+M_1M_1+M_2M_0=2+1+2$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-diagrama-5))

> **Laboratorio interactivo: Caminos de Motzkin y de Dyck: dibuja caminos con pasos arriba, abajo y planos y mira la ecuación algebraica de su serie**
>
> Arma un camino paso a paso con los botones (o recorre todos los de una longitud). El laboratorio avisa si el camino es de Dyck, de Motzkin o ninguno, colorea su descomposición por el primer paso y señala qué término de la ecuación lo cuenta; la tabla compara el conteo con los coeficientes que salen de iterar la ecuación.
>
> «Caminos» cuenta recorriéndolos todos; «serie» son los coeficientes que salen de iterar la ecuación de arriba. Los caminos de Dyck de longitud 2m son los C_m.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-lab-3

Las series algebraicas son las de las **gramáticas libres de contexto** (*context-free grammars*) no ambiguas: el teorema de Chomsky-Schützenberger dice que, si una gramática así genera un lenguaje, la serie que cuenta sus palabras por longitud es algebraica. Los caminos de Dyck son el lenguaje de los paréntesis balanceados, con la gramática $S\to\varepsilon\mid(S)S$, que es literalmente $C=1+xC^2$.

## Funciones D-finitas y sucesiones P-recursivas

El tercer escalón abandona las ecuaciones polinomiales y pide solo una ecuación diferencial lineal. La derivada de una serie formal es la del [capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html): $F'=\sum na_nx^{n-1}$.

**Definición 3.7** (serie D-finita). Una serie $F\in K[[x]]$ es **D-finita** (*D-finite*, también llamada **holonómica**, *holonomic*) si existen polinomios $q_0,\dots,q_r\in K[x]$, no todos nulos, con

$$
q_r(x)F^{(r)}+\cdots+q_1(x)F'+q_0(x)F=0.
$$

Ejemplo: $e^x$ cumple $F'-F=0$. Un ejemplo más raro: $F=\sum_{n\ge0}n!\,x^n$, que no converge en ningún punto distinto de $0$, cumple $x^2F'+(x-1)F+1=0$ (compara el coeficiente de $x^n$ a cada lado) y, derivando una vez para quitar el $1$, la ecuación homogénea $x^2F''+(3x-1)F'+F=0$. Las series D-finitas no necesitan converger. Contraejemplo: la serie de las particiones $\prod_{k\ge1}\frac{1}{1-x^k}$ del [capítulo 4](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html) no es D-finita ([Teorema 3.15](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-singularidades)).

**Definición 3.8** (sucesión P-recursiva). Una sucesión $(a_n)_{n\ge0}$ de $K$ es **P-recursiva** (*P-recursive*) si existen polinomios $p_0,\dots,p_r\in K[n]$, con $p_r\ne0$, tales que

$$
p_r(n)\,a_{n+r}+p_{r-1}(n)\,a_{n+r-1}+\cdots+p_0(n)\,a_n=0\quad\text{para todo }n\ge0.
$$

Ejemplos: $a_n=n!$ cumple $a_{n+1}-(n+1)a_n=0$; los números de Catalan cumplen $(n+2)C_{n+1}-(4n+2)C_n=0$, que sale de dividir $C_{n+1}$ entre $C_n$ con la fórmula [(3.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#eq:c03-catalan); los de Motzkin, $(n+4)M_{n+2}-(2n+5)M_{n+1}-3(n+1)M_n=0$. Si una recurrencia vale solo desde algún $n_0$, se multiplica por $n(n-1)\cdots(n-n_0+1)$ y pasa a valer para todo $n$. Contraejemplo: $a_n=2^{2^n}$, porque despejando $a_{n+r}$ se ve que una sucesión P-recursiva crece a lo sumo como $(n!)^cK^n$. Que una serie D-finita y una sucesión P-recursiva son la misma cosa vista de dos lados es un teorema de Stanley (1980).

**Teorema 3.9** (D-finita si y solo si P-recursiva). Una serie $F=\sum a_nx^n$ es D-finita si y solo si la sucesión $(a_n)$ es P-recursiva.

La idea: multiplicar por $x$ corre los índices y derivar multiplica por $n$ y los corre; así una ecuación diferencial con coeficientes polinomiales, leída coeficiente por coeficiente, es una recurrencia con coeficientes polinomiales, y al revés con el operador $\theta=x\frac{d}{dx}$.

**Demostración · [Teorema 3.9](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-dfinita-precursiva).** Escribimos $u^{\overline i}=u(u+1)\cdots(u+i-1)$ (con $u^{\overline0}=1$) y usamos $a_m=0$ para $m<0$.

($\Rightarrow$) Como $F^{(i)}=\sum_m(m+1)^{\overline i}a_{m+i}x^m$, el coeficiente de $x^n$ en $x^jF^{(i)}$ es $(n-j+1)^{\overline i}\,a_{n-j+i}$ para todo $n\ge0$: si $n<j$ y el índice $n-j+i$ no es negativo, el producto $(n-j+1)^{\overline i}$ contiene el factor $0$. Sea $\sum_iq_iF^{(i)}=0$ con $q_i=\sum_jc_{ij}x^j$. Agrupando por $k=i-j$, el coeficiente de $x^n$ da

$$
\sum_kP_k(n)\,a_{n+k}=0,\qquad P_k(n)=\sum_ic_{i,i-k}\,(n-i+k+1)^{\overline i}.
$$

En $P_k$, el sumando de índice $i$ es un polinomio de grado exactamente $i$ si $c_{i,i-k}\ne0$; como los grados son distintos, $P_k\ne0$ en cuanto algún $c_{i,i-k}\ne0$. Sean $k_0<k_1$ el menor y el mayor $k$ con $P_k\ne0$ (si son iguales, $P_{k_0}(n)a_{n+k_0}=0$ y $a_n=0$ para $n$ grande, que también es P-recursiva). Cambiando $n$ por $n-k_0$ queda una recurrencia de orden $k_1-k_0$ con coeficiente principal $P_{k_1}(n-k_0)\ne0$, válida para todo $n\ge\max(0,k_0)$; se arregla para los primeros $n$ como se dijo antes de la definición.

($\Leftarrow$) Sea $\sum_{k=0}^rp_k(n)a_{n+k}=0$ con $p_r\ne0$. El operador $\theta G=xG'$ cumple $\theta\sum b_nx^n=\sum nb_nx^n$, así que $\sum_np(n)b_nx^n=p(\theta)G$. Sea $F_k=\sum_na_{n+k}x^n$; entonces $x^kF_k=F-R_k$ con $R_k=a_0+\cdots+a_{k-1}x^{k-1}$, y la recurrencia dice $\sum_kp_k(\theta)F_k=0$. De $\theta(x^mG)=x^m(\theta+m)G$ sale $x^mp(\theta)G=p(\theta-m)(x^mG)$, y multiplicando por $x^r$:

$$
0=\sum_kx^{r-k}\,p_k(\theta-k)\bigl(x^kF_k\bigr)=LF-S,\qquad L=\sum_{k=0}^rx^{r-k}p_k(\theta-k),\quad S=\sum_kx^{r-k}p_k(\theta-k)R_k.
$$

$\theta$ lleva polinomios en polinomios, así que $S$ es un polinomio, digamos de grado $s$. Expandiendo $\theta^j$, $L$ es un operador diferencial con coeficientes polinomiales. Si $k'$ es el menor $k$ con $p_k\ne0$, $L(x^m)$ tiene grado $m+r-k'$ con coeficiente principal $p_{k'}(m-k')$, que no se anula para $m$ grande; entonces para esos $m$, $\frac{d^{s+1}}{dx^{s+1}}L(x^m)\ne0$. El operador $\frac{d^{s+1}}{dx^{s+1}}L$ no es nulo, tiene coeficientes polinomiales y anula a $F$, porque $\frac{d^{s+1}}{dx^{s+1}}(LF)=\frac{d^{s+1}}{dx^{s+1}}S=0$.

∎

Con la recurrencia, $n$ términos cuestan del orden de $n$ operaciones, sin expandir la serie. Y se puede «adivinar»: con bastantes términos, los coeficientes de los $p_k$ son las incógnitas de un sistema lineal homogéneo, y una solución que sobrevive a los términos de sobra es una recurrencia casi segura (después se demuestra).

> **Laboratorio interactivo: Adivinar la ecuación: da los primeros términos de una sucesión y el laboratorio busca una recurrencia P-recursiva que los produzca**
>
> Elige una sucesión de la lista o escribe tus términos, y fija el orden $r$ y el grado $d$ de la recurrencia buscada. El laboratorio arma el sistema lineal con fracciones exactas, busca su núcleo, muestra la recurrencia que encontró y la comprueba con los términos que no usó.
>
> Las incógnitas son los coeficientes de los polinomios p_k(n); cada término da una ecuación lineal. Se resuelve con fracciones exactas, se buscan primero el orden y el grado más chicos y se reservan los cuatro últimos términos para comprobar.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-lab-5

### Práctica (en la terminal): De la ecuación de Motzkin a su recurrencia

Vas a calcular los números de Motzkin a partir de $M=1+xM+x^2M^2$ y a encontrar, con álgebra lineal, la recurrencia $(n+2)M_n=(2n+1)M_{n-1}+3(n-1)M_{n-2}$. Usa la carpeta `combinatoria-algebraica` y su entorno de la práctica anterior.

1. Guarda este programa como `motzkin.py`:

```
"""Motzkin: de la ecuación algebraica M = 1 + xM + x²M² a una recurrencia P-recursiva.

Uso: python motzkin.py
"""
from sympy import Matrix, O, factor, symbols

x, n = symbols("x n")
N = 20  # términos que se calculan

# 1. Los términos, por iteración de punto fijo truncada: M <- 1 + xM + x²M²
M = 1
for _ in range(N):
    M = (1 + x * M + x**2 * M**2 + O(x**N)).expand().removeO()
m = [M.coeff(x, k) for k in range(N)]
print("M_n:", m[:12])

# 2. Buscar (a0 + a1·n)·M_n + (b0 + b1·n)·M_(n-1) + (c0 + c1·n)·M_(n-2) = 0
filas = [[t * k**j for t in (m[k], m[k - 1], m[k - 2]) for j in range(2)] for k in range(2, N)]
nucleo = Matrix(filas).nullspace()
print("soluciones independientes:", len(nucleo))
v = nucleo[0] / nucleo[0][1]  # normaliza: el coeficiente de n·M_n vale 1
p0, p1, p2 = (factor(v[2 * i] + v[2 * i + 1] * n) for i in range(3))
print(f"({p0})*M_n + ({p1})*M_(n-1) + ({p2})*M_(n-2) = 0")

# 3. Usar la recurrencia más allá de los términos con que se ajustó
R = [1, 1]
for k in range(2, 40):
    R.append(((2 * k + 1) * R[-1] + 3 * (k - 1) * R[-2]) // (k + 2))
print("coinciden los 20 primeros:", R[:N] == m)
print("M_39 por la recurrencia:", R[39])
```

2. Córrelo:

```
# Windows
python motzkin.py

# macOS y Linux
python3 motzkin.py
```

En esta máquina, la salida fue:

```
M_n: [1, 1, 2, 4, 9, 21, 51, 127, 323, 835, 2188, 5798]
soluciones independientes: 1
(n + 2)*M_n + (-2*n - 1)*M_(n-1) + (-3*(n - 1))*M_(n-2) = 0
coinciden los 20 primeros: True
M_39 por la recurrencia: 22944749046030949
```

**Qué observar:** el sistema de $18$ ecuaciones y $6$ incógnitas tiene un núcleo de dimensión exactamente $1$: la recurrencia de orden $2$ y grado $1$ es única salvo un factor, y es la del temario. La ecuación algebraica implica una recurrencia con coeficientes polinomiales, como garantizan [Teorema 3.11](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-algebraica-dfinita) y [Teorema 3.9](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-dfinita-precursiva). La recurrencia, además, calcula $M_{39}$ con unas pocas multiplicaciones, sin expandir ninguna serie.

## Las tres clases: racional ⊂ algebraica ⊂ D-finita

El primer escalón es inmediato.

**Proposición 3.10** (toda racional es algebraica). Si $F=P/Q$ es racional, $F$ es algebraica de grado $1$.

**Demostración · [Proposición 3.10](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-racional-algebraica).** $F$ anula al polinomio $Q(x)\,y-P(x)$, que no es nulo porque $Q\ne0$.

∎

El segundo escalón es un resultado que se remonta a Abel y que Comtet volvió un método de cálculo en 1964.

**Teorema 3.11** (toda algebraica es D-finita). Si $F\in K[[x]]$ es algebraica de grado $d$, existen polinomios $q_0,\dots,q_d$, no todos nulos, con $\sum_{i=0}^dq_iF^{(i)}=0$. En particular, $F$ es D-finita y sus coeficientes son P-recursivos.

La idea: todas las derivadas de $F$ viven en un mismo espacio vectorial de dimensión $d$ sobre las funciones racionales, y $d+1$ vectores en un espacio de dimensión $d$ son dependientes.

**Demostración · [Teorema 3.11](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-algebraica-dfinita).** Trabajamos en el cuerpo $K((x))$ de las series de Laurent formales, que contiene a $K(x)$ y a $K[[x]]$, donde la derivada cumple las reglas del producto y del cociente. Sea $P(x,y)$ un polinomio de grado $d$ en $y$ con $P(x,F)=0$, de grado mínimo; dividiendo por su coeficiente principal se puede ver como polinomio mónico en $y$ con coeficientes en $K(x)$, y por la minimalidad es irreducible. Entonces $V=K(x)[F]=K(x)+K(x)F+\cdots+K(x)F^{d-1}$ es un cuerpo y un espacio vectorial de dimensión $d$ sobre $K(x)$.

Derivando $P(x,F(x))=0$ con la regla de la cadena: $P_x(x,F)+P_y(x,F)\,F'=0$, donde $P_x$ y $P_y$ son las derivadas parciales. $P_y$ tiene grado $d-1$ en $y$ y no es nulo (su coeficiente principal es $d\ne0$, por la característica cero), así que por la minimalidad de $d$, $P_y(x,F)\ne0$, y $F'=-P_x(x,F)/P_y(x,F)\in V$. Como $V$ es un cuerpo que contiene a $F'$ y a $K(x)$, y la derivada de un polinomio en $F$ con coeficientes en $K(x)$ es otro polinomio en $F$ y $F'$, $V$ es cerrado por derivación: $F,F',\dots,F^{(d)}$ están todas en $V$. Son $d+1$ elementos de un espacio de dimensión $d$, así que hay $r_0,\dots,r_d\in K(x)$ no todos nulos con $\sum r_iF^{(i)}=0$. Multiplicando por un denominador común, los coeficientes son polinomios. La última frase es [Teorema 3.9](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-dfinita-precursiva).

∎

Para Catalan, $d=2$ y en realidad basta el orden $1$: $x(1-4x)C'+(1-2x)C=1$, y derivando una vez se obtiene una ecuación homogénea. De ahí sale $(n+2)C_{n+1}=(4n+2)C_n$.

*Diagrama: **Por qué toda algebraica es D-finita.** De la ecuación polinomial a la derivada implícita, de ahí a que las derivadas viven en un espacio de dimensión $d$ y de ahí a la dependencia lineal. A la derecha, cada paso para la serie de Catalan.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-diagrama-6))

Las inclusiones son estrictas, como muestran dos ejemplos.

**Proposición 3.12** (la raíz cuadrada no es racional). $\sqrt{1-4x}$ no es racional. Por tanto la serie de Catalan $C$ es algebraica y no racional.

**Demostración · [Proposición 3.12](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-raiz-no-racional).** Supón $\sqrt{1-4x}=P/Q$ con $P,Q$ polinomios sin factores comunes. Entonces $P^2=(1-4x)Q^2$. El polinomio $1-4x$ es irreducible y divide a $P^2$, luego divide a $P$; entonces $(1-4x)^2$ divide a $P^2=(1-4x)Q^2$, y $1-4x$ divide a $Q^2$, luego a $Q$. Eso contradice que no tuvieran factores comunes. Si $C$ fuera racional, también lo sería $\sqrt{1-4x}=1-2xC$.

∎

**Proposición 3.13** (la exponencial es trascendente). $e^x$ es D-finita pero no algebraica.

La idea: si $e^x$ cumpliera una ecuación polinomial de grado mínimo, derivarla daría otra de grado menor, salvo que el término independiente cumpla $p'=dp$, cosa que ninguna función racional no nula hace.

**Demostración · [Proposición 3.13](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-exp-no-algebraica).** Es D-finita por $F'-F=0$. Sea $E=e^x$ y supón que $y^d+p_{d-1}y^{d-1}+\cdots+p_0$, con $p_i\in K(x)$ y $d\ge1$ mínimo, se anula en $E$. Como $E'=E$, derivar da $dE^d+\sum_{i<d}(p_i'+ip_i)E^i=0$. Restando $d$ veces la ecuación original queda $\sum_{i<d}(p_i'+(i-d)p_i)E^i=0$, de grado menor que $d$: por la minimalidad, todos sus coeficientes son cero, y en particular $p_0'=d\,p_0$. Si $p_0=A/B\ne0$ con $A,B$ polinomios sin factores comunes, $\frac{p_0'}{p_0}=\frac{A'B-AB'}{AB}$ es una fracción cuyo numerador tiene grado menor que el denominador, así que no puede ser la constante $d\ne0$. Entonces $p_0=0$; si $d=1$ eso dice $E=0$, absurdo, y si $d>1$, dividiendo por $E\ne0$ en el cuerpo $K((x))$ queda una ecuación de grado $d-1$, contra la minimalidad.

∎

Por encima de las D-finitas están casi todas las series, por una razón de conteo y otra analítica.

**Observación 3.14** (casi ninguna serie es D-finita). Una sucesión P-recursiva de números racionales queda determinada por los coeficientes de su recurrencia y por un número finito de valores iniciales (los $n$ donde $p_r$ se anula agregan solo finitos valores más). Eso es una cantidad finita de datos racionales, así que hay una cantidad numerable de series D-finitas en $\mathbb Q[[x]]$, mientras que $\mathbb Q[[x]]$ no es numerable.

**Teorema 3.15** (una D-finita tiene finitas singularidades). Si $F\in\mathbb C[[x]]$ es D-finita, tiene radio de convergencia positivo y cumple $\sum_{i=0}^rq_iF^{(i)}=0$ con $q_r\ne0$, entonces $F$ se extiende analíticamente a lo largo de cualquier camino del plano que evite las raíces de $q_r$. En particular, solo puede tener un número finito de singularidades.

Este teorema de la teoría de ecuaciones diferenciales en el plano complejo se usa sin demostración. Sus consecuencias son fuertes: la serie de las particiones $\prod_k(1-x^k)^{-1}$ explota al acercarse a cada raíz de la unidad, que son infinitas, así que no es D-finita y el número de particiones $p(n)$ no es P-recursivo. Lo mismo $\sec x=1/\cos x$, con polos en todos los $\frac\pi2+k\pi$, aunque $\cos x$ sí es D-finita ($F''+F=0$).

*Diagrama: **La escalera de las tres clases.** Regiones encajadas: racionales dentro de algebraicas dentro de D-finitas dentro de todas las series. En cada región, ejemplos que no pertenecen a la de adentro: $\frac{1+x}{1-x-x^2}$; Catalan, Motzkin y $\sqrt{1-4x}$; $e^x$, $\sum n!x^n$ y $\sum C_n^2x^n$; afuera, las particiones y $\sec x$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-diagrama-7))

Las tres clases se comportan distinto con las operaciones. El **producto de Hadamard** (*Hadamard product*) de dos series es $\sum a_nb_nx^n$, el producto coeficiente a coeficiente.

| Operación | Racionales | Algebraicas | D-finitas |
|---|---|---|---|
| Suma y producto | sí | sí | sí |
| Inversa $1/F$ (con $F(0)\ne0$) | sí | sí | no ($\sec x$) |
| Producto de Hadamard | sí | no | sí |
| Derivada | sí | sí | sí |

Las cerraduras de las D-finitas son teoremas de Stanley (1980); la de la suma es un ejercicio. El ejemplo que separa en la fila de Hadamard es $\sum C_n^2x^n$: es D-finita, pero no algebraica, porque sus coeficientes crecen como $\frac{16^n}{\pi n^3}$ y un teorema de Flajolet prohíbe en las series algebraicas un exponente entero negativo como ese $n^{-3}$.

## De la singularidad a la asintótica: polos, raíces cuadradas y el exponente −3/2

Para saber cómo crecen los coeficientes conviene, cuando se puede, mirar las series como funciones de una variable compleja. Si los coeficientes son números complejos y la serie converge en un disco $|x|<\rho$ de radio máximo, ese **radio de convergencia** (*radius of convergence*) cumple $\limsup|a_n|^{1/n}=1/\rho$, y $\rho$ es la distancia del origen a la **singularidad** (*singularity*) más cercana de la función. Cuando los coeficientes no son negativos, el teorema de Pringsheim agrega que el punto $x=\rho$ mismo es una singularidad, la **dominante** (*dominant singularity*).

> **Imagínalo así.** Una serie es como un vidrio que se puede estirar desde el centro hasta encontrar la primera grieta. Qué tan lejos está la grieta dice qué tan rápido crecen los números (la base exponencial $1/\rho$), y la forma de la grieta (un polo, una raíz cuadrada) dice la corrección polinomial que los acompaña.

Así, la regla general es $a_n\approx\rho^{-n}\,\theta(n)$, con un factor $\theta(n)$ subexponencial que depende del tipo de singularidad. Para las racionales, el factor sale de las fracciones parciales.

**Proposición 3.16** (un polo simple dominante). Sea $F=P/Q$ racional, en forma reducida, y supón que $Q$ tiene una única raíz $\rho$ de módulo mínimo y que es simple. Entonces

$$
a_n\sim C\rho^{-n},\qquad C=-\frac{P(\rho)}{\rho\,Q'(\rho)}.\tag{3.5}
$$

**Demostración · [Proposición 3.16](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-polo).** Por fracciones parciales, $F=\frac{C}{1-x/\rho}+G$, con $G$ racional y sin polos en $|x|\le|\rho|$. Por [Proposición 3.3](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-cuasipolinomio), los coeficientes de $G$ son sumas de términos $P_i(n)\alpha_i^n$ con $|\alpha_i|<1/|\rho|$, así que $[x^n]G/\rho^{-n}\to0$, mientras $[x^n]\frac{C}{1-x/\rho}=C\rho^{-n}$. La constante es $C=\lim_{x\to\rho}(1-x/\rho)F(x)=P(\rho)\lim_{x\to\rho}\frac{1-x/\rho}{Q(x)-Q(\rho)}=-\frac{P(\rho)}{\rho\,Q'(\rho)}$.

∎

Para las palabras sin «11», $P=1+x$, $Q=1-x-x^2$, $\rho=1/\varphi\approx0{,}618$ y $Q'(\rho)=-1-2\rho=-\sqrt5$. Sale $C=\varphi^2/\sqrt5\approx1{,}1708$ y $a_n\approx1{,}1708\cdot\varphi^n$; para $n=10$ da $144{,}001$, y el valor exacto es $F_{12}=144$. Un polo de orden $m$ da, del mismo modo, un factor $n^{m-1}$.

Las algebraicas que vienen de árboles tienen otro tipo de grieta: la raíz cuadrada. Para Catalan la singularidad está en $\rho=\frac14$, donde $\sqrt{1-4x}$ se anula; para Motzkin, $1-2x-3x^2=(1-3x)(1+x)$ y la dominante es $\rho=\frac13$. El resultado general es parte del **análisis de singularidades** (*singularity analysis*) de Flajolet y Odlyzko, y aquí se enuncia en una mirada.

**Teorema 3.17** (la raíz cuadrada y el exponente −3/2). Sea $F$ analítica en un disco algo mayor que $|x|<\rho$ salvo en una ranura que sale de $\rho$ hacia afuera, con única singularidad en $\rho$, y supón que cerca de $\rho$

$$
F(x)=A-B\sqrt{1-x/\rho}+O(1-x/\rho).
$$

Entonces

$$
a_n\sim\frac{B}{2\sqrt\pi}\,\rho^{-n}\,n^{-3/2}.\tag{3.6}
$$

El $-\tfrac32$ viene de la propia raíz: por la serie binomial, $[x^n]\sqrt{1-x}=-\frac{1}{2n-1}\binom{2n}{n}4^{-n}$, y con $\binom{2n}{n}\sim4^n/\sqrt{\pi n}$ eso es $\sim-\frac{1}{2\sqrt\pi}n^{-3/2}$. El teorema dice que el resto del desarrollo no cambia el término principal. En general, $(1-x/\rho)^{-\alpha}$ aporta $\rho^{-n}n^{\alpha-1}/\Gamma(\alpha)$ (la tabla de abajo).

**Ejemplo 3.18** (Catalan y Motzkin). Cerca de $x=\frac14$, $\frac1{2x}\approx2$ y $C(x)\approx2-2\sqrt{1-4x}$: $B=2$ y $C_n\sim\frac{4^n}{\sqrt\pi\,n^{3/2}}$. El cociente entre $C_n$ y esa aproximación vale $0{,}898$ en $n=10$, $0{,}978$ en $n=50$ y $0{,}994$ en $n=200$. Para Motzkin, cerca de $x=\frac13$, $\sqrt{(1-3x)(1+x)}\approx\sqrt{4/3}\sqrt{1-3x}$ y $\frac{1}{2x^2}\approx\frac92$, así que $B=\frac92\cdot\frac{2}{\sqrt3}=3\sqrt3$ y $M_n\sim\frac{3\sqrt3}{2\sqrt\pi}\,3^nn^{-3/2}\approx1{,}4658\cdot3^nn^{-3/2}$, con cocientes $0{,}80$, $0{,}953$ y $0{,}988$ en $n=10,50,200$.

*Diagrama: **Las grietas en el plano complejo.** Para tres series, sus singularidades y el círculo de radio $\rho$ que pasa por la dominante: $\frac{1+x}{1-x-x^2}$ con polos en $0{,}618$ y $-1{,}618$; Catalan con la raíz en $\frac14$; Motzkin con raíces en $\frac13$ y en $-1$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-diagrama-8))

*Diagrama: **Tipo de singularidad y forma de los coeficientes.** Cada fila: la forma local de la serie cerca de $\rho$, el factor que aporta, un ejemplo y su asintótica. El exponente de $n$ sale del tipo de grieta; la base $\rho^{-1}$, de su posición.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-diagrama-9))

*Diagrama: **La asintótica en números.** El cociente entre el valor exacto y la aproximación, para Catalan y Motzkin, de $n=1$ a $n=60$. Las dos curvas suben hacia $1$, la de Motzkin más despacio: sus correcciones de orden $1/n$ son más grandes.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-diagrama-10))

El $n^{-3/2}$ es casi universal en los árboles: toda familia de árboles definida por $T=x\varphi(T)$, como en la inversión de Lagrange, con $\varphi$ razonable, tiene una singularidad de raíz cuadrada y coeficientes $\sim c\,\rho^{-n}n^{-3/2}$ (Meir y Moon). Por eso el mismo exponente aparece en árboles binarios, en caminos de Motzkin y en las estructuras secundarias del **ARN** (ácido ribonucleico, *RNA*).

> **Laboratorio interactivo: La singularidad dominante: mueve los parámetros y mira cómo la singularidad más cercana al origen fija el crecimiento**
>
> Elige una familia: la racional $1/(1-ax-bx^2)$ o la algebraica de los caminos de Motzkin con $c$ colores de paso plano, $M=1+cxM+x^2M^2$. Mueve los parámetros: el plano complejo muestra las singularidades y el círculo de radio $\rho$, y la gráfica de la derecha muestra cómo el cociente $a_n/a_{n-1}$ se acerca a $1/\rho$ y, en la algebraica, cómo $a_n\rho^nn^{3/2}$ se estabiliza.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#03-lab-4

> **En la práctica.** **Programas que reconocen y usan estas clases.** El paquete **gfun** de Maple (Salvy y Zimmermann, 1994) y **ore_algebra** de SageMath (Kauers, Jaroschek y Johansson) adivinan recurrencias y ecuaciones diferenciales a partir de términos y pasan de una a otra; en SymPy, `sympy.holonomic` hace lo mismo con expresiones y `sequence(...).find_linear_recurrence` busca recurrencias con coeficientes constantes. La matriz de transferencia cuenta las palabras que acepta un autómata (lenguajes regulares), resuelve el modelo de Ising unidimensional y los modelos de dímeros de la física estadística, y mide la capacidad de los códigos con restricciones que usan discos y memorias. Las series algebraicas cuentan estructuras secundarias del ARN (Waterman, 1978) y los árboles del análisis de algoritmos. El algoritmo de Zeilberger, que demuestra identidades con sumatorias por computadora, trabaja con sucesiones P-recursivas.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Cuenta las palabras de longitud $n$ en el alfabeto $\{a,b,c\}$ que no tienen dos $a$ seguidas, con el método de la matriz de transferencia. Da la función generatriz y los primeros cinco términos.

**Pista.** Usa dos estados: «la última letra no fue $a$» (el inicial) y «la última fue $a$». Desde el primero hay dos letras que no cambian de estado.

**Solución.** Con los estados $N$ («la última no fue $a$») y $A$, la matriz es $\begin{pmatrix}2&1\\2&0\end{pmatrix}$ y $\det(I-xA)=1-2x-2x^2$. La fila de $N$ de la adjunta es $(1,\ x)$, así que la serie es $\frac{1+x}{1-2x-2x^2}=1+3x+8x^2+22x^3+60x^4+\cdots$. Comprobación: de las $9$ palabras de longitud $2$ solo $aa$ sobra.

**Ejercicio 3.2** ★☆☆. Comprueba que $F=\sum_{n\ge0}n!\,x^n$ cumple $x^2F'+(x-1)F+1=0$ y deduce de esta ecuación la recurrencia $a_n=n\,a_{n-1}$.

**Pista.** Calcula el coeficiente de $x^n$ en cada término: $[x^n]x^2F'=(n-1)a_{n-1}$ y $[x^n]xF=a_{n-1}$.

**Solución.** Para $n\ge1$ el coeficiente de $x^n$ es $(n-1)a_{n-1}+a_{n-1}-a_n=na_{n-1}-a_n$, y para $n=0$ es $1-a_0$. Que todos se anulen es exactamente $a_0=1$ y $a_n=na_{n-1}$, que cumple $n!$.

**Ejercicio 3.3** ★★☆. Demuestra que el número de triangulaciones de un polígono convexo de $n+2$ lados (con diagonales que no se cruzan) es $C_n$, encontrando una descomposición que dé $T=1+xT^2$.

**Pista.** Fija un lado del polígono. En toda triangulación hay exactamente un triángulo que lo contiene; su tercer vértice parte el resto en dos polígonos más chicos.

**Solución.** Sea $t_n$ el número de triangulaciones del polígono de $n+2$ lados, con $t_0=1$ (un segmento). Si el tercer vértice del triángulo del lado fijo deja $i+1$ lados de un lado y $j+1$ del otro, con $i+j=n-1$, quedan dos polígonos de $i+2$ y $j+2$ lados que se triangulan por separado: $t_n=\sum_{i+j=n-1}t_it_j$, es decir, $T=1+xT^2$. Esa ecuación determina los coeficientes uno a uno, así que $t_n=C_n$.

**Ejercicio 3.4** ★★☆. Prueba que $[x^n]\sqrt{1-x}=-\frac{1}{2n-1}\binom{2n}{n}4^{-n}$ para $n\ge0$ y deduce de nuevo la fórmula $C_n=\frac{1}{n+1}\binom{2n}{n}$ a partir de [(3.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#eq:c03-catalan).

**Pista.** $[x^n](1-x)^{1/2}=(-1)^n\binom{1/2}{n}$. Escribe $\binom{1/2}{n}=\frac{\frac12(\frac12-1)\cdots(\frac12-n+1)}{n!}$ y saca los factores $\frac12$.

**Solución.** $\binom{1/2}{n}(-1)^n=-\frac{1\cdot1\cdot3\cdot5\cdots(2n-3)}{2^nn!}$ para $n\ge1$. Como $1\cdot3\cdots(2n-3)=\frac{(2n-2)!}{2^{n-1}(n-1)!}$, el coeficiente es $-\frac{(2n-2)!}{2^{2n-1}n!(n-1)!}=-\frac{1}{2n-1}\binom{2n}{n}4^{-n}$ (multiplica arriba y abajo por $2n(2n-1)$). Entonces $[x^{n+1}]\sqrt{1-4x}=-\frac{1}{2n+1}\binom{2n+2}{n+1}$ y $C_n=-\frac12[x^{n+1}]\sqrt{1-4x}=\frac{1}{2(2n+1)}\binom{2n+2}{n+1}=\frac{1}{n+1}\binom{2n}{n}$.

**Ejercicio 3.5** ★★☆. Los caminos de Motzkin con $c$ colores de paso plano tienen serie $M_c=1+cxM_c+x^2M_c^2$. Resuelve la ecuación, encuentra la singularidad dominante para $c\ge1$ y la base exponencial del crecimiento. ¿Qué pasa con $c=0$?

**Pista.** El discriminante es $(1-cx)^2-4x^2=(1-(c+2)x)(1-(c-2)x)$.

**Solución.** $M_c=\frac{1-cx-\sqrt{(1-(c+2)x)(1-(c-2)x)}}{2x^2}$. Las raíces del discriminante son $\frac{1}{c+2}$ y $\frac{1}{c-2}$ (esta última no existe si $c=2$); para $c\ge1$ la más cercana al origen es $\rho=\frac{1}{c+2}$, así que $[x^n]M_c$ crece como $(c+2)^n$ por una potencia $n^{-3/2}$. Con $c=0$ quedan los caminos de Dyck contados por longitud: hay dos singularidades de igual módulo, $\pm\frac12$, y los coeficientes impares son cero; esa oscilación es lo que dos singularidades dominantes producen.

**Ejercicio 3.6** ★★☆. Partiendo de $(n+2)C_{n+1}=(4n+2)C_n$, encuentra una ecuación diferencial para $C(x)$ y comprueba que coincide con $x(1-4x)C'+(1-2x)C=1$.

**Pista.** Multiplica por $x^{n+1}$ y suma sobre $n\ge0$. Usa $\sum(n+1)C_{n+1}x^{n+1}=xC'$ y $\sum nC_nx^{n+1}=x^2C'$.

**Solución.** $\sum_{n\ge0}(n+2)C_{n+1}x^{n+1}=xC'+(C-1)$ y $\sum_{n\ge0}(4n+2)C_nx^{n+1}=4x^2C'+2xC$. Igualando, $xC'+C-1=4x^2C'+2xC$, es decir, $x(1-4x)C'+(1-2x)C=1$.

**Ejercicio 3.7** ★★★. Demuestra que la suma de dos series D-finitas es D-finita.

**Pista.** Si $F$ cumple una ecuación de orden $r$ con $q_r\ne0$, todas sus derivadas están en el espacio sobre $K(x)$ generado por $F,\dots,F^{(r-1)}$.

**Solución.** Sea $\sum_{i\le r}q_iF^{(i)}=0$ con $q_r\ne0$ (se toma el mayor $i$ con $q_i\ne0$). Despejando, $F^{(r)}$ está en $V_F=\langle F,\dots,F^{(r-1)}\rangle_{K(x)}$, y derivando esa igualdad, cada derivada siguiente también, porque la derivada de $\sum r_iF^{(i)}$ es $\sum(r_i'F^{(i)}+r_iF^{(i+1)})$. Lo mismo con $G$ y un espacio $V_G$ de dimensión $\le s$. Todas las derivadas de $F+G$ están en $V_F+V_G$, de dimensión $\le r+s$, así que $F+G,\dots,(F+G)^{(r+s)}$ son dependientes sobre $K(x)$; quitando denominadores sale la ecuación.

**Ejercicio 3.8** ★★★. Demuestra que el producto de Hadamard de dos series racionales es racional.

**Pista.** Una serie racional con $\deg P<\deg Q$ y $Q(0)=1$ se escribe $a_n=u^{\mathsf T}A^nv$ con la matriz compañera de $Q$. Usa el producto de Kronecker: $(A\otimes B)^n=A^n\otimes B^n$.

**Solución.** Toda racional es un polinomio más una racional propia ($\deg P<\deg Q$), y el producto de Hadamard con un polinomio es un polinomio, así que basta el caso propio. Si $a_n$ cumple la recurrencia de [Teorema 3.2](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-racional-recurrencia) de orden $d$ para todo $n\ge d$, el vector $(a_n,\dots,a_{n+d-1})$ se obtiene del inicial multiplicando por la matriz compañera $A$: $a_n=u^{\mathsf T}A^nv$. Del mismo modo $b_n=u'^{\mathsf T}B^nv'$. Entonces $a_nb_n=(u\otimes u')^{\mathsf T}(A\otimes B)^n(v\otimes v')$, y $\sum_n(A\otimes B)^nx^n=(I-x\,A\otimes B)^{-1}$ tiene entradas racionales por [Teorema 3.4](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html#c03-transferencia).

## Con la IA

### Prompt para la IA: Mi propio autómata

```
Quiero contar las palabras binarias de longitud $n$ sin el patrón «0110». No me des la respuesta: guíame a construir el autómata de prefijos, pregúntame cada transición, revisa mi matriz y ayúdame a calcular $\det(I-xA)$ y a comparar con un conteo por fuerza bruta.
```

### Prompt para la IA: ¿Racional, algebraica o D-finita?

```
Dame cinco sucesiones conocidas sin decirme la clase de su función generatriz. Para cada una, pídeme decidir si es racional, algebraica, D-finita o ninguna, con una ecuación o un argumento de singularidades, y corrígeme.
```

## La idea clave

El tipo de la función generatriz (racional, algebraica, D-finita) dice qué recurrencia cumple y cómo crece la sucesión.

## Pruébate

### Pruébate

- **¿Cuándo es racional una serie de $K[[x]]$?**
  Respuesta: Cuando es $P/Q$ con $Q(0)\ne0$; equivale a que sus coeficientes cumplan, desde algún lugar, una recurrencia lineal con coeficientes constantes.
- **¿Qué cuenta la entrada $(i,j)$ de $A^n$?**
  Respuesta: Los caminos de longitud $n$ de $i$ a $j$ en el grafo de matriz $A$; su serie es la entrada $(i,j)$ de $(I-xA)^{-1}$.
- **¿Qué ecuación cumple la serie de los caminos de Dyck y por qué?**
  Respuesta: $C=1+xC^2$, por la descomposición $U\,P_1\,D\,P_2$ en la primera vuelta al eje.
- **¿Qué es una sucesión P-recursiva?**
  Respuesta: Una que cumple $\sum_{k=0}^rp_k(n)a_{n+k}=0$ con polinomios $p_k$ y $p_r\ne0$; son los coeficientes de las series D-finitas.
- **Da una serie D-finita que no sea algebraica y una que no sea D-finita.**
  Respuesta: $e^x$ (o $\sum n!x^n$); la serie de las particiones $\prod(1-x^k)^{-1}$, que tiene infinitas singularidades.
- **¿Cómo crecen los números de Catalan?**
  Respuesta: Como $\frac{4^n}{\sqrt\pi\,n^{3/2}}$: la base $4$ viene de la singularidad en $\frac14$ y el $n^{-3/2}$, de que es una raíz cuadrada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el polinomio de autocorrelación de un patrón y cómo da, según Guibas y Odlyzko, la función generatriz de las palabras que lo evitan sin construir el autómata?
   Pista: busca «Guibas Odlyzko autocorrelation polynomial pattern avoidance».
2. ¿Por qué el teorema de Perron-Frobenius asegura que una matriz con entradas no negativas tiene un valor propio real que domina a los demás, y cuándo es único?
   Pista: busca «Perron–Frobenius theorem irreducible primitive matrix».
3. ¿Qué es una gramática inherentemente ambigua y cómo usó Flajolet la trascendencia de una serie para probar que ciertos lenguajes lo son?
   Pista: busca «Flajolet inherent ambiguity context-free languages analytic».
4. ¿Qué es la telescopía creativa (*creative telescoping*) y cómo demuestra el algoritmo de Zeilberger identidades como $\sum_k\binom nk^2=\binom{2n}n$?
   Pista: busca «Zeilberger algorithm creative telescoping A=B».

## Para saber más

### Para saber más

- [Analytic Combinatorics](https://algo.inria.fr/flajolet/Publications/book.pdf) · el libro de Flajolet y Sedgewick, con el método simbólico, las clases de series y el análisis de singularidades, en inglés
- [Holonomic function](https://en.wikipedia.org/wiki/Holonomic_function) · funciones D-finitas, sucesiones P-recursivas y sus propiedades de cerradura, en inglés
- [Catalan number](https://en.wikipedia.org/wiki/Catalan_number) · las muchas cosas que cuentan los números de Catalan y sus demostraciones, en inglés
- [A001006: números de Motzkin](https://oeis.org/A001006) · términos, fórmulas, recurrencias y referencias en la OEIS, en inglés
- [Funciones holonómicas en SymPy](https://docs.sympy.org/latest/modules/holonomic/index.html) · el módulo sympy.holonomic, para pasar de expresiones a ecuaciones diferenciales y recurrencias, en inglés
