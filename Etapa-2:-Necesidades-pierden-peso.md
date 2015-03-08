# Etapa 2: Necesidades pierden peso

## **Importante:** 
Tienen que haber muchas necesidades, deberian ser la cantidad de necesidades igual al vector generado.

## Algoritmo:
Tengo dos vectores, uno de multiplos y otro de valor de necesidad.
Para calcular el peso por cada vez que hablo de ella se hace lo siguiente.
<pre>
    private void initPesos(final int peso) {
        int value = peso;
        int s = pesos.length;
        if (peso <= s) {
            for (int i = 0; i<s;i++) {
                pesos[i] = 1;
            }
        }
        for (int i = 0; i < s;i++) {
            pesos[i] = value/(s-i);
            value-= pesos[i];
        }
        pesos[s-1]+= pesos[0] - 1;
        pesos[0] = 1;
        for (int i = 1; i<s/2; i++) {
            while((pesos[s-i] - pesos[s-i-1] > pesos[s-i-1] - pesos[i] || pesos[i] - pesos[i-1] > pesos[s-i-1] - pesos[i])
                    && (pesos[s-i] - pesos[s-i-1] > 0 && pesos[i] - pesos[i-1] > 0)) {
                pesos[s-i-1]++;
                pesos[i]--;
            }
        }
    }
</pre>

Basicamente voy separando linealmente la cantidad, siendo las ultimas las mayores.
Ejemplo
para un valor de 31
el array generado será
[1,4,6,9,12]

**Nota:**
Agregar las provincias es trivial, solo hay que multiplicar los turnos por cantidad de provincias.