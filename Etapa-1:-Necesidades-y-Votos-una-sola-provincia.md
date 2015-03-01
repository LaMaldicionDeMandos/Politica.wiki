# Etapa 1: Necesidades, Votantes y votos,  una sola provincia

## Necesidades
Las Necesidades tienen una prioridad, dependiendo de la cantiad de turnos, esta influye en la cantidad de votos que se gana.

El peso de la necesidad determina cuantos votantes se van a ganar si se Político habla de eso en las campañas.

Ej: Si tengo la necesidad A con un peso 10, y la necesidad B con un peso 20, entonces la necesidad A va a ganar la mitad de votantes que B.

## Votantes
Cada politico tiene Votantes Fanaticos y Comunes, los cuales siguen los siguientes estados.
* **Fanatico:**
Puede pasar a Votante comun si otro politico habla de una necesidad.
* **Votante Comun:**
Puede pasar a Fanatico cuando el politico habla de una necesidad, en cambio puede pasar a Indeciso si otro politico lo hace.
* **Indeciso:**
Puede pasar a votante comun si un politico habla de una necesidad.

## Votos
Los votos que se ganan o pierden son como sigue:
* **Votos Comunes:** Al iniciar es el 10% del total de botantes, este porcentaje se divide por la cantidad de Politicos, los votos que se ganan, los pierden los indecisos.
* **Votos Fanaticos:** Al iniciar son un 20% de los votos comunes, los votos que se ganan se pierden de los votos comunes.

Cada vez que un politico habla, se gana un porcentaje de votos, tanto de comunes como fanaticos

Cada vez que otro politico habla, se pierde un porncetaje, pero dividido por la cantidad de politicos menos uno, o sea, el otro politico puede sacarte votantes, comunes, y fanaticos, aunque los fanaticos se vuelven votantes comunes.

## Valores
Se toman como valores:
* Poblacion: 300000
* Turnos: 20
* Provincias: 1
* Necesidades: 5
* Politicos: 3
* Votantes iniciales: 25% de 1/3, el "1/3" es por la cantidad de politicos.
* Votantes fanaticos: 5% de 1/3.
* Porcentaje de ganancia 1%, esto es el valor por el que se multiplica el peso de la necesidad, por ejemplo, si la necesidad es de 5, la ganancia será un 5%, de los indecisos para ganar votantes comunes y un 5% de los votantes comunes, para ganar fanaticos. 

**Nota:**
La cantidad de turnos es indiferente.
