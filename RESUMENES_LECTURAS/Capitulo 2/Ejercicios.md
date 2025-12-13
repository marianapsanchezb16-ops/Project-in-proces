1. Cuál es la expresión correspondiente a la declaración: "la probabilidad de que llueva el lunes".
==2)Pr (Lluvia | Lunes)==
2. Siguiendo las declaraciones correspondientes a la expresión: "Pr(Lunes | Lluvia)"
==3) La probabilidad de que es lunes, dado que esta lloviendo==
3. Cuál es la expresión correspondiente a la declaración: "la probabilidad de que es lunes, dado que esta lloviendo".
==1)Pr (Lunes | Lluvia)==
4. Bruno de Finetti (1960-1985) dice: "LA PROBABILIDAD NO EXISTE". Queriendo decir que la probabilidad es un mecanismo para describir la incertidumbre desde las perspectiva del observador con conocimiento limitado; carece de realidad objetiva. Siguiendo con el lanzamiento de globo que significa decir "la probabilidad de que haya agua es de 0.7".
RTA: Siguiendo con la afirmación de Finetti quiere decir que hay un 0.7 de incertidumbre de que se presente más agua que tierra.

5. Siguiendo con el ejemplo del lanzamiento del globo. Computa la cuadricula aproximada de la distribución posterior de cada uno de los sets de observaciones. En cada caso, asume un prior uniforme para p. 
1)W,W,W
```r
#Definir cuadricula
p_grid <- seq (from=0, to=1, length.out=20 )
#Crea una rejilla de 20 valores equiespaciados entre 0 y 1.

#Definir el prior
prior <- rep (1, length(p_grid))

#Computar la verosimilitud de cada valor de la cuadricula
likelihood <- dbinom ( 3, size=3, prob=p_grid )
#Siendo 3 el número de observaciones de W. Siendo 3 exitos de 3 ensayos.

#Computa el producto de la verosimilitud y el prior
unstd.posterior <- likelihood * prior

# Estandariza la posterior, asi sumar 1
posterior <- unstd.posterior / sum (unstd.posterior)

#Graficar
plot( p_grid, posterior, type="b",
    xlab="probability of water", ylab="posterior probability")
    mtext("Posterior tras 3 W (prior uniforme)") #Margen a modo de etiqueta
```
2)W,W,W,L
```r
#Definir cuadricula
p_grid <- seq (from=0, to=1, length.out=20 )
#Crea una rejilla de 20 valores equiespaciados entre 0 y 1.

#Definir el prior
prior <- rep (1, length(p_grid))

#Computar la verosimilitud de cada valor de la cuadricula
likelihood <- dbinom ( 3, size=4, prob=p_grid )
#Siendo 3 el número de observaciones de W. Siendo 3 exitos de 4 ensayos.

#Computa el producto de la verosimilitud y el prior
unstd.posterior <- likelihood * prior

# Estandariza la posterior, asi sumar 1
posterior <- unstd.posterior / sum (unstd.posterior)

#Graficar
plot( p_grid, posterior, type="b",
    xlab="probability of water", ylab="posterior probability")
    mtext("Posterior tras 3 W y 1 L(prior uniforme)") #Margen a modo de etiqueta
```

3)L,W,W,L,W,W,W
```r
#Definir cuadricula
p_grid <- seq (0,1, length.out=20 )
#Crea una rejilla de 20 valores equiespaciados entre 0 y 1.

#Definir el prior
prior <- rep (1, length(p_grid))

#Computar la verosimilitud de cada valor de la cuadricula
likelihood <- dbinom ( 5, size=7, prob=p_grid )
#Siendo 3 el número de observaciones de W. Siendo 3 exitos de 3 ensayos.

#Computa el producto de la verosimilitud y el prior
unstd.posterior <- likelihood * prior

# Estandariza la posterior, asi sumar 1
posterior <- unstd.posterior / sum (unstd.posterior)

#Graficar
plot( p_grid, posterior, type="b",
    xlab="probability of water", ylab="posterior probability")
    mtext("Posterior tras 5 W y 2 L(prior uniforme)") #Margen a modo de etiqueta
```
6. Ahora asume un prior para p que es igual a cero cuando p<0.5 y es positivo contante cuando p>0.5.  Computa y grafica la rejilla aproximada de la distribución posterior para cada set de observaciones de antes.
1)W,W,W
```r
#Definir cuadricula
p_grid <- seq (from=0, to=1, length.out=20 )
#Crea una rejilla de 20 valores equiespaciados entre 0 y 1.

# Definir prior: 0 si p < 0.5, constante (1) si p >= 0.5
prior <- ifelse(p_grid < 0.5, 0, 1)

#Computar la verosimilitud de cada valor de la cuadricula
likelihood <- dbinom ( 3, size=3, prob=p_grid )
#Siendo 3 el número de observaciones de W. Siendo 3 exitos de 3 ensayos.

#Computa el producto de la verosimilitud y el prior
unstd.posterior <- likelihood * prior

# Estandariza la posterior, asi sumar 1
posterior <- unstd.posterior / sum (unstd.posterior)

#Graficar
plot( p_grid, posterior, type="b",
    xlab="probability of water", ylab="posterior probability")
    mtext("Posterior tras 3 W (prior no uniforme)") #Margen a modo de etiqueta
```


2)W,W,W,L
```r
#Definir cuadricula
p_grid <- seq (from=0, to=1, length.out=20 )
#Crea una rejilla de 20 valores equiespaciados entre 0 y 1.

# Definir prior: 0 si p < 0.5, constante (1) si p >= 0.5
prior <- ifelse(p_grid < 0.5, 0, 1)

#Computar la verosimilitud de cada valor de la cuadricula
likelihood <- dbinom ( 3, size=4, prob=p_grid )
#Siendo 3 el número de observaciones de W. Siendo 3 exitos de 4 ensayos.

#Computa el producto de la verosimilitud y el prior
unstd.posterior <- likelihood * prior

# Estandariza la posterior, asi sumar 1
posterior <- unstd.posterior / sum (unstd.posterior)

#Graficar
plot( p_grid, posterior, type="b",
    xlab="probability of water", ylab="posterior probability")
    mtext("Posterior tras 3 W y 1 L(prior no uniforme)") #Margen a modo de etiqueta
```


3)L,W,W,L,W,W,W
```r
#Definir cuadricula
p_grid <- seq (0,1, length.out=20 )
#Crea una rejilla de 20 valores equiespaciados entre 0 y 1.

# Definir prior: 0 si p < 0.5, constante (1) si p >= 0.5
prior <- ifelse(p_grid < 0.5, 0, 1)

#Computar la verosimilitud de cada valor de la cuadricula
likelihood <- dbinom ( 5, size=7, prob=p_grid )
#Siendo 3 el número de observaciones de W. Siendo 3 exitos de 3 ensayos.

#Computa el producto de la verosimilitud y el prior
unstd.posterior <- likelihood * prior

# Estandariza la posterior, asi sumar 1
posterior <- unstd.posterior / sum (unstd.posterior)

#Graficar
plot( p_grid, posterior, type="b",
    xlab="probability of water", ylab="posterior probability")
    mtext("Posterior tras 5 W y 2 L(prior no uniforme)") #Margen a modo de etiqueta
```
7. Supongamos que hay dos globos: uno para la Tierra y otro para Marte. El globo terráqueo está cubierto de agua un 70%. El globo terráqueo d e marte es 100% tierra. Uno de los globos de lanza al aire y produce una observación de tierra(land); supongamos que tienen la misma probabilidad de ser lanzados; demuestra que la probabilidad posterior de que el globo sea tierra (Earth), coincida a la probabilidad de ver tierra (land)(Pr(Earth|Land)) es 0.23.
Hay dos globos: E (tierra) y M (marte)
Prior: misma posibilidad -> P(E) = P(M)=0.5
Tierra cubierta de agua 70% :P(land | E)=0.30
Marte es 100% tierra : P(land | M)=1.00
Al lanzar un globo, vemos tierra (land); y queremos Pr(E | land).

Pr(E | land)= Pr(land | E) * Pr(E) / Pr(land)
Pr(land)= Pr(land | E)* Pr(E)+Pr(land | M)* Pr(M)

Pr(land | E)* Pr(E)= 0.30* 0.5=0.15
Pr(land)= 0.30 * 0.5 + 1.00 * 0.5 =0.15 + 0.50 =0.65
Pr(E | land)= 0.15/0.65 = 3/13= ~0.2307

La probabilidad de que sea tierra (earth) baja de 0.5 a ~0.23 

9. Supongamos una baraja de 3 cartas. Cada carta tiene dos caras y cada cara puede ser negra o blanca. Una carta tiene dos caras negras; la segunda tiene una cara negra y una blanca; la tercera tiene dos caras blancas. Ahora todas las cartas se colocan en una bolsa, saca una y la coloca sobre la mesa. Esta muestra una cara negra hacia arriba, sin saber la cara de abajo. Utilice el método de conteo para las maneras en que cada carta podría producir los datos observados.
Como las 3 caras son igualmente favorables, la probabilidad de que la carta sea proporcional al número de caras favorables de esa carta:
P (D | A)-> P(Carta BB | cara arriba B)=1
P (D | B)-> P(Carta BW | cara arriba B)=1/2
P (D | C)-> P(Carta WW | cara arriba B)=0

La probabilidad de la evidencia  P(D)
P(D)-> P (D | A)* P(A) +  P (D | B)* P(B) + P (D | C)* P(C)= 1* 1/3 + 1/2* 1/3 +0
P(D)=1/2

La formula seria:
P(Carta | D)= P(D | Carta)* P(Carta)/ P(D)

Carta A:
P(A | D)= P(D | A)* P(A)/ P(D)= 1* 1/3 / 1/2=2/3 -> ~0.6667
Probabilidad de que la cara sea negra dado que la de arriba sea negra=2/3
Carta B:
P(B | D)= P(D | B)* P(B)/ P(D)= 1/2* 1/3 / 1/2= 1/3 -> ~0.3333
Probabilidad de que la cara sea negra dado que la de arriba sea negra=1/3, aunque seria 0 ya que se observo la cara negra en la parte superior la de abajo seria blanca.
Carta C:
P(C | D)= P(D | C)* P(C)/ P(D)=0

 10. Ahora supongamos 4 cartas BB, BW, WW, BB. De nuevo suponga que saca una y cae boca arriba negra.
==RTA==
Cada carta tiene 2 caras y hay 4 -> 4 x2 =8
Carta A (BB): 2 caras negras
Carta D(BB): 2 caras negras
Carta B(BW): 1 caras negras
Carta C(WW): 0 caras negras
Caras negras de es 2+2+1+0=5 de 8 caras 

La probabilidad de la carta es :
P (A)-> P(Carta BB | cara arriba B)=2/5 =0.4
P (D)-> P(Carta BB | cara arriba B)=2/5
P (B)-> P(Carta BW | cara arriba B)=1/5=0.2
P (C)-> P(Carta WW | cara arriba B)=0
La probabilidad de que la carta sea alguna de dos caras BB = 0.4 + 0.4=0.8=4/5

11. Imagine que la tinta negra es pesada, por lo que las cartas con lados negros son más pesadas que las blancas. Siendo menos probable sacar una carta con lados negros. Suponga tres cartas BB, BW, WW. Después de varios intentos se concluye que por cada carta BB de la bolsa, hay 2 formas de sacar BW y tres formas de sacar WW. Demuestre que la probabilidad de que el otro lado sea negro es ahora de 0.5.
Carta A (BB)= 1/ 1+2+3=1/6
Carta B (BW)= 2/6 = 1/3
Carta C (WW)= 3/6 = 1/2

Probabilidad de ver cara negra
P (D | A)-> P(Carta BB | cara arriba B)=1
P (D | B)-> P(Carta BW | cara arriba B)=1/2
P (D | C)-> P(Carta WW | cara arriba B)=0

Se usa la ley de probabilidad total, es una regla que permite calcular la probabilidad de un evento A sumadas las probabilidades de que ocurra A
P(D) = 1* 1/6 + 1/2 * 1/3 + 0* 1/2= 2/6 = 1/3

Probabilidad posterior:
P(A|D)= P(A | D)= P(D | A)* P(A)/ P(D)= 1* 1/6 / 1/3=1/2 -> 0.5
P(B | D)= P(D | B)* P(B)/ P(D)= 1/2* 1/3 / 1/3= 1/2 -> 0.5
P(C | D)= P(D | C)* P(C)/ P(D)=0

12. Supongamos de nuevo el problemas de la carta original con una sola que muestra negro boca arriba, antes de mirarla sacamos otra carta y cae blanca boca arriba. Demuestre que la probabilidad ahora de que el otro lado sea negro es de 0.75. Contando las formas de ver cada observación, para cada posible carta.
Probabilidad de ver cara negra
P (D | A)-> P(Carta BB | cara arriba B)=1
P (D | B)-> P(Carta BW | cara arriba B)=1/2
P (D | C)-> P(Carta WW | cara arriba B)=0

Para la primera extracción hay 3 cartas con 2 caras posibles (A, B) 3* 2 =6
Para la segunda extracción hay 2 cartas con 2 caras posibles 2* 2=4
Así serian 6* 4=24 resultados igualmente probables

- Conteo según la primera observación
Carta A (BB):
Tiene 2 caras negras
Quedan las cartas BW y WW
Quedando 3 caras blancas posibles para la segunda extracción; siendo las combinaciones de elementos con la primera = 2* 3=6

Carta B (WB):
Tiene 1 cara negra
Quedan las cartas BB y WW
Quedando 2 caras blancas posibles para la segunda extracción; siendo las combinaciones de elementos con la primera = 1* 2=2

Carta C (WW):
Tiene 0 caras negras
Quedan las cartas BW y BB
Quedando 1 caras blancas posibles para la segunda extracción; siendo las combinaciones de elementos con la primera = 0* 1=0

Sumando 6+2+0=8 resultados de sacar la primera observación negra y la segunda blanca

Da esos 8 los que corresponden a que la otra cara la primera sea negra:
P(D| Primera carta negra y segunda blanca)= 6/8 =3/4=0.75

13. Supongamos que hay dos especies de oso panda, igual de comunes y viven en los mismos lugares, con la misma apariencia y alimentación, pero difieren en el tamaño de las familias. La especie A da a luz a gemelos el 10% de las veces y la especie B da a luz a gemelos el 20% de las veces.
Siguiendo con que ahora se esta gestionando con un programa de cría de pandas , se tiene una nueva panda hembra que da a luz a gemelos, cuál es la probabilidad de que su proximo nacimiento sean gemelos?

Especie (A) ->10% gemelos
          ->90% únicos

Especie (B) -> 20% gemelos
           ->80% únicos

P(G)=P(G∣A)P(A) + P(G∣B)P(B)=0.10×0.5+0.20×0.5=0.15
Probabilidad de cada especie:
P(A∣G)=P(G∣A)* P(A)/ P(G)​=0.10×0.5/0.15​=1/3​≈0.3333.
P(B∣G)=P(G∣B)* P(B)/ P(G)​=0.20×0.5/0.15​=2/3​≈0.666..7
La probabilidad de gemelos en el siguiente 
P(g​∣G)=P(A∣G)* P(G∣A)+P(B∣G)* P(G∣B)=1/3​×0.10+2/3×0.20= 1/6≈0.1667

14. Probabilidad de que el panda que tenemos sea la especie A, asumiendo que observamos el primer parto que fueron gemelos.
P(A∣G)=P(G∣A)* P(A)/ P(G)​=0.10×0.5/0.15​=1/3​≈0.3333.


15. ==Continuando con el problema, ahora supón que la misma panda tiene un segundo nacimiento y no son gemelos, calcula probabilidad de que sea la especie A.==
Continuando con las probabilidades posteriores P(A)=1/3, P(B)=2/3
Actualizamos la probabilidad con P(U):
P(A|G)* P(U|A)=1/3* 0.9=0.3
P(B|G)* P(U|B)=2/3* 0.8=0.533
Al sumar 0.3 + 0.5333 =0.8333
Tendra esto algo que ver con la independencia de eventos?


16. Supón que aparece un veterinaria con una prueba genética, que puede identificar la especie. 
- La probabilidad de que identifique correctamente la especie A es de 0.8
- La probabilidad de que identifique correctamente la especie B es de 0.65

Al administrarla dice que la prueba es positiva para la especie A. Primer calculo ignorando el primer nacimiento cual seria la probabilidad que sea la especie A, el segundo teniendo en cuenta el primer nacimiento.

- P(+|A)=0.80 
- P(-|B)=0.65 
P(+|B)=1-0.65= 0.35 (falso positivo para A si es B)
IGNORANDO EL PRIMER PARTO
P(A|+)= P(+|A)* P(A) / P(+)
P(+)= P(+|A) * P(A) + P(+|B)* P(B) = 0.80* 0.5 +0.35 * 0.5= 0.575

P(A|+)=0.80* 0.5 / 0.575 =~0.6956

TENIENDO ENCUENTA EL PRIMER PARTO


