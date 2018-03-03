# Etapa 3: Agrego concepto de características (plata y energía)
Tanto la plata como la energía son primordiales para la cantidad de acciones que se realizan por turno.
En esta etapa no se pueden intercambiar.
Se explica, el primer atributo es la estamina y el segundo es la plata.
El primer personaje tiene mucha estamina, pero logre poca plata, el segundo esta balanceado y el tercero tiene poca estamina pero mucha plata.
La R es la accion de recaudar mientras que la C es campaña.
Hay que tratar de hallar la forma de balancear las cosas

Para que esten balanceados, tengo que ver cuanto tienen que recaudar en 2 turnos
Entonces:
(S = 1, $ = 3) => R(S - 1, $ + 15), C(S - 1, $ - 15)
(S = 2, $ = 2) => R(S - 1, $ + 5), C(S - 1, $ - 15)
(S = 3, $ = 1) => R(S - 1, $ + 3), C(S - 1, $ - 15) 
En este caso cuando hago:
(S = 1, $ = 3) => RC
(S = 2, $ = 2) => RRC
(S = 3, $ = 1) => RRRRRC
Entonces en 2 turnos en todos los casos voy a hacer 1 C y me voy a quedar sin S y sin $
(3, 1) = R -> (2, 3) => R -> (1, 6) => R -> (0, 9)
(2, 2) = R -> (1, 5) => R -> (0, 10)
(1, 3) = R -> (0, 15)

(3, 1) = R -> (2, 12) => R -> (1, 15) => C -> (0, 0)
(2, 2) = R -> (1, 15) => C -> (0, 0)
(1, 3) = C -> (0, 0)