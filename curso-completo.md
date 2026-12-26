# Combinatoria algebraica

> Contar con álgebra: el anillo de series formales, el método simbólico, particiones y q-análogos, la enumeración de Pólya, funciones simétricas y de Schur, tablas de Young, RSK y la fórmula del gancho, la función de Möbius de un orden parcial, matroides y polinomios de grafos, con las demostraciones completas.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-combinatoria-algebraica/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Series formales y el método simbólico

Las funciones generadoras como álgebra: un anillo de series, construcciones que se traducen en operaciones y clases que se vuelven ecuaciones.

### 01. El anillo de las series formales de potencias

K[[x]] como anillo: inversos, composición, derivada, logaritmo y exponencial formales, y la inversión de Lagrange.

- Las funciones generadoras para resolver recurrencias están en Matemáticas discretas; aquí, el anillo que hay detrás
- K[[x]]: suma, producto y cuándo una serie es invertible
- Convergencia formal: la topología x-ádica y las sumas infinitas que tienen sentido
- Composición y la serie inversa para la composición
- Derivada formal, logaritmo y exponencial sin análisis
- La fórmula de inversión de Lagrange, con demostración
- Árboles de Cayley: nⁿ⁻² árboles etiquetados con Lagrange

**Laboratorios**

- La calculadora de series: escribe dos series y mira su producto, su cociente y su composición coeficiente a coeficiente
- ¿Invertible? Cambia el término constante de una serie y mira cuándo aparece su inversa y cuándo deja de existir
- Convergencia formal: suma infinitas series que empiezan cada vez más tarde y mira estabilizarse cada coeficiente
- La inversión de Lagrange en acción: elige φ(x) y mira los coeficientes de la solución de T = xφ(T) calculados de dos formas
- Árboles etiquetados: para n hasta 6, recorre todos los árboles con n vértices y compara su número con nⁿ⁻²

**Prácticas**

- Con SymPy, calcula la serie de T = x·e^T por iteración de punto fijo truncada (`series` en cada paso) y compara sus coeficientes con nⁿ⁻¹/n!. Qué observar: que Lagrange da la fórmula cerrada sin resolver la ecuación.

**La idea clave:** Una serie formal es una sucesión con un álgebra: no hace falta que converja para operar con ella.

### 02. El método simbólico: clases combinatorias y funciones generatrices

Traducir construcciones (sumas, productos, sucesiones, conjuntos, ciclos) en operaciones sobre series ordinarias y exponenciales.

- Clases combinatorias: objetos con tamaño
- Construcciones sin etiquetas: suma, producto, sucesión, multiconjunto y conjunto
- Construcciones con etiquetas y la función generatriz exponencial
- La fórmula exponencial: de los objetos conexos a todos
- Permutaciones por ciclos e involuciones; los números de Stirling de primera especie
- Particiones de conjuntos y los números de Bell (los de Stirling de segunda especie están en Matemáticas discretas)
- Grafos conexos etiquetados a partir de todos los grafos

**Laboratorios**

- El traductor de construcciones: arma una especificación con Seq, Set y Cyc y mira la serie que le corresponde
- Árboles planos: especifica los árboles por su raíz y su sucesión de hijos y mira aparecer los números de Catalan como solución
- La fórmula exponencial: elige una clase de conexos (ciclos, árboles) y mira cómo sus conjuntos dan permutaciones o bosques
- Permutaciones por ciclos: genera una permutación al azar y mira su descomposición en ciclos y el término de la serie que la cuenta
- Grafos conexos: compara para n hasta 7 el número de grafos etiquetados, el de conexos y el logaritmo de la serie

**Prácticas**

- Con SymPy, calcula el logaritmo de Σ 2^C(n,2) xⁿ/n! hasta n = 10 y multiplica por n! para contar los grafos conexos etiquetados. Qué observar: que los números coinciden con los de la enciclopedia de sucesiones (OEIS A001187).

**La idea clave:** Cada construcción combinatoria tiene su operación de series: especificar la clase ya es resolverla.

### 03. Funciones generatrices racionales, algebraicas y D-finitas

Las tres familias de funciones generatrices, el método de la matriz de transferencia y una primera mirada a las asintóticas desde las singularidades.

- Las racionales y las recurrencias lineales con coeficientes constantes (en Matemáticas discretas)
- El método de la matriz de transferencia: palabras con patrones prohibidos y teselados
- Funciones algebraicas: Catalan, Motzkin y los caminos de Dyck
- Funciones D-finitas y sucesiones P-recursivas
- Las tres clases: racional ⊂ algebraica ⊂ D-finita, con ejemplos que separan
- De la singularidad a la asintótica: polos, raíces cuadradas y el exponente −3/2

**Laboratorios**

- La matriz de transferencia: dibuja un autómata de palabras sin «11» y mira la matriz, su potencia y los números de Fibonacci
- Teselar una tira: elige fichas (dominós, monominós, L) y mira la función generatriz racional del número de teselados
- Caminos de Motzkin y de Dyck: dibuja caminos con pasos arriba, abajo y planos y mira la ecuación algebraica de su serie
- La singularidad dominante: mueve los parámetros y mira cómo la singularidad más cercana al origen fija el crecimiento
- Adivinar la ecuación: da los primeros términos de una sucesión y el laboratorio busca una recurrencia P-recursiva que los produzca

**Prácticas**

- Con SymPy, calcula los términos de la serie de Motzkin a partir de M = 1 + xM + x²M² y ajusta la recurrencia (n + 2)Mₙ = (2n + 1)Mₙ₋₁ + 3(n − 1)Mₙ₋₂. Qué observar: que la ecuación algebraica implica una recurrencia con coeficientes polinomiales.

**La idea clave:** El tipo de la función generatriz (racional, algebraica, D-finita) dice qué recurrencia cumple y cómo crece la sucesión.

## Parte 2 · Particiones

Escribir un número como suma: diagramas de Young, identidades que son biyecciones y los q-análogos.

### 04. Particiones y diagramas de Young

Las particiones de un entero, su diagrama, la conjugación y las grandes identidades de Euler, Franklin y Jacobi.

- Particiones y la función generatriz Π 1/(1 − xᵏ) (el producto de monedas está en Matemáticas discretas)
- Diagramas de Young y de Ferrers; la conjugación
- Particiones en partes impares y en partes distintas: Euler, con la biyección de Glaisher
- El teorema del número pentagonal de Euler, con la involución de Franklin
- La recurrencia de Euler para p(n)
- El producto triple de Jacobi, con demostración combinatoria
- Las congruencias de Ramanujan y el rango de Dyson; la asintótica de p(n) está en Teoría de números analítica

**Laboratorios**

- El diagrama de Young: escribe una partición y mira su diagrama, su conjugada (reflejada por la diagonal) y su cuadrado de Durfee
- La biyección de Glaisher: elige una partición en partes impares y mira cómo se funden las partes iguales hasta quedar distintas
- La involución de Franklin: mueve la última fila a la diagonal (o al revés) y mira cómo se cancelan las particiones de signos opuestos
- Todas las particiones de n: elige n hasta 20 y recórrelas ordenadas, con p(n) calculado por la recurrencia pentagonal
- Ramanujan módulo 5: colorea p(n) según su resto módulo 5 y mira la columna de ceros en n ≡ 4

**Prácticas**

- En Python, genera las particiones de n con `sympy.utilities.iterables.partitions` y cuenta las de partes impares y las de partes distintas hasta n = 40. Qué observar: que coinciden siempre, y que el tiempo de generar crece tan rápido como p(n).

**La idea clave:** Una identidad entre funciones generatrices es, casi siempre, una biyección esperando ser dibujada.

### 05. q-análogos: coeficientes gaussianos y conteos con peso

Los coeficientes binomiales con un parámetro q que cuentan subespacios, particiones en una caja e inversiones.

- Los q-enteros, el q-factorial y los coeficientes gaussianos
- Las particiones dentro de una caja k × (n − k), con demostración
- Contar subespacios de dimensión k en Fqⁿ (los cuerpos finitos están en Álgebra abstracta)
- Inversiones de permutaciones y el índice mayor de MacMahon: la misma distribución
- El q-binomio de Cauchy y la q-serie de Vandermonde
- Las identidades de Rogers-Ramanujan: enunciado y una interpretación con particiones
- Unimodalidad de los coeficientes gaussianos

**Laboratorios**

- Particiones en una caja: elige el tamaño de la caja y mira todas las escaleras que caben, agrupadas por el número de cajas
- Subespacios de F₂ⁿ: elige n y k y mira contar los subespacios en forma escalonada, cada uno con su diagrama de Young
- Inversiones e índice mayor: genera las permutaciones de n y compara los histogramas de las dos estadísticas
- q tiende a 1: mueve q y mira el coeficiente gaussiano convertirse en el binomial ordinario
- Unimodal: grafica los coeficientes de [n, k]_q como barras y mira que suben y bajan sin dientes

**Prácticas**

- Con SymPy, define el q-binomio como cociente de q-factoriales, simplifícalo con `cancel` y compara sus coeficientes con el conteo de particiones en una caja. Qué observar: que el cociente es siempre un polinomio con coeficientes enteros positivos.

**La idea clave:** Poner un peso q a cada objeto refina un conteo: en q = 1 vuelve el número y en q = potencia de primo aparecen los espacios vectoriales.

## Parte 3 · Simetría

Contar salvo simetría, polinomios que no cambian al permutar variables y las tablas de Young que los organizan.

### 06. Acciones de grupos y la enumeración de Pólya

El índice de ciclos de una acción, el teorema de Pólya y los conteos salvo simetría de collares, grafos y moléculas.

- Las acciones de grupos y el lema de Burnside están en Álgebra abstracta; aquí se usan para contar con pesos
- El índice de ciclos de un grupo de permutaciones
- El teorema de enumeración de Pólya, con demostración a partir de Burnside
- Collares y pulseras: los grupos cíclico y diédrico
- Colorear las caras del cubo: el grupo de rotaciones
- Grafos no etiquetados: contar salvo isomorfismo
- Isómeros químicos: la aplicación con la que Pólya lo publicó

**Laboratorios**

- El collar: elige el número de cuentas y de colores y mira las coloraciones agrupadas en órbitas por los giros
- El índice de ciclos: elige un grupo (cíclico, diédrico, simétrico, rotaciones del cubo) y mira la estructura de ciclos de cada elemento
- El cubo que gira: colorea las caras y gíralo para ver qué coloraciones son la misma
- Pólya con pesos: sustituye en el índice de ciclos y mira el polinomio que cuenta las coloraciones con cuántas de cada color
- Grafos no etiquetados: para n hasta 5, mira todos los grafos etiquetados agrupados en clases de isomorfismo

**Prácticas**

- En Python con SymPy, construye el índice de ciclos del grupo diédrico Dₙ y sustituye x₁ + x₂ + x₃ en cada variable. Qué observar: que los coeficientes cuentan pulseras con un número dado de cuentas de cada color, y que la suma coincide con Burnside.

**La idea clave:** Para contar salvo simetría, se promedia sobre el grupo: el índice de ciclos guarda todo lo que hace falta.

### 07. Funciones simétricas

El anillo de las funciones simétricas, sus bases (monomiales, elementales, completas, de potencias), el teorema fundamental y las identidades de Newton.

- Polinomios simétricos y el anillo Λ (los polinomios en varias variables están en Álgebra abstracta)
- Las bases monomial, elemental, homogénea completa y de sumas de potencias
- El teorema fundamental: todo simétrico es polinomio en las elementales, con demostración
- Las identidades de Newton y las fórmulas de Vieta
- La involución ω y la dualidad entre e y h
- El producto escalar de Hall
- Matrices de cambio de base y su interpretación combinatoria

**Laboratorios**

- El polinomio simétrico: escribe un polinomio en tres variables y mira si es simétrico y, si lo es, su expresión en las elementales
- El algoritmo del teorema fundamental: mira paso a paso cómo se elimina el monomio dominante
- Newton en acción: elige raíces y mira las sumas de potencias calcularse desde los coeficientes del polinomio
- ω intercambia: aplica ω a una función simétrica y mira e y h cambiar de lugar
- Cambios de base: elige n y mira la matriz que pasa de m a e, con sus entradas como matrices de ceros y unos

**Prácticas**

- Con SymPy (`symmetrize`), escribe x³ + y³ + z³ en términos de las elementales y verifica las identidades de Newton para n = 4. Qué observar: el residuo cero que devuelve `symmetrize` cuando el polinomio es simétrico.

**La idea clave:** Todo polinomio simétrico es un polinomio en las funciones elementales: las raíces solo importan a través de los coeficientes.

### 08. Tablas de Young y funciones de Schur

Las tablas semiestándar, las funciones de Schur, la regla de Jacobi-Trudi con caminos que no se cruzan y la regla de Littlewood-Richardson.

- Tablas de Young estándar y semiestándar
- La función de Schur s_λ como suma sobre tablas
- Las Schur son simétricas: la involución de Bender-Knuth, con demostración
- El cociente de alternantes de Jacobi
- El lema de Lindström-Gessel-Viennot: determinantes que cuentan caminos sin cruces, con demostración
- La identidad de Jacobi-Trudi como corolario
- La regla de Pieri y la de Littlewood-Richardson, enunciada con un ejemplo

**Laboratorios**

- Llena una tabla: elige la forma y el contenido y el laboratorio comprueba filas que no bajan y columnas que suben
- Bender-Knuth: aplica la involución a una tabla y mira cómo intercambia el número de 1 y de 2
- Caminos sin cruces: elige puntos de partida y llegada en la red y mira el determinante contar exactamente las familias que no se tocan
- La cancelación de LGV: toma una familia de caminos que se cruzan y mira cómo el intercambio en el primer cruce la empareja con otra de signo opuesto
- La regla de Pieri: agrega una franja horizontal de cajas a un diagrama y mira todas las formas que salen

**Prácticas**

- En Python, cuenta las tablas semiestándar de forma λ con entradas hasta n y compara con el producto del contenido de los ganchos (la fórmula de Stanley). Qué observar: que s_λ(1, …, 1) coincide con el conteo directo.

**La idea clave:** Un determinante con signos alternos cuenta configuraciones que no se cruzan: los cruces se cancelan de a pares.

### 09. La correspondencia RSK y la fórmula del gancho

Una biyección entre permutaciones y pares de tablas, el teorema de Schensted sobre subsucesiones crecientes y la fórmula del gancho.

- La inserción por filas de Schensted
- La correspondencia de Robinson-Schensted: permutaciones y pares de tablas estándar, con demostración
- La identidad n! = Σ (f^λ)², contada con RSK
- El teorema de Schensted: la primera fila mide la subsucesión creciente más larga
- La generalización de Knuth a matrices y la identidad de Cauchy
- La fórmula del gancho de Frame-Robinson-Thrall, con la demostración probabilística de Greene, Nijenhuis y Wilf
- f^λ es la dimensión de una representación irreducible de Sₙ: el puente con la teoría de representaciones, enunciado

**Laboratorios**

- La inserción animada: escribe una permutación y mira cada número entrar en la tabla, desplazando a otro a la fila siguiente
- RSK al derecho y al revés: obtén el par de tablas y luego reconstruye la permutación sacando las entradas en orden inverso
- La subsucesión creciente más larga: genera una permutación al azar de 1000 elementos y compara la longitud de la primera fila con 2√n
- La forma límite: superpone las formas de RSK de muchas permutaciones al azar y mira aparecer la curva de Vershik-Kerov y Logan-Shepp
- Los ganchos: toca una caja del diagrama y mira su gancho; el laboratorio multiplica las longitudes y da f^λ
- El paseo del gancho: sigue el paseo aleatorio de Greene-Nijenhuis-Wilf hasta una esquina y mira por qué cada esquina sale con la probabilidad justa

**Prácticas**

- En Python, implementa la inserción de Schensted y aplícala a 2000 permutaciones al azar de tamaño 400. Qué observar: que la longitud de la primera fila se concentra cerca de 2√n = 40, un poco por debajo, como predice Baik-Deift-Johansson.

**La idea clave:** RSK convierte una permutación en dos tablas sin perder información, y la forma de las tablas guarda sus subsucesiones monótonas.

## Parte 4 · Órdenes, matroides y grafos

La inclusión-exclusión vuelta álgebra en un orden parcial, la independencia abstracta y los polinomios que guardan la estructura de un grafo.

### 10. Conjuntos parcialmente ordenados y la función de Möbius

El álgebra de incidencia de un orden parcial, la función de Möbius, la inversión que generaliza la inclusión-exclusión y los retículos geométricos.

- Órdenes parciales, retículos y Hasse están en Matemáticas discretas; aquí, su álgebra
- El álgebra de incidencia y la función zeta de un orden
- La función de Möbius y la fórmula de inversión, con demostración
- Tres casos: subconjuntos (inclusión-exclusión), divisores (la μ clásica) y cadenas
- El teorema de Philip Hall: μ cuenta cadenas con signo
- Productos de órdenes y la multiplicatividad de μ
- El retículo de las particiones de un conjunto y el de los subespacios de Fqⁿ

**Laboratorios**

- Calcula μ en un orden que dibujas: el laboratorio llena los valores de abajo hacia arriba con la recurrencia
- Tres órdenes, una fórmula: compara la inversión de Möbius en el álgebra de Boole, en los divisores de n y en una cadena
- Philip Hall: elige un intervalo y mira las cadenas pares e impares cuya diferencia da μ
- El retículo de particiones: para n hasta 5, dibuja las particiones de un conjunto ordenadas por refinamiento y mira μ(0̂, 1̂) = (−1)ⁿ⁻¹(n − 1)!
- La matriz zeta y su inversa: mira cómo la matriz triangular del orden se invierte en la matriz de μ

**Prácticas**

- En Python con NetworkX, construye el diagrama de Hasse de un orden (por ejemplo, los divisores de 360), calcula μ por recurrencia y compara con `sympy.mobius`. Qué observar: que μ(1, n) en los divisores es la μ clásica, y que el cálculo solo usa el orden.

**La idea clave:** La inclusión-exclusión es la inversión de Möbius en el álgebra de Boole; en otro orden, la misma fórmula cuenta otras cosas.

### 11. Matroides

La independencia abstracta: axiomas, rango, circuitos y bases, el teorema del algoritmo voraz, la dualidad y los matroides representables.

- Lo que tienen en común los vectores independientes y los bosques de un grafo
- Los axiomas: conjuntos independientes, bases, circuitos y rango, y su equivalencia
- Matroides vectoriales y gráficos (los árboles generadores están en Matemáticas discretas)
- El algoritmo voraz es óptimo exactamente en los matroides, con demostración
- El matroide dual y la dualidad de grafos planos
- Menores: borrar y contraer
- Matroides representables y el de Fano: representable solo en característica 2

**Laboratorios**

- Matroide vectorial: elige vectores en el plano o el espacio y mira los independientes, las bases y los circuitos
- Matroide gráfico: dibuja un grafo y mira cómo los bosques son los independientes y los ciclos los circuitos
- El voraz que acierta y el que falla: compara el algoritmo voraz en un matroide y en un sistema que no lo es, con el contraejemplo
- El dual de un grafo plano: dibuja un grafo plano y su dual, y mira cómo los árboles de uno son complementos de los del otro
- El plano de Fano: intenta representarlo con vectores en R³ y mira la recta que no cierra; en F₂ sí cierra

**Prácticas**

- En Python con NumPy, construye el matroide de las columnas de una matriz (independientes por rango) y verifica el axioma de intercambio en todos los pares de bases. Qué observar: que en F₂ (rango con aritmética módulo 2) la matriz de Fano da un matroide que sobre los reales cambia.

**La idea clave:** Un matroide es la independencia sin vectores: donde vale el axioma de intercambio, el algoritmo voraz siempre acierta.

### 12. Polinomios de grafos: cromático y de Tutte

El polinomio cromático, borrar y contraer, el teorema de Stanley sobre orientaciones acíclicas y el polinomio de Tutte como invariante universal.

- La coloración y el número cromático están en Matemáticas discretas; aquí, contar coloraciones con k colores
- El polinomio cromático y la recurrencia de borrar y contraer, con demostración
- Propiedades: grado, coeficientes que alternan y el teorema de Whitney por la función de Möbius
- El teorema de Stanley: P(−1) cuenta las orientaciones acíclicas
- El polinomio de Tutte y su universalidad para invariantes de borrar y contraer
- Evaluaciones: árboles generadores (Kirchhoff, en Matemáticas discretas), bosques, el polinomio de flujos y la fiabilidad de una red
- Del polinomio de Tutte al modelo de Potts y al polinomio de Jones, en una mirada

**Laboratorios**

- Borrar y contraer: elige una arista de un grafo que dibujas y mira el árbol de recursión hasta grafos sin aristas
- Contar coloraciones: mueve k y compara el polinomio cromático con el conteo exhaustivo de coloraciones propias
- Orientaciones acíclicas: genera todas las orientaciones de un grafo pequeño y cuenta las acíclicas junto a |P(−1)|
- El plano de Tutte: evalúa T(x, y) en distintos puntos y mira aparecer árboles, bosques, subgrafos conexos y orientaciones
- Fiabilidad de una red: asigna a cada arista una probabilidad de fallar y mira la probabilidad de que la red siga conexa

**Prácticas**

- En Python con NetworkX (`tutte_polynomial` y `chromatic_polynomial`, disponibles en versiones recientes), calcula los polinomios del grafo de Petersen y evalúa T(1, 1). Qué observar: que T(1, 1) = 2000, el número de árboles generadores, igual al de la fórmula de Kirchhoff.

**La idea clave:** Todo invariante de grafos que se calcula borrando y contrayendo es una evaluación del polinomio de Tutte.

---

# El anillo de las series formales de potencias

*En Matemáticas discretas una función generadora era una herramienta: se escribía, se dividía, se leía un coeficiente y se olvidaba. Aquí es el objeto de estudio. Las series formales forman un anillo en el que se suma, se multiplica, se divide, se compone, se deriva y se toman exponenciales y logaritmos sin preguntar nunca si algo converge, porque cada coeficiente se calcula con finitas operaciones. Con ese anillo se demuestra la fórmula de inversión de Lagrange, que despeja una serie de una ecuación como T = x·eᵀ sin resolverla, y con ella sale la fórmula de Cayley: hay nⁿ⁻² árboles con n vértices numerados.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Del truco para recurrencias al anillo que hay detrás

En [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html) la sucesión de Fibonacci se resolvía así: se colgaban sus términos de las potencias de $x$, la recurrencia se volvía la ecuación $F(x)=1+xF(x)+x^2F(x)$, se despejaba $F(x)=1/(1-x-x^2)$ y las fracciones parciales daban la fórmula de Binet. La serie era un andamio: servía para llegar a la fórmula y después se quitaba.

Este capítulo mira el andamio. Hay preguntas que allá se dejaron pasar. ¿Por qué se puede dividir entre $1-x-x^2$ y no entre $x$? ¿Qué significa una suma infinita de series, como $\sum_k(x+x^2)^k$? ¿Tiene sentido $e^{T(x)}$ si $T$ es una serie y no un número? ¿Se puede despejar $T$ de $T=x\,e^{T}$, donde la incógnita está a los dos lados? Las respuestas forman un pequeño cálculo, sin límites ni epsilones, que es el lenguaje de todo el curso.

> **Imagínalo así.** Una serie formal es una hoja de cálculo con infinitas columnas, una por cada potencia de $x$. Cada operación (sumar, multiplicar, dividir, componer) llena la columna $n$ con una fórmula que solo mira un número finito de columnas, y casi siempre solo las de la izquierda. La hoja nunca se termina de llenar, pero cada celda tiene un valor exacto que se calcula en un tiempo finito. No hace falta preguntar si la hoja «converge».

En todo el curso, $K$ es un cuerpo de característica $0$: piensa en $\mathbb Q$, $\mathbb R$ o $\mathbb C$. La característica $0$ hace falta para dividir entre $n!$, como en $e^x=\sum x^n/n!$. Los anillos de polinomios $K[x]$ están en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/09-anillo-de-polinomios.html); aquí se les quita la condición de tener grado finito.

*Diagrama: **La misma serie, dos usos.** A la izquierda, el uso de Matemáticas discretas: de la recurrencia a la fracción y de la fracción a la fórmula cerrada. A la derecha, lo que estudia este capítulo: el anillo $K[[x]]$, su topología, la composición, la derivada con la exponencial y el logaritmo, y la inversión de Lagrange, que termina contando árboles.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-1))

## $K[[x]]$: suma, producto y cuándo una serie es invertible

**Definición 1.1** (series formales de potencias). Una **serie formal de potencias** (*formal power series*) con coeficientes en $K$ es una sucesión $(a_n)_{n\ge0}$ de elementos de $K$, escrita $F(x)=\sum_{n\ge0}a_nx^n$. El coeficiente $a_n$ se escribe $[x^n]F$ y el término constante, $F(0)=a_0$. Dos series son iguales si tienen los mismos coeficientes. Se suman término a término y se multiplican con el **producto de Cauchy** (*Cauchy product*):

$$
\Big(\sum_n a_nx^n\Big)\Big(\sum_n b_nx^n\Big)=\sum_n\Big(\sum_{k=0}^n a_kb_{n-k}\Big)x^n.\tag{1.1}
$$

El conjunto de las series formales es $K[[x]]$.

La $x$ no es un número: es un marcador de posición. Por eso $\sum_n n!\,x^n$ es una serie perfectamente buena, aunque como función de una variable real solo converge en $x=0$. Y por eso $\sum_{n\ge0}x^{-n}$ **no** es una serie formal de potencias: tiene infinitos exponentes negativos, y su producto consigo misma pediría sumar infinitos términos para el coeficiente de $x^0$.

Para medir qué tan «pequeña» es una serie se usa su primer coeficiente no nulo.

**Definición 1.2** (orden de una serie). El **orden** (*order*) de una serie $F\ne0$ es $\operatorname{ord}F=\min\{n: [x^n]F\ne0\}$, y $\operatorname{ord}0=\infty$. Por ejemplo, $\operatorname{ord}(x^3-x^5)=3$ y $\operatorname{ord}(2+x)=0$.

**Proposición 1.3** (K[[x]] es un dominio). Con la suma y el producto de Cauchy, $K[[x]]$ es un anillo conmutativo con unidad $1$ que contiene a $K[x]$. Además, para $F,G\in K[[x]]$,

$$
\operatorname{ord}(FG)=\operatorname{ord}F+\operatorname{ord}G,\qquad \operatorname{ord}(F+G)\ge\min(\operatorname{ord}F,\operatorname{ord}G),
$$

y en particular $FG=0$ implica $F=0$ o $G=0$: $K[[x]]$ es un **dominio de integridad** (*integral domain*).

La idea: cada coeficiente de un producto es una suma finita, así que las leyes de los polinomios se comprueban coeficiente a coeficiente; y en el producto, el término de menor grado es el producto de los términos de menor grado.

**Demostración · [Proposición 1.3](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-dominio).** La asociatividad del producto sale de que $[x^n]\big((FG)H\big)$ y $[x^n]\big(F(GH)\big)$ son ambos $\sum_{i+j+k=n}a_ib_jc_k$, una suma finita sobre las ternas de naturales que suman $n$. La conmutatividad y la distributiva se ven igual, y la unidad es la serie $1+0x+0x^2+\cdots$. Los polinomios son las series con finitos coeficientes no nulos, y en ellas las operaciones coinciden con las de $K[x]$. Para el orden, sean $m=\operatorname{ord}F$ y $k=\operatorname{ord}G$, finitos. Si $i+j=n<m+k$, entonces $i<m$ o $j<k$, y $a_ib_j=0$: los coeficientes de $FG$ por debajo de $x^{m+k}$ son nulos. El de $x^{m+k}$ es $a_mb_k$, porque cualquier otro par tiene $i<m$ o $j<k$, y $a_mb_k\ne0$ porque $K$ es un cuerpo. La desigualdad de la suma es inmediata.

∎

La pregunta interesante es cuándo se puede dividir. En Matemáticas discretas se probó que una serie tiene inversa si y solo si su término constante no es nulo; aquí se recuerda la demostración, porque el mismo esquema, un sistema triangular, reaparece en todo el capítulo.

**Proposición 1.4** (las series invertibles). $F=\sum a_nx^n$ tiene inversa multiplicativa en $K[[x]]$ si y solo si $a_0\ne0$. La inversa $B=\sum b_nx^n$ se calcula con

$$
b_0=\frac1{a_0},\qquad b_n=-\frac1{a_0}\sum_{k=1}^n a_kb_{n-k}\quad(n\ge1).\tag{1.2}
$$

Si los $a_n$ son enteros, la inversa tiene coeficientes enteros si y solo si $a_0=\pm1$.

**Demostración · [Proposición 1.4](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-invertible).** Si $FB=1$, el término constante da $a_0b_0=1$, así que $a_0\ne0$. Si $a_0\ne0$, la condición $FB=1$ es el sistema $a_0b_0=1$ y $\sum_{k=0}^na_kb_{n-k}=0$ para $n\ge1$. La ecuación $n$ contiene a $b_n$ solo en el término $a_0b_n$, así que se despeja como en [(1.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#eq:c01-inversa) a partir de $b_0,\dots,b_{n-1}$; por inducción quedan determinados todos. Para la parte entera: si $a_0=\pm1$, la fórmula solo multiplica, suma y divide entre $\pm1$; si la inversa es entera, $a_0b_0=1$ en $\mathbb Z$ obliga a $a_0=\pm1$.

∎

**Ejemplo 1.5** (Fibonacci en el sistema triangular). Para $F=1-x-x^2$ la fórmula [(1.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#eq:c01-inversa) da $b_0=1$ y $b_n=b_{n-1}+b_{n-2}$: la inversa es $1+x+2x^2+3x^3+5x^4+8x^5+\cdots$, los números de Fibonacci. Para $F=2-x$ da $b_n=1/2^{n+1}$, una inversa con coeficientes racionales que no son enteros: $2-x$ es invertible en $\mathbb Q[[x]]$ pero no en $\mathbb Z[[x]]$. Y $x+x^2$ no tiene inversa: $0\cdot b_0=1$ no tiene solución.

*Diagrama: **La inversa de $1-x-x^2$, ecuación por ecuación.** Cada fila es la ecuación $[x^n](FB)=0$; la única incógnita nueva es $b_n$, que se despeja con los valores de las filas de arriba. Así salen $1,1,2,3,5,8$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-2))

> **Laboratorio interactivo: ¿Invertible? Cambia el término constante de una serie y mira cuándo aparece su inversa y cuándo deja de existir**
>
> Elige la cola de la serie y mueve el término constante $a_0$. El laboratorio resuelve el sistema triangular coeficiente a coeficiente, dibuja los coeficientes de la inversa y dice si es invertible en $\mathbb Q[[x]]$ y en $\mathbb Z[[x]]$. Con $a_0=0$, mira en qué ecuación se detiene.
>
> Cada ecuación [xⁿ](F·B) = 0 tiene una sola incógnita nueva, bₙ, multiplicada por a₀. Por eso todo depende de poder dividir entre a₀.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-lab-2

Toda serie no nula se escribe $F=x^{\operatorname{ord}F}\,U$ con $U(0)\ne0$: se saca la mayor potencia de $x$ que divide a $F$ y lo que queda es invertible. Eso describe todos los ideales del anillo.

**Corolario 1.6** (los ideales de K[[x]]). Los ideales de $K[[x]]$ son $\{0\}$ y los principales $(x^k)=x^kK[[x]]$, $k\ge0$. En particular, $(x)$ es el único **ideal maximal** (*maximal ideal*): las series no invertibles son exactamente las de término constante nulo.

**Demostración · [Corolario 1.6](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-ideales).** Sea $I\ne\{0\}$ un ideal y $k$ el menor orden de sus elementos no nulos. Si $F\in I$ tiene orden $k$, $F=x^kU$ con $U$ invertible, y $x^k=FU^{-1}\in I$. Todo $G\in I$ tiene orden al menos $k$, así que $G=x^k\cdot(G/x^k)$, con $G/x^k$ una serie: $G\in(x^k)$. Luego $I=(x^k)$. Las series no invertibles son las de $a_0=0$, por [Proposición 1.4](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-invertible), y forman $(x)$.

∎

*Diagrama: **El anillo por capas.** Las series invertibles forman la capa exterior ($a_0\ne0$). Dentro están los ideales $(x)\supset(x^2)\supset(x^3)\supset\cdots$: la capa $(x^k)$ son las series de orden al menos $k$. Toda serie es una potencia de $x$ por una invertible.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-3))

## Convergencia formal: la topología $x$-ádica

¿Qué significa $\sum_{k\ge0}(x+x^2)^k$? Cada sumando es una serie, y hay infinitos. Pero $(x+x^2)^k$ tiene orden $k$: no toca los coeficientes de $x^0,\dots,x^{k-1}$. Para saber el coeficiente de $x^5$ basta sumar los sumandos con $k\le5$; los demás aportan $0$. Cada coeficiente es una suma finita.

**Definición 1.7** (convergencia formal). Una sucesión de series $F_0,F_1,F_2,\dots$ **converge** a $F$ si cada coeficiente se estabiliza en el de $F$: para cada $n$ existe $m_0$ tal que $[x^n]F_m=[x^n]F$ para todo $m\ge m_0$. Una suma $\sum_kF_k$ converge si convergen sus sumas parciales, y un producto $\prod_k(1+F_k)$, si convergen sus productos parciales.

Esta convergencia viene de una distancia. Se define $d(F,G)=2^{-\operatorname{ord}(F-G)}$, con $2^{-\infty}=0$: dos series están cerca si coinciden en muchos coeficientes iniciales. Es una distancia **ultramétrica** (*ultrametric*): por [Proposición 1.3](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-dominio), $d(F,H)\le\max\big(d(F,G),d(G,H)\big)$, más fuerte que la desigualdad del triángulo. La topología que define se llama **topología $x$-ádica** (*$x$-adic topology*), y $F_m\to F$ en esta distancia es exactamente [Definición 1.7](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-convergencia). Un ejemplo: los polinomios truncados $F_{\le m}=\sum_{n\le m}a_nx^n$ convergen a $F$, así que los polinomios son densos en $K[[x]]$.

*Diagrama: **Cerca quiere decir «coinciden al principio».** Tres series comparadas coeficiente a coeficiente: $F$ y $G$ coinciden hasta $x^4$, así que $d(F,G)=2^{-5}$. En una distancia ultramétrica todo triángulo es isósceles: de las tres distancias, las dos mayores son iguales.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-4))

**Proposición 1.8** (cuándo converge una suma o un producto). $\sum_kF_k$ converge si y solo si $\operatorname{ord}F_k\to\infty$. Si $F_k(0)=0$ para todo $k$ y $\operatorname{ord}F_k\to\infty$, el producto $\prod_k(1+F_k)$ converge. Además, la suma y el producto de $K[[x]]$ son continuos: si $F_m\to F$ y $G_m\to G$, entonces $F_m+G_m\to F+G$ y $F_mG_m\to FG$.

La idea: el coeficiente de $x^n$ de una suma infinita es finito si y solo si a partir de cierto $k$ ningún sumando toca $x^n$, y eso es que los órdenes crezcan.

**Demostración · [Proposición 1.8](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-sumable).** Si $\operatorname{ord}F_k\to\infty$, para cada $n$ hay $k_0$ con $\operatorname{ord}F_k>n$ para $k\ge k_0$, y el coeficiente de $x^n$ de las sumas parciales deja de cambiar a partir de $k_0$. Recíprocamente, si las sumas parciales $S_m$ convergen, $F_m=S_m-S_{m-1}$ tiene, para cada $n$ fijo, coeficiente de $x^n$ nulo desde algún $m$ en adelante, así que $\operatorname{ord}F_m\to\infty$. Para el producto, $P_m=\prod_{k\le m}(1+F_k)$ cumple $P_m-P_{m-1}=P_{m-1}F_m$, de orden al menos $\operatorname{ord}F_m$, y se aplica lo anterior a la suma telescópica. La continuidad del producto: $[x^n](F_mG_m)$ usa solo los coeficientes de $x^0,\dots,x^n$ de los factores, que se estabilizan.

∎

**Ejemplo 1.9** (tres sumas infinitas). (1) $\sum_k(x+x^2)^k=1/(1-x-x^2)$: la suma converge porque el orden del sumando $k$ es $k$, y por continuidad $(1-x-x^2)\sum_{k\le m}(x+x^2)^k=1-(x+x^2)^{m+1}\to1$. (2) $\prod_{k\ge1}(1+x^k)=1+x+x^2+2x^3+2x^4+3x^5+4x^6+\cdots$ converge, y su coeficiente de $x^n$ cuenta las particiones de $n$ en partes distintas, el tema del [capítulo 4](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html). (3) $\sum_k(1+x)^k/k!$ **no** converge formalmente: todos los sumandos tienen orden $0$, y el término constante sería $\sum_k1/k!=e$, un límite del análisis, no una suma finita.

> **Laboratorio interactivo: Convergencia formal: suma infinitas series que empiezan cada vez más tarde y mira estabilizarse cada coeficiente**
>
> Elige una suma o un producto infinito y mueve el número de términos. Cada fila de la tabla es una suma parcial; las celdas que ya no van a cambiar se marcan. Compara con la suma de las potencias de $1+x$, donde ningún coeficiente se estabiliza.
>
> Cada fila agrega un término a la suma (o un factor al producto). Un coeficiente se estabiliza cuando ningún término posterior lo toca, es decir, cuando los órdenes de los términos lo superan.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-lab-3

## Composición y la serie inversa para la composición

Componer es sustituir: $F(G(x))=\sum_kf_kG(x)^k$. Es una suma infinita de series, y por [Proposición 1.8](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-sumable) tiene sentido cuando los órdenes de $G^k$ crecen. Si $G(0)=0$, entonces $\operatorname{ord}G^k\ge k$ y la suma converge.

**Definición 1.10** (composición de series). Si $F=\sum f_kx^k$ y $G(0)=0$, la **composición** (*composition*) es $F\circ G=F(G(x))=\sum_{k\ge0}f_kG^k$. Su coeficiente de $x^n$ es la suma finita $\sum_{k=0}^nf_k\,[x^n]G^k$.

Si $G(0)\ne0$ la composición no está definida en general: con $F=e^x=\sum x^k/k!$ y $G=1+x$, todos los $G^k=(1+x)^k$ tienen término constante $1$, y el de $F(G)$ sería $\sum1/k!$, otra vez una suma infinita de números. Si $F$ es un polinomio, en cambio, $F(G)$ siempre existe, porque la suma es finita.

*Diagrama: **Por qué hace falta $G(0)=0$.** Matriz de los coeficientes $[x^n]G^k$ para $G=x+x^2$: fila $k$, columna $n$. Por encima de la diagonal todo es cero, porque $G^k$ tiene orden $k$, y cada columna tiene finitas entradas no nulas. Con $G=1+x$ la matriz se llena entera y cada columna sería una suma infinita.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-5))

La composición con una $G$ fija, $F\mapsto F\circ G$, respeta sumas y productos (es un homomorfismo de anillos) y es continua, y la composición es asociativa: $(F\circ G)\circ H=F\circ(G\circ H)$ cuando $G(0)=H(0)=0$. Las tres cosas valen para polinomios, y pasan a las series por continuidad. La identidad para la composición es la serie $x$.

**Teorema 1.11** (la serie inversa para la composición). Sea $G=\sum_{n\ge1}g_nx^n$ con $G(0)=0$. Existe $H$ con $H(0)=0$ y $G(H(x))=H(G(x))=x$ si y solo si $g_1\ne0$. Esa $H$ es única y se llama la **inversa para la composición** (*compositional inverse*) de $G$, $G^{\langle-1\rangle}$.

La idea: $G(H)=x$ vuelve a ser un sistema triangular, ahora con $g_1$ en el papel que tenía $a_0$.

**Demostración · [Teorema 1.11](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-inversa-composicion).** Si $G(H)=x$, el coeficiente de $x$ da $g_1h_1=1$, así que $g_1\ne0$. Supón $g_1\ne0$ y busca $H=\sum_{n\ge1}h_nx^n$. Como $H^k$ tiene orden al menos $k$,

$$
[x^n]G(H)=g_1h_n+\sum_{k=2}^ng_k[x^n]H^k,
$$

y para $k\ge2$, $[x^n]H^k$ solo usa $h_1,\dots,h_{n-1}$ (un producto de $k$ factores de orden $\ge1$ que llegue a $x^n$ no puede usar $h_n$). La ecuación $[x^n]G(H)=[n=1]$ da $h_1=1/g_1$ y despeja cada $h_n$ en función de los anteriores, de modo único. Ya hay $H$ con $G\circ H=x$, y $h_1=1/g_1\ne0$. Por lo mismo hay $L$ con $H\circ L=x$. Entonces $G=G\circ(H\circ L)=(G\circ H)\circ L=L$, y por tanto $H\circ G=H\circ L=x$.

∎

**Ejemplo 1.12** (la inversa de x − x² y los números de Catalan). Con $G=x-x^2$, el sistema da $h_1=1$, $h_2=1$, $h_3=2$, $h_4=5$, $h_5=14$, $h_6=42$: la inversa es $H=\sum_{n\ge1}C_{n-1}x^n$, con $C_n$ los números de Catalan. Se comprueba despejando $H-H^2=x$: $H=(1-\sqrt{1-4x})/2$, la serie de Catalan de Matemáticas discretas multiplicada por $x$. La serie $T$ de los árboles de la última sección es otra inversa: $T=x\,e^T$ equivale a $T\,e^{-T}=x$, así que $T$ es la inversa para la composición de $t\,e^{-t}$.

*Diagrama: **La inversa de $x-x^2$, paso a paso.** En cada paso se escribe $H$ con los coeficientes ya hallados más una incógnita, se calcula el coeficiente de $x^n$ de $H-H^2$ y se iguala a $0$. Salen $1,1,2,5,14$: los números de Catalan.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-6))

> **Laboratorio interactivo: La calculadora de series: escribe dos series y mira su producto, su cociente y su composición coeficiente a coeficiente**
>
> Escribe los coeficientes de $F$ y de $G$ (separados por comas; se aceptan fracciones como $1/2$) o elige una serie de la lista, y elige la operación. La tabla muestra los diez primeros coeficientes; con el deslizador eliges un $n$ y el laboratorio escribe la cuenta exacta de $[x^n]$ y marca los coeficientes que intervienen.
>
> Escribe números enteros o fracciones (por ejemplo 1, -1/2, 3); los que faltan valen 0. En verde, los coeficientes que entran en la cuenta de [xⁿ]; en azul, el coeficiente que se calcula.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-lab-1

## Derivada formal, logaritmo y exponencial sin análisis

La derivada de un polinomio no necesita límites: $x^n\mapsto nx^{n-1}$ y se extiende por linealidad. Con series pasa lo mismo.

**Definición 1.13** (derivada formal). La **derivada formal** (*formal derivative*) de $F=\sum a_nx^n$ es $F'=DF=\sum_{n\ge1}na_nx^{n-1}$.

**Proposición 1.14** (reglas de derivación). Para $F,G\in K[[x]]$: (a) $D(F+G)=F'+G'$ y $D(FG)=F'G+FG'$; (b) si $G(0)=0$, $D\big(F(G)\big)=F'(G)\,G'$; (c) si $F(0)\ne0$, $D(1/F)=-F'/F^2$; (d) $F'=0$ si y solo si $F$ es constante. Por (d), dos series con la misma derivada y el mismo término constante son iguales.

**Demostración · [Proposición 1.14](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-reglas).** (a) La suma es clara. Para el producto, en monomios $D(x^ix^j)=(i+j)x^{i+j-1}=ix^{i-1}x^j+x^i\,jx^{j-1}$; por bilinealidad vale en polinomios, y en series porque cada coeficiente de los dos lados depende de finitos coeficientes de $F$ y $G$ (truncar no cambia el coeficiente que se mira). (b) Para $F=x^k$, por inducción con (a): $D(G^k)=D(G\cdot G^{k-1})=G'G^{k-1}+G(k-1)G^{k-2}G'=kG^{k-1}G'$. Por linealidad vale para polinomios, y para series por continuidad de $D$ y de la composición. (c) Se deriva $F\cdot(1/F)=1$ con (a). (d) Si $na_n=0$ para $n\ge1$, entonces $a_n=0$, porque en característica $0$ el entero $n$ es invertible.

∎

La característica $0$ ya se usó en (d). En $\mathbb F_2[[x]]$, por ejemplo, $D(x^2)=2x=0$ y $x^2$ no es constante.

Ahora se definen la exponencial y el logaritmo como series, y se componen.

**Definición 1.15** (exponencial y logaritmo formales). Sean $E(x)=\sum_{n\ge0}x^n/n!$ y $L(x)=\sum_{n\ge1}(-1)^{n+1}x^n/n$. Para $G$ con $G(0)=0$ se define $\exp G=E(G)$ y $\log(1+G)=L(G)$.

$E$ y $L$ son las series de Taylor de $e^x$ y de $\ln(1+x)$, pero aquí nadie pregunta por su convergencia: son sucesiones de racionales. Que se comporten como la exponencial y el logaritmo hay que demostrarlo, y la herramienta es la derivada.

**Teorema 1.16** (exp y log formales). Sean $\mathcal M=xK[[x]]$ las series sin término constante y $1+\mathcal M$ las de término constante $1$. Entonces: 1. $D\exp G=G'\exp G$ y $D\log(1+G)=G'/(1+G)$. 2. $\exp\colon\mathcal M\to1+\mathcal M$ y $\log\colon1+\mathcal M\to\mathcal M$ son biyecciones inversas una de la otra. 3. $\exp(F+G)=\exp F\cdot\exp G$ y $\log(AB)=\log A+\log B$. 4. Si $G\in\mathcal M$, la única serie $Y$ con $Y'=G'Y$ y $Y(0)=1$ es $Y=\exp G$.

La idea: cada identidad se reduce a que una serie tiene derivada cero y término constante conocido, y por [Proposición 1.14](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-reglas) (d) eso la determina.

**Demostración · [Teorema 1.16](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-exp-log-teo).** (1) $E'=E$ y $L'=1-x+x^2-\cdots=1/(1+x)$ se ven término a término; se aplica la regla de la cadena. (3) Sea $Q=\exp(F+G)\exp(-F)\exp(-G)$. Por (1) y la regla del producto, $Q'=\big((F'+G')-F'-G'\big)Q=0$ y $Q(0)=1$, así que $Q=1$. Con $G=-F$ sale $\exp F\exp(-F)=1$, y entonces $\exp(F+G)=\exp F\exp G$. (2) Para $A=1+G$, sea $P=\exp(\log A)$. Por (1), $P'=(A'/A)P$, y la serie $R=P/A$ tiene $R'=(P'A-PA')/A^2=(A'P-PA')/A^2=0$ y $R(0)=1$; luego $\exp(\log A)=A$. Para $G\in\mathcal M$, $S=\log(\exp G)-G$ tiene $S'=G'\exp G/\exp G-G'=0$ y $S(0)=0$, luego $\log(\exp G)=G$. La identidad del logaritmo en (3) sale de la de $\exp$ aplicando $\log$. (4) $\exp G$ cumple la ecuación por (1). Si $Y$ también, $\big(Y\exp(-G)\big)'=G'Y\exp(-G)-YG'\exp(-G)=0$ y vale $1$ en $0$, así que $Y=\exp G$.

∎

*Diagrama: **Exponencial y logaritmo como un puente.** A la izquierda, las series sin término constante, que se suman; a la derecha, las de término constante $1$, que se multiplican. $\exp$ cruza el puente convirtiendo sumas en productos y $\log$ lo cruza de vuelta. Abajo, las dos derivadas que lo demuestran todo.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-7))

El teorema permite definir potencias con cualquier exponente: para $\alpha\in K$ y $A\in1+\mathcal M$, $A^\alpha=\exp(\alpha\log A)$. Con $\alpha=1/2$ se obtiene la raíz cuadrada $\sqrt{1-4x}=1-2x-2x^2-4x^3-10x^4-\cdots$ que usa la serie de Catalan, y $\big(A^{1/2}\big)^2=\exp(\log A)=A$ por el punto 3. Un ejemplo de logaritmo: $\log\frac1{1-x}=\sum_{n\ge1}x^n/n$, porque las dos series valen $0$ en $0$ y tienen derivada $1/(1-x)$. En el [capítulo 2](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html) el logaritmo de la serie de todos los grafos etiquetados cuenta los grafos conexos.

## La fórmula de inversión de Lagrange

Muchas clases de árboles cumplen una ecuación del tipo $T=x\,\varphi(T)$: un árbol es una raíz ($x$) con una colección de subárboles ($\varphi$ aplicada a $T$). La serie se puede calcular por **iteración de punto fijo** (*fixed-point iteration*): $T_0=0$ y $T_{j+1}=x\,\varphi(T_j)$. Cada paso fija al menos un coeficiente más, porque $T_{j+1}-T_j=x\big(\varphi(T_j)-\varphi(T_{j-1})\big)$ sube el orden en uno. Pero la iteración no da una fórmula. Joseph-Louis Lagrange la encontró en 1770, en un trabajo sobre la resolución de ecuaciones por series.

La demostración usa series con finitos exponentes negativos.

**Definición 1.17** (series de Laurent y residuo). Una **serie de Laurent formal** (*formal Laurent series*) es $F=\sum_{n\ge-m}a_nx^n$ para algún $m\ge0$. Forman un cuerpo, $K((x))$: toda $F\ne0$ es $x^{\operatorname{ord}F}U$ con $U(0)\ne0$, y su inversa es $x^{-\operatorname{ord}F}U^{-1}$. El **residuo** (*residue*) es $\operatorname{res}F=[x^{-1}]F$. La derivada se define igual que antes.

Por ejemplo, $1/(x-x^2)=x^{-1}(1-x)^{-1}=x^{-1}+1+x+x^2+\cdots$ tiene residuo $1$. En cambio $\sum_{n\ge0}x^{-n}$ no está en $K((x))$.

**Lema 1.18** (dos residuos). Para $F\in K((x))$, $\operatorname{res}(F')=0$. Si $F\ne0$, $\operatorname{res}(F'/F)=\operatorname{ord}F$.

**Demostración · [Lema 1.18](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-residuo).** La derivada de $a_nx^n$ es $na_nx^{n-1}$, y para obtener $x^{-1}$ haría falta $n=0$, cuyo término se anula: $\operatorname{res}F'=0$. Si $F=x^mU$ con $U(0)\ne0$, la regla del producto da $F'/F=m/x+U'/U$, y $U'/U$ es una serie de potencias (sin exponentes negativos), así que el residuo es $m$.

∎

**Teorema 1.19** (fórmula de inversión de Lagrange). Sea $\varphi\in K[[t]]$ con $\varphi(0)\ne0$. Existe una única $T\in K[[x]]$ con $T(0)=0$ y

$$
T=x\,\varphi(T),\tag{1.3}
$$

y para todos $n,k\ge1$,

$$
n\,[x^n]\,T^k=k\,[t^{n-k}]\,\varphi(t)^n.\tag{1.4}
$$

En particular, $[x^n]T=\frac1n[t^{n-1}]\varphi(t)^n$.

La idea: $T$ es la inversa para la composición de $\psi(t)=t/\varphi(t)$. Se sustituye $x=\psi(t)$ en el desarrollo de $T^k$, se deriva y se toma un residuo: todos los términos son derivadas, con residuo cero, salvo uno, que aísla el coeficiente buscado.

**Demostración · [Teorema 1.19](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-lagrange).** Sea $\psi(t)=t/\varphi(t)$, una serie con $\psi(0)=0$ y $[t]\psi=1/\varphi(0)\ne0$. La ecuación [(1.3)](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#eq:c01-punto-fijo) dice $\psi(T)=x$, así que por [Teorema 1.11](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-inversa-composicion) tiene una única solución con $T(0)=0$: la inversa $T=\psi^{\langle-1\rangle}$, que cumple también $T(\psi(t))=t$.

Fija $k\ge1$ y escribe $T(x)^k=\sum_{m\ge k}c_mx^m$. Sustituyendo $x=\psi(t)$ y usando $T(\psi(t))=t$:

$$
t^k=\sum_{m\ge k}c_m\,\psi(t)^m.
$$

Se deriva respecto de $t$ (la suma converge, y $D$ es continua): $kt^{k-1}=\sum_mmc_m\psi^{m-1}\psi'$. Ahora se divide entre $\psi^n$, que es invertible en $K((t))$:

$$
\frac{kt^{k-1}}{\psi(t)^n}=\sum_mmc_m\,\psi^{m-1-n}\psi'.
$$

Se toma el residuo. Para $m\ne n$, $\psi^{m-1-n}\psi'=\frac{1}{m-n}\,D\big(\psi^{m-n}\big)$ es una derivada y su residuo es $0$ por [Lema 1.18](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-residuo). Para $m=n$ queda $nc_n\operatorname{res}(\psi'/\psi)=nc_n\operatorname{ord}\psi=nc_n$. A la izquierda, $\psi^{-n}=t^{-n}\varphi(t)^n$, así que el residuo de $kt^{k-1-n}\varphi(t)^n$ es $k[t^{n-k}]\varphi(t)^n$. Igualando, $nc_n=k[t^{n-k}]\varphi(t)^n$.

∎

*Diagrama: **La demostración de Lagrange en cinco movimientos.** Invertir: $T$ es la inversa de $\psi=t/\varphi$. Sustituir: $t^k=\sum c_m\psi^m$. Derivar. Dividir entre $\psi^n$. Tomar el residuo: todos los términos con $m\ne n$ son derivadas y se anulan, y el que queda es $nc_n$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-8))

**Corolario 1.20** (Lagrange para una función de T). Con $T$ como en [Teorema 1.19](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-lagrange) y $H\in K[[t]]$, $n\,[x^n]H(T)=[t^{n-1}]\,H'(t)\,\varphi(t)^n$ para $n\ge1$.

**Demostración · [Corolario 1.20](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-lagrange-h).** Para $H=t^k$ es [(1.4)](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#eq:c01-lagrange), porque $H'=kt^{k-1}$ y $[t^{n-1}]kt^{k-1}\varphi^n=k[t^{n-k}]\varphi^n$. Los dos lados son lineales en $H$, y para $n$ fijo solo intervienen los coeficientes $h_1,\dots,h_n$ de $H$.

∎

**Ejemplo 1.21** (tres familias de árboles). (1) $\varphi=1/(1-t)$: un **árbol plano** (*plane tree*) es una raíz con una sucesión de subárboles. Entonces $[x^n]T=\frac1n[t^{n-1}](1-t)^{-n}=\frac1n\binom{2n-2}{n-1}=C_{n-1}$: $1,1,2,5,14,42$. Es la ecuación $T=x/(1-T)$, o sea $T-T^2=x$, el ejemplo de [Ejemplo 1.12](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-ej-catalan). (2) $\varphi=(1+t)^2$: cada nodo tiene un hijo izquierdo y uno derecho, cada uno presente o no (**árboles binarios**, *binary trees*). $[x^n]T=\frac1n\binom{2n}{n-1}=C_n$: $1,2,5,14,42$. (3) $\varphi=1+t+t^2$: cada nodo tiene $0$, $1$ o $2$ hijos (árboles unario-binarios). $[x^n]T=\frac1n[t^{n-1}](1+t+t^2)^n$ da $1,1,2,4,9,21,51$, los números de Motzkin, que vuelven en el [capítulo 3](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html).

> **Laboratorio interactivo: La inversión de Lagrange en acción: elige φ(x) y mira los coeficientes de la solución de T = xφ(T) calculados de dos formas**
>
> Elige $\varphi$ y mueve el número de pasos de la iteración $T_{j+1}=x\,\varphi(T_j)$. La columna de la iteración se va fijando un coeficiente por paso; la de Lagrange, $\frac1n[t^{n-1}]\varphi^n$, sale de una vez. Toca una fila para ver la cuenta de Lagrange de ese coeficiente.
>
> La iteración empieza en T₀ = 0 y cada paso fija al menos un coeficiente más (es la convergencia x-ádica). La fórmula de Lagrange, (1/n)[tⁿ⁻¹]φ(t)ⁿ, no necesita iterar.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-lab-4

## Árboles de Cayley: $n^{n-2}$ árboles etiquetados con Lagrange

Un **árbol etiquetado** (*labeled tree*) con vértices $\{1,\dots,n\}$ es un grafo conexo sin ciclos sobre esos vértices; dos árboles son distintos si tienen aristas distintas, aunque tengan la misma forma. Un **árbol con raíz** (*rooted tree*) es un árbol con un vértice marcado. La fórmula de Cayley dice que hay $n^{n-2}$ árboles etiquetados. En [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/10-arboles.html) se probó con los códigos de Prüfer, una biyección con las sucesiones de largo $n-2$. Aquí sale del álgebra de este capítulo, sin inventar ninguna biyección.

*Diagrama: **Los 16 árboles con 4 vértices.** Hay dos formas: el camino, con $4!/2=12$ maneras de poner las etiquetas, y la estrella, con $4$ (basta elegir el centro). En total $12+4=16=4^{4-2}$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-9))

Sea $t_n$ el número de árboles con raíz sobre $\{1,\dots,n\}$ y $T(x)=\sum_{n\ge1}t_n\,x^n/n!$, su **serie exponencial** (*exponential generating function*). Se usa la exponencial porque las etiquetas se reparten entre las piezas, como se verá en el capítulo 2. Un **bosque con raíces** es un conjunto de árboles con raíz con vértices disjuntos; sea $f_m$ el número de bosques con raíces sobre $\{1,\dots,m\}$, con $f_0=1$, y $F(x)=\sum_mf_mx^m/m!$.

**Proposición 1.22** (la ecuación de los árboles). $F=\exp T$ y $T=x\,\exp T$.

La idea: quitar la raíz de un árbol deja un bosque, y en un bosque el árbol que contiene la etiqueta $1$ se separa de los demás. La segunda observación da una ecuación diferencial que, por el punto 4 de [Teorema 1.16](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-exp-log-teo), solo tiene la solución $\exp T$.

**Demostración · [Proposición 1.22](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-ecuacion-arboles).** En un bosque sobre $\{1,\dots,m\}$, $m\ge1$, sea $k$ el tamaño del árbol que contiene al $1$. Se eligen sus otros $k-1$ vértices ($\binom{m-1}{k-1}$ maneras), el árbol con raíz sobre ellos ($t_k$) y un bosque con el resto ($f_{m-k}$):

$$
f_m=\sum_{k=1}^m\binom{m-1}{k-1}t_kf_{m-k}.
$$

Dividiendo entre $(m-1)!$, el lado izquierdo es $[x^{m-1}]F'$ y el derecho es $\sum_k\frac{t_k}{(k-1)!}\frac{f_{m-k}}{(m-k)!}=[x^{m-1}](T'F)$. Así $F'=T'F$ con $F(0)=1$, y por [Teorema 1.16](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-exp-log-teo), $F=\exp T$. Por otro lado, un árbol con raíz sobre $\{1,\dots,n\}$ es una raíz ($n$ maneras) más un bosque con raíces sobre los otros $n-1$ vértices, cuyas raíces se unen a ella: $t_n=nf_{n-1}$. Entonces $t_n/n!=f_{n-1}/(n-1)!$, que es $T=xF=x\exp T$.

∎

*Diagrama: **Un árbol con raíz es una raíz y un bosque.** Al quitar la raíz $5$ quedan tres árboles con raíz, unidos a ella por sus raíces $2$, $7$ y $4$. En la ecuación $T=x\exp T$, la $x$ es la raíz y $\exp T$ es el conjunto de subárboles. Abajo, de los árboles con raíz a los árboles: cada árbol tiene $n$ maneras de elegir raíz.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-diagrama-10))

**Teorema 1.23** (fórmula de Cayley). Hay $n^{n-1}$ árboles con raíz y $n^{n-2}$ árboles con vértices $\{1,\dots,n\}$.

**Demostración · [Teorema 1.23](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-cayley).** Por [Proposición 1.22](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-ecuacion-arboles), $T=x\varphi(T)$ con $\varphi(t)=e^t$, y $\varphi(0)=1\ne0$. Por [Teorema 1.19](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-lagrange),

$$
\frac{t_n}{n!}=[x^n]T=\frac1n[t^{n-1}]e^{nt}=\frac1n\cdot\frac{n^{n-1}}{(n-1)!}=\frac{n^{n-1}}{n!},
$$

así que $t_n=n^{n-1}$. Cada árbol da exactamente $n$ árboles con raíz, uno por vértice, así que hay $n^{n-1}/n=n^{n-2}$ árboles.

∎

Para $n=1,\dots,6$ son $1,2,9,64,625,7776$ árboles con raíz y $1,1,3,16,125,1296$ árboles. La serie $T(x)=x+x^2+\frac32x^3+\frac83x^4+\cdots$ se llama **función árbol** (*tree function*).

> **Laboratorio interactivo: Árboles etiquetados: para n hasta 6, recorre todos los árboles con n vértices y compara su número con nⁿ⁻²**
>
> Elige $n$. El laboratorio revisa todos los conjuntos de $n-1$ aristas del grafo completo, se queda con los que forman un árbol y los cuenta. Recórrelos con el deslizador o con los botones; la lectura da su forma, sus grados y la comparación con $n^{n-2}$ y $n^{n-1}$.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#01-lab-5

### Práctica (en la terminal): El punto fijo de T = x·eᵀ contra la fórmula de Lagrange

Vas a calcular la función árbol con SymPy por iteración de punto fijo, truncando en $x^8$ en cada paso, y a comparar sus coeficientes con $n^{n-1}/n!$. Necesitas Python 3.10 o más reciente. Los comandos crean la carpeta `combinatoria-algebraica`, con un entorno virtual, que usan también las prácticas de los demás capítulos.

```
# Windows
mkdir $HOME\combinatoria-algebraica
cd $HOME\combinatoria-algebraica
python -m venv .venv
.venv\Scripts\activate
pip install sympy networkx numpy

# macOS y Linux
mkdir ~/combinatoria-algebraica
cd ~/combinatoria-algebraica
python3 -m venv .venv
source .venv/bin/activate
pip install sympy networkx numpy
```

1. Guarda este programa como `arboles.py` dentro de `combinatoria-algebraica`.

```
"""T = x·e^T por punto fijo truncado, comparado con la fórmula de Lagrange n^(n-1)/n!.

Uso: python arboles.py
"""
from time import perf_counter

from sympy import Rational, exp, factorial, series, symbols

x = symbols("x")
N = 8                      # se trabaja módulo x^N: coeficientes de x^0 a x^(N-1)

inicio = perf_counter()
T = 0
for paso in range(1, N):
    # un paso de la iteración: T ← x·e^T, truncado en x^N
    T = series(x * exp(T), x, 0, N).removeO()
    coefs = [T.coeff(x, n) for n in range(1, N)]
    print(f"paso {paso}: {coefs}")

print("coeficientes de T:", [T.coeff(x, n) for n in range(1, N)])
print("Lagrange n^(n-1)/n!:", [Rational(n ** (n - 1), factorial(n)) for n in range(1, N)])
print("árboles con raíz n! [x^n] T:", [T.coeff(x, n) * factorial(n) for n in range(1, N)])
print("árboles sin raíz n^(n-2):", [n ** (n - 2) for n in range(2, N)])
print(f"tiempo: {perf_counter() - inicio:.1f} s")
```

2. Córrelo:

```
# Windows
python arboles.py

# macOS y Linux
python3 arboles.py
```

En esta máquina, la salida fue (el tiempo cambia de una computadora a otra):

```
paso 1: [1, 0, 0, 0, 0, 0, 0]
paso 2: [1, 1, 1/2, 1/6, 1/24, 1/120, 1/720]
paso 3: [1, 1, 3/2, 5/3, 41/24, 49/30, 1057/720]
paso 4: [1, 1, 3/2, 8/3, 101/24, 63/10, 6607/720]
paso 5: [1, 1, 3/2, 8/3, 125/24, 49/5, 12847/720]
paso 6: [1, 1, 3/2, 8/3, 125/24, 54/5, 16087/720]
paso 7: [1, 1, 3/2, 8/3, 125/24, 54/5, 16807/720]
coeficientes de T: [1, 1, 3/2, 8/3, 125/24, 54/5, 16807/720]
Lagrange n^(n-1)/n!: [1, 1, 3/2, 8/3, 125/24, 54/5, 16807/720]
árboles con raíz n! [x^n] T: [1, 2, 9, 64, 625, 7776, 117649]
árboles sin raíz n^(n-2): [1, 3, 16, 125, 1296, 16807]
tiempo: 2.2 s
```

**Qué observar:** en el paso $j$ quedan fijos los coeficientes de $x^1$ a $x^j$ y ya no cambian: es la convergencia $x$-ádica de la iteración. Hacen falta siete pasos, cada uno con una serie de SymPy, para llegar a $16807/720$; Lagrange da ese mismo número de una vez, $7^6/7!$, sin resolver la ecuación. Multiplicados por $n!$ salen los árboles con raíz, $n^{n-1}$, y divididos entre $n$, la fórmula de Cayley.

> **En la práctica.** **Series formales en el álgebra computacional.** Los sistemas de álgebra computacional implementan $K[[x]]$ truncado: `series` y el módulo `ring_series` de SymPy, `PowerSeriesRing` de SageMath, y las series de **FLINT** (*Fast Library for Number Theory*, biblioteca rápida de teoría de números) y de **PARI/GP**, un sistema de cálculo para teoría de números; las dos están escritas en C. No invierten una serie con el sistema triangular de [Proposición 1.4](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-invertible), que cuesta del orden de $n^2$ operaciones, sino con la **iteración de Newton** (*Newton iteration*) $B\mapsto B(2-FB)$, que duplica en cada paso los coeficientes correctos y, con multiplicación rápida, invierte, compone o toma logaritmos casi en el tiempo de una multiplicación. La función árbol aparece fuera de la combinatoria: $-T(-x)$ es la función $W$ de Lambert (`scipy.special.lambertw`), que resuelve $we^w=x$ y aparece en física, en la enumeración de árboles y en los modelos de epidemias (el tamaño final de un brote en el modelo **SIR**, *Susceptible-Infected-Recovered*, de susceptibles, infectados y recuperados). Los números $n^{n-1}$ y $n^{n-2}$ están en la **OEIS** (*On-Line Encyclopedia of Integer Sequences*, enciclopedia en línea de sucesiones de enteros) como A000169 y A000272.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Calcula los primeros seis coeficientes de $1/(1+x+x^2)$ con [(1.2)](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#eq:c01-inversa) y explica por qué se repiten cada tres.

**Pista.** Multiplica numerador y denominador por $1-x$.

**Solución.** La recursión es $b_n=-b_{n-1}-b_{n-2}$ con $b_0=1$, $b_1=-1$: sale $1,-1,0,1,-1,0$. Como $(1-x)(1+x+x^2)=1-x^3$, la serie es $(1-x)/(1-x^3)=(1-x)(1+x^3+x^6+\cdots)$, que repite el bloque $1,-1,0$.

**Ejercicio 1.2** ★☆☆. Decide cuáles de estas series son invertibles en $\mathbb Q[[x]]$ y cuáles en $\mathbb Z[[x]]$: $1-2x$, $3+x$, $x+x^2$, $-1+x^5$.

**Pista.** Usa la última parte de [Proposición 1.4](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-invertible).

**Solución.** $1-2x$: en las dos ($a_0=1$; la inversa es $\sum2^nx^n$). $3+x$: solo en $\mathbb Q[[x]]$ (su inversa empieza con $1/3$). $x+x^2$: en ninguna ($a_0=0$). $-1+x^5$: en las dos ($a_0=-1$; la inversa es $-\sum x^{5n}$).

**Ejercicio 1.3** ★★☆. Demuestra que $\sum_{k\ge0}\big(x/(1-x)\big)^k$ converge en la topología $x$-ádica y calcula su suma. ¿Qué cuentan sus coeficientes?

**Pista.** El sumando $k$ tiene orden $k$. La suma es una serie geométrica en $u=x/(1-x)$.

**Solución.** Converge por [Proposición 1.8](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-sumable), porque $\operatorname{ord}\big(x/(1-x)\big)^k=k$. Por continuidad, $(1-u)\sum_{k\le m}u^k=1-u^{m+1}\to1$, así que la suma es $1/(1-u)=(1-x)/(1-2x)=1+\sum_{n\ge1}2^{n-1}x^n$. El coeficiente $2^{n-1}$ cuenta las composiciones de $n$: las maneras de escribir $n$ como suma ordenada de enteros positivos. Cada $(x/(1-x))^k$ cuenta las de exactamente $k$ partes.

**Ejercicio 1.4** ★★☆. Halla los primeros cinco coeficientes de la inversa para la composición de $G=x+x^2$ y compáralos con los de $x-x^2$.

**Pista.** Resuelve $H+H^2=x$ coeficiente a coeficiente, o despeja con la fórmula cuadrática.

**Solución.** $H=x-x^2+2x^3-5x^4+14x^5-\cdots$, es decir, $h_n=(-1)^{n-1}C_{n-1}$. Se ve sin cuentas: si $H_-$ es la inversa de $x-x^2$, entonces $-H_-(-x)$ cumple $(-H_-(-x))+(-H_-(-x))^2=-\big(H_-(-x)-H_-(-x)^2\big)=-(-x)=x$.

**Ejercicio 1.5** ★★☆. Para $\alpha\in K$ demuestra que $(1+x)^\alpha=\exp\big(\alpha\log(1+x)\big)$ es $\sum_n\binom\alpha nx^n$, con $\binom\alpha n=\alpha(\alpha-1)\cdots(\alpha-n+1)/n!$.

**Pista.** Las dos series $Y$ cumplen $(1+x)Y'=\alpha Y$ y $Y(0)=1$. Compara coeficientes en esa ecuación.

**Solución.** Para $Y=\exp(\alpha\log(1+x))$, [Teorema 1.16](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-exp-log-teo) da $Y'=\frac{\alpha}{1+x}Y$. Con $Y=\sum y_nx^n$, el coeficiente de $x^n$ en $(1+x)Y'=\alpha Y$ es $(n+1)y_{n+1}+ny_n=\alpha y_n$, o sea $y_{n+1}=\frac{\alpha-n}{n+1}y_n$, con $y_0=1$. Es la misma recurrencia que cumplen los $\binom\alpha n$, así que coinciden.

**Ejercicio 1.6** ★★☆. Un árbol ternario es una raíz con tres lugares para hijos (izquierdo, central, derecho), cada uno vacío u ocupado por otro árbol ternario. Con Lagrange, cuenta los árboles ternarios de $n$ nodos.

**Pista.** La serie cumple $T=x(1+T)^3$.

**Solución.** Por [Teorema 1.19](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-lagrange) con $\varphi=(1+t)^3$: $[x^n]T=\frac1n[t^{n-1}](1+t)^{3n}=\frac1n\binom{3n}{n-1}$. Para $n=1,2,3,4$ da $1,3,12,55$.

**Ejercicio 1.7** ★★★. Acepta que los bosques con raíces formados por exactamente $k$ árboles tienen serie exponencial $T^k/k!$ (se justifica en el [capítulo 2](https://aaramirez.github.io/mate-combinatoria-algebraica/02-metodo-simbolico.html)). Demuestra que hay $\binom{n-1}{k-1}n^{n-k}$ bosques con raíces sobre $\{1,\dots,n\}$ con $k$ árboles, y compruébalo para $n=3$.

**Pista.** Aplica [(1.4)](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#eq:c01-lagrange) con $\varphi=e^t$ y la potencia $k$.

**Solución.** $n[x^n]T^k=k[t^{n-k}]e^{nt}=k\,n^{n-k}/(n-k)!$. El número buscado es $\frac{n!}{k!}[x^n]T^k=\frac{n!}{k!}\cdot\frac{k\,n^{n-k}}{n\,(n-k)!}=\frac{(n-1)!}{(k-1)!\,(n-k)!}n^{n-k}=\binom{n-1}{k-1}n^{n-k}$. Para $n=3$: $k=1$ da $9$ (los árboles con raíz), $k=2$ da $6$ (una arista, $3$ maneras, por la raíz de su árbol, $2$) y $k=3$ da $1$. Con $k=1$ se recupera $n^{n-1}$.

**Ejercicio 1.8** ★★★. Demuestra que $x$ no tiene raíz cuadrada en $K[[x]]$ y que toda serie con $F(0)=1$ tiene exactamente dos raíces cuadradas.

**Pista.** Usa el orden: $\operatorname{ord}(G^2)=2\operatorname{ord}G$. Para la unicidad, factoriza $G^2-H^2$.

**Solución.** Si $G^2=x$, entonces $2\operatorname{ord}G=1$, imposible. Si $F(0)=1$, $G=F^{1/2}=\exp(\frac12\log F)$ cumple $G^2=F$, y $-G$ también. Si $H^2=F$, entonces $(G-H)(G+H)=0$ y, como $K[[x]]$ es un dominio ([Proposición 1.3](https://aaramirez.github.io/mate-combinatoria-algebraica/01-series-formales.html#c01-dominio)), $H=G$ o $H=-G$. Son dos raíces distintas porque $G(0)=1$ y $-G(0)=-1$.

## Con la IA

### Prompt para la IA: Revisa mi demostración de Lagrange

```
Voy a escribir con mis palabras la demostración de la fórmula de inversión de Lagrange $n[x^n]T^k=k[t^{n-k}]\varphi(t)^n$ para $T=x\varphi(T)$, usando series de Laurent y residuos. Revísala paso por paso: dime si cada suma infinita que uso converge en la topología $x$-ádica, dónde uso que $\varphi(0)\ne0$ y dónde uso que el cuerpo tiene característica $0$. No me reescribas la demostración: señala los huecos.
```

### Prompt para la IA: Otra ecuación de árboles

```
Propónme una familia de árboles que no sea binaria, ternaria ni de Catalan (por ejemplo, con restricciones en el número de hijos) y no me digas su serie. Guíame con preguntas a escribir su ecuación $T=x\varphi(T)$, a aplicar Lagrange y a calcular los primeros cinco términos. Después dame un programa corto en Python con SymPy para comprobarlos por iteración de punto fijo.
```

## La idea clave

Una serie formal es una sucesión con un álgebra: no hace falta que converja para operar con ella.

## Pruébate

### Pruébate

- **¿Cuándo es invertible una serie de $K[[x]]$?**
  Respuesta: Cuando su término constante no es nulo; la inversa se calcula con un sistema triangular.
- **¿Qué significa que una sucesión de series converja formalmente?**
  Respuesta: Que cada coeficiente se estabiliza; equivale a que el orden de la diferencia con el límite crezca sin cota.
- **¿Cuándo converge $\sum_kF_k$?**
  Respuesta: Si y solo si $\operatorname{ord}F_k\to\infty$.
- **¿Por qué no se define $e^{1+x}$ como serie formal?**
  Respuesta: Porque la composición pide $G(0)=0$; con $G=1+x$ el término constante sería la suma infinita $\sum1/k!$.
- **¿Qué series tienen inversa para la composición?**
  Respuesta: Las de la forma $g_1x+g_2x^2+\cdots$ con $g_1\ne0$.
- **¿Qué dice la fórmula de Lagrange para $T=x\varphi(T)$?**
  Respuesta: $[x^n]T=\frac1n[t^{n-1}]\varphi(t)^n$, y en general $n[x^n]T^k=k[t^{n-k}]\varphi^n$.
- **¿Qué ecuación cumple la serie exponencial de los árboles con raíz?**
  Respuesta: $T=x\,e^T$, y Lagrange da $t_n=n^{n-1}$; los árboles sin raíz son $n^{n-2}$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la función $W$ de Lambert, qué ramas tiene y cuál es su radio de convergencia como serie de potencias?
   Pista: busca «Lambert W function branches series radius».
2. ¿Cómo funciona la iteración de Newton para invertir una serie y por qué duplica el número de coeficientes correctos en cada paso?
   Pista: busca «Newton iteration power series inversion».
3. ¿Qué son los números $p$-ádicos y en qué se parece su distancia a la distancia $x$-ádica de este capítulo?
   Pista: busca «p-adic absolute value ultrametric».
4. ¿Qué pasa con la exponencial formal en característica $p$ y qué son las potencias divididas?
   Pista: busca «divided power structure formal exponential characteristic p».
5. ¿Para qué problema de mecánica celeste ideó Lagrange su fórmula de inversión?
   Pista: busca «Kepler equation Lagrange inversion».

## Para saber más

### Para saber más

- [Formal power series](https://en.wikipedia.org/wiki/Formal_power_series) · el anillo, su topología, la composición y la derivada formal, en inglés
- [Lagrange inversion theorem](https://en.wikipedia.org/wiki/Lagrange_inversion_theorem) · enunciados, demostraciones y aplicaciones, en inglés
- [Cayley's formula](https://en.wikipedia.org/wiki/Cayley%27s_formula) · la fórmula de Cayley y sus demostraciones, en inglés
- [Power series rings en SageMath](https://doc.sagemath.org/html/en/reference/power_series/index.html) · los anillos de series de SageMath: inversos, composición, inversa para la composición, en inglés
- [Analytic Combinatorics](https://algo.inria.fr/flajolet/Publications/book.pdf) · el libro de Flajolet y Sedgewick, con un apéndice sobre series formales, en inglés
- [A000169 en la OEIS](https://oeis.org/A000169) · la sucesión n^{n-1} con referencias y fórmulas, en inglés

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

---

# Tablas de Young y funciones de Schur

*El diagrama de Young se llena de números: en cada fila no bajan y en cada columna suben. Sumar un monomio por cada forma de llenarlo da la función de Schur, la base más importante del anillo de funciones simétricas. Que sea simétrica no es obvio y lo prueba una involución que intercambia números. Un determinante de funciones completas la calcula, y la razón es un lema sobre caminos en una cuadrícula: el determinante cuenta familias de caminos que no se cruzan, porque las que se cruzan se cancelan de a pares. Al final, las reglas de Pieri y de Littlewood-Richardson multiplican funciones de Schur agregando cajas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Tablas de Young estándar y semiestándar

En el [capítulo 7](https://aaramirez.github.io/mate-combinatoria-algebraica/07-funciones-simetricas.html) el anillo $\Lambda$ tuvo cuatro bases, cada una con un defecto: las monomiales no se multiplican bien, las elementales y las completas no son ortogonales y las potencias necesitan fracciones. Falta una base que tenga todo a la vez: coeficientes enteros, ortonormal para el producto de Hall, estable por $\omega$ y con productos de coeficientes positivos. Esa base sale de llenar el diagrama de Young con números.

> **Imagínalo así.** Una tabla semiestándar es como acomodar personas por estatura en unas gradas: en cada fila nadie es más bajo que el de su izquierda, y en cada columna el de atrás es estrictamente más alto, para que todos vean.

Se usa la notación inglesa del [capítulo 4](https://aaramirez.github.io/mate-combinatoria-algebraica/04-particiones.html): las filas del diagrama de $\lambda$ van de arriba abajo, con $\lambda_i$ cajas la fila $i$, justificadas a la izquierda. La caja de la fila $i$ y la columna $j$ es $(i,j)$.

**Definición 8.1** (tablas de Young). Una **tabla semiestándar** (*semistandard Young tableau*) de forma $\lambda$ es un llenado $T$ de las cajas de $\lambda$ con enteros positivos que **no bajan** a lo largo de cada fila y **suben estrictamente** a lo largo de cada columna. Su **contenido** (*content* o *weight*) es $\alpha=(\alpha_1,\alpha_2,\dots)$, donde $\alpha_i$ es el número de entradas iguales a $i$, y su monomio es $x^T=x_1^{\alpha_1}x_2^{\alpha_2}\cdots$. Una **tabla estándar** (*standard Young tableau*) de forma $\lambda\vdash n$ usa cada número $1,\dots,n$ una sola vez; $f^\lambda$ es el número de tablas estándar de forma $\lambda$. El **número de Kostka** $K_{\lambda\alpha}$ es el número de tablas semiestándar de forma $\lambda$ y contenido $\alpha$.

Con $\lambda=(3,2)$, la tabla de filas $1\,1\,2$ y $2\,3$ es semiestándar con contenido $(2,2,1)$ y monomio $x_1^2x_2^2x_3$. La de filas $1\,2\,4$ y $3\,5$ es estándar. En cambio, el llenado de filas $1\,2\,2$ y $2\,2$ no es semiestándar: en la segunda columna hay un $2$ sobre otro $2$, y las columnas deben subir estrictamente.

Las tablas estándar son un caso particular: con contenido $(1,1,\dots,1)$, filas y columnas suben estrictamente. Hay $f^{(3,2)}=5$: sus primeras filas son $123$, $124$, $125$, $134$ y $135$. En el [capítulo 9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html) se cuentan con la fórmula del gancho.

*Diagrama: **Qué es y qué no es una tabla.** Tres llenados de la forma $(3,2)$. El primero es semiestándar: las filas no bajan y las columnas suben. El segundo es estándar: usa $1,\dots,5$ una vez. El tercero falla en la segunda columna, donde un $2$ queda sobre otro $2$: las cajas rojas marcan la columna que no sube.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-1))

> **Laboratorio interactivo: Llena una tabla: elige la forma y el contenido y el laboratorio comprueba filas que no bajan y columnas que suben**
>
> Elige la forma y la entrada máxima $n$, y toca las cajas para cambiar sus números. Las cajas que rompen una regla se marcan en rojo. La lectura da el contenido y el monomio de tu tabla, dice si es estándar y compara el total de tablas de esa forma con la fórmula del contenido y los ganchos.
>
> Toca una caja para subir su número (después de n vuelve a 1).
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-lab-1

## La función de Schur como suma sobre tablas

**Definición 8.2** (función de Schur). La **función de Schur** (*Schur function*) de la partición $\lambda$ es

$$
s_\lambda=\sum_Tx^T,
$$

donde la suma recorre todas las tablas semiestándar $T$ de forma $\lambda$. Con $n$ variables, $s_\lambda(x_1,\dots,x_n)$ suma solo las tablas con entradas $\le n$, y es $0$ si $\ell(\lambda)>n$, porque una columna de $\ell(\lambda)$ cajas necesita $\ell(\lambda)$ números distintos.

Los casos extremos ya son conocidos. Una sola fila, $\lambda=(k)$, es una sucesión que no baja, es decir, un multiconjunto: $s_{(k)}=h_k$. Una sola columna es una sucesión que sube estrictamente, un subconjunto: $s_{(1^k)}=e_k$. Las Schur interpolan entre las completas y las elementales.

**Ejemplo 8.3** (s₂₁ en tres variables). Las tablas de forma $(2,1)$ con entradas $\le3$ son ocho. Las de contenido con un número repetido, como $1\,1$ sobre $2$ o $1\,2$ sobre $2$, dan los seis monomios de $m_{21}$, una tabla cada uno. Las de contenido $(1,1,1)$ son dos, $1\,2$ sobre $3$ y $1\,3$ sobre $2$. Por tanto

$$
s_{21}(x_1,x_2,x_3)=m_{21}+2m_{111}=e_1e_2-e_3.
$$

*Diagrama: **Las ocho tablas de $s_{21}(x_1,x_2,x_3)$.** Agrupadas por monomio: seis monomios del tipo $x_i^2x_j$ con una tabla cada uno, y el monomio $x_1x_2x_3$ con dos tablas. Debajo, la suma: $m_{21}+2m_{111}$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-2))

Si $\lambda\vdash n$, el coeficiente de $x_1x_2\cdots x_n$ en $s_\lambda$ cuenta las tablas con contenido $(1,\dots,1)$: es $f^\lambda$. Así las tablas estándar quedan dentro de la función de Schur como un coeficiente.

## Las Schur son simétricas: la involución de Bender-Knuth

La definición privilegia el orden $1<2<3<\cdots$: los números chicos van arriba a la izquierda. Por eso sorprende que $s_\lambda$ sea simétrica, es decir, que el número de tablas de contenido $(2,1,0)$ sea igual al de contenido $(0,1,2)$. Basta poder intercambiar el número de $i$ y de $i+1$, porque las transposiciones adyacentes generan $S_n$.

**Teorema 8.4** (Bender-Knuth). Para todo $i\ge1$ hay una involución $\beta_i$ del conjunto de tablas semiestándar de forma $\lambda$ que conserva la cantidad de cada número distinto de $i$ e $i+1$ e intercambia la cantidad de $i$ con la de $i+1$. En consecuencia, $K_{\lambda\alpha}=K_{\lambda\sigma\alpha}$ para toda permutación $\sigma$ del contenido, y $s_\lambda\in\Lambda$.

La idea: en cada columna, un $i$ con un $i+1$ debajo forman una pareja fija que no se toca. Lo que queda libre en cada fila es un bloque de $i$ seguido de un bloque de $i+1$, y se invierten sus tamaños.

**Demostración · [Teorema 8.4](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-bk).** Solo intervienen las cajas con $i$ o $i+1$. Una columna tiene a lo sumo un $i$ y un $i+1$, y si tiene los dos están uno sobre otro: a esa pareja se la llama **fija**. Las demás cajas con $i$ o $i+1$ son **libres**.

*En cada fila, las libres forman un bloque contiguo.* Los $i$ de una fila ocupan columnas consecutivas $a,\dots,b$, y los $i+1$ las siguientes $b+1,\dots,d$. Debajo de los $i$ hay números $>i$ que no bajan, así que los que valen $i+1$ forman un tramo inicial: los $i$ fijos están a la izquierda. Encima de los $i+1$ hay números $<i+1$ que no bajan, así que los que valen $i$ forman un tramo final: los $i+1$ fijos están a la derecha. Lo libre es un bloque del medio: $r$ cajas con $i$ seguidas de $s$ cajas con $i+1$.

*La regla.* $\beta_i$ cambia ese bloque por $s$ cajas con $i$ seguidas de $r$ con $i+1$, en cada fila. Las filas siguen sin bajar. En las columnas: si una caja libre pasa de $i$ a $i+1$, debajo no había un $i+1$ (si no, sería fija), así que había algo $\ge i+2$ o nada; arriba había algo $<i$. Si pasa de $i+1$ a $i$, arriba no había un $i$, así que había algo $<i$, y debajo algo $>i+1$. Las columnas siguen subiendo.

*Es una involución.* Las parejas fijas no cambian y las cajas libres siguen libres, porque una libre está sola en su columna entre los valores $i$, $i+1$. Aplicar $\beta_i$ dos veces devuelve $r$ y $s$ a su lugar.

*El contenido.* Cada pareja fija aporta un $i$ y un $i+1$; cada fila libre cambia $r$ $i$ y $s$ $(i+1)$ por $s$ y $r$. Así el número total de $i$ y el de $i+1$ se intercambian. Como $\beta_i$ es una biyección, $K_{\lambda\alpha}=K_{\lambda s_i\alpha}$, con $s_i$ la transposición de $i$ e $i+1$, y como las transposiciones adyacentes generan $S_n$ ([Álgebra abstracta](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html)), $K_{\lambda\alpha}$ solo depende de $\alpha$ ordenada.

∎

*Diagrama: **La involución de Bender-Knuth con $i=1$, paso a paso.** Una tabla de forma $(6,4,1)$. Primero se marcan las parejas fijas, un $1$ sobre un $2$. En la primera fila quedan libres tres $1$ y un $2$; se invierten los tamaños del bloque y quedan un $1$ y tres $2$. El contenido pasa de $(5,3,3)$ a $(3,5,3)$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-3))

> **Laboratorio interactivo: Bender-Knuth: aplica la involución a una tabla y mira cómo intercambia el número de 1 y de 2**
>
> Elige la forma, pide una tabla al azar y elige $i$. Las parejas fijas se ven en gris y los bloques libres en color. Al aplicar $\beta_i$ cambia cada bloque libre; la lectura compara el contenido antes y después y comprueba que aplicar dos veces devuelve la tabla.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-lab-2

Ahora que $s_\lambda$ es simétrica, su coeficiente en $m_\mu$ es $K_{\lambda\mu}$, y la matriz de Kostka tiene la misma forma triangular que la de las elementales en el capítulo 7, con el orden de dominancia.

**Proposición 8.5** (la matriz de Kostka es unitriangular)

$$
s_\lambda=m_\lambda+\sum_{\mu\triangleleft\lambda}K_{\lambda\mu}m_\mu.
$$

Es decir, $K_{\lambda\lambda}=1$ y $K_{\lambda\mu}\ne0$ solo si $\mu\trianglelefteq\lambda$. En consecuencia, las $s_\lambda$ con $\lambda\vdash n$ forman una base de $\Lambda^n$ sobre cualquier anillo.

**Demostración · [Proposición 8.5](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-kostka).** Sea $T$ de forma $\lambda$ y contenido $\mu$, con $\mu$ una partición. Las entradas $\le k$ forman un diagrama de Young dentro de $\lambda$ (filas que no bajan y columnas que suben), y como cada columna sube estrictamente, ese diagrama tiene a lo sumo $k$ filas. Por tanto $\mu_1+\cdots+\mu_k\le\lambda_1+\cdots+\lambda_k$, que es $\mu\trianglelefteq\lambda$. Si $\mu=\lambda$, las cotas son igualdades para todo $k$: los $1$ llenan la fila 1, los $2$ la fila 2, y así; hay una sola tabla. Una matriz unitriangular con entradas enteras tiene inversa entera.

∎

*Diagrama: **La matriz de Kostka en grado 4.** Filas $s_\lambda$ y columnas $m_\mu$, con las particiones de 4 ordenadas de $(4)$ a $(1^4)$. La diagonal es de unos y los ceros llenan el triángulo de abajo a la izquierda. A la derecha, las dos tablas de forma $(3,1)$ y contenido $(2,1,1)$ que dan $K_{31,211}=2$. La última columna es $f^\lambda$: $1,3,2,3,1$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-4))

Hay dos propiedades más que convierten a las Schur en la base central, y conviene conocerlas ya. Con el producto de Hall del capítulo 7 son **ortonormales**, $\langle s_\lambda,s_\mu\rangle=\delta_{\lambda\mu}$, y la involución las transpone, $\omega(s_\lambda)=s_{\lambda'}$. La segunda se prueba en la sección de Jacobi-Trudi; la primera equivale a la identidad de Cauchy $\sum_\lambda s_\lambda(x)s_\lambda(y)=\prod_{i,j}(1-x_iy_j)^{-1}$, que el [capítulo 9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html) demuestra con la correspondencia RSK.

## El cociente de alternantes de Jacobi

Antes de las tablas, las funciones de Schur se definieron como cocientes de determinantes. Un polinomio es **alternante** (*alternating*) si cambia de signo al intercambiar dos variables. El ejemplo básico es un determinante.

**Definición 8.6** (alternantes). Para un vector $\alpha=(\alpha_1,\dots,\alpha_n)$ de enteros $\ge0$, $a_\alpha(x_1,\dots,x_n)=\det\bigl(x_i^{\alpha_j}\bigr)_{1\le i,j\le n}$. Con $\delta=(n-1,n-2,\dots,1,0)$, $a_\delta=\prod_{i<j}(x_i-x_j)$ es el **determinante de Vandermonde** (*Vandermonde determinant*).

Intercambiar $x_i$ y $x_j$ intercambia dos filas del determinante, así que $a_\alpha$ cambia de signo; si $\alpha$ tiene dos coordenadas iguales, $a_\alpha=0$.

**Teorema 8.7** (Jacobi). Si $\ell(\lambda)\le n$,

$$
s_\lambda(x_1,\dots,x_n)=\frac{a_{\lambda+\delta}}{a_\delta}.
$$

Que el cociente sea un polinomio simétrico se ve directamente: $a_{\lambda+\delta}$ se anula al poner $x_i=x_j$, así que es divisible por cada $x_i-x_j$, que son primos entre sí en $K[x_1,\dots,x_n]$, y por tanto por $a_\delta$; el cociente de dos alternantes es simétrico. La igualdad con las tablas es más profunda: se obtiene de Jacobi-Trudi, que se prueba abajo, junto con una identidad de determinantes, o con una involución que cancela signos, como la del lema de la sección siguiente.

**Ejemplo 8.8** (dos variables). Con $n=2$, $\delta=(1,0)$. Para $\lambda=(k)$: $a_{(k+1,0)}/a_{(1,0)}=(x^{k+1}-y^{k+1})/(x-y)=x^k+x^{k-1}y+\cdots+y^k=h_k(x,y)$. Para $\lambda=(2,1)$: $a_{(3,1)}=x^3y-xy^3=xy(x-y)(x+y)$, y el cociente es $xy(x+y)=x^2y+xy^2$, que son las tablas $1\,1$ sobre $2$ y $1\,2$ sobre $2$.

*Diagrama: **El cociente de alternantes con $\lambda=(2,1)$ y dos variables.** Arriba, $\lambda+\delta=(3,1)$ y el determinante $a_{(3,1)}=x^3y-xy^3$; abajo, el de Vandermonde $a_{(1,0)}=x-y$. Su cociente es $x^2y+xy^2$, y a la derecha están las dos tablas de forma $(2,1)$ con entradas $\le2$ que dan esos dos monomios.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-5))

Esta es la forma en que Jacobi escribió estos cocientes en 1841, y la forma en que Issai Schur los usó en 1901 para describir los caracteres de las representaciones irreducibles del grupo $GL_n(\mathbb C)$: $s_\lambda(x_1,\dots,x_n)$ es la traza de una matriz diagonal con autovalores $x_i$ en la representación de tipo $\lambda$. Hermann Weyl generalizó la fórmula a todos los grupos de Lie compactos.

## El lema de Lindström-Gessel-Viennot

El lema de esta sección es una herramienta general: interpreta un determinante como un conteo de caminos que no se tocan. Bernt Lindström lo publicó en 1973 en el contexto de los matroides, e Ira Gessel y Gérard Viennot lo aplicaron en 1985 a tablas y particiones planas.

**Definición 8.9** (caminos con peso). Sea $G$ un grafo dirigido finito y **acíclico** (*acyclic*: sin ciclos dirigidos), con un peso $w(a)$ en cada arista $a$, tomado en un anillo conmutativo. El peso de un camino es el producto de los pesos de sus aristas, y $e(A,B)$ es la suma de los pesos de los caminos de $A$ a $B$ (con $e(A,A)=1$). Una familia de caminos es **sin cruces** (*non-intersecting*) si sus caminos no comparten ningún vértice.

**Lema 8.10** (Lindström-Gessel-Viennot). Sean $A_1,\dots,A_k$ y $B_1,\dots,B_k$ vértices de $G$. Entonces

$$
\det\bigl(e(A_i,B_j)\bigr)_{1\le i,j\le k}=\sum_{(\sigma,P)}\operatorname{sgn}(\sigma)\prod_{i=1}^kw(P_i),
$$

donde la suma recorre las permutaciones $\sigma\in S_k$ y las familias sin cruces $P=(P_1,\dots,P_k)$ con $P_i$ de $A_i$ a $B_{\sigma(i)}$. En particular, si la única $\sigma$ que admite familias sin cruces es la identidad, el determinante es la suma de los pesos de las familias sin cruces con $P_i$ de $A_i$ a $B_i$.

La idea: al expandir el determinante aparecen todas las familias, se crucen o no, cada una con el signo de su permutación. Las que se cruzan se emparejan intercambiando las colas en el primer cruce, que cambia el signo sin cambiar el peso, y se cancelan.

**Demostración · [Lema 8.10](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-lgv).** Por la fórmula de Leibniz, $\det=\sum_\sigma\operatorname{sgn}(\sigma)\prod_ie(A_i,B_{\sigma(i)})$, y al expandir cada $e(A_i,B_{\sigma(i)})$ queda la suma de $\operatorname{sgn}(\sigma)\prod_iw(P_i)$ sobre **todas** las familias $(\sigma,P)$, con cruces o sin ellos. Hay que ver que las familias con cruces suman $0$.

Para una familia con cruces, sea $i$ el menor índice tal que $P_i$ comparte un vértice con otro camino; sea $v$ el primer vértice de $P_i$ que está en otro camino, y sea $j$ el menor índice distinto de $i$ con $v\in P_j$. Se define la familia nueva cambiando las colas: $P_i'$ es $P_i$ hasta $v$ seguido de $P_j$ desde $v$, y $P_j'$ es $P_j$ hasta $v$ seguido de $P_i$ desde $v$. Los demás caminos no cambian.

*Mismo peso.* Las dos familias usan las mismas aristas, repartidas de otra manera.

*Signo opuesto.* Ahora $P_i'$ termina en $B_{\sigma(j)}$ y $P_j'$ en $B_{\sigma(i)}$: la permutación nueva es $\sigma\circ(i\ j)$, de signo opuesto.

*Es una involución.* El conjunto de vértices cubiertos por los caminos distintos de los de índice $i$ y $j$ no cambió, y los caminos de índice menor que $i$ siguen sin tocar a nadie. El tramo de $P_i'$ antes de $v$ es el de $P_i$, cuyos vértices no estaban en otros caminos; tampoco están en la cola nueva, porque en un grafo acíclico un camino no repite vértices. Así, en la familia nueva se eligen los mismos $i$, $v$ y $j$, y cambiar las colas otra vez devuelve la familia original.

Las familias con cruces quedan emparejadas con pesos iguales y signos opuestos, y su suma es $0$.

∎

**Ejemplo 8.11** (dos caminos en la cuadrícula). En la cuadrícula con pasos al este y al norte, sean $A_1=(0,0)$, $A_2=(2,0)$, $B_1=(2,3)$ y $B_2=(4,3)$. El número de caminos de $(a,b)$ a $(c,d)$ es $\binom{(c-a)+(d-b)}{c-a}$, así que la matriz es $\begin{pmatrix}10&35\\1&10\end{pmatrix}$ y su determinante, $100-35=65$. Un par de caminos que no se tocan va siempre de $A_1$ a $B_1$ y de $A_2$ a $B_2$, porque en el plano dos caminos que se cruzan comparten un vértice. Hay $10\cdot10=100$ pares de esa forma, $35$ de ellos se tocan, y esos $35$ se emparejan con los $35\cdot1$ pares que van de $A_1$ a $B_2$ y de $A_2$ a $B_1$. Quedan $65$ pares sin cruces.

*Diagrama: **Contar con un determinante.** La cuadrícula de $(0,0)$ a $(4,3)$ con $A_1$, $A_2$ abajo y $B_1$, $B_2$ arriba, y un par de caminos sin cruces. A la derecha, la matriz de conteos $e(A_i,B_j)$ y su determinante, $10\cdot10-35\cdot1=65$, que es el número de pares sin cruces.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-6))

*Diagrama: **El intercambio de colas en el primer cruce.** A la izquierda, un par que va de $A_1$ a $B_1$ y de $A_2$ a $B_2$ y se toca en el vértice $v=(2,1)$. A la derecha, el mismo par con las colas cambiadas desde $v$: ahora va de $A_1$ a $B_2$ y de $A_2$ a $B_1$. Las aristas son las mismas, el signo de la permutación cambia y los dos términos se cancelan en el determinante.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-7))

> **Laboratorio interactivo: Caminos sin cruces: elige puntos de partida y llegada en la red y mira el determinante contar exactamente las familias que no se tocan**
>
> Elige el tamaño de la cuadrícula, el número de caminos y dónde empieza y termina cada uno. El laboratorio calcula la matriz de conteos y su determinante, cuenta por fuerza bruta las familias sin cruces y dibuja una; con «Otra familia» las recorres.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-lab-3

> **Laboratorio interactivo: La cancelación de LGV: toma una familia de caminos que se cruzan y mira cómo el intercambio en el primer cruce la empareja con otra de signo opuesto**
>
> Pide un par de caminos que se toquen. Se marca el primer vértice compartido del camino 1; al tocar «Intercambiar las colas» los dos caminos cambian de destino y la permutación cambia de signo. La lectura comprueba con los conteos que los pares con cruce de los dos tipos son la misma cantidad.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-lab-4

## La identidad de Jacobi-Trudi como corolario

Ahora el lema se aplica a una red donde los caminos son filas de tablas.

**Corolario 8.12** (Jacobi-Trudi). Para $\lambda$ con $\ell$ partes, con $h_0=1$ y $h_k=0$ si $k<0$,

$$
s_\lambda=\det\bigl(h_{\lambda_i-i+j}\bigr)_{1\le i,j\le\ell}.\tag{8.1}
$$

La idea: un camino en la cuadrícula que sube de la altura $1$ a la $n$ y da $m$ pasos al este anota $m$ alturas que no bajan, como una fila de una tabla; varios caminos que no se tocan son filas cuyas columnas suben.

**Demostración · [Corolario 8.12](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-jt).** Basta probarlo con $n$ variables, para todo $n$. Sea $G$ la cuadrícula $\mathbb Z\times\{1,\dots,n\}$ con pasos al norte de peso $1$ y pasos al este de peso $x_y$, donde $y$ es la altura del paso. Un camino de $(a,1)$ a $(b,n)$ da $b-a$ pasos al este a alturas $1\le y_1\le\cdots\le y_{b-a}\le n$, y cada sucesión así sale de un solo camino; por tanto $e\bigl((a,1),(b,n)\bigr)=h_{b-a}(x_1,\dots,x_n)$.

Sean $A_i=(-i,1)$ y $B_j=(\lambda_j-j,n)$ para $1\le i,j\le\ell$. Entonces $e(A_i,B_j)=h_{\lambda_j-j+i}$, y la matriz es la traspuesta de la de [(8.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#eq:c08-jt), con el mismo determinante. Los $A_i$ están en la recta de abajo, de derecha a izquierda, y los $B_j$ en la de arriba en el mismo orden; si $\sigma\ne\mathrm{id}$, hay $i<j$ con $\sigma(i)>\sigma(j)$ y los caminos de $A_i$ y $A_j$ se cruzan en el plano, así que comparten un vértice. Por [Lema 8.10](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-lgv), el determinante es la suma de los pesos de las familias sin cruces con $P_i$ de $A_i$ a $B_i$.

A una familia así se le asocia el llenado $T$ de $\lambda$ cuya fila $i$ son las alturas de los $\lambda_i$ pasos al este de $P_i$, de izquierda a derecha. Las filas no bajan. El $k$-ésimo paso al este de $P_i$ termina en la columna $x=k-i$, desde donde $P_i$ sube hasta la altura de su paso siguiente; el $k$-ésimo paso al este de $P_{i+1}$ llega a la columna $x=k-i-1$, la misma en la que $P_i$ subía desde $T(i,k-1)$ hasta $T(i,k)$. Comparando columna por columna, de izquierda a derecha, $P_i$ y $P_{i+1}$ no se tocan si y solo si $T(i+1,k)>T(i,k)$ para todo $k\le\lambda_{i+1}$: el camino de abajo entra en cada columna por encima de donde la deja el de arriba. Los caminos no consecutivos quedan separados por los intermedios. Así las familias sin cruces corresponden a las tablas semiestándar de forma $\lambda$ con entradas $\le n$, y el peso de la familia es $x^T$. El determinante es $s_\lambda(x_1,\dots,x_n)$.

∎

*Diagrama: **Una tabla son caminos que no se cruzan.** La tabla de forma $(3,2)$ con filas $1\,1\,3$ y $2\,3$, con $n=3$. La fila 1 es el camino de $A_1=(-1,1)$ a $B_1=(2,3)$, con pasos al este a alturas $1,1,3$; la fila 2 es el camino de $A_2=(-2,1)$ a $B_2=(0,3)$, con pasos al este a alturas $2,3$. Los caminos no se tocan porque cada columna de la tabla sube.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-8))

Con $\lambda=(2,1)$ la identidad da $s_{21}=\det\begin{pmatrix}h_2&h_3\\h_0&h_1\end{pmatrix}=h_2h_1-h_3$; en tres variables, $h_{21}-h_3=(m_3+2m_{21}+3m_{111})-(m_3+m_{21}+m_{111})=m_{21}+2m_{111}$, como en el ejemplo de $s_{21}$. Con $\lambda=(2,2)$, $s_{22}=h_2^2-h_1h_3$.

La misma red con otra regla de pesos (pasos al este que no pueden repetir altura) da la versión dual, que se enuncia sin demostración: $s_{\lambda'}=\det\bigl(e_{\lambda_i-i+j}\bigr)$. Aplicando $\omega$ a [(8.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#eq:c08-jt), que cambia cada $h$ por la $e$ del mismo índice, se obtiene el determinante de la versión dual.

**Corolario 8.13** (ω transpone). $\omega(s_\lambda)=s_{\lambda'}$ para toda partición $\lambda$.

**Demostración · [Corolario 8.13](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-omega).** $\omega(s_\lambda)=\det\bigl(\omega(h_{\lambda_i-i+j})\bigr)=\det\bigl(e_{\lambda_i-i+j}\bigr)=s_{\lambda'}$, por [(8.1)](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#eq:c08-jt), porque $\omega$ es un homomorfismo de anillos con $\omega(h_k)=e_k$, y por la versión dual.

∎

Con una fila y una columna se recupera lo conocido: $\omega(h_k)=\omega(s_{(k)})=s_{(1^k)}=e_k$.

## La regla de Pieri y la de Littlewood-Richardson

Como las Schur son una base, el producto de dos de ellas es una combinación de Schur. Lo notable es que los coeficientes son enteros $\ge0$ que cuentan algo. El caso más sencillo es multiplicar por una completa.

**Definición 8.14** (formas sesgadas y franjas). Si el diagrama de $\mu$ está contenido en el de $\lambda$, la **forma sesgada** (*skew shape*) $\lambda/\mu$ son las cajas de $\lambda$ que no están en $\mu$. Es una **franja horizontal** (*horizontal strip*) si no tiene dos cajas en una misma columna, y una **franja vertical** si no tiene dos en una misma fila.

**Teorema 8.15** (regla de Pieri)

$$
s_\mu\,h_k=\sum_\lambda s_\lambda,\qquad s_\mu\,e_k=\sum_\nu s_\nu,
$$

donde $\lambda$ recorre las particiones tales que $\lambda/\mu$ es una franja horizontal de $k$ cajas, y $\nu$ aquellas tales que $\nu/\mu$ es una franja vertical de $k$ cajas.

La segunda igualdad sale de la primera aplicando $\omega$ y el corolario anterior, porque transponer cambia franjas horizontales por verticales. La primera se prueba con la inserción de Schensted del [capítulo 9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html), o con el lema de las secciones anteriores; aquí se usa.

**Ejemplo 8.16** (s₂₁ por h₂). A $(2,1)$ se le pueden agregar dos cajas sin poner dos en una misma columna de cuatro maneras: las dos en la fila 1, que da $(4,1)$; una en la fila 1 y otra en la 2, que da $(3,2)$; una en la fila 1 y otra en una fila nueva, $(3,1,1)$; o una en la fila 2 y otra en una fila nueva, $(2,2,1)$. Agregar las dos en la columna 1, para formar $(2,1,1,1)$, no vale. Por tanto

$$
s_{21}h_2=s_{41}+s_{32}+s_{311}+s_{221}.
$$

*Diagrama: **La regla de Pieri con $s_{21}h_2$.** El diagrama de $(2,1)$ en gris y, a su lado, las cuatro formas que salen de agregar una franja horizontal de dos cajas, con las cajas nuevas en color. Abajo, la forma $(2,1,1,1)$ tachada: sus dos cajas nuevas están en la misma columna.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-9))

> **Laboratorio interactivo: La regla de Pieri: agrega una franja horizontal de cajas a un diagrama y mira todas las formas que salen**
>
> Elige la forma $\mu$, el número $k$ de cajas y si la franja es horizontal (producto por $h_k$) o vertical (producto por $e_k$). El laboratorio dibuja todas las formas que salen, con las cajas nuevas en color, y comprueba la regla evaluando las dos sumas con la fórmula del contenido y los ganchos.
>
> Se usa en la página: https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-lab-5

Aplicar Pieri una y otra vez explica los números de Kostka desde el otro lado.

**Corolario 8.17** (las completas en las Schur). $h_\mu=\sum_\lambda K_{\lambda\mu}\,s_\lambda$ para toda partición $\mu$.

**Demostración · [Corolario 8.17](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-h-en-s).** $h_\mu=1\cdot h_{\mu_1}h_{\mu_2}\cdots$. Por [Teorema 8.15](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#c08-pieri), multiplicar por $h_{\mu_1}$, luego por $h_{\mu_2}$, y así, agrega franjas horizontales de $\mu_1$, $\mu_2$, … cajas. Escribir $1$ en las cajas de la primera franja, $2$ en las de la segunda, etc., da una tabla semiestándar de contenido $\mu$: las filas no bajan porque cada franja se agrega a la derecha, y las columnas suben porque una franja no tiene dos cajas en una columna. Recíprocamente, en una tabla semiestándar las cajas con $i$ forman una franja horizontal sobre las cajas con números menores. Así el coeficiente de $s_\lambda$ cuenta las tablas de forma $\lambda$ y contenido $\mu$.

∎

Juntando con $s_\lambda=\sum_\mu K_{\lambda\mu}m_\mu$ y con $\langle h_\mu,m_\nu\rangle=\delta_{\mu\nu}$, se obtiene $\langle h_\mu,s_\lambda\rangle=K_{\lambda\mu}$ de dos maneras, que es lo que se espera de una base ortonormal.

El producto de dos Schur cualesquiera tiene una regla del mismo tipo, más difícil de enunciar. Una palabra es **de retícula** (*lattice word* o *Yamanouchi word*) si cada uno de sus prefijos tiene al menos tantos $1$ como $2$, al menos tantos $2$ como $3$, y así.

**Teorema 8.18** (regla de Littlewood-Richardson). $s_\mu\,s_\nu=\sum_\lambda c^\lambda_{\mu\nu}\,s_\lambda$, donde el **coeficiente de Littlewood-Richardson** (*Littlewood-Richardson coefficient*) $c^\lambda_{\mu\nu}$ es el número de tablas semiestándar de forma sesgada $\lambda/\mu$ y contenido $\nu$ cuya lectura de derecha a izquierda, fila por fila de arriba abajo, es una palabra de retícula.

La regla la enunciaron Dudley Littlewood y Archibald Richardson en 1934; las primeras demostraciones completas, de Schützenberger y de Thomas, llegaron en los años setenta.

**Ejemplo 8.19** (s₂₁ al cuadrado)

$$
s_{21}\,s_{21}=s_{42}+s_{411}+s_{33}+2s_{321}+s_{3111}+s_{222}+s_{2211}.
$$

El coeficiente $2$ de $s_{321}$: la forma sesgada $(3,2,1)/(2,1)$ tiene tres cajas sueltas, una por fila, y hay que llenarlas con dos $1$ y un $2$. La lectura es la caja de la fila 1, luego la de la fila 2 y luego la de la fila 3; las lecturas $112$ y $121$ son de retícula y $211$ no. Una comprobación: con $\lambda\vdash6$, $f^{21}\cdot f^{21}\cdot\binom63=2\cdot2\cdot20=80$ debe ser $\sum c^\lambda f^\lambda=9+10+5+2\cdot16+10+5+9=80$.

*Diagrama: **Littlewood-Richardson con $s_{21}s_{21}$.** Las siete formas que aparecen, cada una con $(2,1)$ en gris y la parte sesgada llenada con tablas de Littlewood-Richardson. Solo $(3,2,1)$ admite dos llenados, con lecturas $1\,1\,2$ y $1\,2\,1$; por eso su coeficiente es $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-combinatoria-algebraica/08-funciones-de-schur.html#08-diagrama-10))

La comprobación del ejemplo usa la dimensión: el coeficiente de $x_1\cdots x_6$ en $s_\mu s_\nu$ es $\binom63f^\mu f^\nu$, porque se eligen qué tres índices van al primer factor. Los coeficientes $c^\lambda_{\mu\nu}$ aparecen en muchas partes: son las multiplicidades al descomponer el producto tensorial de dos representaciones irreducibles de $GL_n$, los números de intersección de las variedades de Schubert en la grassmanniana y las condiciones de la conjetura de Horn sobre autovalores de sumas de matrices hermitianas, que Allen Knutson y Terence Tao probaron en 1999 con un modelo de «panales».

### Práctica (en la terminal): Contar tablas y comparar con la fórmula del contenido y los ganchos

Vas a generar todas las tablas semiestándar de una forma con entradas $\le n$, contarlas y comparar con la fórmula de Stanley $s_\lambda(1,\dots,1)=\prod_{u}\frac{n+c(u)}{h(u)}$, donde $c(u)=j-i$ es el contenido de la caja $u=(i,j)$ y $h(u)$ su gancho (las cajas a su derecha, debajo y ella misma). Usa la carpeta `combinatoria-algebraica` del capítulo 7; si no la tienes, créala como allí.

```
# Windows
cd $HOME\combinatoria-algebraica
.venv\Scripts\activate

# macOS y Linux
cd ~/combinatoria-algebraica
source .venv/bin/activate
```

1. Guarda este programa como `schur.py`.

```
"""Funciones de Schur: tablas semiestándar contadas una por una y con la fórmula del contenido y los ganchos."""
from fractions import Fraction
from math import prod

from sympy import expand, symbols
from sympy.polys.polyfuncs import symmetrize

def tablas(forma, n):
    """Genera las tablas semiestándar de la forma dada con entradas 1..n (filas que no bajan, columnas que suben)."""
    casillas = [(i, j) for i, fila in enumerate(forma) for j in range(fila)]
    T = {}

    def llenar(k):
        if k == len(casillas):
            yield [[T[(i, j)] for j in range(fila)] for i, fila in enumerate(forma)]
            return
        i, j = casillas[k]
        minimo = max(T[(i, j - 1)] if j else 1, T[(i - 1, j)] + 1 if i else 1)
        for v in range(minimo, n + 1):
            T[(i, j)] = v
            yield from llenar(k + 1)

    yield from llenar(0)

def contenido_y_ganchos(forma, n):
    """La fórmula de Stanley: producto de (n + contenido) / gancho sobre las casillas."""
    conj = [sum(1 for f in forma if f > j) for j in range(forma[0])]
    r = Fraction(1)
    for i, fila in enumerate(forma):
        for j in range(fila):
            gancho = (fila - j) + (conj[j] - i) - 1
            r *= Fraction(n + j - i, gancho)
    return r

for forma in [(2, 1), (3, 2), (3, 2, 1), (4, 2, 1), (2, 2, 2)]:
    fila = []
    for n in (2, 3, 4, 5):
        directo = sum(1 for _ in tablas(forma, n))
        fila.append(f"n={n}: {directo} = {contenido_y_ganchos(forma, n)}")
    print(forma, "  ".join(fila))

x = symbols("x1:4")
s21 = expand(sum(prod(x[v - 1] for fila in T for v in fila) for T in tablas((2, 1), 3)))
print("s_21(x1, x2, x3) =", s21)
print("en las elementales:", symmetrize(s21, formal=True)[:2])
```

2. Córrelo:

```
# Windows
python schur.py

# macOS y Linux
python3 schur.py
```

En esta máquina, la salida fue:

```
(2, 1) n=2: 2 = 2  n=3: 8 = 8  n=4: 20 = 20  n=5: 40 = 40
(3, 2) n=2: 2 = 2  n=3: 15 = 15  n=4: 60 = 60  n=5: 175 = 175
(3, 2, 1) n=2: 0 = 0  n=3: 8 = 8  n=4: 64 = 64  n=5: 280 = 280
(4, 2, 1) n=2: 0 = 0  n=3: 15 = 15  n=4: 140 = 140  n=5: 700 = 700
(2, 2, 2) n=2: 0 = 0  n=3: 1 = 1  n=4: 10 = 10  n=5: 50 = 50
s_21(x1, x2, x3) = x1**2*x2 + x1**2*x3 + x1*x2**2 + 2*x1*x2*x3 + x1*x3**2 + x2**2*x3 + x2*x3**2
en las elementales: (s1*s2 - s3, 0)
```

**Qué observar:** el conteo directo y la fórmula coinciden siempre, también cuando dan $0$: con $n=2$ no caben columnas de tres cajas, y la fórmula lo detecta porque la caja $(3,1)$ tiene contenido $-2$ y $n+c=0$. La última línea muestra que $s_{21}(x_1,x_2,x_3)$ es simétrico (resto $0$, como garantiza Bender-Knuth) y que vale $e_1e_2-e_3$.

> **En la práctica.** **Las funciones de Schur en el software, la física y la computación cuántica.** SageMath trae la base de Schur en `SymmetricFunctions(QQ).schur()`, con productos, $\omega$ y cambios de base; los coeficientes de Littlewood-Richardson se calculan con la biblioteca `lrcalc` de Anders Buch, que tiene interfaz para Python. En física, $s_\lambda(x_1,\dots,x_n)$ es el carácter de una representación de $U(n)$ o $GL_n$, y la regla de Littlewood-Richardson dice cómo se descompone el producto de dos sistemas con esas simetrías; la dualidad de Schur-Weyl la conecta con el grupo simétrico. En información cuántica, la **transformada de Schur** (*Schur transform*), con circuitos eficientes desde el trabajo de Bacon, Chuang y Harrow (2006), separa un estado de $n$ qubits según esa dualidad y se usa en estimación de espectros y compresión. En probabilidad, la **medida de Schur** de Okounkov (2001) asigna a cada $\lambda$ un peso proporcional a $s_\lambda(x)s_\lambda(y)$ y aparece en modelos de crecimiento aleatorio de superficies y en las fluctuaciones de la subsucesión creciente más larga del [capítulo 9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html). Y el lema de Lindström-Gessel-Viennot se usa en física estadística para contar teselados por rombos y particiones planas como familias de caminos.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Lista las tablas semiestándar de forma $(2,2)$ con entradas $\le3$ y escribe $s_{22}(x_1,x_2,x_3)$ en la base monomial.

**Pista.** La primera fila no puede tener un $3$ en la segunda caja si la de abajo debe ser mayor. Son seis tablas.

**Solución.** Las tablas (fila de arriba / fila de abajo) son $11/22$, $11/23$, $11/33$, $12/23$, $12/33$ y $22/33$. Las de contenido de tipo $(2,2)$ son $11/22$, $11/33$, $22/33$; las de tipo $(2,1,1)$, una por monomio: $11/23$ da $x_1^2x_2x_3$, $12/23$ da $x_1x_2^2x_3$ y $12/33$ da $x_1x_2x_3^2$. Así $s_{22}(x_1,x_2,x_3)=m_{22}+m_{211}$; la $m_{1111}$ no aparece porque con tres variables es $0$.

**Ejercicio 8.2** ★☆☆. Calcula $f^\lambda$ para las cinco particiones de $4$ y comprueba que $\sum_{\lambda\vdash4}(f^\lambda)^2=24$.

**Pista.** Es la última columna de la matriz de Kostka en grado 4. Para $(2,2)$, el $1$ va arriba a la izquierda y el $4$ abajo a la derecha.

**Solución.** $f^{(4)}=1$, $f^{(3,1)}=3$ (el número debajo del $1$ es $2$, $3$ o $4$), $f^{(2,2)}=2$ ($12/34$ y $13/24$), $f^{(2,1,1)}=3$ y $f^{(1^4)}=1$. Y $1+9+4+9+1=24=4!$. El [capítulo 9](https://aaramirez.github.io/mate-combinatoria-algebraica/09-rsk.html) explica por qué con RSK.

**Ejercicio 8.3** ★★☆. Aplica $\beta_1$ y $\beta_2$ a la tabla de filas $1\,1\,2$ y $2\,3$ y comprueba qué pasa con el contenido.

**Pista.** Para $\beta_1$, el $1$ de la caja $(1,1)$ tiene un $2$ debajo. Para $\beta_2$, mira qué hay encima del $3$ de la segunda fila.

**Solución.** Contenido inicial $(2,2,1)$. Con $\beta_1$: la pareja fija es la columna 1; en la fila 1 quedan libres un $1$ (columna 2, con un $3$ debajo) y un $2$ (columna 3), y $r=s=1$: la tabla no cambia, lo que cuadra con que el contenido ya tiene tantos $1$ como $2$. Con $\beta_2$: no hay parejas fijas (encima del $3$ hay un $1$). En la fila 1 hay un $2$ libre y ningún $3$: pasa a ser $3$. En la fila 2 hay un $2$ y un $3$ libres: no cambian. Queda $1\,1\,3$ sobre $2\,3$, con contenido $(2,1,2)$.

**Ejercicio 8.4** ★★☆. Comprueba la identidad de Jacobi-Trudi para $\lambda=(2,2)$ con las expansiones en monomiales de grado 4 del capítulo 7: $h_{22}=m_4+2m_{31}+3m_{22}+4m_{211}+6m_{1111}$ y $h_{31}=m_4+2m_{31}+2m_{22}+3m_{211}+4m_{1111}$.

**Pista.** La identidad dice $s_{22}=h_2^2-h_1h_3=h_{22}-h_{31}$. Compara con la fila de $(2,2)$ de la matriz de Kostka.

**Solución.** $h_{22}-h_{31}=m_{22}+m_{211}+2m_{1111}$. La fila de $(2,2)$ en la matriz de Kostka es $0,0,1,1,2$: coincide, y $K_{22,1111}=f^{22}=2$.

**Ejercicio 8.5** ★★☆. Con dos variables, prueba que $s_{(a,b)}(x,y)=(xy)^b\,h_{a-b}(x,y)$ de dos maneras: con las tablas y con el cociente de alternantes.

**Pista.** En una tabla de dos filas con entradas $1$ y $2$, la segunda fila solo puede tener $2$, y encima de cada uno debe haber un $1$.

**Solución.** *Tablas:* la fila 2 tiene $b$ cajas con $2$; encima, las primeras $b$ cajas de la fila 1 tienen $1$. Las otras $a-b$ cajas de la fila 1 forman una sucesión que no baja de $1$ y $2$: un monomio de $h_{a-b}(x,y)$. El peso total es $(xy)^b$ por ese monomio. *Alternantes:* $a_{(a+1,b)}=x^{a+1}y^b-x^by^{a+1}=(xy)^b(x^{a-b+1}-y^{a-b+1})$, y al dividir entre $x-y$ queda $(xy)^bh_{a-b}(x,y)$.

**Ejercicio 8.6** ★★☆. Usa la regla de Pieri para escribir $s_1^3=h_1^3$ en la base de Schur y deduce que el coeficiente de $s_\lambda$ en $s_1^n$ es $f^\lambda$.

**Pista.** Cada multiplicación por $h_1$ agrega una caja en cualquier esquina posible. Una sucesión de formas que crecen de a una caja es una tabla estándar.

**Solución.** $s_1h_1=s_2+s_{11}$; $s_2h_1=s_3+s_{21}$ y $s_{11}h_1=s_{21}+s_{111}$, así que $s_1^3=s_3+2s_{21}+s_{111}$. En general, el coeficiente de $s_\lambda$ en $s_1^n$ cuenta las maneras de construir $\lambda$ agregando una caja a la vez; numerar las cajas en el orden en que se agregan da una tabla estándar, y al revés. Es $f^\lambda$, y en grado 3 da $1,2,1$.

**Ejercicio 8.7** ★★★. Demuestra que $f^{(n,n)}$ es el número de Catalan $C_n=\frac1{n+1}\binom{2n}n$.

**Pista.** Lee los números $1,2,\dots,2n$ en orden: si el número está en la fila 1, da un paso hacia arriba; si está en la fila 2, uno hacia abajo.

**Solución.** La regla de la pista da un camino de $2n$ pasos, $n$ arriba y $n$ abajo. La condición de columnas que suben dice que el $k$-ésimo número de la fila 2 es mayor que el $k$-ésimo de la fila 1: en cada momento se han leído al menos tantos números de la fila 1 como de la fila 2, es decir, el camino nunca baja del eje. Esos son los caminos de Dyck, contados por $C_n$ ([capítulo 3](https://aaramirez.github.io/mate-combinatoria-algebraica/03-generatrices-racionales-y-algebraicas.html)), y la correspondencia es biyectiva porque el camino dice en qué fila está cada número.

**Ejercicio 8.8** ★★★. Prueba que $h_k(1,q,q^2,\dots,q^{n-1})$ es el coeficiente gaussiano $\binom{n+k-1}{k}_q$.

**Pista.** Un monomio de $h_k$ evaluado en $x_i=q^{i-1}$ es $q^{a_1+\cdots+a_k}$ con $0\le a_1\le\cdots\le a_k\le n-1$. Usa las particiones en una caja del [capítulo 5](https://aaramirez.github.io/mate-combinatoria-algebraica/05-q-analogos.html).

**Solución.** $h_k(1,q,\dots,q^{n-1})=\sum q^{a_1+\cdots+a_k}$ sobre las sucesiones $0\le a_1\le\cdots\le a_k\le n-1$. Leídas de mayor a menor, son las particiones con a lo sumo $k$ partes, cada una $\le n-1$: las que caben en una caja de $k\times(n-1)$. Su función generatriz es $\binom{k+n-1}{k}_q$.

## Con la IA

### Prompt para la IA: Bender-Knuth con mis tablas

```
Dame una tabla semiestándar de forma $(5,3,2)$ con entradas hasta $4$ y pídeme aplicar $\beta_2$. No me des el resultado: pregúntame primero cuáles son las parejas fijas, después cuáles son los bloques libres de cada fila, y al final revisa mi tabla resultante, sus columnas y su contenido.
```

### Prompt para la IA: Jacobi-Trudi con una forma nueva

```
Quiero comprobar la identidad de Jacobi-Trudi para $\lambda=(3,1,1)$. Ayúdame a armar la matriz de $3\times3$ de funciones completas, a expandir su determinante y a escribir el resultado en la base monomial con tres variables. Luego pídeme contar a mano las tablas de esa forma con entradas $\le3$ para comparar, sin darme la lista.
```

## La idea clave

Un determinante con signos alternos cuenta configuraciones que no se cruzan: los cruces se cancelan de a pares.

## Pruébate

### Pruébate

- **¿Qué condiciones cumple una tabla semiestándar?**
  Respuesta: Las entradas no bajan a lo largo de cada fila y suben estrictamente a lo largo de cada columna.
- **¿Qué son $s_{(k)}$ y $s_{(1^k)}$?**
  Respuesta: $h_k$ y $e_k$: una fila es un multiconjunto y una columna, un subconjunto.
- **¿Qué hace la involución de Bender-Knuth $\beta_i$?**
  Respuesta: Deja fijas las parejas de $i$ sobre $i+1$ e invierte, en cada fila, los tamaños del bloque libre de $i$ y del de $i+1$; así intercambia el número de $i$ y de $i+1$.
- **¿Por qué las $s_\lambda$ son una base de $\Lambda^n$?**
  Respuesta: Porque $s_\lambda=m_\lambda+\sum_{\mu\triangleleft\lambda}K_{\lambda\mu}m_\mu$: la matriz de Kostka es unitriangular.
- **¿Qué dice el lema de Lindström-Gessel-Viennot?**
  Respuesta: Que $\det(e(A_i,B_j))$ es la suma con signo de las familias de caminos sin vértices comunes; si solo la identidad las admite, las cuenta.
- **¿Qué dice la identidad de Jacobi-Trudi?**
  Respuesta: $s_\lambda=\det(h_{\lambda_i-i+j})$.
- **¿Qué formas aparecen en $s_\mu h_k$?**
  Respuesta: Las $\lambda$ tales que $\lambda/\mu$ es una franja horizontal de $k$ cajas, cada una con coeficiente $1$.
- **¿Cuánto vale el coeficiente de $s_{321}$ en $s_{21}^2$?**
  Respuesta: $2$, por las dos tablas de Littlewood-Richardson de forma $(3,2,1)/(2,1)$ y contenido $(2,1)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el cálculo de Schubert y por qué el anillo de cohomología de la grassmanniana es un cociente de $\Lambda$ en el que las clases de Schubert son funciones de Schur?
   Pista: busca «Schubert calculus Grassmannian cohomology Schur functions».
2. ¿Qué es el *jeu de taquin* de Schützenberger y cómo convierte una tabla de forma sesgada en una de forma normal?
   Pista: busca «jeu de taquin rectification».
3. ¿Qué dice la fórmula de caracteres de Weyl para un grupo de Lie compacto y por qué el cociente de alternantes es su caso para $U(n)$?
   Pista: busca «Weyl character formula unitary group».
4. ¿Qué son las particiones planas y cómo se cuentan con familias de caminos sin cruces, hasta llegar a la fórmula de MacMahon?
   Pista: busca «plane partitions MacMahon formula Lindström Gessel Viennot».
5. ¿Qué probaron Knutson y Tao sobre los coeficientes de Littlewood-Richardson con su modelo de panales (*honeycombs*), y qué es la propiedad de saturación?
   Pista: busca «Knutson Tao saturation honeycomb».

## Para saber más

### Para saber más

- [Schur polynomial](https://en.wikipedia.org/wiki/Schur_polynomial) · definiciones por tablas y por alternantes, Jacobi-Trudi y propiedades, en inglés
- [Lindström–Gessel–Viennot lemma](https://en.wikipedia.org/wiki/Lindstr%C3%B6m%E2%80%93Gessel%E2%80%93Viennot_lemma) · el enunciado, la demostración y aplicaciones, en inglés
- [Littlewood–Richardson rule](https://en.wikipedia.org/wiki/Littlewood%E2%80%93Richardson_rule) · la regla, ejemplos e historia, en inglés
- [Young tableau](https://en.wikipedia.org/wiki/Young_tableau) · tablas estándar y semiestándar, la fórmula del gancho y sus usos, en inglés
- [lrcalc](https://pypi.org/project/lrcalc/) · la biblioteca de Anders Buch para coeficientes de Littlewood-Richardson, con interfaz para Python, en inglés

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
