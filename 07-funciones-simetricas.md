---
titulo: "Funciones simétricas"
curso: "Combinatoria algebraica"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funciones simétricas

*¿Cuánto vale la suma de los cuadrados de las raíces de $t^3-6t^2+11t-6$ sin calcular ninguna raíz? La respuesta está en los polinomios que no cambian al permutar sus variables. Forman un anillo con cuatro bases naturales, cada una con su conteo: subconjuntos, multiconjuntos, potencias y órbitas de monomios. El teorema fundamental dice que todo se escribe con las elementales, las identidades de Newton pasan de coeficientes a sumas de potencias, una involución intercambia dos bases y un producto escalar las vuelve duales. Las cajas del diagrama de Young vuelven a aparecer: ahora son exponentes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Polinomios simétricos y el anillo Λ

El polinomio $t^3-6t^2+11t-6$ tiene raíces $1,2,3$, y la suma de sus cuadrados es $1+4+9=14$. Pero ese $14$ se puede obtener sin conocer las raíces: $r_1^2+r_2^2+r_3^2=(r_1+r_2+r_3)^2-2(r_1r_2+r_1r_3+r_2r_3)=6^2-2\cdot11$. La expresión $r_1^2+r_2^2+r_3^2$ no distingue entre las raíces: si se intercambian sus nombres, no cambia. Este capítulo muestra que toda expresión con esa propiedad se calcula con los coeficientes, y organiza el álgebra que lo hace posible.

> **Imagínalo así.** Una bolsa con fichas: el total de puntos de la bolsa, o la suma de sus cuadrados, no depende del orden en que se sacan las fichas. Una función simétrica es una cuenta sobre la bolsa que no mira etiquetas ni turnos.

Los polinomios en varias variables, con sus órdenes de monomios, están en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html). Aquí $K$ es un anillo conmutativo (casi siempre $\mathbb Z$, $\mathbb Q$ o $\mathbb C$) y el grupo simétrico $S_n$ ([Álgebra abstracta](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html)) actúa sobre $K[x_1,\dots,x_n]$ permutando las variables: $(\sigma f)(x_1,\dots,x_n)=f(x_{\sigma(1)},\dots,x_{\sigma(n)})$.

**Definición 7.1** (polinomio simétrico). Un polinomio $f\in K[x_1,\dots,x_n]$ es **simétrico** (*symmetric polynomial*) si $\sigma f=f$ para toda $\sigma\in S_n$. Los simétricos forman un subanillo, el **anillo de invariantes** $\Lambda_n=K[x_1,\dots,x_n]^{S_n}$, y $\Lambda_n^k$ es el subespacio de los homogéneos de grado $k$.

Son simétricos $x_1+x_2+x_3$, $x_1x_2x_3$ y $(x_1-x_2)^2(x_1-x_3)^2(x_2-x_3)^2$. Un contraejemplo instructivo es $g=x_1^2x_2+x_2^2x_3+x_3^2x_1$: el giro $x_1\to x_2\to x_3\to x_1$ lo deja igual, pero el intercambio de $x_1$ y $x_2$ lo lleva a $x_2^2x_1+x_1^2x_3+x_3^2x_2\ne g$. Es invariante por el subgrupo $A_3$ y no por todo $S_3$. Que $\Lambda_n$ es un anillo se ve porque cada $\sigma$ actúa como automorfismo: $\sigma(fg)=(\sigma f)(\sigma g)$.

Como $\sigma$ solo reordena exponentes, un polinomio es simétrico exactamente cuando su coeficiente es el mismo en todos los monomios de una misma órbita. Y cada órbita tiene un representante natural: el monomio cuyos exponentes, ordenados de mayor a menor, forman una partición.

**Definición 7.2** (función simétrica monomial). Para una partición $\lambda=(\lambda_1,\dots,\lambda_\ell)$ con $\ell\le n$, la **monomial** (*monomial symmetric function*) $m_\lambda(x_1,\dots,x_n)$ es la suma de todos los monomios distintos $x^\alpha=x_1^{\alpha_1}\cdots x_n^{\alpha_n}$ cuyo vector $\alpha$ es un reordenamiento de $(\lambda_1,\dots,\lambda_\ell,0,\dots,0)$.

En tres variables, $m_{(2,1)}=x_1^2x_2+x_1^2x_3+x_2^2x_1+x_2^2x_3+x_3^2x_1+x_3^2x_2$ tiene seis términos y $m_{(1,1,1)}=x_1x_2x_3$ uno solo. En cambio, $x_1^2x_2+x_2^2x_3+x_3^2x_1$ no es una $m_\lambda$: le faltan tres monomios de la órbita.

**Proposición 7.3** (las monomiales son una base). Las $m_\lambda$ con $\lambda\vdash k$ y $\ell(\lambda)\le n$ forman una base de $\Lambda_n^k$ como $K$-módulo.

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-base-m).** Si $f$ es simétrico y $c_\alpha$ es su coeficiente en $x^\alpha$, aplicar $\sigma$ da $c_{\alpha}=c_{\sigma\cdot\alpha}$, de modo que $c$ es constante en cada órbita de exponentes. Cada órbita contiene exactamente un vector ordenado de mayor a menor, una partición $\lambda$ con a lo sumo $n$ partes. Entonces $f=\sum_\lambda c_\lambda m_\lambda$. Las $m_\lambda$ son independientes porque no comparten monomios.

∎

*Diagrama: **Diez monomios, tres órbitas.** Los monomios de grado 3 en $x,y,z$ dibujados en un triángulo: cada punto es un vector de exponentes $(a,b,c)$ con $a+b+c=3$. A la izquierda, coloreados por órbita: las tres esquinas forman $m_3$, los seis puntos de los lados $m_{21}$ y el centro $m_{111}$. A la derecha, el polinomio cíclico $x^2y+y^2z+z^2x$: solo tres puntos de la órbita de $m_{21}$, y por eso no resiste las reflexiones del triángulo.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-diagrama-1))

El número de variables estorba: una identidad como $p_2=e_1^2-2e_2$ vale con cualquier $n$. Por eso se pasa a infinitas variables.

**Definición 7.4** (el anillo Λ). $\Lambda^k$ es el conjunto de las series formales de grado $k$ en $x_1,x_2,\dots$ con coeficientes en $K$ que no cambian al permutar cualquier cantidad finita de variables. El **anillo de las funciones simétricas** (*ring of symmetric functions*) es $\Lambda=\bigoplus_{k\ge0}\Lambda^k$.

Una función simétrica no es una función ni un polinomio: es una serie con infinitos términos pero de grado acotado, como $m_{(1)}=x_1+x_2+\cdots$. Por el mismo argumento de [Proposición 7.3](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-base-m), las $m_\lambda$ con $\lambda\vdash k$ forman una base de $\Lambda^k$, así que $\dim\Lambda^k=p(k)$, el número de particiones de $k$ del [capítulo 4](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html). Las series de muchas variables están en el [capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html).

**Observación 7.5** (probar con pocas variables). Poner $x_{n+1}=x_{n+2}=\cdots=0$ manda $m_\lambda$ a $m_\lambda(x_1,\dots,x_n)$ si $\ell(\lambda)\le n$, y a $0$ si no. En grado $k$ con $n\ge k$ no se pierde ninguna $m_\lambda$: una identidad entre funciones de grado $k$ vale en $\Lambda$ si vale con $k$ variables.

> **Laboratorio interactivo: El polinomio simétrico: escribe un polinomio en tres variables y mira si es simétrico y, si lo es, su expresión en las elementales**
>
> Escribe un polinomio en $x,y,z$ o elige uno de los ejemplos. El triángulo muestra sus monomios del grado elegido: un polinomio es simétrico si el dibujo resiste los seis movimientos del triángulo. La lectura dice qué monomio rompe la simetría o, si no hay ninguno, la suma de monomiales y la expresión en $e_1,e_2,e_3$ que da el teorema fundamental.
>
> Escribe con x, y, z, enteros, +, -, * (o nada), ^ y paréntesis. Grado máximo 9.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-lab-1

## Las bases monomial, elemental, homogénea completa y de sumas de potencias

Las monomiales son la base obvia, pero no se multiplican bien: $m_1\cdot m_1=m_2+2m_{11}$ y los productos se complican rápido. Hay tres familias con productos fáciles, porque cada una nace de un solo índice $k$ y se extiende a particiones multiplicando.

**Definición 7.6** (elementales, completas y potencias). Para $k\ge1$:

- la **elemental** (*elementary symmetric function*) $e_k=\sum_{i_1<i_2<\cdots<i_k}x_{i_1}\cdots x_{i_k}=m_{(1^k)}$;
- la **homogénea completa** (*complete homogeneous symmetric function*) $h_k=\sum_{i_1\le i_2\le\cdots\le i_k}x_{i_1}\cdots x_{i_k}=\sum_{\lambda\vdash k}m_\lambda$;
- la **suma de potencias** (*power sum*) $p_k=\sum_i x_i^k=m_{(k)}$.

Con $e_0=h_0=1$, y para una partición $\lambda$, $e_\lambda=e_{\lambda_1}e_{\lambda_2}\cdots$, y lo mismo $h_\lambda$ y $p_\lambda$.

Cada una cuenta algo: $e_k$ suma un monomio por cada **subconjunto** de $k$ variables, $h_k$ uno por cada **multiconjunto** de tamaño $k$ y $p_k$ uno por cada variable elevada a $k$. En tres variables:

$$
e_2=xy+xz+yz,\qquad h_2=x^2+y^2+z^2+xy+xz+yz,\qquad p_2=x^2+y^2+z^2,
$$

y ya aparecen dos relaciones: $h_2=p_2+e_2$ y $p_1^2=p_2+2e_2$.

Las tres familias tienen funciones generatrices en una variable auxiliar $t$, series formales con coeficientes en $\Lambda$:

$$
E(t)=\sum_{k\ge0}e_kt^k=\prod_{i\ge1}(1+x_it),\qquad H(t)=\sum_{k\ge0}h_kt^k=\prod_{i\ge1}\frac1{1-x_it},\tag{7.1}
$$

$$
P(t)=\sum_{k\ge1}p_kt^{k-1}=\sum_{i\ge1}\frac{x_i}{1-x_it}=\frac{d}{dt}\log H(t).\tag{7.2}
$$

Al expandir $\prod(1+x_it)$, cada factor aporta $1$ o $x_it$: elegir un subconjunto. Al expandir $\prod(1+x_it+x_i^2t^2+\cdots)$, cada factor aporta una potencia: elegir un multiconjunto. La última igualdad es la derivada del logaritmo formal del [capítulo 1](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html): $\log H(t)=\sum_i-\log(1-x_it)$, y la derivada de cada sumando es $x_i/(1-x_it)$.

Evaluar en $x_1=\cdots=x_n=1$ y el resto en $0$ convierte cada familia en un número conocido: $e_k(1^n)=\binom nk$ cuenta los subconjuntos de $k$ elementos de un conjunto de $n$, $h_k(1^n)=\binom{n+k-1}k$ cuenta los multiconjuntos (las combinaciones con repetición de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/02-conteo.html)) y $p_k(1^n)=n$. La identidad $E(t)=(1+t)^n$ se vuelve el binomio de Newton y $H(t)=(1-t)^{-n}$, el binomio con exponente negativo. Las funciones simétricas son conteos con todos los pesos todavía a la vista.

*Diagrama: **Las cuatro familias en grado 3.** Cada fila es una función de grado 3 y cada columna, una monomial: $m_3$, $m_{21}$ o $m_{111}$. La entrada es el coeficiente. Las $e_\lambda$ llenan la esquina de abajo a la derecha, las $p_\lambda$ la de abajo a la izquierda y las $h_\lambda$ no dejan ceros.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-diagrama-2))

Las cuatro familias son bases en el mismo sentido, aunque eso falta probarlo. La figura ya sugiere por qué: cada matriz es triangular si se ordenan bien las filas.

## El teorema fundamental: todo simétrico es polinomio en las elementales

El cálculo $r_1^2+r_2^2+r_3^2=e_1^2-2e_2$ se generaliza con un algoritmo que recuerda la división larga: se mira el monomio más grande, se resta un producto de elementales que lo tenga como monomio más grande y se repite con lo que sobra.

**Definición 7.7** (orden lexicográfico y monomio líder). Entre monomios de $K[x_1,\dots,x_n]$, $x^\alpha>x^\beta$ en el **orden lexicográfico** (*lexicographic order*) si la primera coordenada no nula de $\alpha-\beta$ es positiva. El **término líder** (*leading term*) de $f\ne0$ es su término con el monomio más grande.

Así $x_1^2x_3>x_1x_2^5$ (gana el exponente de $x_1$) y $x_1x_2^2>x_1x_2x_3^7$. Este orden es compatible con el producto: el término líder de $fg$ es el producto de los términos líderes, porque los demás productos dan monomios más chicos (si $K$ no tiene divisores de cero, el coeficiente no se anula).

**Lema 7.8** (los líderes de los simétricos y de las elementales). (a) Si $f\in\Lambda_n$ tiene término líder $cx^\alpha$, entonces $\alpha_1\ge\alpha_2\ge\cdots\ge\alpha_n$. (b) El término líder de $e_1^{a_1}e_2^{a_2}\cdots e_n^{a_n}$ es $x_1^{a_1+\cdots+a_n}x_2^{a_2+\cdots+a_n}\cdots x_n^{a_n}$, con coeficiente $1$.

**Demostración · [Lema 7.8](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-lider).** (a) Si $\alpha_i<\alpha_{i+1}$, al intercambiar $x_i$ y $x_{i+1}$ aparece en $f$ el monomio con esos dos exponentes intercambiados y el mismo coeficiente $c$, y ese monomio es mayor que $x^\alpha$, contra que $x^\alpha$ es el líder. (b) El líder de $e_k$ es $x_1x_2\cdots x_k$. El líder del producto es el producto de los líderes: $x_1$ aparece en todos los factores, $x_2$ en todos salvo los $e_1$, y así hasta $x_n$, que solo aparece en los $e_n$.

∎

Hay una lectura con el diagrama de Young. Si $\alpha=\lambda$ es una partición, sus columnas tienen alturas $\lambda'_1\ge\lambda'_2\ge\cdots$, y una columna de altura $k$ es el líder $x_1\cdots x_k$ de $e_k$. Por eso el líder de $e_{\lambda'}$ es $x^\lambda$: hay que tomar un $e_k$ por cada columna de altura $k$, es decir, $a_k=\lambda_k-\lambda_{k+1}$.

*Diagrama: **Un diagrama de Young leído por columnas.** El diagrama de $\lambda=(4,2,1)$ tiene columnas de alturas $3,2,1,1$: su conjugada es $\lambda'=(3,2,1,1)$. Cada columna de altura $k$ es el monomio líder de $e_k$, y el producto $e_3e_2e_1e_1$ tiene como líder $x_1^4x_2^2x_3$: la fila $i$ cuenta cuántas columnas pasan por ella.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-diagrama-3))

**Teorema 7.9** (teorema fundamental de los polinomios simétricos). Todo $f\in\Lambda_n$ se escribe de una única manera como polinomio en $e_1,\dots,e_n$ con coeficientes en $K$. Es decir, $\Lambda_n=K[e_1,\dots,e_n]$ y $e_1,\dots,e_n$ son algebraicamente independientes.

La idea: el lema da, para cada líder posible, un producto de elementales con ese mismo líder. Restarlo baja el líder, y como hay finitos monomios de cada grado, el proceso termina.

**Demostración · [Teorema 7.9](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-fundamental).** *Existencia.* Basta el caso homogéneo de grado $d$, porque cada componente homogénea de un simétrico es simétrica. Sea $cx^\alpha$ el líder de $f\ne0$. Por [Lema 7.8](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-lider) (a), $\alpha$ es decreciente; con $a_k=\alpha_k-\alpha_{k+1}$ ($\alpha_{n+1}=0$), la parte (b) dice que $g=c\,e_1^{a_1}\cdots e_n^{a_n}$ tiene el mismo líder $cx^\alpha$. Entonces $f-g$ es simétrico, homogéneo de grado $d$, y es $0$ o tiene un líder menor que $x^\alpha$. Hay finitos monomios de grado $d$, así que tras finitos pasos queda $0$ y $f$ es la suma de los $g$ restados.

*Unicidad.* Sea $Q=\sum_a c_a\,y_1^{a_1}\cdots y_n^{a_n}$ un polinomio no nulo y supón $Q(e_1,\dots,e_n)=0$. Por [Lema 7.8](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-lider) (b), el término $c_a e^a$ tiene líder $c_ax^{\beta(a)}$ con $\beta(a)=(a_1+\cdots+a_n,\,a_2+\cdots+a_n,\dots,a_n)$. La función $a\mapsto\beta(a)$ es inyectiva, porque $a_k=\beta_k-\beta_{k+1}$. Entre los $a$ con $c_a\ne0$, el de $\beta(a)$ más grande aporta un monomio que ningún otro término alcanza, así que no se cancela: $Q(e_1,\dots,e_n)\ne0$, contradicción.

∎

**Ejemplo 7.10** (la suma de los cubos). Sea $f=p_3=x^3+y^3+z^3$. El líder es $x^3$, con exponente $(3,0,0)$, así que $a=(3,0,0)$ y se resta $e_1^3=m_3+3m_{21}+6m_{111}$: queda $-3m_{21}-6m_{111}$, con líder $-3x^2y$ y $a=(1,1,0)$. Se suma $3e_1e_2=3m_{21}+9m_{111}$: queda $3m_{111}=3xyz$, con $a=(0,0,1)$. Se resta $3e_3$ y queda $0$. Por tanto

$$
p_3=e_1^3-3e_1e_2+3e_3.
$$

*Diagrama: **El algoritmo del teorema fundamental con $x^3+y^3+z^3$.** Cada fila muestra el resto actual, su término líder, el producto de elementales que tiene ese mismo líder y lo que queda al restarlo. Tres pasos bastan, y la columna de la derecha acumula $e_1^3-3e_1e_2+3e_3$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-diagrama-4))

> **Laboratorio interactivo: El algoritmo del teorema fundamental: mira paso a paso cómo se elimina el monomio dominante**
>
> Elige un polinomio simétrico de la lista y avanza un paso a la vez. En cada paso se marca el término líder, se dibuja su diagrama de Young partido en columnas (cada columna de altura $k$ es un $e_k$) y se resta el producto de elementales; la lectura acumula la expresión final.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-lab-2

**Corolario 7.11** (las elementales generan Λ). $\Lambda=K[e_1,e_2,\dots]$ con las $e_k$ algebraicamente independientes, y las $e_\lambda$ con $\lambda\vdash k$ forman una base de $\Lambda^k$.

**Demostración · [Corolario 7.11](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-base-e).** Un producto $e_1^{a_1}e_2^{a_2}\cdots$ tiene grado $\sum ka_k$, y si ese grado es $k$, es una $e_\lambda$ con $\lambda\vdash k$. Por [Observación 7.5](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-restriccion), basta trabajar con $n=k$ variables, donde ninguna $e_\lambda$ con $\lambda\vdash k$ se anula y [Teorema 7.9](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-fundamental) da que las $e_\lambda$ generan $\Lambda_k^k$ y son independientes.

∎

La idea de ordenar los monomios y eliminar el más grande aparece en la segunda demostración que Gauss dio, en 1816, del teorema fundamental del álgebra; el resultado mismo se usaba desde el siglo XVIII, con Waring y Lagrange. Hoy es el ejemplo más sencillo de una base de Gröbner trabajando: el orden lexicográfico y la división por términos líderes son los mismos.

El teorema vale con coeficientes enteros: si $f$ tiene coeficientes en $\mathbb Z$, su expresión en las $e_k$ también, porque el algoritmo solo resta múltiplos enteros. Esto se usa para probar que algo es entero sin calcularlo: el discriminante de un polinomio mónico con coeficientes enteros es entero aunque sus raíces no lo sean.

## Las identidades de Newton y las fórmulas de Vieta

**Proposición 7.12** (fórmulas de Vieta). Si $r_1,\dots,r_n$ son las raíces (con multiplicidad) de un polinomio mónico, en un cuerpo donde se factoriza,

$$
\prod_{i=1}^n(t-r_i)=t^n-e_1(r)t^{n-1}+e_2(r)t^{n-2}-\cdots+(-1)^ne_n(r).
$$

**Demostración · [Proposición 7.12](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-vieta).** Al expandir el producto, cada factor aporta $t$ o $-r_i$. El coeficiente de $t^{n-k}$ suma, sobre los subconjuntos $S$ de $k$ índices que aportan $-r_i$, el producto $\prod_{i\in S}(-r_i)$: es $(-1)^ke_k(r)$.

∎

Con [Teorema 7.9](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-fundamental) sale una consecuencia muy usada: una expresión simétrica de las raíces es un polinomio en los coeficientes. Para $t^2+bt+c$, el discriminante $(r_1-r_2)^2=e_1^2-4e_2=b^2-4c$, sin resolver nada. Para una cúbica, el mismo cálculo da

$$
\prod_{i<j}(r_i-r_j)^2=e_1^2e_2^2-4e_2^3-4e_1^3e_3+18e_1e_2e_3-27e_3^2.
$$

Falta la otra pregunta del principio: pasar de los coeficientes a las sumas de potencias $p_k$ de las raíces.

**Teorema 7.13** (identidades de Newton). Para todo $k\ge1$,

$$
ke_k=\sum_{i=1}^k(-1)^{i-1}e_{k-i}\,p_i,\qquad kh_k=\sum_{i=1}^kh_{k-i}\,p_i.\tag{7.3}
$$

La idea: el logaritmo convierte el producto que define $E(t)$ en una suma, y su derivada es una serie de sumas de potencias.

**Demostración · [Teorema 7.13](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-newton).** Por [(7.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#eq:c07-P), $H'(t)=H(t)P(t)$. El coeficiente de $t^{k-1}$ a la izquierda es $kh_k$ y a la derecha $\sum_{i=1}^kh_{k-i}p_i$. Para $E(t)=\prod(1+x_it)$, la derivada logarítmica es

$$
\frac{E'(t)}{E(t)}=\sum_i\frac{x_i}{1+x_it}=\sum_{k\ge1}(-1)^{k-1}p_kt^{k-1},
$$

así que $E'(t)=E(t)\sum_{i\ge1}(-1)^{i-1}p_it^{i-1}$, y el coeficiente de $t^{k-1}$ da la primera identidad.

∎

Con las raíces $1,2,3$ se tiene $e_1=6$, $e_2=11$, $e_3=6$ y $e_k=0$ para $k\ge4$. La identidad, despejada como $p_k=e_1p_{k-1}-e_2p_{k-2}+\cdots+(-1)^{k-1}ke_k$, da $p_1=6$, $p_2=6\cdot6-2\cdot11=14$, $p_3=6\cdot14-11\cdot6+3\cdot6=36$ y $p_4=6\cdot36-11\cdot14+6\cdot6=98$. Y en efecto $1+16+81=98$.

*Diagrama: **De las raíces a las potencias sin pasar por las raíces.** Arriba, las raíces $1,2,3$. Vieta las convierte en los coeficientes $6,11,6$ del polinomio, y Newton convierte los coeficientes en las sumas de potencias $6,14,36,98$; cada $p_k$ usa los anteriores con signos alternos.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-diagrama-5))

**Corolario 7.14** (las potencias generan Λ sobre los racionales). Si $\mathbb Q\subseteq K$, entonces $\Lambda=K[p_1,p_2,\dots]$ con las $p_k$ algebraicamente independientes, y las $p_\lambda$ con $\lambda\vdash k$ forman una base de $\Lambda^k$.

**Demostración · [Corolario 7.14](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-base-p).** Despejando en [(7.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#eq:c07-newton), $e_k=\frac1k\sum_{i=1}^k(-1)^{i-1}e_{k-i}p_i$, y por inducción cada $e_k$ es un polinomio en $p_1,\dots,p_k$. Por [Corolario 7.11](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-base-e), las $p_\lambda$ con $\lambda\vdash k$ generan $\Lambda^k$. Son $p(k)$ elementos que generan un espacio de dimensión $p(k)$, así que son base, y de ahí la independencia algebraica.

∎

Sobre $\mathbb Z$ esto falla: $e_2=\frac12(p_1^2-p_2)$, y el $\frac12$ no se puede evitar.

> **Laboratorio interactivo: Newton en acción: elige raíces y mira las sumas de potencias calcularse desde los coeficientes del polinomio**
>
> Mueve las raíces sobre la recta. La gráfica muestra el polinomio que las tiene por raíces; la tabla da sus coeficientes por Vieta y las sumas de potencias $p_1,\dots,p_8$ de dos maneras: con la recurrencia de Newton, que solo usa los coeficientes, y sumando las potencias de las raíces.
>
> La columna «Newton» solo usa los coeficientes e₁, …, eₙ: pₖ = e₁pₖ₋₁ − e₂pₖ₋₂ + … ± k·eₖ, con eₖ = 0 si k > n.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-lab-3

### Práctica (en la terminal): El teorema fundamental y Newton en SymPy

Vas a escribir sumas de potencias en las elementales con `symmetrize` y a comprobar las identidades de Newton con cuatro variables. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una carpeta `combinatoria-algebraica` con un entorno virtual; si ya la creaste en otro capítulo, entra y activa el entorno, y salta el `pip install`.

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

1. Guarda este programa como `newton.py` en esa carpeta.

```
"""El teorema fundamental y las identidades de Newton con SymPy."""
from itertools import combinations
from math import prod

from sympy import expand, symbols
from sympy.polys.polyfuncs import symmetrize

x, y, z = symbols("x y z")
for f in [x**3 + y**3 + z**3, x**2*y + y**2*z + z**2*x, (x - y)**2 * (y - z)**2 * (z - x)**2]:
    expresion, resto, _ = symmetrize(expand(f), formal=True)
    print(f"{f}\n   = {expresion}   resto: {resto}")

X = symbols("x1:5")  # cuatro variables

def e(k):
    return sum(prod(c) for c in combinations(X, k)) if k else 1

def p(k):
    return sum(v**k for v in X)

for k in range(1, 7):
    newton = expand(k * e(k) - sum((-1)**(i - 1) * e(k - i) * p(i) for i in range(1, k + 1)))
    print(f"k = {k}: k e_k - sum (-1)^(i-1) e_(k-i) p_i = {newton}")
```

2. Córrelo:

```
# Windows
python newton.py

# macOS y Linux
python3 newton.py
```

En esta máquina, la salida fue:

```
x**3 + y**3 + z**3
   = s1**3 - 3*s1*s2 + 3*s3   resto: 0
x**2*y + x*z**2 + y**2*z
   = s1*s2 - 3*s3   resto: -x**2*z - x*y**2 - y*z**2
(-x + z)**2*(x - y)**2*(y - z)**2
   = -4*s1**3*s3 + s1**2*s2**2 + 18*s1*s2*s3 - 4*s2**3 - 27*s3**2   resto: 0
k = 1: k e_k - sum (-1)^(i-1) e_(k-i) p_i = 0
k = 2: k e_k - sum (-1)^(i-1) e_(k-i) p_i = 0
k = 3: k e_k - sum (-1)^(i-1) e_(k-i) p_i = 0
k = 4: k e_k - sum (-1)^(i-1) e_(k-i) p_i = 0
k = 5: k e_k - sum (-1)^(i-1) e_(k-i) p_i = 0
k = 6: k e_k - sum (-1)^(i-1) e_(k-i) p_i = 0
```

**Qué observar:** SymPy reordena los factores al imprimirlos y llama `s1, s2, s3` a $e_1,e_2,e_3$. El resto es `0` justo cuando el polinomio es simétrico: el cíclico $x^2y+y^2z+z^2x$ deja como resto la otra mitad de la órbita de $m_{21}$, con signo menos. El discriminante de la cúbica sale con coeficientes enteros, como predice el teorema. Las identidades de Newton dan $0$ también para $k=5,6$, aunque con cuatro variables $e_5=e_6=0$.

## La involución ω y la dualidad entre e y h

Las elementales y las completas son como gemelas: una cuenta subconjuntos y la otra multiconjuntos. La relación exacta está en sus generatrices: por [(7.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#eq:c07-EH), $E(t)H(-t)=\prod_i(1+x_it)/(1+x_it)=1$.

**Proposición 7.15** (la relación entre e y h). Para todo $k\ge1$, $\displaystyle\sum_{i=0}^k(-1)^ie_ih_{k-i}=0$.

La identidad sale de $E(t)H(-t)=1$, pero tiene una prueba que se dibuja: los términos con signo $+$ y con signo $-$ se emparejan.

**Demostración · [Proposición 7.15](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-eh).** Los términos de $\sum_i(-1)^ie_ih_{k-i}$ son pares $(S,M)$ con $S$ un conjunto de variables, $M$ un multiconjunto, $|S|+|M|=k$, peso $x^Sx^M$ y signo $(-1)^{|S|}$. Sea $j$ el menor índice que aparece en $S$ o en $M$ (existe porque $k\ge1$). Si $x_j\in S$, se pasa a $M$; si no, se pasa una copia de $x_j$ de $M$ a $S$. El peso no cambia, $|S|$ cambia en $1$ y el signo se invierte. Aplicar la regla dos veces vuelve al par inicial, porque $j$ sigue siendo el menor índice. Es una involución sin puntos fijos que invierte el signo, así que la suma es $0$.

∎

*Diagrama: **La involución que cancela $e_0h_2-e_1h_1+e_2h_0$ en dos variables.** A la izquierda, los cuatro términos con signo $+$; a la derecha, los cuatro con signo $-$. Cada flecha mueve la variable de menor índice entre el conjunto $S$ (en recuadro) y el multiconjunto $M$, y empareja términos de igual peso y signo opuesto.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-diagrama-6))

La identidad determina las $h$ a partir de las $e$ y viceversa con la misma fórmula: es simétrica en los dos papeles. Eso sugiere una simetría del anillo entero.

**Definición 7.16** (la involución ω). $\omega\colon\Lambda\to\Lambda$ es el homomorfismo de anillos con $\omega(e_k)=h_k$ para todo $k\ge1$. Está bien definido porque, por [Corolario 7.11](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-base-e), las $e_k$ son generadores libres.

**Teorema 7.17** (ω es una involución). $\omega(h_k)=e_k$ para todo $k$, de modo que $\omega^2=\mathrm{id}$ y $\omega$ es un automorfismo. Además $\omega(p_k)=(-1)^{k-1}p_k$, y para toda partición

$$
\omega(p_\lambda)=\varepsilon_\lambda\,p_\lambda,\qquad\varepsilon_\lambda=(-1)^{|\lambda|-\ell(\lambda)}.
$$

La idea: aplicar $\omega$ a una identidad que liga $e$ y $h$ da la misma identidad con los papeles cambiados, y la identidad determina cada familia a partir de la otra.

**Demostración · [Teorema 7.17](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-omega-inv).** Aplicando $\omega$ a [Proposición 7.15](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-eh): $\sum_{i=0}^k(-1)^ih_i\,\omega(h_{k-i})=0$. Por inducción en $k$, supón $\omega(h_j)=e_j$ para $j<k$. El término $i=0$ es $\omega(h_k)$ y los demás dan $\sum_{i=1}^k(-1)^ih_ie_{k-i}$, de modo que $\omega(h_k)=-\sum_{i=1}^k(-1)^ih_ie_{k-i}$. Multiplicando [Proposición 7.15](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-eh) por $(-1)^k$ y reordenando, eso es exactamente $e_k$. Entonces $\omega^2(e_k)=\omega(h_k)=e_k$, y como las $e_k$ generan, $\omega^2=\mathrm{id}$.

Para las potencias, aplica $\omega$ a la primera identidad de Newton: $kh_k=\sum_{i=1}^k(-1)^{i-1}h_{k-i}\,\omega(p_i)$. La segunda identidad dice $kh_k=\sum_{i=1}^kh_{k-i}p_i$. Por inducción, si $\omega(p_i)=(-1)^{i-1}p_i$ para $i<k$, los términos $i<k$ coinciden y queda $(-1)^{k-1}\omega(p_k)=p_k$. Por último $\omega(p_\lambda)=\prod_i(-1)^{\lambda_i-1}p_{\lambda_i}$, y $\sum_i(\lambda_i-1)=|\lambda|-\ell(\lambda)$.

∎

Como $\omega$ es un automorfismo que lleva cada $e_\lambda$ a $h_\lambda$, también las $h_\lambda$ forman una base y $\Lambda=K[h_1,h_2,\dots]$. El signo $\varepsilon_\lambda$ tiene nombre conocido: es el signo de una permutación cuyos ciclos tienen longitudes $\lambda_1,\lambda_2,\dots$, porque un ciclo de longitud $j$ es producto de $j-1$ transposiciones. Una comprobación: $p_2=h_2-e_2$, así que $\omega(p_2)=e_2-h_2=-p_2$, y $\varepsilon_{(2)}=-1$. La imagen de la base monomial no tiene una forma tan limpia: las $\omega(m_\lambda)$ se llaman funciones simétricas «olvidadas» (*forgotten symmetric functions*). En el [capítulo 8](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html) se verá que $\omega$ transpone el diagrama de Young de cada función de Schur.

*Diagrama: **ω como espejo.** Una fila de $k$ cajas representa $h_k$ y una columna de $k$ cajas, $e_k$: $\omega$ refleja el diagrama por la diagonal y cambia una por la otra. Abajo, las potencias no cambian de lugar, solo de signo: $p_1,-p_2,p_3,-p_4$. Aplicar el espejo dos veces devuelve todo a su sitio.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-diagrama-7))

> **Laboratorio interactivo: ω intercambia: aplica ω a una función simétrica y mira e y h cambiar de lugar**
>
> Elige el grado, una partición $\lambda$ y una familia ($e$, $h$, $p$ o $m$). Las barras muestran la función y su imagen por $\omega$ escritas en la base monomial; la lectura dice en qué se convirtió y comprueba que aplicar $\omega$ dos veces devuelve la función inicial.
>
> Cada fila es una monomial m_μ. La barra izquierda es el coeficiente de la función elegida y la derecha, el de su imagen por ω; hacia la derecha si es positivo y hacia la izquierda si es negativo.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-lab-4

## El producto escalar de Hall

Las bases $h$ y $m$ juegan papeles opuestos: una se multiplica bien y la otra se lee bien. Philip Hall las volvió duales con un producto escalar.

**Definición 7.18** (producto escalar de Hall). El **producto escalar de Hall** (*Hall inner product*) es la forma bilineal $\langle\cdot,\cdot\rangle$ en $\Lambda$ con $\langle h_\lambda,m_\mu\rangle=\delta_{\lambda\mu}$ para todas las particiones $\lambda,\mu$. Dos bases $\{u_\lambda\}$, $\{v_\lambda\}$ de $\Lambda^k$ son **duales** si $\langle u_\lambda,v_\mu\rangle=\delta_{\lambda\mu}$.

De la definición no es obvio ni que la forma sea simétrica. Todo se aclara con una serie en dos juegos de variables, $x$ e $y$, llamada el **núcleo de Cauchy** (*Cauchy kernel*).

**Proposición 7.19** (dos expansiones del núcleo de Cauchy). Con $z_\lambda=\prod_{i\ge1}i^{m_i}\,m_i!$, donde $m_i$ es el número de partes de $\lambda$ iguales a $i$,

$$
\prod_{i,j\ge1}\frac1{1-x_iy_j}=\sum_\lambda h_\lambda(x)\,m_\lambda(y)=\sum_\lambda\frac{p_\lambda(x)\,p_\lambda(y)}{z_\lambda}.\tag{7.4}
$$

**Demostración · [Proposición 7.19](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-nucleo).** Para cada $j$, $\prod_i(1-x_iy_j)^{-1}=H(y_j)=\sum_kh_k(x)y_j^k$, así que el producto sobre $j$ es $\sum_\alpha h_{\alpha_1}(x)h_{\alpha_2}(x)\cdots y^\alpha$. Agrupando los $\alpha$ que son reordenamientos de una misma $\lambda$ queda $\sum_\lambda h_\lambda(x)m_\lambda(y)$. Para la segunda, el logaritmo formal es

$$
\sum_{i,j}\sum_{k\ge1}\frac{(x_iy_j)^k}k=\sum_{k\ge1}\frac{p_k(x)p_k(y)}k,
$$

y al tomar la exponencial, el coeficiente de $p_\lambda(x)p_\lambda(y)$ es $\prod_i\frac1{i^{m_i}m_i!}=\frac1{z_\lambda}$: cada $k$ aparece $m_k$ veces, con $\frac1k$ cada una y el $\frac1{m_k!}$ de la exponencial.

∎

**Lema 7.20** (criterio de dualidad). Dos bases $\{u_\lambda\}$, $\{v_\lambda\}$ de $\Lambda^k$, $\lambda\vdash k$, son duales si y solo si $\sum_{\lambda\vdash k}u_\lambda(x)v_\lambda(y)$ es la parte de grado $k$ en $x$ del núcleo de Cauchy.

**Demostración · [Lema 7.20](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-duales).** Escribe $u_\lambda=\sum_\rho a_{\lambda\rho}h_\rho$ y $v_\mu=\sum_\sigma b_{\mu\sigma}m_\sigma$, con matrices $A$, $B$. Por la definición, $\langle u_\lambda,v_\mu\rangle=\sum_\rho a_{\lambda\rho}b_{\mu\rho}=(AB^{\mathsf T})_{\lambda\mu}$. Por otro lado, $\sum_\lambda u_\lambda(x)v_\lambda(y)=\sum_{\rho,\sigma}(A^{\mathsf T}B)_{\rho\sigma}h_\rho(x)m_\sigma(y)$, que es igual a $\sum_\rho h_\rho(x)m_\rho(y)$ si y solo si $A^{\mathsf T}B=I$. Para matrices cuadradas, $A^{\mathsf T}B=I$ equivale a $BA^{\mathsf T}=I$, y trasponiendo, a $AB^{\mathsf T}=I$.

∎

**Corolario 7.21** (las potencias son ortogonales). Si $\mathbb Q\subseteq K$, $\langle p_\lambda,p_\mu\rangle=z_\lambda\delta_{\lambda\mu}$. En consecuencia $\langle\cdot,\cdot\rangle$ es simétrica, es definida positiva sobre $\mathbb R$, y $\omega$ es una isometría: $\langle\omega f,\omega g\rangle=\langle f,g\rangle$.

**Demostración · [Corolario 7.21](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-pp).** Por [(7.4)](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#eq:c07-cauchy) y [Lema 7.20](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-duales), $\{p_\lambda\}$ y $\{p_\lambda/z_\lambda\}$ son duales. La forma es diagonal en la base $p$ con entradas $z_\lambda>0$: es simétrica y definida positiva. Y $\omega$ multiplica cada $p_\lambda$ por $\varepsilon_\lambda=\pm1$, así que $\langle\omega p_\lambda,\omega p_\mu\rangle=\varepsilon_\lambda\varepsilon_\mu z_\lambda\delta_{\lambda\mu}=\langle p_\lambda,p_\mu\rangle$.

∎

**Ejemplo 7.22** (el producto de Hall en grado 2). En grado 2, $h_2=m_2+m_{11}$ y $h_{11}=m_2+2m_{11}$, así que $\langle h_2,h_2\rangle=1$, $\langle h_2,h_{11}\rangle=\langle h_{11},h_2\rangle=1$ y $\langle h_{11},h_{11}\rangle=2$: la matriz $\begin{pmatrix}1&1\\1&2\end{pmatrix}$ es simétrica y tiene determinante $1$. Además $p_2=m_2=2h_2-h_{11}$, de donde $\langle p_2,p_2\rangle=\langle 2h_2-h_{11},m_2\rangle=2$, que es $z_{(2)}$. Y $p_{11}=h_{11}$ da $\langle p_{11},p_{11}\rangle=\langle h_{11},m_2+2m_{11}\rangle=2=z_{(1,1)}$, mientras que $\langle p_2,p_{11}\rangle=\langle 2h_2-h_{11},m_2+2m_{11}\rangle=2\langle h_2,m_2\rangle-2\langle h_{11},m_{11}\rangle=0$, como pide [Corolario 7.21](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-pp): solo sobreviven los pares con el mismo índice.

El número $z_\lambda$ tiene un significado en $S_n$: es el tamaño del centralizador de una permutación de tipo $\lambda$, así que la clase de conjugación de tipo $\lambda$ tiene $n!/z_\lambda$ elementos. Sumar sobre las clases da $\sum_{\lambda\vdash n}1/z_\lambda=1$, que es la ecuación de clases de [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html) dividida entre $n!$. Por la misma razón, $h_n=\sum_{\lambda\vdash n}p_\lambda/z_\lambda$ es el índice de ciclos de $S_n$ del [capítulo 6](https://aaramirez.github.io/mate-combinatoria-algebraica/06-enumeracion-de-polya.html).

*Diagrama: **$z_\lambda$ y las clases de $S_4$.** Para cada tipo de ciclo $\lambda\vdash4$, la barra mide cuántas permutaciones tienen ese tipo: $6,8,3,6,1$, que suman $24$. Al lado, $z_\lambda=24/(\text{tamaño de la clase})$: $4,3,8,4,24$, la norma $\langle p_\lambda,p_\lambda\rangle$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-diagrama-8))

## Matrices de cambio de base y su interpretación combinatoria

Cada par de bases da una matriz de cambio, y las entradas de las principales son conteos.

**Proposición 7.23** (las matrices cuentan matrices). Para $\lambda,\mu\vdash k$:

- $e_\lambda=\sum_\mu M_{\lambda\mu}m_\mu$, donde $M_{\lambda\mu}$ es el número de matrices de ceros y unos con sumas por filas $\lambda$ y sumas por columnas $\mu$;
- $h_\lambda=\sum_\mu N_{\lambda\mu}m_\mu$, donde $N_{\lambda\mu}$ es el número de matrices de enteros $\ge0$ con esas sumas;
- $p_\lambda=\sum_\mu R_{\lambda\mu}m_\mu$, donde $R_{\lambda\mu}$ es el número de funciones $f\colon\{1,\dots,\ell(\lambda)\}\to\{1,\dots,\ell(\mu)\}$ con $\sum_{f(i)=j}\lambda_i=\mu_j$ para cada $j$.

**Demostración · [Proposición 7.23](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-matrices).** El coeficiente de $m_\mu$ es el del monomio $x^\mu$. En $e_\lambda=\prod_ie_{\lambda_i}$, un término es la elección, para cada factor $i$, de un conjunto de $\lambda_i$ variables. Se anota en una matriz $A$ con $a_{ij}=1$ si el factor $i$ eligió $x_j$: las filas suman $\lambda_i$ y el término es $x^\mu$ exactamente cuando la columna $j$ suma $\mu_j$. Para $h_\lambda$ igual, pero cada factor elige un multiconjunto y $a_{ij}$ es la multiplicidad de $x_j$. En $p_\lambda=\prod_i\sum_jx_j^{\lambda_i}$, un término es la elección de un $j=f(i)$ por factor, y da $x^\mu$ cuando cada $x_j$ recibe exponente total $\mu_j$.

∎

Como trasponer una matriz cambia filas por columnas, $M$ y $N$ son simétricas: $M_{\lambda\mu}=M_{\mu\lambda}$. Y como $\langle h_\lambda,m_\mu\rangle=\delta_{\lambda\mu}$, las entradas se leen con el producto de Hall: $\langle h_\lambda,h_\mu\rangle=N_{\lambda\mu}$ y $\langle e_\lambda,h_\mu\rangle=M_{\lambda\mu}$.

*Diagrama: **La matriz de $e$ a $m$ en grado 4 y una de sus entradas.** A la izquierda, la matriz $M_{\lambda\mu}$ con las particiones de 4; los ceros llenan la esquina de arriba a la izquierda. A la derecha, las cinco matrices de ceros y unos con filas $(2,1,1)$ y columnas $(2,1,1)$, que explican la entrada $M_{211,211}=5$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-diagrama-9))

¿Dónde están los ceros? Hace falta un orden entre particiones.

**Definición 7.24** (orden de dominancia). Para $\lambda,\mu\vdash k$, $\mu\trianglelefteq\lambda$ (**$\lambda$ domina a $\mu$**, *dominance order*) si $\mu_1+\cdots+\mu_i\le\lambda_1+\cdots+\lambda_i$ para todo $i$.

Es un orden parcial, y no total: $(3,1,1,1)$ y $(2,2,2)$ no se comparan, porque $3>2$ pero $3+1+1<2+2+2$. Si hay una matriz de ceros y unos con filas $\lambda$ y columnas $\mu$, sus primeras $i$ columnas tienen $\mu_1+\cdots+\mu_i$ unos, y la fila $r$ aporta a lo sumo $\min(\lambda_r,i)$; como $\sum_r\min(\lambda_r,i)=\lambda'_1+\cdots+\lambda'_i$, eso obliga a $\mu\trianglelefteq\lambda'$. Para $\mu=\lambda'$ todas las cotas se alcanzan y la matriz es única: la que llena el diagrama de Young (el teorema de Gale y Ryser dice que la condición basta). Así $M$ es unitriangular respecto de la dominancia, con unos en las entradas $(\lambda,\lambda')$: esa es otra prueba de que las $e_\lambda$ son base, sobre cualquier anillo.

*Diagrama: **El orden de dominancia en las particiones de 6.** Diagrama de Hasse con $(6)$ arriba y $(1^6)$ abajo. Las dos parejas en color, $(4,1,1)$ con $(3,3)$ y $(3,1,1,1)$ con $(2,2,2)$, no se comparan. La conjugación $\lambda\mapsto\lambda'$ invierte el dibujo de arriba abajo.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-diagrama-10))

Las demás matrices salen multiplicando estas. Por ejemplo, la que escribe las $e_\lambda$ en las $h_\mu$ es $M N^{-1}$, y por [Teorema 7.17](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-omega-inv) es también la que escribe las $h_\lambda$ en las $e_\mu$: $\omega$ intercambia los papeles y la matriz no cambia. En el [capítulo 8](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html) aparece otra base, las funciones de Schur, y con ella la matriz más importante de todas, la de Kostka, unitriangular como $M$ pero con entradas que cuentan tablas de Young.

> **Laboratorio interactivo: Cambios de base: elige n y mira la matriz que pasa de m a e, con sus entradas como matrices de ceros y unos**
>
> Elige el grado $n$ y la familia ($e$, $h$ o $p$). La tabla muestra la matriz de cambio a las monomiales, con las particiones ordenadas y en color las entradas $(\lambda,\lambda')$. Toca una entrada para ver las matrices (o funciones) que cuenta.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#07-lab-5

> **En la práctica.** **Las funciones simétricas en el software y en la ingeniería.** SymPy reescribe un polinomio simétrico en las elementales con `symmetrize`, y SageMath tiene el anillo $\Lambda$ completo: `SymmetricFunctions(QQ)` con las bases `e`, `h`, `p`, `m` y `s`, los cambios entre ellas, $\omega$ y el producto de Hall. Las identidades de Newton viven en lugares inesperados. El algoritmo de **Faddeev–LeVerrier** calcula el polinomio característico de una matriz $A$ a partir de las trazas $\operatorname{tr}(A^k)$, que son las sumas de potencias $p_k$ de sus autovalores. Los decodificadores de los códigos **BCH** y **Reed–Solomon**, que protegen los códigos QR, los discos ópticos y las transmisiones espaciales, reciben los síndromes (sumas de potencias de los localizadores de error) y usan Newton para obtener los coeficientes del polinomio localizador. En física estadística, $h_k$ y $e_k$ son las funciones de partición de $k$ bosones y $k$ fermiones libres, y la relación $E(t)H(-t)=1$ liga los dos gases.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Escribe $m_{21}$ y $m_{111}$ en tres variables en términos de $e_1,e_2,e_3$, y comprueba que $e_1e_2=m_{21}+3m_{111}$.

**Pista.** $m_{111}=e_3$. Para $e_1e_2$, cuenta de cuántas formas aparece $xyz$ al multiplicar $x+y+z$ por $xy+xz+yz$.

**Solución.** $m_{111}=e_3$. En $e_1e_2$, el monomio $x^2y$ sale una sola vez ($x\cdot xy$) y $xyz$ sale tres veces ($x\cdot yz$, $y\cdot xz$, $z\cdot xy$): $e_1e_2=m_{21}+3m_{111}$. Por tanto $m_{21}=e_1e_2-3e_3$.

**Ejercicio 7.2** ★☆☆. Comprueba que $h_2=\frac12(p_1^2+p_2)$ y $e_2=\frac12(p_1^2-p_2)$, y deduce que $\omega(p_2)=-p_2$ sin usar [Teorema 7.17](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-omega-inv).

**Pista.** $p_1^2=p_2+2e_2$ y $h_2=p_2+e_2$.

**Solución.** De $p_1^2=p_2+2e_2$ sale $e_2=\frac12(p_1^2-p_2)$, y entonces $h_2=p_2+e_2=\frac12(p_1^2+p_2)$. Como $\omega(e_1)=h_1$, es decir $\omega(p_1)=p_1$, aplicar $\omega$ a $p_2=h_2-e_2$ da $\omega(p_2)=e_2-h_2=-p_2$.

**Ejercicio 7.3** ★★☆. Sin calcular las raíces de $t^3-2t+5$, halla la suma de sus cuadrados, de sus cubos y de sus cuartas potencias.

**Pista.** Por Vieta, $e_1=0$, $e_2=-2$, $e_3=-5$. Usa la recurrencia $p_k=e_1p_{k-1}-e_2p_{k-2}+e_3p_{k-3}-\cdots$ con el último término $(-1)^{k-1}ke_k$.

**Solución.** $p_1=e_1=0$; $p_2=e_1p_1-2e_2=4$; $p_3=e_1p_2-e_2p_1+3e_3=-15$; $p_4=e_1p_3-e_2p_2+e_3p_1-4e_4=0+8+0-0=8$.

**Ejercicio 7.4** ★★☆. Calcula $z_\lambda$ para las tres particiones de $3$, comprueba que $\sum1/z_\lambda=1$ y escribe $h_3$ y $e_3$ en la base $p$.

**Pista.** $z_{(3)}=3$, $z_{(2,1)}=2$, $z_{(1,1,1)}=3!=6$. Usa [(7.4)](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#eq:c07-cauchy) con una sola variable $y_1=1$, y después aplica $\omega$.

**Solución.** $\frac13+\frac12+\frac16=1$. Con $y=(1,0,0,\dots)$, el núcleo de Cauchy es $H(1)=\sum h_k$ y $p_\lambda(y)=1$, así que $h_3=\frac13p_3+\frac12p_2p_1+\frac16p_1^3$. Aplicando $\omega$, con $\varepsilon_{(3)}=1$, $\varepsilon_{(2,1)}=-1$, $\varepsilon_{(1,1,1)}=1$: $e_3=\frac13p_3-\frac12p_2p_1+\frac16p_1^3$.

**Ejercicio 7.5** ★★☆. Halla $M_{\lambda\mu}$ y $N_{\lambda\mu}$ para $\lambda=(2,1)$ y $\mu=(1,1,1)$ contando matrices, y compara con la figura de las cuatro familias en grado 3.

**Pista.** Son matrices de $2\times3$ con filas que suman $2$ y $1$ y columnas que suman $1$.

**Solución.** Si las columnas suman $1$, cada columna tiene un solo $1$ y las entradas ya son $0$ o $1$, así que $M=N$. Hay que elegir qué columna va a la segunda fila: $3$ formas. Ambas valen $3$, como en la figura: $e_{21}$ y $h_{21}$ tienen coeficiente $3$ en $m_{111}$.

**Ejercicio 7.6** ★★☆. Demuestra que $\langle h_\lambda,h_\mu\rangle=N_{\lambda\mu}$ y deduce, sin usar [Corolario 7.21](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#c07-pp), que el producto de Hall es simétrico en la base $h$.

**Pista.** Escribe $h_\mu$ en la base $m$ y usa la definición. Para la simetría, traspón las matrices que cuenta $N$.

**Solución.** $h_\mu=\sum_\nu N_{\mu\nu}m_\nu$, así que $\langle h_\lambda,h_\mu\rangle=\sum_\nu N_{\mu\nu}\delta_{\lambda\nu}=N_{\mu\lambda}$. Trasponer es una biyección entre matrices con filas $\mu$ y columnas $\lambda$ y matrices con filas $\lambda$ y columnas $\mu$, así que $N_{\mu\lambda}=N_{\lambda\mu}$ y $\langle h_\lambda,h_\mu\rangle=\langle h_\mu,h_\lambda\rangle$.

**Ejercicio 7.7** ★★★. Escribe el discriminante de la cúbica $t^3+at^2+bt+c$ en términos de $a,b,c$, y compruébalo con $t^3-6t^2+11t-6$, cuyas raíces son $1,2,3$.

**Pista.** Por Vieta, $e_1=-a$, $e_2=b$, $e_3=-c$. Usa la fórmula del discriminante de la sección de Vieta.

**Solución.** Sustituyendo: $a^2b^2-4b^3-4a^3c+18abc-27c^2$. Con $a=-6$, $b=11$, $c=-6$: $4356-5324-5184+7128-972=4$. Directamente, $(1-2)^2(1-3)^2(2-3)^2=1\cdot4\cdot1=4$.

**Ejercicio 7.8** ★★★. Demuestra que $e_k=\sum_{\lambda\vdash k}\varepsilon_\lambda z_\lambda^{-1}p_\lambda$ y deduce que la fracción de permutaciones pares de $S_k$ es $\frac12$ para $k\ge2$.

**Pista.** Aplica $\omega$ a la expresión de $h_k$ que da el núcleo de Cauchy con una sola variable $y_1=1$. Después evalúa en $x=(1,0,0,\dots)$, donde $p_\lambda=1$.

**Solución.** Con $y=(1,0,\dots)$, [(7.4)](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html#eq:c07-cauchy) da $h_k=\sum_{\lambda\vdash k}p_\lambda/z_\lambda$, y aplicando $\omega$, $e_k=\sum\varepsilon_\lambda p_\lambda/z_\lambda$. En $x=(1,0,\dots)$, $e_k=0$ para $k\ge2$ y $p_\lambda=1$: $\sum_\lambda\varepsilon_\lambda/z_\lambda=0$. Como $k!/z_\lambda$ es el número de permutaciones de tipo $\lambda$ y $\varepsilon_\lambda$ su signo, hay tantas pares como impares.

## Con la IA

### Prompt para la IA: El algoritmo a mano

```
Dame un polinomio simétrico homogéneo de grado 4 en tres variables, con coeficientes enteros pequeños, y no me digas su expresión en $e_1,e_2,e_3$. Guíame con el algoritmo del término líder: en cada paso pregúntame cuál es el líder, qué producto de elementales debo restar y qué queda. Si me equivoco en un paso, muéstrame el monomio que conté mal.
```

### Prompt para la IA: Revisar una demostración

```
Voy a escribir con mis palabras la demostración de que $\omega(p_k)=(-1)^{k-1}p_k$ usando las identidades de Newton. Revísala como un profesor exigente: señala cada paso donde uso algo que no probé, si la inducción está bien planteada y si confundo la identidad para $e$ con la de $h$.
```

## La idea clave

Todo polinomio simétrico es un polinomio en las funciones elementales: las raíces solo importan a través de los coeficientes.

## Pruébate

### Pruébate

- **¿Cuándo es simétrico un polinomio en $x_1,\dots,x_n$?**
  Respuesta: Cuando no cambia al permutar las variables; equivale a tener el mismo coeficiente en todos los monomios de cada órbita.
- **¿Qué dimensión tiene $\Lambda^k$ y qué base la muestra?**
  Respuesta: $p(k)$, el número de particiones de $k$; la base de las monomiales $m_\lambda$, $\lambda\vdash k$.
- **¿Qué cuentan $e_k$ y $h_k$?**
  Respuesta: Subconjuntos de $k$ variables y multiconjuntos de tamaño $k$, respectivamente.
- **¿Qué producto de elementales tiene líder $x^\lambda$?**
  Respuesta: $e_{\lambda'}$: un $e_k$ por cada columna de altura $k$ del diagrama de $\lambda$.
- **¿Cómo se escribe $p_3$ en las elementales?**
  Respuesta: $p_3=e_1^3-3e_1e_2+3e_3$.
- **¿Qué dicen las identidades de Newton?**
  Respuesta: $ke_k=\sum_{i=1}^k(-1)^{i-1}e_{k-i}p_i$: los coeficientes determinan las sumas de potencias de las raíces, y al revés con denominadores.
- **¿Qué hace $\omega$ con $e_k$, $h_k$ y $p_k$?**
  Respuesta: Cambia $e_k$ por $h_k$ y viceversa, y manda $p_k$ a $(-1)^{k-1}p_k$.
- **¿Cuánto vale $\langle p_\lambda,p_\mu\rangle$?**
  Respuesta: $z_\lambda$ si $\lambda=\mu$ y $0$ si no; $z_\lambda$ es el tamaño del centralizador de una permutación de tipo $\lambda$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las funciones cuasisimétricas (QSym) y por qué su anillo es dual del de las funciones simétricas no conmutativas (NSym)?
   Pista: busca «quasisymmetric functions Gessel» y «noncommutative symmetric functions».
2. ¿Por qué el algoritmo de Faddeev–LeVerrier es numéricamente inestable para matrices grandes, aunque sea exacto en aritmética racional?
   Pista: busca «Faddeev-LeVerrier numerical stability».
3. ¿Qué son los polinomios de Hall–Littlewood y de Macdonald, y cómo deforman las bases de este capítulo con parámetros $q$ y $t$?
   Pista: busca «Macdonald polynomials q t».
4. ¿Cómo usó Lagrange los polinomios simétricos de las raíces (sus «resolventes») para explicar las fórmulas de la cúbica y la cuártica, y qué tiene que ver eso con la teoría de Galois?
   Pista: busca «Lagrange resolvent quartic».
5. ¿Qué es el anillo de invariantes de un grupo finito que actúa sobre polinomios y qué dice el teorema de Chevalley–Shephard–Todd sobre cuándo es un anillo de polinomios?
   Pista: busca «Chevalley Shephard Todd theorem reflection groups».

## Para saber más

### Para saber más

- [Ring of symmetric functions](https://en.wikipedia.org/wiki/Ring_of_symmetric_functions) · el anillo Λ, sus bases, ω y el producto de Hall, en inglés
- [Newton's identities](https://en.wikipedia.org/wiki/Newton%27s_identities) · enunciados, demostraciones y aplicaciones, incluida la de los polinomios característicos, en inglés
- [Elementary symmetric polynomial](https://en.wikipedia.org/wiki/Elementary_symmetric_polynomial) · el teorema fundamental y las fórmulas de Vieta, en inglés
- [Symmetric functions en SageMath](https://doc.sagemath.org/html/en/reference/combinat/sage/combinat/sf/sfa.html) · el anillo Λ con sus bases y operaciones, en inglés
- [Polinomios en SymPy](https://docs.sympy.org/latest/modules/polys/reference.html) · referencia del módulo de polinomios, con symmetrize, en inglés
