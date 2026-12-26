---
titulo: "La correspondencia RSK y la fórmula del gancho"
curso: "Combinatoria algebraica"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La correspondencia RSK y la fórmula del gancho

*Una permutación de n números y un par de tablas de Young estándar de la misma forma parecen objetos sin relación. La inserción de Schensted los une: cada número entra en una tabla y desplaza a otro hacia la fila de abajo, y al terminar quedan dos tablas que guardan toda la permutación. De esa biyección salen la identidad que escribe n! como suma de cuadrados de números de tablas, la longitud de la subsucesión creciente más larga leída en la primera fila, la identidad de Cauchy para las funciones de Schur y, con un paseo aleatorio por el diagrama, la fórmula del gancho que cuenta las tablas sin listarlas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La inserción por filas de Schensted

En el [capítulo 8](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html) el diagrama de Young se llenó de números: una **tabla de Young estándar** (*standard Young tableau*) de forma $\lambda\vdash n$ pone $1,2,\dots,n$ en las cajas con filas que crecen hacia la derecha y columnas que crecen hacia abajo, y $f^\lambda$ es el número de esas tablas. Para $n=3$ los valores son $1,2,1$ y $1^2+2^2+1^2=6=3!$; para $n=4$ son $1,3,2,3,1$ y $1+9+4+9+1=24=4!$. La explicación es una biyección entre permutaciones y pares de tablas de la misma forma. Este capítulo la construye, la usa para leer subsucesiones crecientes y termina con una fórmula cerrada para $f^\lambda$.

> **Imagínalo así.** Piensa en una fila de casilleros ordenados: quien llega toma el primer casillero cuyo dueño tiene un número mayor que el suyo y manda al antiguo dueño a la fila de abajo, que sigue la misma regla. Nadie se pierde: cada llegada desplaza a lo sumo a una persona por fila, y al final aparece una caja nueva en el borde.

La pieza básica es insertar un número en una tabla. Trabajaremos con **tablas parciales**: diagramas llenos de números distintos (no necesariamente $1,\dots,n$) con filas y columnas crecientes.

**Definición 9.1** (inserción por filas). Sea $P$ una tabla parcial y $x$ un número que no está en $P$. La **inserción por filas** (*row insertion*) $P\leftarrow x$ se hace así:

1. Si $x$ es mayor que todas las entradas de la primera fila, se pone al final de esa fila y se termina.
2. Si no, $x$ ocupa el lugar de $y$, la menor entrada de la fila que es mayor que $x$. Se dice que $x$ **desplaza** (*bumps*) a $y$.
3. Se repite con $y$ en la segunda fila, después en la tercera, hasta que un número se pone al final de una fila (quizá una fila nueva, vacía).

Las cajas cuyo contenido cambia forman el **camino de desplazamiento** (*bumping path*).

Por ejemplo, con $P$ de filas $1\,3\,6$ y $4$, insertar $2$: en la primera fila, la menor entrada mayor que $2$ es $3$, así que la fila queda $1\,2\,6$ y $3$ baja. En la segunda fila, $3$ desplaza a $4$, que baja a una tercera fila vacía. El resultado tiene filas $1\,2\,6$, $3$ y $4$. Contraejemplo: poner el $2$ en una fila nueva, sin desplazar a nadie, daría la primera columna $1,4,2$, que no crece: no sería una tabla. Desplazar es lo que mantiene el orden.

*Diagrama: **Insertar 2 en una tabla.** A la izquierda, la tabla de filas $1\,3\,6$ y $4$. El $2$ desplaza al $3$, el $3$ desplaza al $4$ y el $4$ abre una fila nueva. Las flechas marcan el camino de desplazamiento, que baja y nunca se mueve a la derecha; a la derecha, la tabla resultante con la caja nueva resaltada.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-diagrama-1))

**Lema 9.2** (la inserción da una tabla). Si $P$ es una tabla parcial y $x\notin P$, entonces $P\leftarrow x$ es una tabla parcial, su forma es la de $P$ más una caja, y esa caja es una **esquina exterior** (*outer corner*): un lugar donde se puede agregar una caja y seguir teniendo un diagrama de Young. Además, el camino de desplazamiento se mueve, de cada fila a la siguiente, a una columna igual o más a la izquierda.

La idea: cada fila queda ordenada por construcción; lo que hay que cuidar son las columnas, y el camino que nunca se va a la derecha es lo que las protege.

**Demostración · [Lema 9.2](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-insercion-valida).** Las filas siguen crecientes porque cada número reemplaza a la menor entrada mayor que él (o va al final).

Camino hacia la izquierda: si en la fila $r$ se desplaza a $y$ de la columna $j$, la entrada de $(r+1,j)$, si existe, es mayor que $y$ (está debajo). Así que en la fila $r+1$ el número $y$ cae en una columna $j'\le j$.

Columnas: sea $z$ el número que llega a la fila $r+1$, a la columna $j'$, desde la columna $j\ge j'$ de la fila $r$. Abajo de $(r+1,j')$ hay, si acaso, algo mayor que lo que $z$ reemplazó, y por tanto mayor que $z$. Arriba, en $(r,j')$, hay un número menor que $z$: el que lo desplazó si $j'=j$, o una entrada a la izquierda de la columna $j$ si $j'<j$.

Esquina: el proceso termina al final de una fila $r$, en la columna $c$. Si $r>1$, el número vino de una columna $j\ge c$ de la fila $r-1$, que tiene entonces al menos $c$ cajas: la caja nueva es una esquina exterior.

∎

## La correspondencia de Robinson-Schensted

Para una permutación $\sigma=\sigma_1\sigma_2\cdots\sigma_n$ en notación de una línea, se insertan sus números uno por uno en una tabla que empieza vacía. Esa es la **tabla de inserción** $P$. A la vez se lleva una segunda tabla, la **tabla de registro** $Q$, que anota en qué caja creció $P$ en cada paso: en el paso $i$ se escribe $i$ en la caja nueva.

**Definición 9.3** (correspondencia de Robinson-Schensted). Para $\sigma\in S_n$ sea $P_0=Q_0=\varnothing$ y, para $i=1,\dots,n$, $P_i=P_{i-1}\leftarrow\sigma_i$; $Q_i$ es $Q_{i-1}$ con $i$ escrito en la caja que $P_i$ tiene de más. La **correspondencia de Robinson-Schensted** (*Robinson-Schensted correspondence*, RS) es $\sigma\mapsto(P(\sigma),Q(\sigma))=(P_n,Q_n)$.

Gilbert de Beauregard Robinson la describió en 1938 en un trabajo sobre representaciones del grupo simétrico; Craige Schensted la redescubrió en 1961 para estudiar subsucesiones crecientes, y Donald Knuth la extendió a matrices en 1970. De ahí la sigla **RSK** (*Robinson-Schensted-Knuth*).

**Ejemplo 9.4** (la permutación 4 1 3 6 2 5). Con $\sigma=4\,1\,3\,6\,2\,5$: el $1$ desplaza al $4$; el $3$ y el $6$ van al final de la primera fila; el $2$ hace el camino de la figura anterior; el $5$ desplaza al $6$, que va al final de la segunda fila. Resultado:

$$
P=\begin{array}{ccc}1&2&5\\3&6\\4\end{array}\qquad
Q=\begin{array}{ccc}1&3&4\\2&6\\5\end{array}
$$

Las dos tienen forma $(3,2,1)$ y las dos son estándar. Este es el ejemplo que recorre el capítulo.

*Diagrama: **Robinson-Schensted paso a paso para $4\,1\,3\,6\,2\,5$.** Cada columna es un paso: arriba el número que entra, en el medio la tabla de inserción $P_i$ y abajo la de registro $Q_i$. La caja nueva de cada paso está resaltada en las dos tablas, que crecen siempre por la misma esquina.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-diagrama-2))

> **Laboratorio interactivo: La inserción animada: escribe una permutación y mira cada número entrar en la tabla, desplazando a otro a la fila siguiente**
>
> Escribe una permutación (o pide una al azar) y avanza paso a paso. En cada paso se marca el camino de desplazamiento en $P$, la caja nueva en $Q$ y la lectura explica qué número desplazó a cuál.
>
> Rosa: las cajas del camino de desplazamiento del último paso (el número pequeño es el que estaba antes). Verde: la caja nueva, la misma en P y en Q.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-lab-1

Para ver que no se pierde información hay que ir hacia atrás. La operación inversa es **extraer** (*reverse bumping*): se quita el número $y$ de una esquina $c$; en la fila de arriba, $y$ ocupa el lugar de la mayor entrada menor que $y$, que sube; al pasar la primera fila, el número desplazado sale de la tabla.

**Lema 9.5** (extraer deshace insertar). Si $P'=P\leftarrow x$ y $c$ es la caja nueva, extraer desde $c$ en $P'$ devuelve $P$ y expulsa $x$. Recíprocamente, si se extrae desde una esquina de una tabla $P'$ y sale $x$ dejando $P$, entonces $P\leftarrow x=P'$ y la caja nueva es $c$.

La idea: al insertar, $x$ reemplazó a «la menor mayor que $x$»; al extraer, $y$ reemplaza a «la mayor menor que $y$», y en una fila ordenada esas dos reglas son inversas una de la otra.

**Demostración · [Lema 9.5](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-extraccion).** Basta ver un paso. Si al insertar, en la fila $r$, $x$ desplazó a $y$ de la columna $j$, en la fila nueva la columna $j$ tiene $x<y$ y la $j+1$, si existe, algo mayor que $y$. La mayor entrada menor que $y$ es $x$: al extraer, $y$ vuelve a la columna $j$ y sube $x$. Encadenando los pasos, extraer recorre el camino al revés.

Recíprocamente, si al extraer $y$ reemplaza a $x$, la mayor entrada menor que $y$, en la fila de antes $y$ era la menor entrada mayor que $x$, así que insertar $x$ lo devuelve al lugar de $y$ y baja a $y$.

∎

**Teorema 9.6** (Robinson-Schensted). La correspondencia RS es una biyección entre $S_n$ y el conjunto de pares $(P,Q)$ de tablas de Young estándar de la misma forma $\lambda\vdash n$.

La idea: $Q$ dice en qué orden creció $P$, así que la caja de $n$ en $Q$ dice desde dónde extraer para recuperar $\sigma_n$; se repite con $n-1$, y así hasta vaciar.

**Demostración · [Teorema 9.6](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-rs).** El par es válido: por [Lema 9.2](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-insercion-valida), $P_n$ es una tabla con las entradas $1,\dots,n$, y cada $i$ se escribe en $Q$ en una esquina exterior, siendo mayor que todo lo anterior, así que $Q$ es estándar.

La inversa: dado $(P,Q)$, la caja de $n$ en $Q$ es una esquina; se extrae desde ella en $P$, el número que sale es $\sigma_n$, se quita $n$ de $Q$ y se repite con $n-1$. Por [Lema 9.5](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-extraccion), este procedimiento y RS se deshacen uno al otro paso a paso: son funciones inversas.

∎

*Diagrama: **RS al revés.** Desde el par final $(P,Q)$ de $4\,1\,3\,6\,2\,5$: la caja del $6$ en $Q$ es la $(2,2)$; en $P$ se quita el $6$ de esa caja, sube a la primera fila, reemplaza al $5$ (la mayor entrada menor que $6$) y el $5$ sale: $\sigma_6=5$. Después la caja del $5$ en $Q$ indica la siguiente extracción, que hace el camino de tres filas y expulsa el $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-diagrama-3))

> **Laboratorio interactivo: RSK al derecho y al revés: obtén el par de tablas y luego reconstruye la permutación sacando las entradas en orden inverso**
>
> Elige una permutación o un par de tablas estándar al azar de la misma forma. Con «Sacar» se extrae la caja del número mayor de $Q$ y se recupera la permutación de atrás hacia adelante; la lectura compara el resultado con la permutación de partida.
>
> Naranja: la caja del número mayor de Q, desde donde se extraerá. Rosa: las cajas de P que cambiaron en la última extracción.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-lab-2

La biyección tiene una simetría que no es nada evidente en la construcción: invertir la permutación intercambia las dos tablas.

**Teorema 9.7** (simetría de Schützenberger). Para toda $\sigma\in S_n$, $P(\sigma^{-1})=Q(\sigma)$ y $Q(\sigma^{-1})=P(\sigma)$.

No la demostramos aquí. Una comprobación: $\sigma=2\,4\,1\,3$ da $P$ de filas $1\,3$ y $2\,4$ y $Q$ de filas $1\,2$ y $3\,4$; su inversa, $3\,1\,4\,2$, da las mismas tablas intercambiadas.

**Corolario 9.8** (involuciones y tablas). Las **involuciones** (*involutions*), las permutaciones con $\sigma^{-1}=\sigma$, corresponden por RS a los pares $(P,P)$. Por tanto el número de involuciones de $n$ es $\sum_{\lambda\vdash n}f^\lambda$, y cada involución es la que corresponde a una única tabla estándar.

**Demostración · [Corolario 9.8](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-involuciones).** Si $\sigma=\sigma^{-1}$, [Teorema 9.7](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-simetria) da $P(\sigma)=P(\sigma^{-1})=Q(\sigma)$. Si $P(\sigma)=Q(\sigma)$, entonces $\sigma^{-1}$ tiene el par $(Q(\sigma),P(\sigma))=(P(\sigma),Q(\sigma))$, y por [Teorema 9.6](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-rs) $\sigma^{-1}=\sigma$. Las involuciones están en biyección con las tablas $P$, y hay $f^\lambda$ de cada forma.

∎

Con $n=4$ salen $1+3+2+3+1=10$ involuciones: la identidad, las seis transposiciones y los tres productos de dos transposiciones disjuntas.

## La identidad $n!=\sum(f^\lambda)^2$, contada con RSK

El enigma de la primera sección queda resuelto de un golpe.

**Corolario 9.9** (suma de cuadrados)

$$
n!=\sum_{\lambda\vdash n}\bigl(f^\lambda\bigr)^2.\tag{9.1}
$$

**Demostración · [Corolario 9.9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-suma-cuadrados).** Se cuentan los dos lados de [Teorema 9.6](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-rs). A la izquierda hay $|S_n|=n!$ permutaciones. A la derecha, para cada forma $\lambda\vdash n$ hay $f^\lambda$ maneras de elegir $P$ y otras $f^\lambda$ de elegir $Q$, independientes entre sí. Sumando sobre las formas, $\sum_\lambda(f^\lambda)^2$.

∎

Lo valioso no es la cuenta, que también se puede verificar con números, sino que RS **refina** la identidad: dice qué permutaciones van a qué forma. Las $24$ permutaciones de $4$ se reparten en $1$ de forma $(4)$ (la identidad), $9$ de forma $(3,1)$, $4$ de forma $(2,2)$, $9$ de forma $(2,1,1)$ y $1$ de forma $(1,1,1,1)$ (la permutación $4\,3\,2\,1$). La siguiente sección dice qué tienen en común las de una misma forma.

*Diagrama: **Las 24 permutaciones de 4, por forma.** Para cada una de las cinco formas $\lambda\vdash4$, su diagrama, el número $f^\lambda$ y un cuadrado de $f^\lambda\times f^\lambda$ puntos, uno por cada par $(P,Q)$. Los cinco cuadrados suman $1+9+4+9+1=24$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-diagrama-4))

## El teorema de Schensted: la primera fila mide la subsucesión creciente más larga

En $\sigma=4\,1\,3\,6\,2\,5$ la **subsucesión creciente más larga** (*longest increasing subsequence*) tiene $3$ elementos (por ejemplo $1\,3\,6$, o $1\,3\,5$, o $1\,2\,5$), y ninguna tiene $4$. La primera fila de $P$ también tiene $3$ cajas. Schensted inventó la inserción para probar que eso siempre pasa. Ojo: la primera fila $1\,2\,5$ de $P$ es en este caso una subsucesión creciente de $\sigma$, pero en general no lo es; lo que coincide es la **longitud**.

**Lema 9.10** (la columna donde entra). Si al insertar $\sigma_i$ en la primera fila este queda en la columna $j$, entonces la subsucesión creciente más larga de $\sigma_1\cdots\sigma_i$ que termina en $\sigma_i$ tiene longitud exactamente $j$.

La idea: en la primera fila, la entrada de la columna $j$ es siempre el menor final posible de una subsucesión creciente de longitud $j$; las entradas de la primera fila nunca cambian de columna, solo se reemplazan por números menores.

**Demostración · [Lema 9.10](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-lema-fila).** En la primera fila una entrada no cambia de columna hasta que la desplazan, y entonces la reemplaza un número menor: el valor de cada columna solo baja.

Inducción en $i$. Si $\sigma_i$ entra en la columna $j\ge2$, a su izquierda hay un $\sigma_k<\sigma_i$ con $k<i$ que entró en la columna $j-1$; por inducción hay una subsucesión creciente de longitud $j-1$ que termina en $\sigma_k$, y agregando $\sigma_i$ sale una de longitud $j$.

Al revés, si $\sigma_{k_1}<\dots<\sigma_{k_m}=\sigma_i$ con $k_1<\dots<k_m=i$ y $m\ge2$, por inducción $\sigma_{k_{m-1}}$ entró en una columna $\ge m-1$. Justo antes de insertar $\sigma_i$, esa columna tiene un valor $\le\sigma_{k_{m-1}}<\sigma_i$, y por el orden de la fila también las anteriores. Entonces $\sigma_i$ entra en una columna $j\ge m$.

∎

**Teorema 9.11** (Schensted). Si $\sigma\mapsto(P,Q)$ con forma $\lambda$, entonces $\lambda_1$, la longitud de la primera fila, es la longitud de la subsucesión creciente más larga de $\sigma$.

**Demostración · [Teorema 9.11](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-schensted).** La primera fila tiene tantas cajas como la mayor columna en que entró algún número. Por [Lema 9.10](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-lema-fila), esa es la mayor longitud de una subsucesión creciente que termina en algún $\sigma_i$, es decir, la de toda $\sigma$.

∎

Schensted probó también la versión para columnas: el número de filas, $\lambda'_1$, es la longitud de la **subsucesión decreciente más larga**. Su prueba usa que leer $\sigma$ al revés traspone $P$; la tomamos como enunciado. En el ejemplo, $4\,3\,2$ es decreciente y $P$ tiene tres filas.

**Corolario 9.12** (Erdős-Szekeres). Toda permutación de más de $rs$ números tiene una subsucesión creciente de longitud $r+1$ o una decreciente de longitud $s+1$.

**Demostración · [Corolario 9.12](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-erdos-szekeres).** Si la forma $\lambda$ tiene $\lambda_1\le r$ columnas y $\lambda'_1\le s$ filas, cabe en un rectángulo de $s\times r$ y tiene a lo sumo $rs$ cajas. Con más de $rs$ cajas, $\lambda_1>r$ o $\lambda'_1>s$, y se aplica [Teorema 9.11](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-schensted) y su versión para columnas.

∎

Curtis Greene (1974) dio el cuadro completo: $\lambda_1+\dots+\lambda_k$ es el mayor tamaño de una unión de $k$ subsucesiones crecientes. La forma de RS es un retrato fiel de la estructura monótona de la permutación.

*Diagrama: **La permutación como nube de puntos.** Cada $\sigma_i$ es el punto $(i,\sigma_i)$. En azul, una subsucesión creciente más larga ($1\,3\,6$), que sube de izquierda a derecha; en naranja, una decreciente más larga ($4\,3\,2$). A la derecha, la forma $(3,2,1)$ de $P$: tres columnas y tres filas, las dos longitudes.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-diagrama-5))

¿Qué tan larga es la subsucesión creciente más larga de una permutación al azar? Stanisław Ulam lo preguntó en 1961. John Hammersley probó en 1972 que $L_n/\sqrt n$ tiene límite, y en 1977 Logan y Shepp, y por separado Vershik y Kerov, mostraron que vale $2$ mirando la forma de RS. La respuesta fina llegó en 1999.

**Teorema 9.13** (Baik-Deift-Johansson, enunciado). Si $L_n$ es la longitud de la subsucesión creciente más larga de una permutación uniforme de $S_n$, entonces $L_n/\sqrt n\to2$ y

$$
\frac{L_n-2\sqrt n}{n^{1/6}}
$$

converge en distribución a la **distribución de Tracy-Widom** (*Tracy-Widom distribution*), la misma que describe el mayor valor propio de una matriz hermítica aleatoria grande. Su media es $\approx-1{,}77$, así que $L_n$ queda en promedio un poco por debajo de $2\sqrt n$.

> **Laboratorio interactivo: La subsucesión creciente más larga: genera una permutación al azar de 1000 elementos y compara la longitud de la primera fila con 2√n**
>
> Mueve $n$ y genera permutaciones al azar. Se dibuja la nube de puntos con una subsucesión creciente más larga marcada, y la lectura compara $\lambda_1$ con $2\sqrt n$. El botón de repetir junta muchas muestras y muestra su promedio.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-lab-3

### Práctica (en la terminal): Schensted con 2000 permutaciones de 400 números

Vas a programar la inserción y ver que la primera fila se concentra cerca de $2\sqrt n$. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan la carpeta `combinatoria-algebraica` con un entorno virtual; si aún no existe, créala así (si existe, solo entra y activa el entorno):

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

1. Guarda este programa como `schensted.py` en esa carpeta.

```
"""Inserción de Schensted: la primera fila de P contra 2*sqrt(n).

Uso: python schensted.py
"""
import random
from bisect import bisect_right
from math import sqrt
from statistics import mean, pstdev

def insertar(P, x):
    """Inserta x en la tabla P (lista de filas) y devuelve la fila donde creció."""
    for r, fila in enumerate(P):
        j = bisect_right(fila, x)
        if j == len(fila):
            fila.append(x)
            return r
        fila[j], x = x, fila[j]  # x desplaza al primero mayor, que baja
    P.append([x])
    return len(P) - 1

def rs(sigma):
    P, Q = [], []
    for i, x in enumerate(sigma, start=1):
        r = insertar(P, x)
        if r == len(Q):
            Q.append([])
        Q[r].append(i)
    return P, Q

P, Q = rs([4, 1, 3, 6, 2, 5])
print("P =", P)
print("Q =", Q)

random.seed(2026)
n, veces = 400, 2000
largos = []
for _ in range(veces):
    sigma = random.sample(range(1, n + 1), n)
    P, _ = rs(sigma)
    largos.append(len(P[0]))
print(f"n = {n}: 2*sqrt(n) = {2 * sqrt(n):.1f}")
print(f"primera fila: media {mean(largos):.2f}, desv. tipica {pstdev(largos):.2f}, minimo {min(largos)}, maximo {max(largos)}")
print(f"correccion de Baik-Deift-Johansson: 2*sqrt(n) - 1.771*n^(1/6) = {2 * sqrt(n) - 1.7711 * n ** (1 / 6):.2f}")
```

2. Córrelo (tarda alrededor de un segundo):

```
# Windows
python schensted.py

# macOS y Linux
python3 schensted.py
```

En esta máquina, la salida fue:

```
P = [[1, 2, 5], [3, 6], [4]]
Q = [[1, 3, 4], [2, 6], [5]]
n = 400: 2*sqrt(n) = 40.0
primera fila: media 35.72, desv. tipica 2.15, minimo 28, maximo 45
correccion de Baik-Deift-Johansson: 2*sqrt(n) - 1.771*n^(1/6) = 35.19
```

**Qué observar:** las dos primeras líneas son el ejemplo del capítulo. La media queda cerca de $36$, por debajo de $2\sqrt n=40$: la corrección $-1{,}77\,n^{1/6}$ de Baik-Deift-Johansson explica casi toda la diferencia. La dispersión, unos $2$ números, es del orden de $n^{1/6}\approx2{,}7$.

La forma completa también tiene límite si se gira $45^\circ$ (la **notación rusa**, *Russian convention*) y se reduce por $\sqrt n$.

**Teorema 9.14** (forma límite de Vershik-Kerov y Logan-Shepp, enunciado). Dibuja la caja $(i,j)$ como el cuadrado $[j-1,j]\times[i-1,i]$ del plano $(x,y)$ y pasa a las coordenadas $u=(x-y)/\sqrt n$, $v=(x+y)/\sqrt n$. Entonces el borde del diagrama de RS de una permutación uniforme de $S_n$ converge en probabilidad, cuando $n\to\infty$, a la curva

$$
\Omega(u)=\frac2\pi\Bigl(u\arcsin\frac u2+\sqrt{4-u^2}\Bigr)\quad(|u|\le2),\qquad\Omega(u)=|u|\quad(|u|\ge2).
$$

La curva toca las rectas $v=|u|$ en $u=\pm2$: la primera fila y la primera columna miden alrededor de $2\sqrt n$, como dice el teorema anterior.

*Diagrama: **La forma límite.** El diagrama de RS de una permutación al azar de $400$ números, girado $45^\circ$ y reducido por $\sqrt{400}=20$, junto a la curva $\Omega$ de Vershik-Kerov y Logan-Shepp. El borde escalonado ya casi no se separa de la curva; las rectas $v=|u|$ son los bordes del cuadrante.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-diagrama-6))

> **Laboratorio interactivo: La forma límite: superpone las formas de RSK de muchas permutaciones al azar y mira aparecer la curva de Vershik-Kerov y Logan-Shepp**
>
> Elige $n$ y cuántas permutaciones superponer. Cada forma se dibuja girada y reducida por $\sqrt n$, con transparencia; la curva $\Omega$ va encima. La lectura da la distancia media entre los bordes y la curva.
>
> Cada caja de la forma se gira 45° (notación rusa) y todo se reduce por √n. Con n chico las escaleras se dispersan; con n grande se pegan a la curva.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-lab-4

## La generalización de Knuth a matrices y la identidad de Cauchy

Una permutación es una matriz de ceros y unos con un $1$ en cada fila y cada columna. Knuth se preguntó qué pasa con una matriz cualquiera de enteros no negativos, y la respuesta son pares de tablas **semiestándar** (*semistandard*, filas que no bajan y columnas que suben, [capítulo 8](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html)).

**Definición 9.15** (arreglo de dos líneas). Sea $A=(a_{ij})$ una matriz de enteros no negativos con finitas entradas no nulas. Su **arreglo de dos líneas** (*two-line array*) lista cada columna $\binom{i}{j}$ repetida $a_{ij}$ veces, en orden: los de arriba no bajan y, entre los que tienen el mismo de arriba, los de abajo no bajan.

Con $A=\begin{pmatrix}0&2&1\\1&1&0\end{pmatrix}$ el arreglo es $\begin{pmatrix}1&1&1&2&2\\2&2&3&1&2\end{pmatrix}$. La fila de abajo se inserta como antes, con una sola precisión: con números repetidos, $x$ desplaza a la menor entrada **estrictamente** mayor que $x$. La fila de arriba se registra en $Q$. Una permutación es el caso en que el arreglo es $\begin{pmatrix}1&2&\cdots&n\\\sigma_1&\sigma_2&\cdots&\sigma_n\end{pmatrix}$.

**Teorema 9.16** (RSK de Knuth, enunciado). La inserción del arreglo de dos líneas es una biyección entre las matrices de enteros no negativos (con finitas entradas no nulas) y los pares $(P,Q)$ de tablas semiestándar de la misma forma. El número $j$ aparece en $P$ tantas veces como la suma de la columna $j$ de $A$, y el número $i$ aparece en $Q$ tantas veces como la suma de la fila $i$.

La prueba sigue el esquema de [Teorema 9.6](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-rs). La sutileza es que $Q$ quede semiestándar: las cajas nuevas de columnas con el mismo número arriba forman una franja horizontal, porque los de abajo llegan en orden creciente.

**Ejemplo 9.17** (una matriz de 2 × 3). Para la matriz de arriba, la inserción de $2,2,3,1,2$ da

$$
P=\begin{array}{ccc}1&2&2\\2&3\end{array}\qquad Q=\begin{array}{ccc}1&1&1\\2&2\end{array}
$$

El contenido de $P$ (un $1$, tres $2$ y un $3$) son las sumas de las columnas $(1,3,1)$, y el de $Q$ (tres $1$ y dos $2$) las sumas de las filas $(3,2)$.

*Diagrama: **RSK de Knuth.** A la izquierda, la matriz con sus sumas de filas y columnas; en el centro, el arreglo de dos líneas, donde cada entrada $a_{ij}$ se vuelve $a_{ij}$ columnas $\binom ij$; a la derecha, el par de tablas semiestándar: $P$ guarda las sumas de las columnas y $Q$ las de las filas.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-diagrama-7))

Si se pesa cada matriz con $\prod_{i,j}(x_iy_j)^{a_{ij}}$, la biyección se vuelve una identidad entre series en dos juegos de variables, la **identidad de Cauchy** (*Cauchy identity*).

**Corolario 9.18** (identidad de Cauchy)

$$
\prod_{i,j\ge1}\frac1{1-x_iy_j}=\sum_\lambda s_\lambda(x)\,s_\lambda(y),\tag{9.2}
$$

donde la suma recorre todas las particiones y $s_\lambda$ es la función de Schur.

**Demostración · [Corolario 9.18](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-cauchy).** A la izquierda, desarrollar cada factor como serie geométrica, $\frac1{1-x_iy_j}=\sum_{a\ge0}(x_iy_j)^a$, y multiplicar es elegir un exponente $a_{ij}$ para cada par $(i,j)$: el lado izquierdo es la suma, sobre todas las matrices $A$, de $\prod(x_iy_j)^{a_{ij}}=x^{\text{filas}(A)}y^{\text{columnas}(A)}$, donde $x^{\text{filas}(A)}=\prod_ix_i^{\sum_ja_{ij}}$. Por [Teorema 9.16](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-rsk), esa matriz corresponde a un par $(P,Q)$ con $x^{\text{filas}(A)}=x^Q$ e $y^{\text{columnas}(A)}=y^P$, donde $x^Q$ es el monomio del contenido de $Q$. Sumando sobre los pares de forma $\lambda$ queda $\sum_Qx^Q\sum_Py^P=s_\lambda(x)s_\lambda(y)$, que es la definición de la función de Schur como suma sobre tablas.

∎

Tomando en los dos lados el coeficiente de $x_1x_2\cdots x_ny_1y_2\cdots y_n$ quedan, a la izquierda, las matrices de permutación, y a la derecha los pares de tablas estándar: vuelve a salir $n!=\sum(f^\lambda)^2$. En el lenguaje del producto escalar de Hall del [capítulo 7](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html), la identidad de Cauchy dice que las $s_\lambda$ son una base ortonormal.

## La fórmula del gancho de Frame-Robinson-Thrall

Sabemos contar $f^\lambda$ con la recurrencia de las esquinas: en una tabla estándar el número $n$ está en una esquina, y quitándolo queda una tabla de una forma con una caja menos.

**Lema 9.19** (recurrencia de las esquinas). $f^\varnothing=1$ y, para $\lambda\vdash n\ge1$, $f^\lambda=\sum_cf^{\lambda-c}$, donde $c$ recorre las **esquinas** (*corners*) de $\lambda$: las cajas al final de su fila y al pie de su columna.

**Demostración · [Lema 9.19](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-esquinas).** En una tabla estándar de forma $\lambda$, la caja de $n$ no tiene nada a la derecha ni debajo con un número mayor, así que es una esquina. Quitarla da una tabla estándar de forma $\lambda-c$, y agregar $n$ en la esquina $c$ a una tabla de forma $\lambda-c$ da una de forma $\lambda$. Las tablas se parten según la esquina que ocupa $n$.

∎

La recurrencia funciona, pero recorre todas las formas intermedias. En 1954 J. Sutherland Frame, Gilbert Robinson y Robert Thrall encontraron un producto cerrado.

**Definición 9.20** (gancho). El **gancho** (*hook*) de la caja $(i,j)$ de $\lambda$ es la caja misma, las cajas a su derecha en la fila $i$ (el **brazo**, *arm*) y las de debajo en la columna $j$ (la **pierna**, *leg*). Su **longitud de gancho** (*hook length*) es

$$
h(i,j)=\lambda_i-j+\lambda'_j-i+1.
$$

En $\lambda=(4,2,1)$ la caja $(1,1)$ tiene brazo de $3$ cajas y pierna de $2$, así que $h(1,1)=6$; las longitudes de la primera fila son $6,4,2,1$, las de la segunda $3,1$ y la de la tercera $1$. Las esquinas son justo las cajas con $h=1$.

**Teorema 9.21** (fórmula del gancho). Para $\lambda\vdash n$,

$$
f^\lambda=\frac{n!}{\prod_{c\in\lambda}h(c)}.\tag{9.3}
$$

**Ejemplo 9.22** (tres formas). Para $(4,2,1)$: $\frac{7!}{6\cdot4\cdot2\cdot1\cdot3\cdot1\cdot1}=\frac{5040}{144}=35$. Para $(3,2,1)$: los ganchos son $5,3,1,3,1,1$ y $\frac{720}{45}=16$. Para el rectángulo $(4,4,4)$: $\frac{12!}{(6\cdot5\cdot4\cdot3)(5\cdot4\cdot3\cdot2)(4\cdot3\cdot2\cdot1)}=462$.

*Diagrama: **Los ganchos de $(4,2,1)$.** Cada caja lleva su longitud de gancho. Resaltado, el gancho de la caja $(1,1)$: la caja, su brazo de tres cajas y su pierna de dos, en total $6$. Abajo, el producto $144$ y la cuenta $7!/144=35$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-diagrama-8))

> **Laboratorio interactivo: Los ganchos: toca una caja del diagrama y mira su gancho; el laboratorio multiplica las longitudes y da el número de tablas estándar**
>
> Escribe una partición. Cada caja muestra su longitud de gancho; al tocar una, se pinta su brazo y su pierna. La lectura da el producto de los ganchos, $n!/\prod h$ y el valor de $f^\lambda$ calculado por la recurrencia de las esquinas, para compararlos.
>
> Toca una caja: se pinta su brazo (rosa) y su pierna (verde). Los números verdes son las esquinas (gancho 1).
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-lab-5

La demostración de Curtis Greene, Albert Nijenhuis y Herbert Wilf (1979) es probabilística: un paseo al azar por el diagrama cae en cada esquina con la probabilidad justa para que se cumpla la recurrencia de las esquinas.

**Definición 9.23** (paseo del gancho). El **paseo del gancho** (*hook walk*) en $\lambda\vdash n$ empieza en una caja elegida al azar con probabilidad $1/n$. Desde la caja $(i,j)$, si no es una esquina, salta a una de las otras $h(i,j)-1$ cajas de su gancho, elegida al azar con probabilidad $1/(h(i,j)-1)$. Se detiene al llegar a una esquina.

Cada salto va a la derecha o hacia abajo, así que el paseo termina siempre, en una esquina. Sea $F(\lambda)=n!/\prod_ch(c)$ el lado derecho de la fórmula. Para probar $F=f$ basta ver que $F$ cumple la misma recurrencia que $f$, es decir, que $\sum_cF(\lambda-c)/F(\lambda)=1$. Como las probabilidades de terminar en cada esquina suman $1$, alcanza con el siguiente lema.

**Lema 9.24** (Greene-Nijenhuis-Wilf). El paseo del gancho termina en la esquina $c=(\alpha,\beta)$ con probabilidad

$$
\frac{F(\lambda-c)}{F(\lambda)}=\frac1n\prod_{i<\alpha}\frac{h(i,\beta)}{h(i,\beta)-1}\prod_{j<\beta}\frac{h(\alpha,j)}{h(\alpha,j)-1}.
$$

La idea: el producto se desarrolla en una suma sobre los conjuntos de filas y columnas que el paseo puede visitar, y cada término es exactamente la probabilidad de visitar esas filas y esas columnas; la cuenta cierra gracias a una identidad entre ganchos que solo vale porque $c$ es una esquina.

**Demostración · [Lema 9.24](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-paseo-prob).** *La igualdad de la derecha.* Al quitar la esquina $c$, las únicas longitudes de gancho que cambian son las de las cajas de la fila $\alpha$ a la izquierda de $c$ y las de la columna $\beta$ encima de $c$: cada una baja en $1$. La caja $c$, con $h=1$, desaparece. Por tanto $\frac{F(\lambda-c)}{F(\lambda)}=\frac{(n-1)!}{n!}\prod\frac{h}{h-1}$ sobre esas cajas.

*Una identidad.* Para una caja $(a,b)$ con $a\le\alpha$ y $b\le\beta$, como $c$ es una esquina ($\lambda_\alpha=\beta$, $\lambda'_\beta=\alpha$),

$$
\bigl(h(a,\beta)-1\bigr)+\bigl(h(\alpha,b)-1\bigr)=(\lambda_a-\beta+\alpha-a)+(\beta-b+\lambda'_b-\alpha)=h(a,b)-1.
$$

*Probabilidad de visitar unas filas y columnas dadas.* Sean $A$ un conjunto de filas con $\max A=\alpha$ y $B$ un conjunto de columnas con $\max B=\beta$, y sea $(a,b)=(\min A,\min B)$. Llamemos $p(A,B)$ a la probabilidad de que el paseo que **empieza** en $(a,b)$ pase exactamente por las filas de $A$ y las columnas de $B$ y termine en $c$. Afirmamos que

$$
p(A,B)=\prod_{i\in A\setminus\{\alpha\}}\frac1{h(i,\beta)-1}\prod_{j\in B\setminus\{\beta\}}\frac1{h(\alpha,j)-1}.
$$

Por inducción en $|A|+|B|$. Si $A=\{\alpha\}$ y $B=\{\beta\}$, el paseo empieza en $c$ y $p=1$. Si no, el primer salto desde $(a,b)$ debe ir a la siguiente fila de $A$ (bajando en la columna $b$) o a la siguiente columna de $B$ (avanzando en la fila $a$), cada uno con probabilidad $\frac1{h(a,b)-1}$. Así

$$
p(A,B)=\frac1{h(a,b)-1}\Bigl(p(A\setminus\{a\},B)+p(A,B\setminus\{b\})\Bigr),
$$

donde un término vale $0$ si no se puede quitar ($a=\alpha$ o $b=\beta$). Sea $\Pi$ el producto que afirmamos para $p(A,B)$. Por inducción, $p(A\setminus\{a\},B)=\Pi\,(h(a,\beta)-1)$ y $p(A,B\setminus\{b\})=\Pi\,(h(\alpha,b)-1)$; si $a=\alpha$, el factor $h(\alpha,\beta)-1=0$ coincide con el término nulo, y lo mismo si $b=\beta$. Con la identidad, $p(A,B)=\Pi\,\frac{(h(a,\beta)-1)+(h(\alpha,b)-1)}{h(a,b)-1}=\Pi$.

*Suma final.* La probabilidad de terminar en $c$ es $\frac1n\sum_{A,B}p(A,B)$ sobre todos los pares $(A,B)$ con máximos $\alpha$ y $\beta$, porque el paseo empieza en $(\min A,\min B)$ con probabilidad $1/n$. Pero

$$
\sum_{A,B}p(A,B)=\prod_{i<\alpha}\Bigl(1+\frac1{h(i,\beta)-1}\Bigr)\prod_{j<\beta}\Bigl(1+\frac1{h(\alpha,j)-1}\Bigr)=\prod_{i<\alpha}\frac{h(i,\beta)}{h(i,\beta)-1}\prod_{j<\beta}\frac{h(\alpha,j)}{h(\alpha,j)-1},
$$

al desarrollar el producto: cada sumando elige qué filas $i<\alpha$ y qué columnas $j<\beta$ visita el paseo.

∎

**Demostración · [Teorema 9.21](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-gancho).** Por inducción en $n$; para $n\le1$ ambos lados valen $1$. Las probabilidades de terminar en cada esquina suman $1$, así que [Lema 9.24](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-paseo-prob) da $\sum_cF(\lambda-c)=F(\lambda)$. Por inducción $F(\lambda-c)=f^{\lambda-c}$, y por [Lema 9.19](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-esquinas) $F(\lambda)=\sum_cf^{\lambda-c}=f^\lambda$.

∎

En $(4,2,1)$ las esquinas son $(1,4)$, $(2,2)$ y $(3,1)$, y las formas que quedan al quitarlas tienen $f=16$, $10$ y $9$. El paseo termina en ellas con probabilidades $\frac{16}{35}$, $\frac{10}{35}$ y $\frac9{35}$.

*Diagrama: **Un paseo del gancho en $(4,2,1)$.** El paseo empieza en la caja $(1,1)$, salta a la $(1,3)$ (una de las cinco cajas de su gancho, con probabilidad $1/5$) y de ahí a la esquina $(1,4)$ (la única otra caja de su gancho). A la derecha, las tres esquinas con la probabilidad de terminar en cada una: $16/35$, $10/35$ y $9/35$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-diagrama-9))

> **Laboratorio interactivo: El paseo del gancho: sigue el paseo aleatorio de Greene-Nijenhuis-Wilf hasta una esquina y mira por qué cada esquina sale con la probabilidad justa**
>
> Elige una partición y lanza un paseo para verlo saltar, o lanza miles. Las barras comparan la frecuencia con que el paseo terminó en cada esquina con la fracción $f^{\lambda-c}/f^\lambda$.
>
> Azul: dónde está el paseo; naranja: su gancho, al que puede saltar; verde: las esquinas. En las barras, azul es la frecuencia observada y verde la predicción f^λ−c/f^λ.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-lab-6

### Práctica (en la terminal): La fórmula del gancho contra la recurrencia

Vas a comprobar la fórmula del gancho para todas las formas con hasta $10$ cajas y, de paso, la identidad $n!=\sum(f^\lambda)^2$. Usa la carpeta `combinatoria-algebraica` con el entorno activado.

1. Guarda este programa como `ganchos.py`. La función `partitions` de SymPy devuelve cada partición como un diccionario parte → multiplicidad.

```
"""Fórmula del gancho contra la recurrencia de las esquinas, y n! = suma de (f^lambda)^2.

Uso: python ganchos.py
"""
from functools import lru_cache
from math import factorial, prod

from sympy.utilities.iterables import partitions

def ganchos(lam):
    conj = [sum(1 for parte in lam if parte > j) for j in range(lam[0])]
    return [[lam[i] - j + conj[j] - i - 1 for j in range(lam[i])] for i in range(len(lam))]

def f_gancho(lam):
    return factorial(sum(lam)) // prod(h for fila in ganchos(lam) for h in fila)

@lru_cache(maxsize=None)
def f_esquinas(lam):
    """Cuenta tablas estándar quitando la caja del n (siempre está en una esquina)."""
    if sum(lam) <= 1:
        return 1
    total = 0
    for i in range(len(lam)):
        if i == len(lam) - 1 or lam[i] > lam[i + 1]:
            menor = list(lam)
            menor[i] -= 1
            total += f_esquinas(tuple(p for p in menor if p > 0))
    return total

print("ganchos de (4, 2, 1):", ganchos((4, 2, 1)), " f =", f_gancho((4, 2, 1)))
for n in range(1, 11):
    formas = [tuple(sorted(sum(([k] * m for k, m in p.items()), []), reverse=True)) for p in partitions(n)]
    iguales = all(f_gancho(l) == f_esquinas(l) for l in formas)
    suma = sum(f_gancho(l) ** 2 for l in formas)
    print(f"n={n:2d}: {len(formas):3d} formas, gancho = esquinas: {iguales}, suma de cuadrados {suma} = n! {suma == factorial(n)}")
```

2. Córrelo:

```
# Windows
python ganchos.py

# macOS y Linux
python3 ganchos.py
```

En esta máquina, la salida fue (las primeras y las últimas líneas):

```
ganchos de (4, 2, 1): [[6, 4, 2, 1], [3, 1], [1]]  f = 35
n= 1:   1 formas, gancho = esquinas: True, suma de cuadrados 1 = n! True
n= 2:   2 formas, gancho = esquinas: True, suma de cuadrados 2 = n! True
n= 3:   3 formas, gancho = esquinas: True, suma de cuadrados 6 = n! True
n= 9:  30 formas, gancho = esquinas: True, suma de cuadrados 362880 = n! True
n=10:  42 formas, gancho = esquinas: True, suma de cuadrados 3628800 = n! True
```

**Qué observar:** en las $42$ formas de $10$ cajas la fórmula coincide con la recurrencia, y la suma de cuadrados da $10!=3\,628\,800$. La recurrencia visita todas las formas intermedias; la fórmula del gancho da cada $f^\lambda$ con un solo producto.

## $f^\lambda$ como dimensión de una representación de $S_n$

Robinson llegó a su correspondencia desde las representaciones. Una **representación** (*representation*) de un grupo finito $G$ es un homomorfismo de $G$ en las matrices invertibles de $d\times d$ (en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html) se vieron las matrices de permutación como primer ejemplo; los espacios vectoriales y las matrices están en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html)). Es **irreducible** si ningún subespacio propio no nulo queda fijo por todas las matrices. Un teorema general dice que, sobre los complejos, la suma de los cuadrados de las dimensiones de las irreducibles es $|G|$.

**Teorema 9.25** (las irreducibles de Sₙ, enunciado). Las representaciones irreducibles complejas de $S_n$, salvo isomorfismo, están indexadas por las particiones $\lambda\vdash n$. La que corresponde a $\lambda$, el **módulo de Specht** (*Specht module*) $S^\lambda$, tiene dimensión $f^\lambda$, y tiene una base indexada por las tablas estándar de forma $\lambda$.

Así, $n!=\sum(f^\lambda)^2$ es el caso $G=S_n$ de la fórmula general, y RS es una prueba combinatoria de ella. Para $n=3$, las formas $(3)$, $(2,1)$ y $(1,1,1)$ son la representación trivial, la estándar de dimensión $2$ (en el plano $x_1+x_2+x_3=0$) y la del signo. La **fórmula de Frobenius** une además los caracteres de $S^\lambda$ con la función de Schur $s_\lambda$ del [capítulo 8](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html).

*Diagrama: **El puente con las representaciones.** Tres caminos llegan a $n!=\sum(f^\lambda)^2$: contar pares de tablas con RS, sumar los cuadrados de las dimensiones de las irreducibles de $S_n$ y leer el coeficiente de $x_1\cdots x_ny_1\cdots y_n$ en la identidad de Cauchy. Abajo, el caso $n=3$ con sus tres formas y sus tres representaciones.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#09-diagrama-10))

> **En la práctica.** **Subsucesiones crecientes en el software.** El **ordenamiento por paciencia** (*patience sorting*) guarda solo la primera fila de RS y halla la subsucesión creciente más larga en tiempo $O(n\log n)$. Así trabaja `git diff --patience`: empareja las líneas que aparecen una sola vez en cada versión y busca la subsucesión creciente más larga de esas parejas. En genómica, alineadores como MUMmer encadenan coincidencias entre dos genomas con la misma idea. SageMath trae `RSK` (con varias inserciones), `StandardTableaux` y la fórmula del gancho; la OEIS registra las involuciones $1,2,4,10,26,76,\dots$ (A000085). En física estadística, la distribución de Tracy-Widom reaparece en modelos de crecimiento de superficies (la clase **KPZ**, *Kardar-Parisi-Zhang*).

## Ejercicios

**Ejercicio 9.1** ★☆☆. Calcula el par $(P,Q)$ de $\sigma=2\,4\,1\,3$ y comprueba [Teorema 9.11](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-schensted).

**Pista.** Inserta $2$, $4$, $1$ y $3$ en orden. El $1$ desplaza al $2$; el $3$ desplaza al $4$.

**Solución.** $P_1=2$; $P_2=2\,4$; al insertar $1$, la primera fila queda $1\,4$ y el $2$ baja; al insertar $3$, la primera fila queda $1\,3$ y el $4$ baja al final de la segunda. $P$ tiene filas $1\,3$ y $2\,4$; $Q$, filas $1\,2$ y $3\,4$. La forma es $(2,2)$: la subsucesión creciente más larga mide $2$ (por ejemplo $2\,4$ o $1\,3$) y la decreciente más larga también ($2\,1$, $4\,3$), como dicen las dos longitudes.

**Ejercicio 9.2** ★☆☆. Demuestra que $f^\lambda=f^{\lambda'}$ de dos maneras: con la fórmula del gancho y con una biyección.

**Pista.** ¿Qué le pasa a cada gancho al reflejar el diagrama por la diagonal? ¿Y a una tabla estándar?

**Solución.** Al conjugar, la caja $(i,j)$ pasa a $(j,i)$ y su brazo y su pierna se intercambian: la longitud de gancho es la misma, así que el producto de los ganchos no cambia y la fórmula da el mismo número. Biyección: trasponer una tabla estándar de forma $\lambda$ da una tabla de forma $\lambda'$ cuyas filas son las columnas de la original, que crecen; es estándar y la trasposición es su propia inversa.

**Ejercicio 9.3** ★★☆. Reconstruye la permutación cuyo par es $P$ de filas $1\,2$ y $3\,4$, $Q$ de filas $1\,3$ y $2\,4$. Compara con el ejercicio 1.

**Pista.** El $4$ de $Q$ está en la caja $(2,2)$: extrae desde esa caja de $P$. Repite con el $3$ de $Q$, en la caja $(1,2)$.

**Solución.** Se extrae el $4$ de $P$: sube a la primera fila, reemplaza al $2$ (la mayor entrada menor que $4$) y sale el $2$: $\sigma_4=2$. Queda $P$ con filas $1\,4$ y $3$, y $Q$ con filas $1\,3$ y $2$. El $3$ de $Q$ está en $(1,2)$: sale el $4$, $\sigma_3=4$. Queda $1$ / $3$ con $Q$ $1$ / $2$: el $2$ de $Q$ está en $(2,1)$; el $3$ sube, desplaza al $1$, que sale: $\sigma_2=1$. Queda $\sigma_1=3$. La permutación es $3\,1\,4\,2$, la inversa de $2\,4\,1\,3$, con las tablas intercambiadas, como predice [Teorema 9.7](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-simetria).

**Ejercicio 9.4** ★★☆. Con la fórmula del gancho, demuestra que $f^{(n,n)}=\frac1{n+1}\binom{2n}n$, el número de Catalan.

**Pista.** En la fila de arriba los ganchos son $n+1,n,\dots,2$; en la de abajo, $n,n-1,\dots,1$.

**Solución.** La caja $(1,j)$ tiene brazo $n-j$ y pierna $1$, así que $h=n-j+2$, que recorre $n+1,\dots,2$; su producto es $(n+1)!$. La caja $(2,j)$ tiene $h=n-j+1$, que recorre $n,\dots,1$, con producto $n!$. Entonces $f^{(n,n)}=\frac{(2n)!}{(n+1)!\,n!}=\frac1{n+1}\binom{2n}n$. Para $n=4$, el rectángulo de $2\times4$ tiene $14$ tablas.

**Ejercicio 9.5** ★★☆. Usa [Corolario 9.8](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-involuciones) para contar las involuciones de $\{1,\dots,5\}$ y compara con la recurrencia $I_n=I_{n-1}+(n-1)I_{n-2}$.

**Pista.** Los $f^\lambda$ de las siete formas de $5$ son $1,4,5,6,5,4,1$.

**Solución.** $\sum f^\lambda=1+4+5+6+5+4+1=26$. La recurrencia ($n$ queda fijo, o forma una transposición con uno de los otros $n-1$) con $I_0=I_1=1$ da $I_2=2$, $I_3=4$, $I_4=10$ e $I_5=10+4\cdot4=26$.

**Ejercicio 9.6** ★★☆. Construye una permutación de $9$ números sin subsucesiones crecientes ni decrecientes de longitud $4$, y calcula su forma por RS. ¿Por qué no existe una de $10$?

**Pista.** Tres bloques decrecientes de tres números, con los bloques en orden creciente; o al revés.

**Solución.** $\sigma=7\,8\,9\,4\,5\,6\,1\,2\,3$: cada bloque es creciente y los bloques bajan, así que una subsucesión creciente usa un solo bloque (longitud $\le3$) y una decreciente toma a lo sumo un número de cada bloque (longitud $\le3$). Su forma es el cuadrado $(3,3,3)$, con $P$ de filas $1\,2\,3$, $4\,5\,6$ y $7\,8\,9$. Con $10>3\cdot3$ números, [Corolario 9.12](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-erdos-szekeres) obliga a una de longitud $4$: la forma tendría $10$ cajas y no cabría en un cuadrado de $3\times3$.

**Ejercicio 9.7** ★★★. En $\lambda=(3,1)$ calcula a mano la probabilidad de que el paseo del gancho termine en cada esquina y verifica [Lema 9.24](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-paseo-prob).

**Pista.** Los ganchos son $h(1,1)=4$, $h(1,2)=2$, $h(1,3)=1$ y $h(2,1)=1$. Desde $(1,1)$ hay $3$ saltos posibles; desde $(1,2)$, uno solo.

**Solución.** Las esquinas son $(1,3)$ y $(2,1)$. Se empieza en cada caja con probabilidad $\frac14$. Desde $(1,3)$ o $(2,1)$ el paseo ya terminó. Desde $(1,2)$ salta a $(1,3)$. Desde $(1,1)$ salta a $(1,2)$, $(1,3)$ o $(2,1)$ con $\frac13$ cada una, y desde $(1,2)$ sigue a $(1,3)$. Así $P\bigl((1,3)\bigr)=\frac14\bigl(\frac23+1+1+0\bigr)=\frac23$ y $P\bigl((2,1)\bigr)=\frac14\bigl(\frac13+0+0+1\bigr)=\frac13$. Por el lema: quitar $(1,3)$ deja $(2,1)$, con $f=2$; quitar $(2,1)$ deja $(3)$, con $f=1$; y $f^{(3,1)}=3$. Las probabilidades $\frac23$ y $\frac13$ coinciden.

**Ejercicio 9.8** ★★★. Usa la versión para columnas del teorema de Schensted para mostrar que el número de permutaciones de $n$ sin subsucesión decreciente de longitud $3$ es $\sum_{\lambda\vdash n,\ \lambda'_1\le2}(f^\lambda)^2$, y compruébalo para $n\le5$ con los números de Catalan $1,2,5,14,42$.

**Pista.** Que no haya decreciente de longitud $3$ dice que la forma tiene a lo sumo dos filas. Las formas con dos filas son $(n-k,k)$ y la fórmula del gancho da $f^{(n-k,k)}=\binom nk-\binom n{k-1}$.

**Solución.** Por la versión para columnas, la decreciente más larga mide $\lambda'_1$, el número de filas, así que las permutaciones buscadas son las de forma con $\le2$ filas, y RS las cuenta como $\sum(f^\lambda)^2$ sobre esas formas. Con $f^{(n-k,k)}=\binom nk-\binom n{k-1}$: para $n=3$, $1^2+2^2=5$; para $n=4$, $1+3^2+2^2=14$; para $n=5$, $1+4^2+5^2=42$; y $n=1,2$ dan $1$ y $2$. Son los números de Catalan; la prueba general usa que un par de tablas de dos filas se codifica con un camino de Dyck.

**Ejercicio 9.9** ★★☆. Aplica RSK a la matriz simétrica $\begin{pmatrix}1&1\\1&0\end{pmatrix}$. ¿Qué observas en $P$ y $Q$? ¿Qué enunciado de este capítulo generaliza?

**Pista.** El arreglo de dos líneas es $\begin{pmatrix}1&1&2\\1&2&1\end{pmatrix}$.

**Solución.** Se insertan $1$, $2$ y $1$: la primera fila queda $1\,2$, y el segundo $1$ desplaza al $2$, que baja. $P$ tiene filas $1\,1$ y $2$; $Q$ registra $1,1,2$ en las mismas cajas y es igual a $P$. Es la versión de Knuth de [Corolario 9.8](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html#c09-involuciones): trasponer la matriz intercambia $P$ y $Q$, así que las matrices simétricas corresponden a los pares $(P,P)$.

## Con la IA

### Prompt para la IA: RS a mano, con corrección

```
Dame una permutación de 7 números al azar y pídeme su par $(P,Q)$ por la inserción de Schensted. No me des la respuesta: revisa mis tablas paso a paso y, si me equivoco, dime en qué inserción. Al final pídeme leer en $P$ la longitud de la subsucesión creciente más larga y encontrarla.
```

### Prompt para la IA: La prueba del paseo del gancho

```
Guíame por la demostración de Greene, Nijenhuis y Wilf con la forma $(3,2)$: las esquinas, el producto de la fórmula para cada una y el árbol de caminos desde cada caja con sus probabilidades. Hazme preguntas y no me des el árbol hasta que yo lo intente.
```

## La idea clave

RSK convierte una permutación en dos tablas sin perder información, y la forma de las tablas guarda sus subsucesiones monótonas.

## Pruébate

### Pruébate

- **¿Qué hace la inserción por filas $P\leftarrow x$?**
  Respuesta: Pone $x$ en el lugar de la menor entrada mayor que $x$ de la primera fila (o al final) y repite abajo con el desplazado.
- **¿Qué guardan las tablas $P$ y $Q$ de RS?**
  Respuesta: $P$ guarda los números insertados; $Q$, el orden en que creció la forma. Juntas determinan la permutación.
- **¿Por qué $n!=\sum(f^\lambda)^2$?**
  Respuesta: Porque RS es una biyección entre permutaciones y pares de tablas estándar de la misma forma.
- **¿Qué mide la primera fila de $P$?**
  Respuesta: La longitud de la subsucesión creciente más larga de $\sigma$; la primera columna mide la decreciente más larga.
- **¿Cuánto mide, aproximadamente, la subsucesión creciente más larga de una permutación al azar de $n$?**
  Respuesta: Alrededor de $2\sqrt n$, un poco menos, con fluctuaciones de orden $n^{1/6}$.
- **¿Cuánto vale $f^{(3,2,1)}$?**
  Respuesta: $720/(5\cdot3\cdot1\cdot3\cdot1\cdot1)=16$.
- **¿Qué cuenta $f^\lambda$ en teoría de representaciones?**
  Respuesta: La dimensión de la representación irreducible $S^\lambda$ de $S_n$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el juego de taquin (*jeu de taquin*) de Schützenberger y cómo da otra manera de calcular la tabla $P$ deslizando cajas?
   Pista: busca «jeu de taquin rectification Schützenberger».
2. ¿Qué son las relaciones de Knuth y el monoide plástico, y por qué dos palabras tienen la misma tabla $P$ si y solo si son equivalentes por ellas?
   Pista: busca «Knuth relations plactic monoid».
3. ¿Cómo se construye un módulo de Specht a partir de los tabloides y los politabloides?
   Pista: busca «Specht module polytabloid construction».
4. ¿Qué es la distribución de Tracy-Widom y por qué aparece tanto en matrices aleatorias como en subsucesiones crecientes?
   Pista: busca «Tracy-Widom distribution random matrices Ulam problem».
5. ¿Qué es la construcción geométrica de Viennot con «sombras» y cómo prueba la simetría $P(\sigma^{-1})=Q(\sigma)$?
   Pista: busca «Viennot shadow lines Robinson-Schensted».

## Para saber más

### Para saber más

- [Robinson–Schensted correspondence](https://en.wikipedia.org/wiki/Robinson%E2%80%93Schensted_correspondence) · la inserción, la extracción y la simetría, con ejemplos, en inglés
- [Robinson–Schensted–Knuth correspondence](https://en.wikipedia.org/wiki/Robinson%E2%80%93Schensted%E2%80%93Knuth_correspondence) · la versión para matrices y la identidad de Cauchy, en inglés
- [Hook length formula](https://en.wikipedia.org/wiki/Hook_length_formula) · la fórmula del gancho con varias demostraciones, incluida la del paseo, en inglés
- [Longest increasing subsequence](https://en.wikipedia.org/wiki/Longest_increasing_subsequence) · el algoritmo de paciencia y el resultado de Baik-Deift-Johansson, en inglés
- [git diff](https://git-scm.com/docs/git-diff) · la documentación de Git, con la opción --patience que usa subsucesiones crecientes, en inglés
- [RSK en SageMath](https://doc.sagemath.org/html/en/reference/combinat/sage/combinat/rsk.html) · la función RSK y sus variantes, en inglés
- [OEIS A000085](https://oeis.org/A000085) · el número de involuciones, que es la suma de los f^\lambda, en inglés
