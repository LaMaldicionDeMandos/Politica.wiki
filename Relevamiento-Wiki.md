# Atributos de los candidatos
**Nota:** A Partido A, B Partido B, I Independientes

* **Carisma:** Incrementa la eficacia de **Discursos** y **Anuncios**
* **Apariencia:** Incrementa la eficacia de **Entrevistas** 
* **Credibilidad:** Incrementa la eficacia de **Tus anuncios negativos** y decrementa la eficacia de los **Anuncios negativos de los rivales**
* **Experiencia:** Incrementa la posibilidad de **Ganar aprobación** y baja el costo de **Tu Home**
* **Inteligencia:** Incrementa las **respuestas válidas en una entrevista** 
* **Aprobación de los Medios:** Determina cuanto le gustás a los medios, influye mucho en **los votantes independientes**
* **Aprobación de las minorias:** Incrementa la cantidad de **Conciencia** generadas por los HQ, en areas con una gran población minoritaria
* **Religión:** Incrementa la cantidad de **Conciencia* generada por los HQ, en areas con una gran población religiosa
* **Fondeo:** Determina cuanto **Dinero** puede obtener tu candidato en los **Fondeos**
* **Energía:** Determina cuantas acciones podes hacer por turno

|Atributo|A|B|I|
|--------|-|-|--|
|Apariencia|8|2|18|
|Carisma|15|8|30|
|Credibilidad|16|20|50|
|Experiencia|6|6|6|
|Inteligencia|5|5|5|
|Aprobación mediatica|40|-10|12|
|Aprobación de las minorias|60|5|35|
|Aprobación mediatica|40|-10|12|
|Religiosidad|4|9|6|

# Discursos
Está fuertemente relacionado con la inclinación de los votantes y la importancia de la problemática, ademas incrementa la conciencia.

Consume mucha energia, pero no requiere dinero, por lo que es una buena estrategia para los que tienen poca plata.
Se ganan muchos votantes independientes.

# Fondeo
Cada vez que se hace fondeo en una provincia, se recibe menos dinero (no ir siempre a la misma provincia)
La capacidad de conseguir fondeos del candidato favorece a mayores fondeos.
Se tiene en cuenta para el fondeo, que tan bien conocido es el candidato y que tan odiado es. Es decir que la conciencie afecta, para aumentar la conciencia se pueden colocar sedes y anuncios.

# Problemáticas 
Cada problematica tiene dos valores base.
* **Importancia:** Lo portante que es para cada parte.
* **Posición:** Determina si el partido opone, favorece o es indiferente al tema.

Los dos valores se multiplican para representar un solo valor

### Ejemplos:
* **Aborto Legal:** 

|Partido|Importancia|Posición|
|-------|-----------|--------|
|A|4|4|
|B|4|-4|
|I|4|2|

* **Reducción de Deficit:** 

|Partido|Importancia|Posición|
|-------|-----------|--------|
|A|2|2|
|B|2|4|
|I|2|4|


# Operadores políticos
Los operadores se contratan con plata, los operativos pueden ser para favorecer en tu campaña, o para atacar a la campaña de los opositores.

## Operativos
### Veneficiarios
|Operador|Descripción|Efecto|Afecta|
|--------|-----------|------|------|
|Gurú de la publicidad|Estableció conexiones con los medios de publicidad.|Disminuye los costos de mantenimiento de su publicidad en el estado de destino en un 75%.|Provincia|
|Consultor|Un profesional en todos los sentidos de la palabra, el Consultor tiene el cerebro, la experiencia y las conexiones para sacar el nombre de un candidato a las calles. |Aumenta tu conciencia en un + 4% por semana en la provincia objetivo.|Provincia|
|Asesor de Aspecto|Un consultor de moda se centra en lo que es importante: el lienzo del cuerpo. Cada día es una oportunidad para que un candidato use algo impresionante para atraer a la demografía superficial que se preocupa por tales asuntos.|Apariencia +10 puntos. Los anuncios se vuelven más efectivos.|Bonificación permanente|
|Escritor de Discursos|Cada sílaba hablada por un candidato es analizada, desglosada y pisada por expertos políticos. El escritor de discursos asegura que un candidato está transmitiendo el mensaje adecuado a los votantes de todo el mundo, con la cantidad justa de narrativa personal conmovedora.|Carisma +10 puntos. Los discursos se hacen más efectivos.|Bonificación permanente|
|Spin Doctor|Siempre capaz de encontrar lo bueno en una situación, incluso los realmente asquerosos y malos, el Spin Doctor pulirá la reputación de un candidato como candidato. Cualquiera que sea la provincia de destino en el que reside el Spin Doctor verá un aumento de las calificaciones del 15%.|Aumenta tus calificaciones de emisión en un 15% en la provincia objetivo de destino.|Provincia|
|Asesor de relaciones públicas|Los medios de comunicación son una institución viciosa que salta sobre los errores de cualquier candidato desfavorable como un león en un pedazo de carne cruda. El Consultor de relaciones públicas vive y respira control de daños, y asegura que cada interacción con los medios beneficie la campaña de un candidato.|Media Bias +10 puntos. Las entrevistas se vuelven más efectivas.|Bonificación permanente|

### Veneficiarios
|Operador|Descripción|Efecto|Afecta|
|--------|-----------|------|------|
|Fixer|Han surgido rumores de que el Fixer ha prometido apoyo. Se sabe que The Fixer utiliza su propia marca de "persuasión constructiva" en individuos que actúan en contra de sus amigos políticos. Esperemos que un candidato pueda mantener a este nuevo y poderoso compadre fuera de problemas.|Elimina uno de los operativos políticos del oponente. Desaparece con el uso.|Operativo del contrario|
|Intimador|El Intimidator derribará los letreros de la campaña, ejercerá presión sobre las estaciones, disminuirá la conciencia y mantendrá a las personas alejadas de las urnas mediante una variedad de técnicas poco inteligentes. También usará técnicas por todo lo alto cuando sea necesario.|Reduce la conciencia del oponente en un porcentaje establecido por semana en el estado objetivo.|Provincia|
|Desprestigiador|The Smear Merchant es rápido en el sorteo con bromas y bromas a tiempo. Al unirse a la Campaña Electoral candidata, el Comerciante de Smear atacará a su oponente con libros y escritos cómicos, cada uno lleno hasta el tope con comentarios de cortes, reduciendo las calificaciones del oponente.|Reduce la calificación de la problematica del oponente en un 15%|Provincia|


## Activistas
Pueden aparecer al azar en el mapa. Aparecen en cualquier provincia, y el primer candidato que llegue es el que lo va a poder usar.
**Nota Importante:** Si el icono del activista es amarillo, puede estar buscando ayuda o arruinar tu campaña.
Si el activista tiene el color Verde, es bueno para tu camapaña, pero si es rojo, es dañino.

|Operador|Descripción|Efecto|Afecta|
|--------|-----------|------|------|
|Animadora|Un ayudante alegre y, probablemente no coincidentemente, muy atractivo se ha unido al equipo de un candidato. Los expertos predicen que la animadora duplicará la concientización en cualquier estado objetivo dado ganado a través de anuncios, visitas o campañas.|Duplica todas las ganancias de Conciencia en el estado objetivo.|Provincia|
|Definidor|El Definidor se ha unido a los equipos con un candidato, prometiendo asegurarse de que la explicación del candidato esté en el mensaje. Se asegurará de disminuir las calificaciones de la problematica del oponente del candidato (en el la provincia objetivo en el que se encuentra) en%.|Decrementa las calificaciones de la problematica del oponente en la provincia|Provincia|
|Objetante|Un loco, desagradable y muy ligeramente ofensivo Heckler se ha unido a las filas del Equipo de Elecciones de un candidato, cuyo oponente ahora tendrá que trabajar el doble de duro en el estado objetivo en el que Heckler está entrometiéndose. Felicitaciones a un candidato por este afortunado hallazgo.|Duplica los costos de resistencia para el oponente en la provincia objetivo.|Provincia|
|Amigo de la Farandula|Tomando un rápido respiro del foco en el estrellato de Hollywood, una estrella de cine aclamada por la crítica ha programado las próximas semanas para respaldar a un candidato. Dispuesto a mudarse a cualquier estado objetivo que se considere necesario, este nuevo activo para un candidato El Equipo de Elecciones aumentará la conciencia de su amigo político desde hace mucho tiempo semanalmente.|Aumenta la conciencia en una provincia en un + 3% por semana.|Provincia|
|Consultor harto|Un Consultor harto se ha unido al equipo. Uno podría preguntarse por qué el candidato querría la ayuda de un cínico (el Consultor harto elimina el 10% de todos los ratings en esta provincia objetivo), pero un candidato insiste: "Creo que el Consultor harto podría ser útil ... una vez que se ocupa de sus problemas ". La mayoría de los expertos son muy escépticos. El Consultor harto permanece en la provincia objetivo en la que lo encontraste.|Reduce los ratings en un 10% en el estado objetivo. Permanece en la provincia objetivo de forma permanente.|Provincia|
|Kook|Cuando no esté haciendo documentales o escribiendo libros, el Kook nacional ahora ayudará a ayudar a la población a tomar mejores decisiones. ¿Esto ayudará a la campaña de un candidato? ¿O exactamente lo contrario? Cualquiera que sea el resultado, el Kook va a agitar las cosas en la provincia objetivo en la que se encuentra.|Modifica su puntaje político en todos los temas en la provincia objetivo.|Provincia, permanente|
|Demanda Judicial|Qué lástima; Tan pronto como un candidato llegó a la provincia objetivo a principios de esta semana, el candidato recibió una dura demanda.|Drena $ de tus reservas.|Una sola vez en la provincia|
|Media Darling|¡Sonríe para la cámara! ¡Más fuerte! ¡Más bonita! Un Media Darling se ha aliado con un candidato en esta elección, ayudando a la aspirante a presidenta en la provincia objetivo en la que se encuentra al elevar todos los ratings en un 10%. Una vez colocada, se pone cómoda y no puede ser movida.|Aumenta todos los ratings de candidatos propios en el estado objetivo.|Provincia, permanente|
|Millonario|Un viejo hombre de dinero se ha ofrecido para apoyar a un candidato, ayudando al candidato a conectarse con sus amigos ricos y ricos en cualquier provincia objetivo en el que haya publicado.|Aumenta el potencial de recaudación de fondos en la provincia objetivo en un 25%.|Provincia|
|Director de Cine|Un director de cine decidió dedicarse a los barrios marginales por un tiempo en el mundo de la publicidad política, y se unió al equipo de un candidato, reduciendo los costos de producción de publicidad a la mitad donde quiera que esté.|Reduce a la mitad el costo de la creación de anuncios en la provincia de destino para usted.|Provincia|