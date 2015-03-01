# Etapa 2: Necesidades pierden peso

## Algoritmo:
Tengo dos vectores, uno de multiplos y otro de valor de necesidad.
Para calcular el peso por cada vez que hablo de ella se hace lo siguiente.
<pre>
i = 0
Si suma < peso 
--- multiplos[i]++
--- i++
Sino si suma > peso
--- multiplos[i-1]--
--- multiplos[i]++
--- i++
Sino
--- fin
</pre>
Al finalizar
valor[0] = multiplo[0]
valor[i > 0] = valor[i-1] + multiplo[i-1]*multiplo[i]