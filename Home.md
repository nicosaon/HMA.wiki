¡Bienvenidos a la wiki del curso HMA!

# Curso "Herramientas matemáticas y estadísticas para el modelado en agroecología (HMA)"

*27 de Febrero al 4 de Marzo de 2023*   
*El Bolsón, República Argentina*

*Profesor*: Nicolás F. Seoane

# Cronograma

Día 1:
Unidad 1: [Matemática](#Matemática)

Conocimientos correlativos necesarios: Sistemas de ecuaciones lineales. Funciones. Análisis de funciones (dominio, imagen, mínimos, máximos, puntos críticos y de inflexión). Derivadas. Integrales.
Funciones. Función de varias variables. Derivadas parciales. Aproximaciones lineales. Series de Taylor.
Álgebra lineal. Vectores. Matrices. Operaciones con vectores y matrices. Traza y determinante de una matriz. Inversa. Autovalores. Autovectores. Ecuaciones diferenciales. Ecuaciones de primer orden. Soluciones generales y aproximaciones. Método de Euler. Aplicaciones a modelos de crecimiento/decrecimiento y a la ecuación logística.


Día 2:
Unidad 2: Estadística
Conocimientos correlativos necesarios: Probabilidad. Distribuciones. Inferencia para una y dos muestras: pruebas de hipótesis, intervalos de confianza. Análisis de Varianza. Regresión lineal simple.
Distribuciones de probabilidad. Estimación de parámetros de una distribución. Método de momentos. Máxima verosimilitud.
Modelos con distribución normal. Modelos lineales con una o más variables predictoras, categóricas y continuas. Medidas repetidas. Transformaciones lineales.
Modelos no lineales: regresión con polinomios. Supuestos y diagnósticos de un modelo. Predicción y validación. Selección de modelos: AIC, BIC, LRT.


Día 3:
Modelos lineales generalizados. Modelos con distintas distribuciones: Poisson, Bernoulli. Regresión logística. Sobredispersión y subdispersión. Modelos multinivel. Intercepto variable y pendiente variable. Varianza variable: modelado de la varianza. Nociones de series de tiempo. 

Día 4:
Unidad 3: Modelado
Introducción al modelado. Modelos clásicos en ecología: modelos de crecimiento exponencial y logístico.
Técnicas numéricas y gráficas. Análisis de equilibrios y estabilidad. Soluciones generales y transformaciones. Aplicaciones a la producción.
Modelos estructurados en clases.
Formulación de un modelo cuantitativo para sistemas naturales o productivos. Descripción cualitativa y cuantitativa. Componentes determinísticos y estocásticos.
Otras estrategias de modelado: redes neuronales, modelado difuso, teoría de juegos.

Día 5:
Integración de Conceptos. Corrección y discusión de ejercicios. Desarrollo de modelos propios.

Día 6:
Entrega de Trabajos Finales con modelos propios. Evaluación


# Matemática 

# Sistema de Ecuaciones Lineales

Sea A una ecuación lineal con variables $x_1,\ldots,x_n$ (comúnmente $x,y$ con dos variables y $x,y,z$ con tres) que se puede escribir en la forma:
$$a_1x_1+\cdots+a_nx_n=b$$
donde $b$ y $a_1,\ldots,a_n$ son números reales o complejos que normalmente se conocen de antemano.

Un "sistema de ecuaciones lineales" es una colección de ecuaciones lineales que utilizan las mismas variables. Por ejemplo, las ecuaciones:
$$\begin{align}&3x_1+5x_2=9\\&2x_3-9x_4=10\end{align}$$
no son un sistema de ecuaciones lineales porque las dos ecuaciones no comparten ninguna variable, mientras que sumando la ecuación: 
$$8x_2+2x_3=0$$
hace que la colección sea un sistema de ecuaciones porque las variables se comparten entre las ecuaciones.

Una **solución** a un sistema de ecuaciones lineales es una lista de valores $s_1,\ldots,s_n$ que se pueden intercambiar con las variables $x_1,\ldots,x_n$ tal que cada ecuación se vuelve verdadera. Un sistema de ecuaciones lineales puede tener exactamente una, infinitas soluciones o no tener solución.

==Resolver sistemas de ecuaciones==
Al resolver un sistema de ecuaciones, hay varias formas de resolverlo.

=== Sustitución ===
La sustitución es el concepto más sencillo de entender, pero se vuelve más ineficiente cuantas más ecuaciones hay.

<matemáticas>\begin{align}
-5x_1 - x_2 + 2x_3 & = -19\\
3x_1 + 5x_2 - 3x_3 & = -7\\
x_1 - 4x_2 + 3x_3 & = 18
\end{align}</matemáticas>

Adapte la primera ecuación para que una variable sea la función de las variables restantes.

<matemáticas>x_1 = -\frac{-19+x_2-2x_3}{5}</matemáticas>

Sustituye la variable por su equivalente en la segunda ecuación.

<matemáticas>3(-\frac{-19+x_2-2x_3}{5}) + 5x_2 - 3x_3 = -7</matemáticas>

Adapta la ecuación para resolver <math>x_2</math>

<matemáticas>x_2=\frac{9x_3-92}{22}</matemáticas>

Sustituye <math>x_1</math>en la última ecuación.

<matemáticas>-\frac{-19+x_2-2x_3}{5} - 4x_2 + 3x_3 = 18</matemáticas>

Luego conecta <math>x_2</math>en términos de <math>x_3</math>:

<matemáticas>-\frac{-19+\frac{9x_3-92}{22}-2x_3}{5}-4\cdot \frac{9x_3-92}{22}+3x_3=18</matemáticas>

<matemáticas>x_3 = -2</matemáticas>

Resuelve <matemáticas>x_3</matemáticas>:

<matemáticas>x_2=\frac{9\left(-2\right)-92}{22}</matemáticas>

<matemáticas>x_2 = -5</matemáticas>

Resuelve <matemáticas>x_1</matemáticas>:

<matemáticas>x_1=-\frac{-19-5-2(-2)}{5}</matemáticas>

<matemáticas>x_1=4</matemáticas>
<!--<matemáticas>\begin{align}
-3x_1 + 11x_2 - 16x_3 & = -96\\
6x_1 - 15x_2 - 3x_3 & = -228\\
-10x_1 + 9x_2 - 7x_3 & = 144
\end{align}</matemáticas>-->

===Notación matricial===
Para un sistema dado de ecuaciones, cada ecuación se puede escribir como una fila en una [[matriz]]. Para una "matriz de coeficientes", cada uno de los coeficientes se escribe en columnas alineadas. Por ejemplo, el sistema
:<matemáticas>\begin{align}&2x_2-8x_3=8\\&x_1-2x_2+x_3=0\\&-4x_1+5x_2+9x_3=-9\end{align}</matemáticas>
se escribiría como la matriz de coeficientes
:<matemáticas>\begin{bmatrix}0&2&-8\\1&-2&3\\-4&5&9\end{bmatrix}</math>

Una ''matriz aumentada'' muestra la matriz de coeficientes con una columna adicional para los valores de <math>b</math> . La matriz aumentada para el sistema anterior es
:<matemáticas>\begin{bmatrix}0&2&-8&8\\1&-2&1&0\\-4&5&9&-9\end{bmatrix}</math>

El objetivo de resolver por una matriz es producir una matriz de la forma
:<matemáticas>\begin{bmatrix}
1&0&\cdots&0&s_1\\0&1&\cdots&0&s_2\\
\vdots&\vdots&\ddots&\vdots&\vdots\\
0&0&\cdots&1&s_n\end{bmatriz}</math>
de modo que cada variable esté emparejada con un valor de solución. Esto se conoce como [[forma escalonada reducida]]. La matriz se puede poner en esta forma mediante el uso de ''operaciones elementales de fila''. Se dice que las matrices son "equivalentes a filas" si una matriz puede transformarse en la otra usando solo operaciones elementales de filas. Las tres operaciones elementales de fila son:
*Reemplazo: reemplazar una fila por una suma de sí misma y un múltiplo de otra fila.
* Intercambio - intercambio de dos filas
* Escalado: multiplica una fila por una constante distinta de cero.

La forma estándar, también conocida como [[Eliminación de Gauss-Jordon|Método de eliminación de Gauss-Jordon]], de resolver usando operaciones de fila es trabajar de izquierda a derecha e intentar hacer el valor en la fila apropiada (por ejemplo, el primera fila en la primera columna) igual a 1, luego lleva todos los demás valores a 0. Esto tiene la ventaja de que nunca se deshace el trabajo realizado anteriormente. Para resolver la matriz aumentada:
:<matemáticas>\begin{bmatrix}0&2&-8&8\\1&-2&1&0\\-4&5&9&-9\end{bmatrix}</math>

Intercambie la primera y la segunda fila para obtener 1 en <math>A_{1,1}</math>
:<matemáticas>\begin{bmatrix}1&-2&1&0\\0&2&-8&8\\-4&5&9&-9\end{bmatrix}</math>
Reemplace <math>R_3</math> con <math>R_3+4R_1</math>
:<matemáticas>\begin{bmatrix}1&-2&1&0\\0&2&-8&8\\0&-3&13&-9\end{bmatrix}</math>
Escala <math>R_2</math> por <math>\frac12</math>
:<matemáticas>\begin{bmatrix}1&-2&1&0\\0&1&-4&4\\0&-3&13&-9\end{bmatrix}</math>
Reemplace <math>R_1</math> con <math>R_1+2R_2</math>
:<matemáticas>\begin{bmatrix}1&0&-7&8\\0&1&-4&4\\0&-3&13&-9\end{bmatrix}</math>
Reemplace <math>R_3</math> con <math>R_3+3R_2</math>
:<matemáticas>\begin{bmatrix}1&0&-7&8\\0&1&-4&4\\0&0&1&3\end{bmatrix}</math>
Reemplace <math>R_1</math> con <math>R_1+7R_3</math>
:<matemáticas>\begin{bmatriz}1&0&0&29\\0&1&-
4&4\\0&0&1&3\end{bmatriz}</math>
Reemplace <math>R_2</math> con <math>R_2+4R_3</math>
:<matemáticas>\begin{bmatrix}1&0&0&29\\0&1&0&16\\0&0&1&3\end{bmatrix}</math>
Por tanto, la solución del sistema es (29, 16, 3).

Otra forma es la regla de Cramer, que establece que en un sistema de ecuaciones lineales, x<sub>n</sub> = D<sub>xn</sub>/D, donde D es el determinante de la matriz de coeficientes y D< sub>xn</sub> es el coeficiente determinante con los coeficientes de x<sub>n</sub> reemplazados con las constantes a la derecha de las ecuaciones. Sin embargo, esto solo funciona en una matriz cuadrada, y cada ecuación debe tener la forma ax<sub>1</sub>+ax<sub>2</sub>+...=C.
[[Categoría:Álgebra lineal]]
