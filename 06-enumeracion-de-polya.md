---
titulo: "Acciones de grupos y la enumeración de Pólya"
curso: "Combinatoria algebraica"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Acciones de grupos y la enumeración de Pólya

*El lema de Burnside dice cuántos collares distintos hay. No dice cuántos tienen exactamente tres cuentas negras, ni cuántas moléculas de benceno con dos átomos de cloro existen, ni cuántos grafos de cinco vértices tienen cuatro aristas. Para eso hace falta un polinomio que lleve la cuenta por colores: el índice de ciclos del grupo, que guarda solo cuántos ciclos de cada largo tiene cada simetría. George Pólya lo usó en 1937 para contar compuestos químicos, y con una sola sustitución resuelve collares, pulseras, cubos pintados, grafos no etiquetados e isómeros.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Las acciones de grupos y el lema de Burnside están en Álgebra abstracta; aquí se usan para contar con pesos

En el capítulo de [acciones de grupos de Álgebra abstracta](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html) están las órbitas, los estabilizadores y el **lema de Burnside** (*Burnside's lemma*): si un grupo finito $G$ actúa sobre un conjunto finito $X$, el número de órbitas es el promedio de los puntos fijos, $|X/G|=\frac1{|G|}\sum_{g\in G}|\operatorname{Fix}(g)|$. Allí salen los $130$ collares de $6$ cuentas con $3$ colores y los $10$ cubos pintados con $2$ colores. Este capítulo usa ese lema sin volver a demostrarlo y le agrega una pieza: un peso para cada objeto.

La pregunta que Burnside no responde de inmediato es de inventario. De los $130$ collares, ¿cuántos usan exactamente dos cuentas de cada color? Se podría repetir Burnside con el conjunto más chico de las pinturas que tienen ese contenido, pero habría que rehacer la cuenta para cada contenido. La idea de Pólya es hacer todas las cuentas a la vez, con un polinomio en el que cada color es una variable.

> **Imagínalo así.** Burnside es un portero que cuenta cuántas personas distintas entraron, aunque algunas pasaron varias veces disfrazadas. Pólya es un portero que además anota de qué color iba vestida cada una, y al final entrega una planilla: tantas de rojo, tantas de azul, tantas mitad y mitad. La planilla completa cabe en un solo polinomio.

Primero, de qué se cuentan las órbitas. Sea $X$ un conjunto finito de **posiciones** (las cuentas de un collar, las caras de un cubo, los pares de vértices de un grafo) y $Y=\{1,\dots,m\}$ un conjunto de **colores**. Una **coloración** (*coloring*) es una función $f\colon X\to Y$. Si $G$ actúa sobre las posiciones, también actúa sobre las coloraciones moviendo la pintura: $(g\cdot f)(x)=f(g^{-1}\cdot x)$. El inverso hace que la regla sea una acción con la convención de composición del curso de Álgebra abstracta (primero el factor de la derecha).

**Definición 6.1** (peso de una coloración). Sean $y_1,\dots,y_m$ variables, una por color. El **peso** (*weight*) de una coloración $f\colon X\to\{1,\dots,m\}$ es el monomio

$$
w(f)=\prod_{x\in X}y_{f(x)}=y_1^{a_1}y_2^{a_2}\cdots y_m^{a_m},
$$

donde $a_j$ es el número de posiciones pintadas con el color $j$. El vector $(a_1,\dots,a_m)$ es el **contenido** de la coloración.

Como $g$ solo cambia de lugar la pintura, $g\cdot f$ usa cada color tantas veces como $f$: el peso es constante en cada órbita, y se puede hablar del peso $w(O)$ de una órbita $O$. Por ejemplo, con un collar de $4$ cuentas, colores blanco ($y_1=x$) y negro ($y_2=y$) y los giros de $C_4$, las seis órbitas tienen pesos $x^4$, $x^3y$, $x^2y^2$ (dos órbitas: las negras juntas o enfrentadas), $xy^3$ y $y^4$.

Un contraejemplo muestra que la invariancia no es automática. Si al grupo se le agrega la operación de intercambiar los dos colores, la órbita de $xxxy$ contiene a $yyyx$, y esas dos coloraciones tienen pesos distintos: $x^3y$ y $xy^3$. El peso solo es una función de las órbitas si el grupo mueve las posiciones y deja los colores quietos.

**Lema 6.2** (Burnside con pesos). Sea $G$ un grupo finito que actúa sobre un conjunto finito $\mathcal C$ y $w\colon\mathcal C\to R$ una función, con valores en un anillo conmutativo que contiene a $\mathbb Q$, constante en cada órbita. Entonces

$$
\sum_{O\in\mathcal C/G}w(O)=\frac1{|G|}\sum_{g\in G}\ \sum_{f\in\operatorname{Fix}(g)}w(f).\tag{6.1}
$$

Con $w\equiv1$ es el lema de Burnside.

La idea es la del lema sin pesos: contar de dos maneras los pares $(g,f)$ con $g\cdot f=f$, esta vez sumando $w(f)$ en lugar de $1$.

**Demostración · [Lema 6.2](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#c06-burnside-pesos).** Sea $S=\sum_{g}\sum_{f\in\operatorname{Fix}(g)}w(f)$, la suma de $w(f)$ sobre los pares $(g,f)$ con $g\cdot f=f$. Ordenando por $f$, $S=\sum_{f\in\mathcal C}|G_f|\,w(f)$, y por el teorema órbita-estabilizador $|G_f|=|G|/|G\cdot f|$. Si $O$ es una órbita, sus $|O|$ elementos tienen el mismo peso $w(O)$ y aportan $|O|\cdot\frac{|G|}{|O|}w(O)=|G|\,w(O)$. Así $S=|G|\sum_Ow(O)$.

∎

*Diagrama: **De Burnside a Pólya.** A la izquierda, lo que viene de Álgebra abstracta: una acción de $G$ sobre las posiciones $X$, el lema de Burnside y el teorema órbita-estabilizador. En el centro, lo nuevo: la acción sobre las coloraciones, el peso de cada coloración y Burnside con pesos. A la derecha, el atajo de este capítulo: el índice de ciclos $Z_G$ y la sustitución $t_i\mapsto p_i$ que da el inventario completo.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-diagrama-1))

*Diagrama: **El inventario de los collares de 4 cuentas.** Las $16$ pinturas de un collar de $4$ cuentas con blanco y negro se reparten en $6$ órbitas por los giros. Cada columna es un peso; debajo, un representante de cada órbita y su tamaño. La fila de abajo es el polinomio $x^4+x^3y+2x^2y^2+xy^3+y^4$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-diagrama-4))

## El índice de ciclos de un grupo de permutaciones

Para Burnside basta saber cuántas pinturas fija cada $g$. Para Pólya basta saber algo todavía más pobre: cuántos ciclos de cada largo tiene $g$ como permutación de las posiciones. Todo lo demás del grupo se puede olvidar.

**Definición 6.3** (índice de ciclos). Sea $G$ un grupo de permutaciones de un conjunto $X$ con $|X|=n$ (o un grupo que actúa sobre $X$). Para $g\in G$, sea $c_i(g)$ el número de ciclos de largo $i$ de $g$, contando los puntos fijos como ciclos de largo $1$; la sucesión $(c_1(g),\dots,c_n(g))$ es su **tipo de ciclos** (*cycle type*). El **índice de ciclos** (*cycle index*) de la acción es el polinomio

$$
Z_G(t_1,\dots,t_n)=\frac1{|G|}\sum_{g\in G}t_1^{c_1(g)}t_2^{c_2(g)}\cdots t_n^{c_n(g)}.\tag{6.2}
$$

Se escribe $Z_G$ con subíndice para no confundirlo con el centro $Z(G)$ del grupo. Los giros $C_4$ del collar de $4$ cuentas: la identidad tiene $4$ ciclos de largo $1$, el giro de un lugar y el de tres tienen un ciclo de largo $4$, y el de dos lugares tiene dos ciclos de largo $2$. Entonces

$$
Z_{C_4}=\tfrac14\left(t_1^4+t_2^2+2t_4\right).
$$

Para $S_3$ actuando sobre $\{1,2,3\}$: la identidad, tres transposiciones (un punto fijo y un $2$-ciclo) y dos $3$-ciclos, así que $Z_{S_3}=\frac16(t_1^3+3t_1t_2+2t_3)$.

El índice de ciclos es de la **acción**, no del grupo abstracto. Un contraejemplo: el grupo de dos elementos $\{e,s\}$ que intercambia los dos extremos de un segmento tiene $Z=\frac12(t_1^2+t_2)$; el mismo grupo actuando sobre los cuatro vértices de un rectángulo, por el reflejo que cambia la mitad izquierda por la derecha, tiene $Z=\frac12(t_1^4+t_2^2)$. Los dos grupos son isomorfos y los índices son distintos.

*Diagrama: **El índice de ciclos de C₄, giro por giro.** Los cuatro giros del collar de $4$ cuentas, cada uno con sus ciclos dibujados como flechas del mismo color sobre las cuentas y el monomio que aporta: $t_1^4$, $t_4$, $t_2^2$ y $t_4$. Su promedio es $Z_{C_4}=\frac14(t_1^4+t_2^2+2t_4)$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-diagrama-2))

Para los grupos cíclicos hay una fórmula cerrada. Usa la **función φ de Euler** (*Euler's totient function*), $\varphi(d)$, el número de enteros entre $1$ y $d$ coprimos con $d$ (se estudia en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html)).

**Proposición 6.4** (índice de ciclos del grupo cíclico). Para los giros $C_n$ de $n$ posiciones en círculo,

$$
Z_{C_n}=\frac1n\sum_{d\mid n}\varphi(d)\,t_d^{\,n/d}.\tag{6.3}
$$

La idea: el giro de $j$ lugares parte el círculo en $\operatorname{mcd}(j,n)$ ciclos, todos del mismo largo, y se agrupan los $j$ según ese largo.

**Demostración · [Proposición 6.4](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#c06-ciclico).** El giro $\rho^j$ ($0\le j<n$) tiene $e=\operatorname{mcd}(j,n)$ ciclos de largo $d=n/e$; es el cálculo del lema de los collares en Álgebra abstracta. Así $\rho^j$ aporta $t_d^{n/d}$ con $d=n/\operatorname{mcd}(j,n)$. Falta contar los $j$ con un $d$ dado: $n/\operatorname{mcd}(j,n)=d$ equivale a $j=(n/d)\,j'$ con $0\le j'<d$ y $\operatorname{mcd}(j',d)=1$, y de esos hay $\varphi(d)$.

∎

Para el grupo simétrico, el tipo de ciclos de una permutación de $n$ elementos es una partición $\lambda\vdash n$: sus partes son los largos de los ciclos. Reaparece el diagrama de Young del [capítulo 4](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html), con una fila por ciclo. Se escribe $m_i(\lambda)$ para el número de partes iguales a $i$ y $t_\lambda=t_{\lambda_1}t_{\lambda_2}\cdots$.

**Proposición 6.5** (índice de ciclos del grupo simétrico). El número de permutaciones de $S_n$ con tipo de ciclos $\lambda$ es $n!/z_\lambda$, con $z_\lambda=\prod_i i^{m_i(\lambda)}m_i(\lambda)!$. Por tanto

$$
Z_{S_n}=\sum_{\lambda\vdash n}\frac{t_\lambda}{z_\lambda}.\tag{6.4}
$$

La idea: se escriben los $n$ elementos en todos los órdenes en el molde de ciclos de $\lambda$, y cada permutación aparece exactamente $z_\lambda$ veces.

**Demostración · [Proposición 6.5](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#c06-simetrico).** Se fija un molde: $m_1$ ciclos de largo $1$, después $m_2$ de largo $2$, y así, con los huecos en orden. Cada una de las $n!$ listas de $\{1,\dots,n\}$ llena el molde y da una permutación de tipo $\lambda$, y toda permutación de tipo $\lambda$ sale así. Dos listas dan la misma permutación si y solo si una se obtiene de la otra rotando dentro de cada ciclo ($i$ rotaciones por cada ciclo de largo $i$) o permutando entre sí los ciclos del mismo largo ($m_i!$ maneras). Esas operaciones forman un grupo de orden $z_\lambda$ que actúa sin puntos fijos sobre las listas, así que cada permutación sale $z_\lambda$ veces. Por órbita-estabilizador hay $n!/z_\lambda$ permutaciones de tipo $\lambda$, y [(6.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#eq:c06-indice) da la fórmula.

∎

Para $n=4$: los tipos $(1,1,1,1)$, $(2,1,1)$, $(2,2)$, $(3,1)$ y $(4)$ tienen $z_\lambda=24,4,8,3,4$, y por tanto $1,6,3,8,6$ permutaciones. Así $Z_{S_4}=\frac1{24}(t_1^4+6t_1^2t_2+3t_2^2+8t_1t_3+6t_4)$. Los números $z_\lambda$ vuelven en el [capítulo 7](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html), como normalización del producto escalar de las funciones simétricas.

> **Laboratorio interactivo: El índice de ciclos: elige un grupo (cíclico, diédrico, simétrico, rotaciones del cubo) y mira la estructura de ciclos de cada elemento**
>
> Elige el grupo y el número de posiciones. La tabla agrupa los elementos por tipo de ciclos, con el monomio que aporta cada tipo y cuántos elementos lo tienen; abajo aparece $Z_G$. Toca un tipo para ver sus elementos en notación de ciclos.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-lab-2

## El teorema de enumeración de Pólya, con demostración a partir de Burnside

Ya están todas las piezas. Sea $p_i=y_1^i+y_2^i+\cdots+y_m^i$ la **suma de potencias** (*power sum*) de los colores; por ejemplo, con blanco y negro, $p_1=x+y$, $p_2=x^2+y^2$.

**Teorema 6.6** (teorema de enumeración de Pólya). Sea $G$ un grupo finito que actúa sobre un conjunto finito $X$ de posiciones y sean $m$ colores con variables $y_1,\dots,y_m$. La suma de los pesos de las órbitas de coloraciones $X\to\{1,\dots,m\}$ es

$$
\sum_{O}w(O)=Z_G(p_1,p_2,\dots,p_n),\qquad p_i=y_1^i+\cdots+y_m^i.\tag{6.5}
$$

Es decir, el coeficiente de $y_1^{a_1}\cdots y_m^{a_m}$ en $Z_G(p_1,\dots,p_n)$ es el número de coloraciones con contenido $(a_1,\dots,a_m)$ salvo la acción de $G$.

La idea: una coloración fija por $g$ es constante en cada ciclo de $g$. Elegir un color por ciclo es elegir un término de un producto, y un ciclo de largo $i$ pintado con el color $j$ aporta $y_j^i$; la suma sobre los colores de ese ciclo es $p_i$.

**Demostración · [Teorema 6.6](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#c06-polya).** Se aplica [Lema 6.2](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#c06-burnside-pesos) a la acción sobre las coloraciones con el peso $w$. Basta probar que, para cada $g\in G$,

$$
\sum_{f\in\operatorname{Fix}(g)}w(f)=p_1^{c_1(g)}p_2^{c_2(g)}\cdots p_n^{c_n(g)}.
$$

Si $g\cdot f=f$, entonces $f(g^{-1}\cdot x)=f(x)$ para todo $x$, así que $f$ toma el mismo valor en $x,g\cdot x,g^2\cdot x,\dots$: es constante en cada ciclo de $g$. Recíprocamente, toda $f$ constante en los ciclos de $g$ queda fija. Las coloraciones fijas corresponden entonces a las maneras de elegir un color $j_C$ para cada ciclo $C$, y el peso de la coloración es $\prod_Cy_{j_C}^{|C|}$. Sumar sobre todas las elecciones independientes es desarrollar el producto

$$
\prod_{C}\bigl(y_1^{|C|}+\cdots+y_m^{|C|}\bigr)=\prod_Cp_{|C|}=\prod_ip_i^{c_i(g)}.
$$

Se promedia sobre $g$ y queda $Z_G(p_1,\dots,p_n)$.

∎

**Corolario 6.7** (el número de órbitas). El número de coloraciones con $m$ colores salvo la acción de $G$ es $Z_G(m,m,\dots,m)$.

Basta poner $y_1=\cdots=y_m=1$: cada $p_i$ vale $m$ y cada órbita pesa $1$. Es el lema de Burnside, porque $m^{c_1(g)+\cdots+c_n(g)}$ es el número de pinturas que fija $g$.

**Ejemplo 6.8** (el inventario de los collares de 4 cuentas). Con $Z_{C_4}=\frac14(t_1^4+t_2^2+2t_4)$ y dos colores,

$$
\tfrac14\bigl[(x+y)^4+(x^2+y^2)^2+2(x^4+y^4)\bigr]=x^4+x^3y+2x^2y^2+xy^3+y^4.
$$

El $2$ de $x^2y^2$ son las dos órbitas con dos negras: juntas o enfrentadas. La suma de los coeficientes es $6$, los collares del lema de Burnside.

*Diagrama: **La demostración paso a paso, con el giro de dos lugares.** El giro $\rho^2$ de un collar de $4$ cuentas tiene dos ciclos de largo $2$: $\{1,3\}$ y $\{2,4\}$. Una pintura fija es constante en cada ciclo; cada ciclo elige blanco ($x^2$) o negro ($y^2$), y las cuatro elecciones suman $(x^2+y^2)^2=p_2^2$. Se hace lo mismo con cada giro, se promedia y sale el inventario.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-diagrama-3))

> **Laboratorio interactivo: Pólya con pesos: sustituye en el índice de ciclos y mira el polinomio que cuenta las coloraciones con cuántas de cada color**
>
> Elige el grupo y el número de colores. Se muestran $Z_G$, la sustitución $t_i\mapsto p_i$ y el polinomio resultante como tabla de contenidos. Elige un contenido (por ejemplo, $2$ rojas, $2$ azules y $2$ verdes) y compara su coeficiente con el conteo por fuerza bruta de las órbitas con ese contenido.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-lab-4

## Collares y pulseras: los grupos cíclico y diédrico

Un **collar** (*necklace*) es una coloración de $n$ cuentas en círculo salvo giros, el grupo $C_n$. Una **pulsera** (*bracelet*) es lo mismo salvo giros y vueltas, el grupo diédrico $D_n$ de orden $2n$. Por [(6.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#eq:c06-ciclico), los collares de $n$ cuentas con contenido dado se leen en $Z_{C_n}(p_1,\dots,p_n)$. Para las pulseras hace falta saber cómo son los reflejos.

**Proposición 6.9** (índice de ciclos del grupo diédrico)

$$
Z_{D_n}=\frac12Z_{C_n}+\begin{cases}\dfrac12\,t_1t_2^{(n-1)/2},& n\text{ impar},\\[2mm]\dfrac14\bigl(t_2^{n/2}+t_1^2t_2^{(n-2)/2}\bigr),& n\text{ par}.\end{cases}\tag{6.6}
$$

La idea: los $n$ giros dan la mitad de $Z_{C_n}$, porque ahora se divide entre $2n$. Los $n$ reflejos son simetrías por un eje, y su tipo depende de si el eje pasa por cuentas o entre cuentas.

**Demostración · [Proposición 6.9](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#c06-diedrico).** Los giros aportan $\frac1{2n}\sum_j(\text{monomio de }\rho^j)=\frac12Z_{C_n}$. Un reflejo es una permutación de orden $2$: sus ciclos son puntos fijos (las cuentas sobre el eje) y transposiciones. Si $n$ es impar, cada uno de los $n$ ejes pasa por una cuenta y por el punto medio del lado opuesto: un punto fijo y $(n-1)/2$ transposiciones, $\frac{n}{2n}t_1t_2^{(n-1)/2}$. Si $n$ es par, $n/2$ ejes pasan por dos cuentas opuestas (dos puntos fijos y $(n-2)/2$ transposiciones) y $n/2$ ejes pasan por puntos medios de lados opuestos ($n/2$ transposiciones); cada grupo aporta $\frac{n/2}{2n}=\frac14$ de su monomio.

∎

*Diagrama: **Los reflejos según la paridad.** Un pentágono y un hexágono de cuentas con un eje de cada clase. En el pentágono, todo eje pasa por una cuenta y por un lado: tipo $t_1t_2^2$. En el hexágono, un eje por dos cuentas opuestas da $t_1^2t_2^2$ y un eje por dos lados opuestos da $t_2^3$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-diagrama-5))

**Ejemplo 6.10** (seis cuentas, tres colores). Con $n=6$: $Z_{C_6}=\frac16(t_1^6+t_2^3+2t_3^2+2t_6)$ y, por [(6.6)](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#eq:c06-diedrico), $Z_{D_6}=\frac1{12}(t_1^6+3t_1^2t_2^2+4t_2^3+2t_3^2+2t_6)$. Con tres colores, $Z_{C_6}(3,\dots,3)=\frac16(729+27+18+6)=130$ collares y $Z_{D_6}(3,\dots,3)=\frac1{12}(729+243+108+18+6)=92$ pulseras. Con los pesos, el coeficiente de $y_1^2y_2^2y_3^2$ es $16$ para collares y $11$ para pulseras.

Una pulsera junta a lo sumo dos collares: uno y su imagen en el espejo. Cuando son distintos, el collar es **quiral** (*chiral*). Con dos colores y seis cuentas hay $14$ collares y $13$ pulseras: exactamente un par quiral, $\mathsf{001011}$ y $\mathsf{001101}$, que en el inventario aparece en el término $x^3y^3$ (cuatro collares, tres pulseras).

*Diagrama: **Un par quiral.** Los collares $\mathsf{001011}$ y $\mathsf{001101}$ de seis cuentas, uno junto al otro con el eje del espejo en medio. Ningún giro lleva uno en el otro, pero el reflejo sí: son dos collares y una sola pulsera. Abajo, el término $x^3y^3$ del inventario de $C_6$ ($4$) y el de $D_6$ ($3$).* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-diagrama-6))

El índice de ciclos de $C_n$ también da una fórmula para los collares con un número fijo de cuentas negras, sin desarrollar ningún polinomio.

**Corolario 6.11** (collares con k cuentas negras). El número de collares de $n$ cuentas con $k$ negras y $n-k$ blancas es

$$
\frac1n\sum_{d\mid\operatorname{mcd}(n,k)}\varphi(d)\binom{n/d}{k/d}.
$$

**Demostración · [Corolario 6.11](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#c06-collares-contenido).** Con blanco $x$ y negro $y$, por [Teorema 6.6](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#c06-polya) y [(6.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#eq:c06-ciclico) es el coeficiente de $x^{n-k}y^k$ en $\frac1n\sum_{d\mid n}\varphi(d)(x^d+y^d)^{n/d}$. Al desarrollar $(x^d+y^d)^{n/d}$ solo aparecen potencias de $y$ múltiplos de $d$; el término $x^{n-k}y^k$ aparece si $d\mid k$, con coeficiente $\binom{n/d}{k/d}$, y $d\mid k$ junto con $d\mid n$ es $d\mid\operatorname{mcd}(n,k)$.

∎

> **Laboratorio interactivo: El collar: elige el número de cuentas y de colores y mira las coloraciones agrupadas en órbitas por los giros**
>
> Elige $n$ y el número de colores, y si se permiten también las vueltas (pulseras). Cada tarjeta es una órbita: un representante, su tamaño y su contenido. Las tarjetas se agrupan por contenido, y la lectura compara cada grupo con el coeficiente que da Pólya. Toca una órbita para ver todas sus pinturas.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-lab-1

### Práctica (en la terminal): El índice de ciclos de los grupos cíclico y diédrico con SymPy

Vas a construir $Z_{C_6}$ y $Z_{D_6}$ recorriendo los elementos de cada grupo, sustituir $t_i\mapsto x_1^i+x_2^i+x_3^i$ y leer los coeficientes. Usa la carpeta `combinatoria-algebraica` y su entorno; si no la tienes, créala como en el [capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html). Para entrar:

```
# Windows
cd $HOME\combinatoria-algebraica
.venv\Scripts\activate

# macOS y Linux
cd ~/combinatoria-algebraica
source .venv/bin/activate
```

1. Guarda este programa como `polya.py`:

```
"""Pólya para collares y pulseras: el índice de ciclos y la sustitución t_i -> x1^i + x2^i + x3^i."""
from sympy import symbols, Rational, expand
from sympy.combinatorics.named_groups import DihedralGroup, CyclicGroup

x1, x2, x3 = symbols("x1 x2 x3")
t = symbols("t1:13")                      # t1, t2, ..., t12

def indice_de_ciclos(G):
    """Z_G: el promedio, sobre los elementos, del monomio t_1^c1 t_2^c2 ... de su tipo de ciclos."""
    total = 0
    for g in G.elements:
        monomio = 1
        for largo, cuantos in g.cycle_structure.items():
            monomio *= t[largo - 1] ** cuantos
        total += monomio
    return expand(Rational(1, G.order()) * total)

def polya(Z, n, colores):
    """Sustituye t_i por la suma de potencias p_i de los colores."""
    sust = {t[i - 1]: sum(c**i for c in colores) for i in range(1, n + 1)}
    return expand(Z.subs(sust))

n = 6
for nombre, G in [("C6 (collares)", CyclicGroup(n)), ("D6 (pulseras)", DihedralGroup(n))]:
    Z = indice_de_ciclos(G)
    P = polya(Z, n, (x1, x2, x3))
    print(nombre)
    print("  Z =", Z)
    print("  con 2, 2 y 2 cuentas de cada color:", P.coeff(x1, 2).coeff(x2, 2).coeff(x3, 2))
    print("  con 3 cuentas x1 y 3 cuentas x2:", P.coeff(x1, 3).coeff(x2, 3).coeff(x3, 0))
    print("  total (todos los colores = 1):", P.subs({x1: 1, x2: 1, x3: 1}))
    burnside = sum(3 ** len(g.full_cyclic_form) for g in G.elements) // G.order()
    print("  Burnside con 3 colores:", burnside)
```

2. Córrelo:

```
# Windows
python polya.py

# macOS y Linux
python3 polya.py
```

En esta máquina, la salida fue:

```
C6 (collares)
  Z = t1**6/6 + t2**3/6 + t3**2/3 + t6/3
  con 2, 2 y 2 cuentas de cada color: 16
  con 3 cuentas x1 y 3 cuentas x2: 4
  total (todos los colores = 1): 130
  Burnside con 3 colores: 130
D6 (pulseras)
  Z = t1**6/12 + t1**2*t2**2/4 + t2**3/3 + t3**2/6 + t6/6
  con 2, 2 y 2 cuentas de cada color: 11
  con 3 cuentas x1 y 3 cuentas x2: 3
  total (todos los colores = 1): 92
  Burnside con 3 colores: 92
```

**Qué observar:** los coeficientes del polinomio cuentan pulseras o collares con un contenido dado, y la suma de todos, que se obtiene poniendo cada color en $1$, coincide con Burnside. El término de $D_6$ con $t_2^3$ vale $\frac4{12}=\frac13$: el giro de media vuelta más los tres reflejos por lados opuestos. Entre $C_6$ y $D_6$ el conteo con tres y tres baja de $4$ a $3$: es el par quiral de la figura.

## Colorear las caras del cubo: el grupo de rotaciones

Los $24$ giros del cubo y su reparto por ejes están en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html): la identidad, $6$ giros de $\pm90^\circ$ y $3$ de $180^\circ$ por ejes de caras opuestas, $8$ de $\pm120^\circ$ por ejes de vértices opuestos y $6$ de $180^\circ$ por ejes de aristas opuestas. Allí se usaron solo los números de ciclos. Para Pólya hacen falta los largos.

Sobre las seis caras: la identidad da $t_1^6$. Un giro de $90^\circ$ deja fijas las dos caras del eje y mueve las otras cuatro en un ciclo: $t_1^2t_4$. Uno de $180^\circ$ por el mismo eje cambia las cuatro caras laterales de a pares: $t_1^2t_2^2$. Uno de $120^\circ$ por una diagonal mueve las tres caras que tocan cada vértice del eje: $t_3^2$. Y uno de $180^\circ$ por el eje de dos aristas opuestas cambia las caras de a pares: $t_2^3$. Así

$$
Z_{\text{cubo, caras}}=\frac1{24}\left(t_1^6+6t_1^2t_4+3t_1^2t_2^2+8t_3^2+6t_2^3\right).\tag{6.7}
$$

**Ejemplo 6.12** (el inventario del cubo con dos colores). Con rojo ($r$) y azul ($a$),

$$
Z_{\text{cubo}}(p_1,\dots,p_4)=r^6+r^5a+2r^4a^2+2r^3a^3+2r^2a^4+ra^5+a^6.
$$

Los coeficientes suman $10$, los cubos de dos colores. Con tres caras rojas y tres azules hay $2$ cubos: las tres rojas comparten un vértice, o dos rojas son opuestas y la tercera las une como una banda. Con tres colores y dos caras de cada uno hay $6$.

*Diagrama: **El cubo por tipos de giro.** Arriba, una fila por cada clase de giros con su eje, cuántos giros tiene y el monomio que aportan sobre las caras: $t_1^6$, $6\,t_1^2t_4$, $3\,t_1^2t_2^2$, $8\,t_3^2$ y $6\,t_2^3$. Abajo, los dos cubos con tres caras rojas y tres azules, dibujados como desarrollos planos: las tres rojas alrededor de un vértice y las tres rojas en banda.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-diagrama-7))

> **Laboratorio interactivo: El cubo que gira: colorea las caras y gíralo para ver qué coloraciones son la misma**
>
> Toca una cara del desarrollo para cambiar su color (hay tres colores) y gira el cubo con los botones por cada eje. La vista en perspectiva muestra tres caras; la lectura dice el tamaño de la órbita de tu pintura, cuántos giros la dejan igual y cuántos cubos distintos hay con su mismo contenido según Pólya.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-lab-3

## Grafos no etiquetados: contar salvo isomorfismo

Un grafo simple con vértices $\{1,\dots,n\}$ es una coloración de los $\binom n2$ pares de vértices con dos colores: arista o no arista ([Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/08-grafos.html)). Hay $2^{\binom n2}$ grafos **etiquetados**. Dos grafos son **isomorfos** (*isomorphic*) si una permutación de los vértices lleva uno en el otro, y un grafo **no etiquetado** (*unlabeled graph*) es una clase de isomorfismo: una órbita de $S_n$ actuando sobre los pares. Con Pólya, basta el índice de ciclos de esa acción.

**Proposición 6.13** (el tipo de ciclos sobre los pares). Sea $\sigma\in S_n$ y $\sigma^{(2)}$ la permutación que induce sobre los pares $\{u,v\}$. Entonces:

- un ciclo de $\sigma$ de largo $i$ impar aporta $(i-1)/2$ ciclos de largo $i$ de $\sigma^{(2)}$; uno de largo $i$ par aporta $(i-2)/2$ ciclos de largo $i$ y uno de largo $i/2$;
- dos ciclos de $\sigma$ de largos $i$ y $j$ aportan $\operatorname{mcd}(i,j)$ ciclos de largo $\operatorname{mcm}(i,j)$, formados por los pares con un extremo en cada uno.

La idea: se sigue el par $\{u,v\}$ bajo las potencias de $\sigma$ y se cuenta cuándo vuelve.

**Demostración · [Proposición 6.13](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#c06-pares).** Si $u,v$ están en un mismo ciclo de largo $i$, se identifican con $0$ y $s$ en $\mathbb Z/i\mathbb Z$ ($0<s<i$) y $\sigma$ suma $1$. El par $\{0,s\}$ vuelve a sí mismo tras $k$ pasos si $\{k,s+k\}=\{0,s\}$, es decir, si $k\equiv0$, o si $k\equiv s$ y $s+k\equiv0$, lo que pide $2s\equiv0$, o sea $s=i/2$. Así el par de «diámetro» $\{0,i/2\}$ (solo si $i$ es par) tiene órbita de largo $i/2$ y los demás pares, de largo $i$. Hay $\binom i2$ pares: si $i$ es impar forman $\binom i2/i=(i-1)/2$ ciclos; si $i$ es par, los $i/2$ diámetros forman un ciclo y los $\binom i2-i/2=i(i-2)/2$ restantes, $(i-2)/2$ ciclos de largo $i$. Si $u$ está en un ciclo de largo $i$ y $v$ en otro de largo $j$, el par vuelve tras $k$ pasos si y solo si $i\mid k$ y $j\mid k$: el largo es $\operatorname{mcm}(i,j)$, y los $ij$ pares se reparten en $ij/\operatorname{mcm}(i,j)=\operatorname{mcd}(i,j)$ ciclos.

∎

**Ejemplo 6.14** (los once grafos de cuatro vértices). En $S_4$, la identidad induce $t_1^6$. Una transposición $(1\,2)$ fija los pares $\{1,2\}$ y $\{3,4\}$ y cambia $\{1,3\}\leftrightarrow\{2,3\}$ y $\{1,4\}\leftrightarrow\{2,4\}$: $t_1^2t_2^2$. Un producto $(1\,2)(3\,4)$ también da $t_1^2t_2^2$. Un $3$-ciclo da $t_3^2$ y un $4$-ciclo, $t_2t_4$. Con las cantidades $1,6,3,8,6$:

$$
Z_{S_4^{(2)}}=\tfrac1{24}\left(t_1^6+9t_1^2t_2^2+8t_3^2+6t_2t_4\right).
$$

Con $p_i=1+y^i$ (no arista, arista) sale $1+y+2y^2+3y^3+2y^4+y^5+y^6$: once grafos, con $0,1,\dots,6$ aristas.

*Diagrama: **Una permutación de vértices mueve las aristas.** A la izquierda, $K_4$ con la permutación $\sigma=(1\,2\,3)$ de sus vértices. A la derecha, la permutación que induce sobre las seis aristas: dos ciclos de largo $3$, uno con las aristas del triángulo $123$ y otro con las que van al vértice $4$. Un grafo queda fijo por $\sigma$ si toma o deja enteras cada una de esas dos familias.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-diagrama-8))

*Diagrama: **Los once grafos no etiquetados de cuatro vértices.** Agrupados por número de aristas, de $0$ a $6$: $1,1,2,3,2,1,1$. Debajo de cada uno, cuántos grafos etiquetados representa, que es $4!/|\operatorname{Aut}|$; la suma de todos es $2^6=64$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-diagrama-9))

Los números de grafos no etiquetados con $n=1,\dots,8$ vértices son $1,2,4,11,34,156,1044,12346$ (OEIS A000088). Crecen como $2^{\binom n2}/n!$: casi todos los grafos grandes no tienen simetrías, y cada clase tiene casi $n!$ etiquetados. Pólya cuenta las clases; encontrarlas una por una, o decidir si dos grafos dados son isomorfos, es otro problema, el que resuelven nauty y sus parientes.

> **Laboratorio interactivo: Grafos no etiquetados: para n hasta 5, mira todos los grafos etiquetados agrupados en clases de isomorfismo**
>
> Elige $n$. El laboratorio genera los $2^{\binom n2}$ grafos etiquetados, los agrupa por clase de isomorfismo y dibuja un representante de cada clase con su tamaño. Toca una clase para ver todos sus grafos etiquetados. La lectura compara el número de clases con Pólya y cada tamaño con $n!/|\operatorname{Aut}|$.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-lab-5

### Práctica (en la terminal): El atlas de grafos de NetworkX contra Pólya

NetworkX trae un atlas con todos los grafos no etiquetados de hasta $7$ vértices. Vas a contarlos y compararlos con el índice de ciclos sobre los pares. Usa la carpeta y el entorno de la práctica anterior.

1. Guarda este programa como `atlas.py`:

```
"""Grafos no etiquetados: el atlas de NetworkX contra el conteo de Pólya."""
from collections import Counter
from math import factorial, gcd

import networkx as nx
from sympy.utilities.iterables import partitions

def polya_grafos(n):
    """Cuenta los grafos de n vértices salvo isomorfismo con el índice de ciclos sobre los pares."""
    total = 0
    for tipo in partitions(n):
        z = 1
        for i, m in tipo.items():
            z *= i**m * factorial(m)
        ciclos = [i for i, m in tipo.items() for _ in range(m)]
        c = 0                                    # ciclos de la permutación inducida sobre los pares
        for a, i in enumerate(ciclos):
            c += i // 2                          # pares dentro de un ciclo de largo i
            c += sum(gcd(i, j) for j in ciclos[a + 1:])   # pares entre dos ciclos
        total += factorial(n) // z * 2**c
    return total // factorial(n)

atlas = nx.graph_atlas_g()                       # todos los grafos de 0 a 7 vértices
por_n = Counter(G.number_of_nodes() for G in atlas)
for n in range(1, 8):
    print(n, "atlas:", por_n[n], " Pólya:", polya_grafos(n))

aristas = Counter(G.number_of_edges() for G in atlas if G.number_of_nodes() == 4)
print("n = 4 por número de aristas:", dict(sorted(aristas.items())))
```

2. Córrelo:

```
# Windows
python atlas.py

# macOS y Linux
python3 atlas.py
```

En esta máquina, la salida fue:

```
1 atlas: 1  Pólya: 1
2 atlas: 2  Pólya: 2
3 atlas: 4  Pólya: 4
4 atlas: 11  Pólya: 11
5 atlas: 34  Pólya: 34
6 atlas: 156  Pólya: 156
7 atlas: 1044  Pólya: 1044
n = 4 por número de aristas: {0: 1, 1: 1, 2: 2, 3: 3, 4: 2, 5: 1, 6: 1}
```

**Qué observar:** el atlas tiene los grafos uno por uno (son $1253$ contando el de cero vértices) y Pólya los cuenta sin construir ninguno, sumando sobre las $15$ particiones de $7$ en lugar de recorrer $2^{21}$ grafos etiquetados. La función usa $i/\!/2$ ciclos dentro de un ciclo de largo $i$, que es $(i-1)/2$ o $(i-2)/2+1$ según la paridad, y $\operatorname{mcd}(i,j)$ entre dos ciclos: la [Proposición 6.13](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#c06-pares). La última línea es el inventario por aristas del ejemplo de los once grafos.

## Isómeros químicos: la aplicación con la que Pólya lo publicó

George Pólya publicó el teorema en 1937, en un artículo largo de *Acta Mathematica* cuyo título habla de grupos, grafos y compuestos químicos. John Howard Redfield había llegado a una idea equivalente en 1927, pero su trabajo pasó inadvertido durante décadas. Y Arthur Cayley ya había contado en la década de 1870 los **isómeros** (*isomers*) de los alcanos, moléculas con la misma fórmula y distinta estructura, contando árboles.

El ejemplo más simple es el benceno, un anillo de seis carbonos con un hidrógeno en cada uno. Sustituir algunos hidrógenos por cloro es colorear los seis vértices de un hexágono con dos colores, salvo las simetrías del anillo, que son las de $D_6$. Con $p_i=h^i+c^i$ en $Z_{D_6}$ sale

$$
h^6+h^5c+3h^4c^2+3h^3c^3+3h^2c^4+hc^5+c^6.
$$

El $3$ de $h^4c^2$ son los tres diclorobencenos que los químicos llaman *orto*, *meta* y *para*: los dos cloros en carbonos vecinos, separados por uno o enfrentados. Con dos sustituyentes distintos $X$ e $Y$ (contenido $h^4xy$) también hay $3$.

*Diagrama: **Isómeros contados por Pólya.** Arriba, los tres diclorobencenos (orto, meta y para) como hexágonos con dos vértices marcados. Abajo, un carbono con cuatro sustituyentes distintos en los vértices de un tetraedro: con los $12$ giros hay $2$ moléculas, una imagen especular de la otra; si se permiten también los reflejos ($S_4$), hay $1$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#06-diagrama-10))

En el espacio, el metano $\mathrm{CH_4}$ tiene el carbono en el centro de un tetraedro y los cuatro hidrógenos en los vértices. Los giros del tetraedro forman el grupo $A_4$ de orden $12$: la identidad, $8$ giros de $120^\circ$ por un vértice (un punto fijo y un $3$-ciclo) y $3$ medias vueltas por ejes de aristas opuestas (dos $2$-ciclos). Entonces $Z=\frac1{12}(t_1^4+8t_1t_3+3t_2^2)$. Con cuatro sustituyentes distintos, como en $\mathrm{CHFClBr}$, el coeficiente de $y_1y_2y_3y_4$ en $Z(p_1,p_2,p_3)$ es $\frac{4!}{12}=2$: hay dos moléculas, imágenes especulares una de otra que ningún giro superpone. Es la **quiralidad** (*chirality*) de los químicos, y el par de moléculas son **enantiómeros** (*enantiomers*). Con el grupo $S_4$, que agrega los reflejos, el mismo coeficiente vale $1$.

El conteo de los alcanos usa Pólya de forma recursiva. Un **radical alquilo** $\mathrm{C}_n\mathrm{H}_{2n+1}$ es un carbono unido a la raíz y a otros tres lugares, cada uno vacío (un hidrógeno) o con un radical más chico, y esos tres lugares se pueden permutar. Si $A(x)=\sum a_nx^n$ cuenta los radicales por número de carbonos, Pólya con el grupo $S_3$ de los tres lugares da

$$
A(x)=1+x\,Z_{S_3}\bigl(A(x),A(x^2),A(x^3)\bigr)=1+\frac x6\Bigl(A(x)^3+3A(x)A(x^2)+2A(x^3)\Bigr).\tag{6.8}
$$

La sustitución $t_i\mapsto A(x^i)$ es la versión de Pólya en la que los «colores» son los propios radicales, pesados por su número de carbonos. Iterando en el anillo de series del [capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html), los coeficientes son $1,1,1,2,4,8,17,39,89,211,\dots$ (OEIS A000598): un metilo, un etilo, dos propilos, cuatro butilos. Con una ecuación parecida para los árboles sin raíz salen los alcanos: $1,1,1,2,3,5,9,18,35,75$ para $n=1,\dots,10$ (OEIS A000602), con los dos butanos y los tres pentanos de los libros de química.

> **En la práctica.** **Dónde se cuenta con Pólya hoy.** En **química computacional**, los generadores de estructuras moleculares, que listan todos los isómeros compatibles con una fórmula o con un espectro, usan acciones de grupos para no repetir moléculas, y el conteo de Pólya les dice cuántas deberían salir. En **teoría de grafos y redes**, el índice de ciclos sobre los pares cuenta las clases de isomorfismo, y programas como nauty (con su envoltorio de Python `pynauty`) o la función `is_isomorphic` de NetworkX las distinguen una por una. En **diseño de circuitos**, las herramientas de síntesis lógica agrupan las funciones booleanas salvo permutar y negar entradas, y el número de esas clases sale de un índice de ciclos. Para calcular, SageMath trae `cycle_index()` en todo grupo de permutaciones (por ejemplo, `DihedralGroup(6).cycle_index()`), que devuelve el índice escrito en la base de sumas de potencias del [capítulo 7](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html); se prueba sin instalar nada en [SageMathCell](https://sagecell.sagemath.org/). La OEIS guarda las sucesiones de collares, pulseras, grafos e isómeros con sus fórmulas.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Escribe $Z_{C_5}$ con [(6.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#eq:c06-ciclico) y calcula cuántos collares de $5$ cuentas tienen exactamente $2$ negras y $3$ blancas.

**Pista.** Los divisores de $5$ son $1$ y $5$, con $\varphi(1)=1$ y $\varphi(5)=4$.

**Solución.** $Z_{C_5}=\frac15(t_1^5+4t_5)$. Con $p_1=x+y$ y $p_5=x^5+y^5$, el coeficiente de $x^3y^2$ es $\frac15\binom52=2$ (el término $4p_5$ no tiene $x^3y^2$). Son las dos negras juntas o separadas por una blanca.

**Ejercicio 6.2** ★☆☆. Comprueba con [Proposición 6.5](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#c06-simetrico) que los tipos de ciclos de $S_4$ tienen $1,6,3,8,6$ elementos y que suman $24$.

**Pista.** Calcula $z_\lambda=\prod_ii^{m_i}m_i!$ para $(1^4)$, $(2,1^2)$, $(2^2)$, $(3,1)$ y $(4)$.

**Solución.** $z_{(1^4)}=1^4\cdot4!=24$, $z_{(2,1,1)}=2\cdot1\cdot1^2\cdot2!=4$, $z_{(2,2)}=2^2\cdot2!=8$, $z_{(3,1)}=3\cdot1=3$, $z_{(4)}=4$. Los cocientes $24/z_\lambda$ son $1,6,3,8,6$, y $1+6+3+8+6=24$.

**Ejercicio 6.3** ★★☆. Calcula $Z_{D_5}$ y el número de pulseras de $5$ cuentas con $3$ colores. Compáralo con los $51$ collares.

**Pista.** $n=5$ es impar: los cinco reflejos tienen tipo $t_1t_2^2$.

**Solución.** $Z_{D_5}=\frac1{10}(t_1^5+4t_5+5t_1t_2^2)$. Con $3$ colores: $\frac1{10}(243+12+135)=\frac{390}{10}=39$ pulseras, contra $\frac15(243+12)=51$ collares. Hay $12$ pares quirales: $51-39=12$.

**Ejercicio 6.4** ★★☆. Halla el índice de ciclos de los giros del cubo actuando sobre sus $8$ vértices y cuenta los cubos con los vértices pintados de $2$ colores.

**Pista.** Un giro de $90^\circ$ por un eje de caras mueve los cuatro vértices de cada cara del eje en un ciclo. Uno de $120^\circ$ deja fijos los dos vértices del eje.

**Solución.** Identidad $t_1^8$; giros de $\pm90^\circ$ (6), $t_4^2$; de $180^\circ$ por caras (3), $t_2^4$; de $\pm120^\circ$ (8), $t_1^2t_3^2$; de $180^\circ$ por aristas (6), $t_2^4$. Así $Z=\frac1{24}(t_1^8+6t_4^2+9t_2^4+8t_1^2t_3^2)$ y con $2$ colores, $\frac1{24}(256+24+144+128)=\frac{552}{24}=23$.

**Ejercicio 6.5** ★★☆. Lista los grafos no etiquetados de $4$ vértices con $3$ aristas y comprueba que son $3$, como dice el coeficiente de $y^3$ del ejemplo de los once grafos.

**Pista.** Tres aristas pueden cerrar un triángulo o no. Si no lo cierran, mira el grado máximo.

**Solución.** El triángulo con un vértice aislado ($K_3\cup K_1$), el camino de cuatro vértices $P_4$ y la estrella $K_{1,3}$. Cubren todos los casos: si no hay triángulo, el grafo es un árbol de $4$ vértices, y los árboles de $4$ vértices son el camino y la estrella.

**Ejercicio 6.6** ★★☆. Usa $Z_{D_6}$ para contar los derivados del benceno con dos cloros y un bromo ($\mathrm{C_6H_3Cl_2Br}$).

**Pista.** Es el coeficiente de $h^3c^2b$ en $Z_{D_6}(p_1,\dots,p_6)$ con $p_i=h^i+c^i+b^i$. Solo los términos $t_1^6$ y $t_1^2t_2^2$ pueden aportar, porque el contenido tiene un $1$.

**Solución.** De $t_1^6$: el multinomial $\frac{6!}{3!\,2!\,1!}=60$. De $3t_1^2t_2^2$: $p_1^2p_2^2$ con $b$ en un $p_1$ (que aporta $b$), el otro $p_1$ y los dos $p_2$ deben dar $h^3c^2$: el otro $p_1$ es $h$ y los $p_2$ son $h^2$ y $c^2$ en algún orden; son $2\cdot2=4$ maneras, por $3$: $12$. Total $\frac1{12}(60+12)=6$ isómeros.

**Ejercicio 6.7** ★★★. Demuestra que el número de collares de $n$ cuentas con $2$ colores es $\frac1n\sum_{d\mid n}\varphi(d)2^{n/d}$ y deduce que $n$ divide a $\sum_{d\mid n}\varphi(d)2^{n/d}$. Compruébalo para $n=6$.

**Pista.** Es el [Corolario 6.7](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#c06-polya-total) con [(6.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#eq:c06-ciclico). Un número de órbitas es entero.

**Solución.** Con $m=2$, cada $t_d$ vale $2$ y $Z_{C_n}(2,\dots,2)=\frac1n\sum_{d\mid n}\varphi(d)2^{n/d}$. Como cuenta órbitas, es entero, así que $n$ divide a la suma. Para $n=6$: $\varphi(1)2^6+\varphi(2)2^3+\varphi(3)2^2+\varphi(6)2=64+8+8+4=84=6\cdot14$: $14$ collares.

**Ejercicio 6.8** ★★★. Calcula con [(6.8)](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html#eq:c06-radicales) los coeficientes $a_0,\dots,a_4$ y dibuja los cuatro radicales butilo ($n=4$).

**Pista.** Con $a_0=1$, el coeficiente $a_n$ es el de $x^{n-1}$ en $\frac16(A^3+3A(x)A(x^2)+2A(x^3))$, que solo usa $a_0,\dots,a_{n-1}$.

**Solución.** $a_1=\frac16(1+3+2)=1$. Para $a_2$, el coeficiente de $x$: $A^3$ da $3a_1=3$, $A(x)A(x^2)$ da $a_1=1$ y $A(x^3)$ da $0$: $\frac16(3+3)=1$. Para $a_3$, el de $x^2$: $A^3$ da $3a_2+3a_1^2=6$, $A(x)A(x^2)$ da $a_2+a_1=2$, $A(x^3)$ da $0$: $\frac16(6+6)=2$. Para $a_4$, el de $x^3$: $A^3$ da $3a_3+6a_1a_2+a_1^3=13$, $A(x)A(x^2)$ da $a_3+a_1a_1=3$, $A(x^3)$ da $a_1=1$: $\frac16(13+9+2)=4$. Los butilos: la cadena recta (n-butilo), la que se une por el segundo carbono (sec-butilo), la ramificada por el extremo (isobutilo) y la que tiene el carbono de la raíz unido a otros tres (terc-butilo).

## Con la IA

### Prompt para la IA: Pólya con un objeto mío

```
Quiero contar las maneras de pintar las aristas de un tetraedro con dos colores, salvo giros, separadas por el número de aristas de cada color. No me des el resultado: pídeme primero el índice de ciclos de los 12 giros del tetraedro actuando sobre sus 6 aristas, revisa los tipos de ciclos que proponga para cada clase de giro y después guíame en la sustitución de cada t_i por la suma de potencias p_i. Al final compara mi polinomio con el tuyo.
```

### Prompt para la IA: Revisa mi demostración

```
Voy a escribir la demostración del teorema de Pólya a partir del lema de Burnside con pesos. Revisa si justifiqué que una coloración fija por g es constante en cada ciclo, si el producto de las sumas de potencias está bien explicado y si usé en algún lugar que el peso es constante en las órbitas. Señala los huecos sin reescribirla.
```

## La idea clave

Para contar salvo simetría, se promedia sobre el grupo: el índice de ciclos guarda todo lo que hace falta.

## Pruébate

### Pruébate

- **¿Qué es el índice de ciclos de una acción?**
  Respuesta: El promedio, sobre los elementos del grupo, del monomio $t_1^{c_1}t_2^{c_2}\cdots$ que registra cuántos ciclos de cada largo tiene cada uno.
- **¿Qué se sustituye en el índice de ciclos para obtener el inventario?**
  Respuesta: Cada $t_i$ por la suma de potencias $p_i=y_1^i+\cdots+y_m^i$ de los colores.
- **¿Por qué una coloración fija por $g$ es constante en los ciclos de $g$?**
  Respuesta: Porque $f(g^{-1}x)=f(x)$ para todo $x$, así que $f$ no cambia al recorrer un ciclo.
- **¿Cuántos collares y cuántas pulseras hay con $6$ cuentas y $3$ colores?**
  Respuesta: $130$ collares y $92$ pulseras.
- **¿Qué monomio aporta un giro de $90^\circ$ del cubo sobre sus caras?**
  Respuesta: $t_1^2t_4$: dos caras fijas y un ciclo de cuatro.
- **¿Cuántos grafos no etiquetados de $4$ vértices hay?**
  Respuesta: $11$, con $1,1,2,3,2,1,1$ de $0$ a $6$ aristas.
- **¿Por qué hay dos moléculas $\mathrm{CHFClBr}$?**
  Respuesta: Con los $12$ giros del tetraedro, las $24$ colocaciones forman $2$ órbitas, imágenes especulares una de otra.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una palabra de Lyndon y por qué los collares aperiódicos de $n$ cuentas con $k$ colores se cuentan con la función de Möbius de la teoría de números?
   Pista: busca «Lyndon words aperiodic necklaces Möbius function».
2. ¿Qué son las especies combinatorias de Joyal y cómo generalizan el índice de ciclos a clases de objetos con etiquetas?
   Pista: busca «combinatorial species cycle index series Joyal».
3. ¿Qué cuenta el teorema de De Bruijn cuando el grupo también actúa sobre los colores?
   Pista: busca «De Bruijn's generalization of Pólya's theorem color permutations».
4. ¿Por qué decidir si dos grafos son isomorfos no se sabe resolver en tiempo polinomial, y qué probó László Babai en 2015?
   Pista: busca «graph isomorphism problem quasipolynomial Babai».
5. ¿Qué son las clases NPN de funciones booleanas y cuántas hay para funciones de cuatro entradas?
   Pista: busca «NPN equivalence classes Boolean functions logic synthesis».

## Para saber más

### Para saber más

- [Pólya enumeration theorem](https://en.wikipedia.org/wiki/P%C3%B3lya_enumeration_theorem) · enunciado, demostración y ejemplos con collares, cubos y grafos, en inglés
- [Cycle index](https://en.wikipedia.org/wiki/Cycle_index) · índices de ciclos de los grupos cíclico, diédrico, simétrico y de acciones inducidas, en inglés
- [Necklace (combinatorics)](https://en.wikipedia.org/wiki/Necklace_(combinatorics)) · collares, pulseras y sus fórmulas, en inglés
- [OEIS A000088](https://oeis.org/A000088) · número de grafos no etiquetados de n vértices, con referencias, en inglés
- [OEIS A000602](https://oeis.org/A000602) · número de alcanos con n carbonos, desde Cayley, en inglés
- [Grupos de permutaciones finitos en SageMath](https://doc.sagemath.org/html/en/reference/categories/sage/categories/finite_permutation_groups.html) · cycle_index y sus ejemplos, en inglés
