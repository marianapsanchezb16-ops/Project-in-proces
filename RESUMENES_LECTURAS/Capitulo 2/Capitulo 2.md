Los modelos tienen dos marcos: un mundo pequeño del modelo en sí y el mundo grande en el que esperamos aplicarlo, y el desafió más grande es olvidar a distinción entre los dos mundos.
El mundo pequeño es descrito como n mundo lógico auto contenido del modelo. Dentro de este se consideran todas las posibilidades, sin sorpresas inesperadas. En este se debe asegurar que la lógica maneje los supuestos favorables. 
Los modelos bayesianos poseen argumentos para ser óptimos: 
- Ningún modelo alternativo podría usar mejor la información de los datos ni respaldaros.
Esta supone que el mundo pequeño sea una descripción del mundo real.
El mundo grande se dan eventos que no se imaginan en el mundo pequeño, por lo que en el pequeño es una representación incompleta del mundo grande, cometiendo errores así se consideren correctos los eventos. 
En el modelo bayesiano aprenden de los datos de igual manera que para el mundo pequeño, mientras que en el grande deben demostrarse y no deducirse lógicamente. Al alternar entre los dos mundos permite métodos formales como inferencia bayesiana y los informales como revisión por pares. 
El mundo pequeño explica la teoría de la probabilidad en: contar las maneras que pueden ocurrir las cosas.
Muchos animales pueden superar los análisis bayesianos, al considerar los costos de la recopilación y el procesamiento; ya sabiendo que información ignorar y poner mas atención, no es necesario ser bayesiano; mientras los humanos les proporciona la forma de descubrir datos relevantes y procesamiento lógico.

## El jardín de los senderos bifurcados

La inferencia bayesiana consiste simplemente en contar y comparar posibilidades.
Siendo la historia de un hombre con un libro lleno de contradicciones, donde las decisiones de los personajes se bifurcan en diferentes caminos, donde cada decisión se ramifica en un jardín en expansión de senderos que se bifurcan.
Al igual que la inferencia bayesiana se debe considerar todas posibilidades para hacer una buena inferencia y se crean secuencias alternativas de los eventos. 
A medida que se conoce el suceso las secuencias  alternativas se van descartando dejando las lógicamente consistentes con el conocimiento.
El enfoque solo proporciona una clasificación cuantitativa de la hipótesis, bastante conservada según las suposiciones y los datos; garantizando mejores respuestas.

[[EJEMPLO 1_ conteo de probabilidades]]

### Combinación de otra información

Se realiza una multiplicación de los recuentos. 
Al suponer que las conjeturas con igualmente posibles las podemos comparar con los recuentos de las maneras en que cada conjetura es compatible con los datos. 
Siguiendo con el ejemplo 1 entonces ![[Pasted image 20251115101142.png]] es más posible que ![[Pasted image 20251115101205.png]] y ambas son tres veces mas plausibles que ![[Pasted image 20251115101222.png]]. 
Al extraer otra canica se obtienen dos opciones:
1. Empezar de cero y crear un jardín con cuatro capas  para trazar los demás caminos que sean compatibles con la secuencia de datos. 
2. Tomar los conteos previos y actualizarlos a una nueva observación.
Estas opciones son idénticas siempre y cuando la nueva observación sea lógicamente independiente de las observaciones previas.

![[Pasted image 20251115112353.png]]
De manera que para calcularlo contamos el número de maneras en que cada conjetura puede crear una nueva observación, posteriormente multiplicamos cada uno de los nuevos conteos por el número previo de maneras. 

De manera que cada vez que lleguen nuevos datos, siempre y cuando sean independientes de las observaciones anteriores, se puede multiplicar el nuevo conteo por el anterior para saber el número de maneras lógicamente posibles.

El método puede afirmar:
1. Cuando tenemos información previa que sugiere ![[Pasted image 20251115114400.png]] formas de que una conjetura produzca una observación previa ![[Pasted image 20251115114544.png]]. 
2. Adquiere nuevas observaciones ![[Pasted image 20251115114644.png]] que la conjetura puede producir en ![[Pasted image 20251115114702.png]] maneras.
3. El número de maneras en que la conjeturas puede explicar ![[Pasted image 20251115114836.png]] y ![[Pasted image 20251115114856.png]] es producto de ![[Pasted image 20251115115435.png]].  Se multiplica para de manera abreviada enumerar y contar todos los caminos del jardín que podrían producir las observaciones. 
Los datos previos y nueves son los mismos en este caso, pero podrían ser diferentes. 
En este caso el prior data es el mismo new data (maras sacadas de la bolsa); sin embargo en general son diferentes tipos.
Al adquirir nueva información de la empresa de que las maras azules son raras, asique por cada bolsa con tres maras azules, hacen dos bolsas: una con dos maras azules y dos blancas y una con una azul y tres blancas. Asique cada bolsa debe tener al menos una azul y una blanca. 
![[Pasted image 20251127173837.png]]
Asique se traza una diferencia en los conteos, siendo la conjetura de dos maras azules más plausible que la de tres. 
Si no se llegara a tener información previa de las conjeturas, es que cada número de formas de cada conjetura sea correcto, sin mirar los datos. -> ==Principio de indiferencia==. Cuando no hay razón para decir que una conjetura es más plausible que otra, mira todas las conjeturas equitativamente. 
Pero la estructura del modelo y el contexto científico siempre da información mejor que la ignorancia. 

### De los conteos a la probabilidad
Principio de la ignorancia honesta: Cuando no sabes que causa los datos, las causas potenciales que tal vez produzcan los datos en más formas son más plausibles. 
Llevando a contar los posibles caminos a traves del jardín; usando casi siempre una forma de transformarlos en probabilidades.
- Lo que más importa son los valores relativos. 
- La cantidad de datos crece y se dificulta la manipulación. 
Considerando la plausibilidad actualizada de cada posible composición, después de ver los datos:
![[Pasted image 20251127175416.png]]
El símbolo alpha significa ==proporcional a==.
Asique definimos p como al proporción de maras que son azules. ![[Pasted image 20251127175720.png]]
La plausibilidad de p después de ver ![[Pasted image 20251127175957.png]] formas de p que producen nuevas observaciones x ![[Pasted image 20251127180108.png]] plausibilidad de p.
Significando que para cualquier valor de p, juzgamos la plausibilidad de el valor de p proporcional al número de formas que se puede tomar.
Y construye las probabilidades al estandarizar la plausibilidad, así la suma de las plausibilidades de todas las posibles conjeturas es 1. 
Para estandarizar añade todos los productos, uno para cada valor de p y divide cada uno por la suma de los productos:
![[Pasted image 20251127180941.png]]
Actualizando la tabla con los valores de p y la plausibilidad.
![[Pasted image 20251127181032.png]]
Computa las plausibilidades en R:
```r
ways <- c(0, 3, 8, 9, 0 ) #Productos mencionados antes 
ways/sum(ways) #Denominador
#[1] 0.00 0.15 0.40 0.45 0.00
```
La plausibilidades son también probabilidades:
No son números reales negativos (cero o positiva) que suman 1. 
Cada pieza de calculo tiene  un socio en la teoría de probabilidad aplicada. 
- ==VALOR DEL PARAMETRO==: Una conjetura de la proporción de maras azules, p.
- ==VEROSIMILITUD==: Número relativo de formas que un valor de p produce datos. Derivado de enumerar todas las posibles secuencias que pueden pasar y eliminando las inconsistences con los datos. 
- ==PROBABILIDAD PREVIA==: es la plausibilidad previa de cualquier valor especifico de p. 
- ==PROBABILIDAD POSTERIOR==: La plausibilidad actualizada de cualquier valor especifico de p.
## Construyendo un modelo
Siguiendo la lógica con un ejemplo bayesiano, se usara una versión del globo de tierra en mini, cada vez que se lance se mirará donde apunta el dedo índice si es tierra o agua, de manera que se ve así:
W L W W W L W L W -> datos observados
W -> Agua
L -> Tierra
Diseña un bucle con tres pasos siguiendo el modelo bayesiano:
1. Historia de los datos: Motiva al modelo a narrar como los datos posiblemente surjan.
2. Actualización: Educa al modelo alimentando los datos.
3. Evaluar: Todos los modelos estadísticos requieren supervisión, que conduce al modelo principal.
### Historia de los datos
Produce una historia de como los datos llegaron a ser. 
Puede ser descriptiva, con especificaciones de asociaciones, usadas para predecir resultados. 
O ser causal, teoría de como los eventos producen otros eventos.
Cualquier historia causal tiende a ser descriptiva también; pero las historias descriptivas son difíciles de interpretar causalmente.
L historia de los datos es una reformulación del proceso de muestreo:
1. La verdadera proporción del globo es p.
2. Un solo lanzamiento del globo tiene la probabilidad p de produce una observación de agua (W).
3. Cada lanzamiento del globo es independiente de los otros.
Posteriormente de traslada a un modelo formal de probabilidad para que el proceso de construcción pueda separarse en series de decisiones de componentes.
### Actualización Bayesiana
El modelo bayesiano comienza con un set de plausibilidades asignada a cada posibilidad, siendo las plausibilidades previas que se actualizan para producir plausibilidades posteriores. 
Siguiendo el ejemplo, se programa la maquina inicialmente asignando con la misma plausibilidad a cada proporción de agua, cada valor de p.
![[Pasted image 20251128105729.png]]
La línea horizontal representa la plausibilidad inicial de cada valor de p. 
Después del primer lanzamiento "W" el modelo actualiza las plausibilidades a una línea p =0 porque observamos que al menos hay 1 mota de agua. Siendo el modelo quien lo ejecuta automáticamente con la teoría de la probabilidad.
Asimismo, la plausibilidad de p > 0.5; debido a que no hay evidencia de tierra aun.
Las muestras del globo se añaden una a la vez para ser vistas las plausibilidades de cada posible valor. Siendo la curva discontinua la curva solida anterior, actualizándose cada vez que se añade una evidencia. Cada conclusión es el pinto de inicio de la inferencia futura.
Cada vez que hay una observación de agua la curva se mueve a la derecha y con cada observación de tierra a la izquierda, y la altura maxima de la curva aumenta con el muestreo, significa que menores valores de p acumula más plausibilidad así como la cantidad de evidencias aumentan. 
En algunos casos los datos se presentaron todos en uno, por la conveniencia. Siendo importante entender que representa una abreviatura del aprendizaje integrado.
#### Tamaño de la muestra e inferencia confiable
Existe un número mínimo de observaciones para una estimación estadística util. Como se necesitarían 30 observaciones para usar la distribución Gaussiana. En inferencia estadística no bayesiana, los procedimientos son justificados por el comportamiento de muestras grandes, llamado comportamiento ==asintótico==.
Los estimadores bayesianos por otro lado, tienen una interpretación valida, sin importar el tamaño de la muestra, pero depende de las plausibilidades previas.

### Evaluar 
El modelo de aprendizaje bayesiano ofrece buenos resultados con la información dada, sin embargo es necesario revisarlos por alguna posible mal funcionalidad. 
Incluso si las dos comparaciones coincidan, cualquier muestra de datos puede llegar a ser engañosa. Es necesario tener en mente dos principios:
1. La certeza de un modelo no garantiza que el modelo es uno bueno. Muchos modelos pueden estar confiados de inferencia, incluso cuando el modelo es engañoso; debido a que as inferencias con condicionales al modelo.
2. Es importante supervisar y criticar el trabajo de tu modelo. 

El objetivo no es comprobar el valor de verdad de los supuestos del modelo. Los modelos no necesitan ser completamente verdaderos para producir inferencias precisas. 
El verdadero objetico es comporbar la idoneidad de l modelo para algún proposito. Significando plantear y responder preguntas adicionales, aparte de las originales para el modelo. 

## Componentes de modelo
1. El número de formas que cada conjetura puede producir una observación.
2. El número acumulado de formas de cada conjetura produce un set de data. 
3. La plausibilidad inicial de cada conjetura cusa de la data. 
Cada cosa tiene una analogia directa en la teoría de la probabilidad convencional.  Escoger un modelo estadístico implica elegir las distribuciones y dispositivos que representan el numero relativo de formas que las cosas pueden pasar. 
### Variables 
Son símbolos que pueden tomar diferente valores. En un contexto científico las variables incluyen, cosas que queremos inferir -> proporciones y rangos.
Las variables inobservables se denominan ==parámetros==, sin embargo estas se podrían inferir por medio de otras variables.
### Definiciones
Una vez tenemos las variables listadas, se define cada una de ellas. 
Se crea un modelo encargado de relatar las variables de una a otra.
Siguiendo el ejemplo del lanzamiento del globo para cada posible variable inobservada debe definir el número relativo de formas que cada valor observado puede surgir, mientras las inobservables se define la plausibilidad previa que cada valor puede tomar.

#### Variables observables
Para el conteo de W y L se define como la plausibilidad de cada combinación podría ser para un valor especifico de p. 
En estadística la función de distribución asignada a una variable observable es usualmente llamada verosimilitud. 
En el caso del lanzamiento del globo, comienza con nominando los posibles eventos (W, L) , y se busca decir que tan probable es esa muestra exacta.
Agregas suposiciones:
1. Cada lanzamiento es independiente de los otros lanzamientos
2. La probabilidad de W es la misma en cada lanzamiento, la teoria de la probabilidad proporciona una respuesta unica (==distribución binomial ==)
La probabilidad de observar W y L, con probabilidad p de agua en cada lanzamiento es:
![[Pasted image 20251128223951.png]]
Y en R:
```r
dbiom(6, size=9, prob= 0.5)
#[1] 0.1640625
```
Siendo como resultado el numero relativo de formas de obtener 6 agua, con un p=0.5 y N = W+L en nueve.
#### Variables Inobservables 
La distribución que asignamos a variables observables usualmente tienen sus propias variables. Si p no es observada, es llamado un  parámetro; aun sin observarlo se define.
Para cada parámetro que la maquina bayesiana considere, es necesario dar la distribución previa para cada posible valor del parámetro. 
La subjetividad bayesiana se enfatiza en la elección de valores previos; los análisis de datos previos y bayesianos no son mas unidos subjetivamente que las probabilidades y los supuestos de muestreo repetido. El priori es una suposición, que debe interrogarse como otras.

#### Nace un modelo
Con todo el trabajo se realiza un resumen del modelo.
Las variables observables W y L son conteos relativos de la distribución binomial.
![[Pasted image 20251128231713.png]]
(N=W+L). Con una convención para comunicar la suposición que los conteos relativos  de formas de hacer W en N ensayos con probabilidad p en cada uno viene de la distribución binomial. 
Y un parámetro inobservable p:
![[Pasted image 20251129075942.png]]
Que significa que p tiene un prior uniforme sobre todo el rango posible, de 0 a 1.

## Hacer un modelo para llevar
Una vez tu nombres las variables y seleccionas las definiciones de cada uno, el modelo bayesiano puede actualizar todas las distribuciones previas a sus consecuencias lógicas->==distribución posterior==
Para cada posible combinación de datos, verosimilitud, parámetros y prior, solo hay una distribución posterior.
La distribución posterior toma forma de los parámetros de probabilidad, condicional en los datos. 
### Teorema bayesiano
La definición de la distribución posterior surge del teorema bayesiano. Siendo una implicación trivial de la teoría de la probabilidad. 
La probabilidad conjunta de los datos W y L cualquier valor de p es:
![[Pasted image 20251129081925.png]]
Significando que la probabilidad de W, L y p es el producto de Pr(W, L | p) y la prior probabilidad Pr(p).
![[Pasted image 20251129082144.png]]
Siendo lo mismo alreves donde la probabilidad es condicional, en el lado derecho.
Igualmente hay uno igual:
![[Pasted image 20251129082359.png]]
Para después resolver, Pr(p|W, L):
![[Pasted image 20251129082524.png]]
Y el teorema dice que la probabilidad de cualquier valor particular de p, considerando los datos, es igual al producto de la plausibilidad relativa de loso datos, condicional en p, y la plausibilidad prior de p, dividida en esta cosa Pr(W, L), la cual es llamada ==Probabilidad media de los datos==. 
La cual tiene forma de:
![[Pasted image 20251129083424.png]]
La probabilidad Pr(W, L) es la probabilidad media de los datos, promedio sobre el anterior (prior). Solo estandarizando la posterior asegura la suma a 1.
Matemáticamente es así:
![[Pasted image 20251129083708.png]]
El operador E= expectación
Comúnmente llamadas estadística matemática marginal, también la probabilidad llamada verosimilitud marginal. 
Y la integral define la forma de calcular el promedio sobre la distribución continua de valores, como los infinitos valores posibles de p.
La probabilidad posterior es proporcional al producto de la probabilidad anterior y la probabilidad de los datos. Cada valor especifico de p, el número de caminos a través del jardín de datos bifurcados es el producto de número de caminos anterior y el nuevo número de caminos.
La multiplicación es un conteo comprimido, la probabilidad promedio estandariza los conteos para que sumen uno; concluyendo que el teorema expresa el conteo que exige la lógica.
![[Pasted image 20251129090617.png]]
Se observa la interacción multiplicativa de una prior y una probabilidad de los datos. 
En las filas se observa, que una distribución anterior de la izquierda se multiplica por la probabilidad de los datos para producir una distribución posterior a la derecha. 
Superior: una distribución anterior plana construye una posterior, proporcional a la probabilidad.
Centro: una distribución anterior por pasos, que asigna probabilidad cero a tos los valores menores de 0.5, siendo una distribución posterior truncada.
Abajo: una distribución anterior con pico que desplaza y sesga la posterior, en relación con la probabilidad.
Si las distribuciones anteriores varían, vana variar las posteriores.

### Motores
La acción del motor se conoce como condicionar los datos previos, siguiendo las reglas de la teoría de la probabilidad, que define una distribución posterior única para un conjunto de suposiciones y observaciones.
Algunos modelos pueden ser condicionados formalmente si se restringe la elección de prior a formas especiales fáciles matemáticamente.
Existen varias técnicas que se usan para aproximar la matemática que sigue la definición del teorema de bayes. Existen tres motores de condicionamiento diferentes:
1. Aproximación a la cuadricula
2. Aproximación cuadrática
3. Cadena de Markov Monte Carlo (MCMC)

#### Aproximación a la cuadricula
Podemos obtener una aproximación de la distribución posterior continua considerando solo una cuadricula finita de los valores de los parámetros.
Cualquier valor particular de un parámetro de p, es un asunto simple computar la probabilidad posterior:
multiplica la probabilidad prior de p por la verosimilitud de p; en cada cuadricula generando un aproximado de la distribución posterior exacta. 
El problema es que escala muy poco, medida que el número de parámetros aumenta.
Para construir una cuadricula:
1. Define la cuadricula. Decide cuantos puntos usas para estimar la posterior, y una lista de los valores de los parámetros.
2. Computa el valor de prior de cada parámetro en la cuadricula.
3. Computa la verosimilitud de cada parámetro.
4. Computa el valor de cada parámetro posterior sin estandarizar, multiplicando la prior por la verosimilitud.
5. Estandariza la posterior, dividiendo cada valor por la suma de todos los valores.
```r
#Definir cuadricula
p_grid <- seq (form=0, to=1, length.out=20 )
#Crea una rejilla de 20 valores equiespaciados entre 0 y 1.
#Cada valor de p_grid representa un valor posible para la probabilidad p que queremos estimar.

#Definir el prior
prior <- rep (1, 20)
#Significa que todas las probabilidades previas son iguales-> prior uniformes

#Computar la verosimilitud de cada valor de la cuadricula
likelihood <- dbinom ( 6, size=9, prob=p_grid )
#Calcula la verosimilitud para cada valor de p_grid, con una función binomial: 6 exitos en 9 ensayos. 
#Daria un p(X=6|p) evaluado en cada p de la rejilla (6 el número de W)

#Computa el producto de la verosimilitud y el prior
unstd.posterior <- likelihood * prior
#Multiplica la verosimilitud por el prior, dando el posterior no estandarizado.

# Estandariza la posterior, asi sumar 1
posterior <- unstd.posterior / sum (unstd.posterior)
#Normaliza el vector para que sume 1 (siendo una distribución discreta). 
#Posterior ahora es P(p|datos) en cada punto de la rejilla.
```
El código realiza una cuadricula de 20 puntos.
```r
plot( p_grid, posterior, type="b",
    xlab="probability of water", ylab="posterior probability"
    mtext("20 ponits")) #Margen a modo de etiqueta
```
La densidad correcta de la cuadricula depende de la precisión deseada para la aproximación. Más puntos es más precisión, pero demasiados solo sera la inferencias de los primeros.
![[Pasted image 20251129131232.png]]

En cada grafico, la distribución de posterior de los datos y el modelo del lanzamiento del globo se aproxima con un número finito de puntos uniformemente espaciados.
Con solo 5 puntos la aproximación es mala y con 20 es mejor.

#### Aproximación cuadrática
La razón por la que el número de valores únicos considerando la cuadricula crece rápidamente al igual el número de parámetros en el modelo aumenta.
Para un solo parámetro no es problema para la cuadricula computar 100 o 1000 valores, pero para dos parámetros de 100 valores cada uno es mas complicado de computar.
En condiciones generales en la aproximación cuadrática, la región cercana al pico tendrá una forma casi Gaussiana o normal; significando que la distribución posterior puede aproximarse de forma útil mediante una [[Distribución Gaussiana]].
La distribución Gaussiana puede describirse con dos número:
1. Ubicación de su centro (media).
2. Dispersión (varianza)
Una dispersión gaussiana se le conoce como aproximación cuadrática porque el logaritmo forma una parábola, y está es una función cuadrática.
Es usada en bastantes procedimientos estadísticos llegando a ser exacta.
El procedimiento que aplica R contiene dos comandos:
1.Encontrar el modelo posterior. Logrando con un algoritmo de optimización, el cual sube la distribución posterior.
2.Estimar la curvatura cerca del pico. Primero es necesario encontrar el pico de la distribución posterior. Así calcular la aproximación cuadrática de la distribución posterior.

Para código de R:
```r
library(rethinking)
globe.qa <-quap(
    alist(
         W ~ dbinom (W+L ,p), # verosimilitud binomial
         p ~ dunif(0,1) # uniformidad previa
         ) ,
         data=list(W=6, L=3))
# Mostrar resumen de la aproximación cuadratica
precis (globe.qa)
```
Usar quap permite especificar modelos de regresión diferentes; proporciona una formula que define la probabilidad de los datos y el prior, una lista de datos. 
![[Pasted image 20251130160540.png]]

En cada grafico, la distribución posterior es azul y la aproximación es negra; y se presenta una curva para cada número de lanzamientos de 9 con 6 aguas. El centro es el doble de los datos con la misma fracción de agua, n=18 y w=12, n=36 y w=24.
Amedida que aumenta la cantidad de datos, la aproximación mejora.
```r
p    0.67    0.16    0.42    0.92
```
El valor posterior del valor medio es p=0.67 (media). La curvatura es la desviación estándar (StdDev) 0.16. Y los dos últimos valores son el 89% intervalo percentil. Se podría describir: Asumir la la posterior Gaussiana, es maximizar a 0.67, y la desviación estándar es 0.16.
Se podría usar dbeta, para asegurar es la respuesta exacta.
```r
# Calculo analitico
W <- 6
L<- 3
curva ( dbeta (x , W+1 , L+1), from=0, to =1)
# aproximación cuadratica
curva (dnorm(x , 0.67 , 0.16) , lty=2 , add=TRUE)
```
#### Monte Carlo de Cadenas de Markov
Los modelos multinivel donde no es satisfactoria el uso de cuadricula ni aproximación cuadrática, es posible presentar decenas de miles de parámetros; igualmente no siempre permiten una función unica para la distribución posterior. Por lo que se creo el modelo con varias técnicas de ajuste contraintuitivas, capaz de manejar modelos complejos, comenzando 1990.
Extraen muestras de la posterior, siendo una colección de valores de parámetros y las frecuencias de los valores de las plausibilidades posteriores. 
Construyendo una imagen a partir del histograma de estas muestras.
Monte Carlo lanzamiento del globo:
```r
p <- rep( NA , n_samples )
p[1] <- 0.5
W <- 6
L <- 3
for ( i in 2:n_samples ) {
p_new <- rnorm( 1 , p[i-1] , 0.1 )
if ( p_new < 0 ) p_new <- abs( p_new )
if ( p_new > 1 ) p_new <- 2 - p_new
q0 <- dbinom( W , W+L , p[i-1] )
q1 <- dbinom( W , W+L , p_new )
p[i] <- ifelse( runif(1) < q1/q0 , p_new , p[i-1] )
}
```
Los valores en p son muestras de la distribución posterior:
```r
dens( p , xlim=c(0,1) )
curve( dbeta( x , W+1 , L+1 ) , lty=2 , add=TRUE )
```
