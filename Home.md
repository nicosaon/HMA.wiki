Welcome to the HMA wiki!



# Curso "Herramientas matemáticas y estadísticas para el modelado en agroecología (HMA)"

# Cronograma

Día 1:
Unidad 1: Matemática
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




Given the A '''linear equation''' is an [[equation]] with variables <math>x_1,\ldots,x_n</math> (commonly <math>x,y</math> with two variables and <math>x,y,z</math> with three) that can be written in the form
:<math>a_1x_1+\cdots+a_nx_n=b</math>
where <math>b</math> and <math>a_1,\ldots,a_n</math> are real or complex numbers which are usually known beforehand.

A '''system of linear equations''' is a collection of linear equations using the same variables. For example, the equations
:<math>\begin{align}&3x_1+5x_2=9\\&2x_3-9x_4=10\end{align}</math>
are not a system of linear equations because the two equations do not share any variables, whereas adding the equation
:<math>8x_2+2x_3=0</math>
makes the collection a system of equation because variables are shared between equations.

A '''solution''' to a system of linear equations is a list of values <math>s_1,\ldots,s_n</math> that can be exchanged with the variables <math>x_1,\ldots,x_n</math> such that every equation becomes true. A system of linear equations may have no solution, exactly one solution, or infinitely many solutions.

==Solving systems of equations==
When solving a system of equations, there are several ways to go about solving it.

=== Substitution ===
Substitution is the most straightfoward concept to grasp, but it becomes more innefficient the more equations there are. 

<math>\begin{align}
-5x_1 - x_2 + 2x_3 & = -19\\
3x_1 + 5x_2 - 3x_3 & = -7\\
x_1 - 4x_2 + 3x_3 & = 18
\end{align}</math>

Adapt the first equation so one variable is the function of the remaining variables.

<math>x_1 = -\frac{-19+x_2-2x_3}{5}</math>

Substitute the variable for its equivalent in the second equation.

<math>3(-\frac{-19+x_2-2x_3}{5}) + 5x_2 - 3x_3 = -7</math>

Adapt the equation to solve for <math>x_2</math>

<math>x_2=\frac{9x_3-92}{22}</math>

Substitute <math>x_1</math>in the last equation.

<math>-\frac{-19+x_2-2x_3}{5} - 4x_2 + 3x_3 = 18</math>

Then plug in <math>x_2</math>in terms of <math>x_3</math>:

<math>-\frac{-19+\frac{9x_3-92}{22}-2x_3}{5}-4\cdot \frac{9x_3-92}{22}+3x_3=18</math>

<math>x_3 = -2</math>

Solve <math>x_3</math>:

<math>x_2=\frac{9\left(-2\right)-92}{22}</math>

<math>x_2 = -5</math>

Solve <math>x_1</math>:

<math>x_1=-\frac{-19-5-2(-2)}{5}</math>

<math>x_1=4</math>
<!--<math>\begin{align}
-3x_1 + 11x_2 - 16x_3 & = -96\\
6x_1 - 15x_2 - 3x_3 & = -228\\
-10x_1 + 9x_2 - 7x_3 & = 144
\end{align}</math>-->

===Matrix Notation===
For a given system of equations, each equation can be written as a row in a [[matrix]]. For a ''coefficient matrix'', each of the coefficients is written in aligned columns. For example, the system
:<math>\begin{align}&2x_2-8x_3=8\\&x_1-2x_2+x_3=0\\&-4x_1+5x_2+9x_3=-9\end{align}</math>
would be written as the coefficient matrix
:<math>\begin{bmatrix}0&2&-8\\1&-2&3\\-4&5&9\end{bmatrix}</math>

An ''augmented matrix'' shows the coefficient matrix with an additional column for the values of <math>b</math> . The augmented matrix for the above system is
:<math>\begin{bmatrix}0&2&-8&8\\1&-2&1&0\\-4&5&9&-9\end{bmatrix}</math>

The goal of solving by a matrix is to produce a matrix of the form
:<math>\begin{bmatrix}
1&0&\cdots&0&s_1\\0&1&\cdots&0&s_2\\
\vdots&\vdots&\ddots&\vdots&\vdots\\
0&0&\cdots&1&s_n\end{bmatrix}</math>
so that each variable is paired with a solution value. This is known as [[reduced row-echelon form]]. The matrix can be put into this form by the use of ''elementary row operations''. Matrices are said to be ''row-equivalent'' if one matrix may be transformed into the other using only elementary row operations. The three elementary row operations are:
*Replacement - replacing one row by a sum of itself and a multiple of another row.
*Interchange - exchange two rows
*Scaling - multiply a row by a non-zero constant.

The standard way, also known as the [[Gauss-Jordon Elimination|Gauss-Jordon Elimination Method]], of solving using row operations is to work from left to right and attempt to make the value in the appropriate row (for example, the first row in the first column) equal to 1, then bring all the other values to 0. This has the advantage of never undoing work previously done. To solve the augmented matrix:
:<math>\begin{bmatrix}0&2&-8&8\\1&-2&1&0\\-4&5&9&-9\end{bmatrix}</math>

Interchange the first and second rows to get 1 in <math>A_{1,1}</math>
:<math>\begin{bmatrix}1&-2&1&0\\0&2&-8&8\\-4&5&9&-9\end{bmatrix}</math>
Replace <math>R_3</math> with <math>R_3+4R_1</math>
:<math>\begin{bmatrix}1&-2&1&0\\0&2&-8&8\\0&-3&13&-9\end{bmatrix}</math>
Scale <math>R_2</math> by <math>\frac12</math>
:<math>\begin{bmatrix}1&-2&1&0\\0&1&-4&4\\0&-3&13&-9\end{bmatrix}</math>
Replace <math>R_1</math> with <math>R_1+2R_2</math>
:<math>\begin{bmatrix}1&0&-7&8\\0&1&-4&4\\0&-3&13&-9\end{bmatrix}</math>
Replace <math>R_3</math> with <math>R_3+3R_2</math>
:<math>\begin{bmatrix}1&0&-7&8\\0&1&-4&4\\0&0&1&3\end{bmatrix}</math>
Replace <math>R_1</math> with <math>R_1+7R_3</math>
:<math>\begin{bmatrix}1&0&0&29\\0&1&-4&4\\0&0&1&3\end{bmatrix}</math>
Replace <math>R_2</math> with <math>R_2+4R_3</math>
:<math>\begin{bmatrix}1&0&0&29\\0&1&0&16\\0&0&1&3\end{bmatrix}</math>
Thus, the solution to the system is (29, 16, 3).

Another way is Cramer's rule, which states that in a system of linear equations, x<sub>n</sub> = D<sub>xn</sub>/D, Where D is the determinant of the coefficient matrix and D<sub>xn</sub> is the coefficient determinant with the coefficients of x<sub>n</sub> replaced with the constants on the right of the equations. However, this only works in a square matrix, and each equation must be in the form ax<sub>1</sub>+ax<sub>2</sub>+...=C.
[[Category:Linear algebra]]

