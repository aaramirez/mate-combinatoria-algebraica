# Combinatoria algebraica

> Contar con álgebra: el anillo de series formales, el método simbólico, particiones y q-análogos, la enumeración de Pólya, funciones simétricas y de Schur, tablas de Young, RSK y la fórmula del gancho, la función de Möbius de un orden parcial, matroides y polinomios de grafos, con las demostraciones completas.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-combinatoria-algebraica/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones, sus laboratorios y sus prácticas.*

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
