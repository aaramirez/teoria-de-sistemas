---
titulo: "Demoras y oscilación: la ducha, el juego de la cerveza y el efecto látigo"
curso: "Teoría de sistemas: pensar la empresa como un sistema"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Demoras y oscilación: la ducha, el juego de la cerveza y el efecto látigo

*El jueves 8 de abril de 2027, quinta sesión del taller, el comité mira un gráfico que parece contar dos historias distintas: en septiembre de 2026 faltó Pasta corta y en enero de 2027 sobran 26.000 cajas con fecha corta. Este capítulo muestra que es la misma historia. Con una ducha, el juego de la cerveza del MIT y una cadena de cuatro eslabones se ve cómo una demora dentro de un ciclo de equilibrio convierte la corrección en oscilación, cómo la variación crece de la góndola a la fábrica y qué se puede hacer para amortiguarla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html.

Es el **jueves 8 de abril de 2027**, de 8:00 a 10:00, en la sala del comité de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados (todos los datos del curso son sintéticos). Es la quinta sesión del taller que **Inés Benavides** y **Daniela Ortiz** conducen para que el comité de dirección «deje de buscar culpables y empiece a ver estructuras». En la sesión anterior el comité vio cómo la tienda en línea crecía hasta el límite de su reparto, con un freno que tardaba semanas en notarse (el [capítulo anterior](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html)). Hoy toca mirar con lupa esa palabra: la **demora**.

**Federico Lagos**, de operaciones, trae el inventario de **Pasta corta** (el producto P04) del centro de distribución. Son dos gráficos en una sola pantalla y el comité los lee como si fueran de empresas distintas. A la izquierda, **septiembre de 2026**: un quiebre de stock. A la derecha, **enero de 2027**: 26.000 cajas en el almacén, el equivalente a **5,4 semanas** de venta, con un objetivo de 9.600 cajas (dos semanas). Parte del producto tiene fecha corta.

La historia la conocen todos y cada uno la cuenta con un culpable. Entre el 10 y el 23 de agosto la línea de pastas estuvo parada; la demanda de Pasta corta es de unas 4.800 cajas por semana, así que dejaron de producirse unas **9.600 cajas**. Hubo quiebre en septiembre. Las cadenas y los distribuidores, asustados, pidieron más de lo que necesitaban para asegurarse. Planeación leyó esos pedidos como demanda real y subió el plan de producción **50 % durante ocho semanas**. En diciembre los pedidos se desplomaron. «Nos equivocamos al subir el plan», dice el jefe de planeación de la demanda. «Nosotros solo pedimos lo que creímos que nos iba a tocar», le han dicho los distribuidores a Federico. **Valeria Saavedra**, de finanzas, mira el inventario de fecha corta y no dice nada.

Daniela no busca al culpable. Hace una pregunta: «¿Cuánto tarda una cosa en llegar desde que alguien decide pedirla?». La decisión de la sesión es concreta: **Ricardo Benavides**, el director general, fija una regla provisional para Planeación, **ningún cambio del plan de producción de más del 20 % de una sola vez**; si hace falta más, se sube en dos pasos con una semana de espera en el medio. La regla es un parche honesto: la estructura de fondo se rediseña más adelante, con la información compartida del [capítulo 11](https://aaramirez.github.io/teoria-de-sistemas/11-sistema-viable.html) y las palancas del [capítulo 15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html). Este capítulo explica por qué la regla tiene sentido.

## La ducha: corregir de más cuando la respuesta tarda

> **Imagínalo así.** Una ducha con el calentador lejos. Quieres el agua a 38 °C. Abres la llave del agua caliente y sale fría; la giras más. Sigue fría; la giras más. De pronto llega el agua que pediste hace diez segundos, y te quema. Giras hacia el frío con prisa y unos segundos después sale helada. Terminas bailando entre el frío y el calor. Nadie aquí es torpe: **el agua tarda en llegar y tú corriges como si ya hubiera llegado**.

En el capítulo anterior un ciclo de equilibrio se acercaba a su meta cada vez más despacio. La ducha tiene el mismo ciclo: la meta son 38 °C, la brecha es la diferencia entre lo que quieres y lo que sientes, y la corrección es el giro de la llave. Lo nuevo es que entre la corrección y su efecto hay una **demora** (*delay*): el tiempo que pasa entre una acción y el momento en que se ve su resultado. En el diagrama, una demora se marca con **dos rayas cruzadas** sobre la flecha.

*Diagrama: **La ducha: el mismo ciclo de equilibrio, con demora.** A la izquierda, el ciclo: la temperatura que sientes se resta de la meta de 38 °C y da la brecha (signo «−»); la brecha mueve la llave («+»); y la llave cambia la temperatura que sientes («+»), con dos rayas cruzadas sobre esa flecha, la demora de unos segundos. En el centro, una **B**. A la derecha, dos curvas con la misma demora: quien corrige suave sube a la meta y se queda; quien corrige fuerte se pasa, se enfría de más, se pasa hacia el otro lado y oscila. Para leerla, compara las dos curvas con la meta.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html#06-diagrama-1))

La explicación es corta. Con una demora, **la brecha que ves ya no es la que hay**: lo que sientes ahora es el resultado de lo que giraste hace unos segundos, y lo que giras ahora se verá después. Cuando el agua sigue fría, te parece que la corrección no funcionó y la repites, pero la corrección anterior aún está en camino. Cuando por fin llega todo junto, te pasaste. El ciclo no cambió de tipo: sigue siendo de equilibrio y sigue buscando su meta. Pero ahora **corrige tarde y de más**, y por eso **oscila**: pasa por encima de la meta, por debajo, por encima.

Hay dos palancas, y el laboratorio deja moverlas por separado:

- **La demora.** Cuanto más tarda el agua en llegar, más fácil es pasarse. Con una demora de un segundo casi cualquier forma de corregir funciona; con cinco, solo la más suave.
- **Qué tan fuerte se corrige.** Una corrección suave llega más despacio, pero llega. Una fuerte llega rápido, se pasa y puede no calmarse nunca.

Las dos están ligadas, y esa es la idea que importa: **cuanto más larga la demora, más suave hay que corregir**. En el modelo del laboratorio, con una demora de un segundo se puede corregir con una fuerza de hasta 1,0 y el sistema se calma; con tres segundos el límite baja a 0,45, y con cinco a 0,28. Pasado ese límite, cada pasada es mayor que la anterior. Y un vaivén completo dura varias veces la demora (en la ducha, de cuatro a cinco veces), de modo que una demora de tres meses produce ciclos de más de un año: tan lentos que quien los vive no los reconoce como un ritmo, y los toma por «mala suerte» o por «mala temporada».

> **Laboratorio interactivo: La ducha**
>
> Quieres el agua a 38 °C y partes de 26 °C. Mueve qué tan fuerte corriges la llave y cuánto tarda el agua en llegar, y mira la temperatura durante un minuto. Prueba las cuatro combinaciones de arriba (paciente o impaciente, con poca o mucha demora) y el botón que reproduce la ducha segundo a segundo. Fíjate en el límite que la lectura calcula para cada demora: es el punto desde el que corregir más fuerte deja de calmarse.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html#06-lab-1

El resultado que más sorprende es el de **la corrección fuerte con mucha demora**: nadie hace nada mal, pero el sistema no se calma. La oscilación no viene del carácter de quien gira la llave. Viene de la **estructura**: un ciclo de equilibrio, una demora y una corrección fuerte. Cambiar a quien gira la llave no cambia la estructura. Es el mismo mensaje del [capítulo 1](https://aaramirez.github.io/teoria-de-sistemas/01-que-es-un-sistema.html), esta vez con una gráfica.

### Práctica (en el navegador): Corregir un inventario con demora en una hoja de cálculo

Abre una hoja de cálculo gratuita (Google Sheets, Excel en línea o LibreOffice) y arma el inventario de Pasta corta con una regla de corrección y dos semanas de demora de material. En A1 a D1 escribe los títulos «Semana», «Pedido», «Llega» e «Inventario», y en F1 escribe `k` y en G1 el valor `0,25` (con punto si tu hoja está en inglés). En la fila 2 (semana 0) pon 4800 en B2, 4800 en C2 y 0 en D2: el inventario tras la parada. En la fila 3 pon `=MAX(0;4800+$G$1*(9600-D2))` en B3, 4800 en C3 y `=D2+C3-4800` en D3. En la fila 4 copia B3 y D3, y pon `=B2` en C4. Copia la fila 4 hacia abajo hasta la semana 30 (fila 32) y haz una gráfica de líneas con la columna D. La hoja dice: «cada semana pido lo que se vende (4.800) más una fracción `k` de lo que falta para el objetivo de 9.600, y lo pedido llega dos semanas después». Si tu hoja separa los argumentos con coma, escribe `=MAX(0,4800+$G$1*(9600-D2))`.

**Qué observar:** con `k` = 0,25 el inventario sube a unas 10.950 cajas hacia la semana 9, se pasa un poco del objetivo y se acerca a 9.600 hacia la semana 30. Cambia G1 a 0,8 y mira la gráfica: el inventario sube a unas 24.600 cajas, cae casi a cero y vuelve a subir a unas 22.500, sin calmarse. Es el mismo ciclo y la misma demora de dos semanas: solo cambió qué tan fuerte se corrige. Prueba valores entre 0,25 y 0,8 y busca desde dónde deja de calmarse: con dos semanas de demora el límite es cerca de 0,62, la misma cuenta que muestra la lectura del laboratorio de la ducha.

## Tipos de demora: de información, de material y de percepción

Ninguna demora es igual a otra, y distinguirlas sirve porque cada tipo se ataca de manera distinta. En una empresa casi siempre hay tres, y las tres están en el inventario de Pasta corta.

*Diagrama: **Tres lugares donde puede haber una demora.** El ciclo de equilibrio del inventario de Pasta corta tiene cuatro variables en círculo: el inventario real del centro de distribución, el inventario que se ve en el informe, la brecha contra el objetivo de 9.600 cajas y la orden de producción y despacho. Tres flechas llevan dos rayas cruzadas, y cada una tiene su nota: arriba, de la realidad al informe, la demora de información (el informe sale el lunes con datos del viernes); abajo, de la brecha a la orden, la de percepción y decisión (esperar dos semanas de quiebre antes de creerlo y decidir); a la izquierda, de la orden al inventario real, la de material (producir y despachar tarda unas dos semanas). La flecha de la derecha, del informe a la brecha, no lleva demora. Para leerla, recorre el círculo y cuenta cuánto tiempo suman las tres demoras.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html#06-diagrama-2))

- **Demora de información** (*information delay*): el dato llega tarde. Lo que el tablero muestra es la foto de hace unos días o semanas, no el estado de hoy. Un informe mensual de inventario es una demora de información de hasta un mes; una predicción de ventas basada en promedios de varios meses tiene la demora de esos meses.
- **Demora de material** (*material delay*): la cosa física tarda. Producir, empacar, transportar, recibir. En la cadena de Pasta corta, cada tramo tiene unas **dos semanas** entre que alguien pide y que el producto llega. Es la demora más fácil de ver, porque se puede tocar, y por eso suele ser la única que se discute.
- **Demora de percepción y decisión** (*perception delay*): tardamos en darnos cuenta y en decidir. Se necesitan varias señales para creer que un cambio es real y no ruido, y después hay que reunir a quienes deciden. Planeación esperó dos semanas de quiebre antes de reaccionar, y cuando reaccionó fue con fuerza, para compensar la espera.

Hay una cuarta, menos visible, que el [capítulo 4](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html) ya anticipó: la **inercia de las existencias**. Una reputación, la confianza en un equipo o la experiencia acumulada tardan meses en llenarse y en vaciarse, y por eso un cambio en lo que se hace tarda en aparecer en lo que se logra.

Una tabla resume cómo se ve cada demora en Alimentos Ejemplo y qué sirve para acortarla.

| Tipo de demora | Cómo se ve en Alimentos Ejemplo | Qué la acorta |
|---|---|---|
| **De información** | El informe de inventario sale el lunes con datos del viernes; planeación no ve las ventas en caja de las cadenas, solo sus pedidos | Datos más frecuentes: la venta en caja de las cadenas por **EDI** (*Electronic Data Interchange*, el intercambio electrónico de datos entre empresas; capítulo [13](https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html)) |
| **De material** | Producir y despachar Pasta corta tarda unas dos semanas; contratar a una persona de planta, unos tres meses | Producir en lotes más chicos y más seguido; procesos de selección más cortos |
| **De percepción y decisión** | Planeación esperó dos semanas de quiebre para subir el plan; el comité mira los indicadores una vez al mes | Alertas automáticas; reglas claras de cuándo y cuánto cambiar |
| **De inercia** | La confianza de una cadena en el servicio se gana en meses y se pierde en semanas | No hay atajo: se planifica con ella y se la protege |

Hay una consecuencia práctica que vale para toda la cadena: **las demoras de las tres clases se suman**. Si la información llega con dos semanas de atraso, la decisión se toma una semana después y el material tarda dos semanas en llegar, entre que algo pasa y que su corrección se nota en el almacén hay unas cinco semanas. Para un ciclo que corrige cada semana, cinco semanas son cinco correcciones hechas sin ver el efecto de ninguna.

## El juego de la cerveza del MIT

La ducha es un ciclo con una persona. ¿Qué pasa cuando el ciclo cruza varias personas, cada una con su demora? Para responderlo, el grupo de **Jay Forrester** en la Escuela Sloan del MIT, que fundó la **dinámica de sistemas** (*system dynamics*), creó a comienzos de los años sesenta un juego de mesa que hoy se conoce como el **juego de la cerveza** (*beer distribution game*). Forrester había descrito esos problemas en su libro *Industrial Dynamics* (1961), y el juego los hace vivir.

Las reglas son simples. Cuatro personas representan los cuatro eslabones de una cadena de cerveza: el minorista, el mayorista, el distribuidor y la fábrica. Cada semana, cada eslabón recibe un pedido del eslabón de abajo, mira su inventario, despacha lo que puede y decide cuánto pedir al de arriba. Los pedidos tardan en llegar hacia arriba y las cajas, en llegar hacia abajo (en la versión clásica, dos semanas para cada cosa), y los jugadores **no pueden hablar entre sí**. Gana quien tiene menos costo: se paga por cada caja que está parada en inventario y por cada caja que se debe al cliente.

La demanda del consumidor es lo más aburrido del mundo: **sube una sola vez, de 4 cajas por semana a 8, y se queda en 8**. Es todo el «evento» que el juego tiene. Y, sin embargo, juego tras juego, el resultado se parece: en el minorista, el pedido salta un poco por encima de 8; en el mayorista, bastante más; en el distribuidor, mucho más; y en la fábrica, a veces una fila de pedidos enormes seguida de semanas de pedidos casi nulos. Casi todos los equipos terminan con faltantes graves en algún momento, y poco después con montañas de inventario.

John Sterman, también del MIT, estudió esas partidas con grupos de jugadores, entre ellos directivos y estudiantes, y publicó los resultados en 1989. Lo que encontró es lo que más enseña: **los jugadores no eran torpes y aun así producían oscilaciones**. Lo que fallaba era un hábito de razonamiento: ignoraban lo que **ya habían pedido y todavía no llegaba** (el inventario «en camino», que en el juego se llama la línea de suministro). Veían un faltante y pedían más; el faltante seguía porque los pedidos no habían llegado, y pedían más; cuando todo llegaba junto, tenían exceso. Es la ducha, con una cadena entera.

Hay dos lecciones del juego que se citan siempre:

1. **La estructura produce el comportamiento.** Cambia a los jugadores y el patrón vuelve. Los participantes lo viven como mala suerte o como culpa de otro eslabón («los de arriba no entregan», «los de abajo piden cosas absurdas»), y casi nunca como producto del sistema que construyeron entre todos.
2. **La variación crece de abajo hacia arriba.** Una demanda estable del consumidor se convierte en una demanda inestable para la fábrica. Ese fenómeno tiene nombre propio en la logística.

## El efecto látigo en la cadena de suministro

Un látigo se mueve apenas en la mano y se agita con violencia en la punta. El **efecto látigo** (*bullwhip effect*) es lo mismo en una **cadena de suministro** (*supply chain*): **la variación de los pedidos crece a medida que se sube por la cadena, aunque la demanda del consumidor varíe poco.** Forrester ya lo había descrito (a veces se lo llama efecto Forrester), y en 1997 Hau Lee, V. Padmanabhan y Seungjin Whang le dieron el nombre y el análisis que se usa hoy, a partir de casos reales, entre ellos el de los pañales desechables que cuenta el recuadro de más abajo.

La cadena de Pasta corta de Alimentos Ejemplo tiene cuatro eslabones: **supermercado, distribuidor, centro de distribución y planta**. Con las cifras del caso, la variación semanal (medida con el **coeficiente de variación** (*coefficient of variation*), que compara cuánto se mueve una serie con su promedio) crece así: las ventas en caja del supermercado varían un **5 %**; sus pedidos, un **11 %**; los del distribuidor, un **19 %**; y las órdenes de producción de la planta, un **32 %**. En el centro de distribución, unos 24 %. Son cifras ilustrativas, pero lo que muestran es real: la planta ve una demanda seis veces más inestable que la que vive la góndola.

*Diagrama: **El efecto látigo en la cadena de Pasta corta.** De izquierda a derecha, los cuatro eslabones (planta, centro de distribución, distribuidor y supermercado) y el consumidor. Arriba, las cajas viajan hacia el consumidor; abajo, los pedidos viajan hacia la planta, y cada tramo tarda dos semanas. Debajo de cada eslabón, una barra con la variación semanal de lo que pide: 5 % la venta en caja, 11 % el supermercado, 19 % el distribuidor, 24 % el centro de distribución y 32 % las órdenes de producción de la planta. Para leerla, compara la altura de las barras de derecha a izquierda.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html#06-diagrama-3))

Lee, Padmanabhan y Whang identificaron **cuatro causas**, y las cuatro están en Alimentos Ejemplo:

- **Procesamiento de la señal de demanda.** Cada eslabón proyecta su demanda a partir de los pedidos que recibe del de abajo, no de lo que se vendió en la góndola. Si el pedido sube un poco, la proyección sube, y se pide un poco más para cubrir la proyección y la reposición. Esa amplificación se repite en cada eslabón.
- **Juego del racionamiento.** Cuando se sabe que habrá escasez, los clientes piden más de lo que necesitan para quedarse con una parte mayor del producto escaso, porque el proveedor reparte lo poco que hay en proporción a lo pedido. Son los **pedidos fantasma** (*phantom orders*) de septiembre de 2026: las cadenas no necesitaban más; querían asegurarse. Y cuando la escasez pasa, cancelan.
- **Pedidos por lotes.** Pedir una vez cada quince días en vez de cada semana convierte una demanda pareja en saltos. Las cadenas piden por quincena, de modo que el pedido que le llega a Alimentos Ejemplo es de cero un par de semanas y de un tamaño doble en la siguiente.
- **Fluctuación de precios.** Una promoción hace que se compre de más cuando el precio baja y de menos cuando sube, y el pedido ya no refleja lo que se consume.

Hay una cosa que el efecto látigo no es: **no es un error ni una intención de nadie**. Cada eslabón se comporta de manera razonable con la información que tiene. El supermercado que pide de más cuando le dicen que hay escasez hace lo que haría cualquiera. El efecto aparece **entre** los eslabones, no dentro de ellos, y eso lo vuelve invisible desde cada puesto, igual que el atasco que mostró el [capítulo 1](https://aaramirez.github.io/teoria-de-sistemas/01-que-es-un-sistema.html) no se ve desde un auto.

> **Laboratorio interactivo: La cadena de cuatro eslabones: tú decides el pedido**
>
> Elige un eslabón y decide cada semana cuántas cajas pedir. Las demás decisiones las toma una regla de reposición. Cada pedido tarda dos semanas en llegar. La demanda del consumidor es de unas 4.800 cajas por semana, con una promoción en la semana 6. Juega 26 semanas y mira cómo se comparan las barras de variación de la venta en caja, del supermercado, del distribuidor, del centro de distribución y de la planta. Después reinicia y prueba las dos opciones: compartir la venta en caja con todos, y que todos corrijan la mitad (con «Seguir la regla 4 semanas» hasta el final, en cualquier eslabón que elijas, salen las cifras del texto). La cadena de este laboratorio es una versión simple (cada eslabón pide por una regla de reposición y un pronóstico suavizado), calibrada para que la regla sola dé cifras como las del caso: 11, 19, 24 y 32 %.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html#06-lab-2

Lo que se ve al jugar es una enseñanza más personal que la de cualquier gráfico. Quien juega con la regla «pedir lo que me pidieron» logra que su eslabón varíe lo que varía el de abajo, y reduce la barra de la planta; quien se asusta ante un faltante y pide un 30 % más que la regla «por si acaso» la sube. En ambos casos el jugador hace algo razonable. Y la demora de dos semanas entre pedir y recibir hace que el efecto de cada decisión se vea cuando ya se tomaron otras dos.

## Amortiguar: compartir información, corregir menos y esperar

Si el efecto látigo sale de la estructura, el remedio también es estructural. Para amortiguarlo hay cinco palancas, de menor a mayor esfuerzo, y las dos primeras se pueden probar en el laboratorio de arriba.

1. **Compartir la información de la venta final.** Si todos los eslabones ven lo que se vendió en la góndola, ninguno tiene que adivinar la demanda a partir del pedido del de abajo. Es la palanca más eficaz de todas. En el laboratorio, con la venta en caja visible para todos, las variaciones de cada eslabón (supermercado, distribuidor, centro de distribución y planta) son 11, 12, 11 y 9 %: **dejan de crecer**. En una empresa real eso se hace con EDI o con datos de punto de venta de las cadenas. Es una de las apuestas del [capítulo 13](https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html) con cinco tiendas de Supermercados La Plaza, y del proceso mensual de planificación de ventas y operaciones (**S&OP**, *Sales and Operations Planning*) del [capítulo 11](https://aaramirez.github.io/teoria-de-sistemas/11-sistema-viable.html).
2. **Corregir menos.** La ducha enseña que cuanto más larga la demora, más suave hay que corregir. Si todos los eslabones corrigen la brecha de inventario con la mitad de fuerza (la opción «Todos corrigen la mitad» del laboratorio, siguiendo la regla en cualquier eslabón), las variaciones son 7, 9, 10 y 12 %, contra 11, 19, 24 y 32 % con la corrección entera. Un pedido que cierre una parte de la brecha por semana, en vez de toda de golpe, es la versión empresarial de girar la llave poco a poco.
3. **Mirar lo que ya viene en camino.** Es la lección de Sterman: al decidir cuánto pedir, contar el inventario más lo pedido y no recibido, no solo lo que hay en el almacén. Eso evita pedir el doble porque el primer pedido todavía no llegó.
4. **Esperar.** Una regla que obligue a dejar pasar un tiempo, por ejemplo la que Ricardo fijó el jueves, ya reconoce la demora: no se vuelve a cambiar el plan hasta ver el efecto del cambio anterior.
5. **Acortar las demoras y achicar los lotes.** Pedir cada semana en vez de cada quincena (una palanca que el [capítulo 15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html) pone en el plan), producir en series más pequeñas, estabilizar los precios para no provocar compras anticipadas. Es lo más lento de lograr, porque cambia cómo trabajan terceros.

Hay una sexta, que se menciona aparte: un **amortiguador** (*buffer*), una reserva que absorbe los vaivenes, como un inventario de seguridad (*safety stock*). Es útil y tiene costo, y se la estudia en el [capítulo 15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html) como una de las palancas más débiles: amortigua el síntoma sin tocar la estructura. Cuánto inventario de seguridad conviene tener es un problema de optimización, que el curso [«Investigación de operaciones»](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html) desarrolla.

*Diagrama: **Dos cadenas con las mismas reglas de pedido.** Arriba, cada eslabón ve solo el pedido del siguiente: la variación semanal de lo que pide cada uno sube de 11 % en el supermercado a 32 % en la planta. Abajo, el cuadro «venta en caja» manda líneas punteadas a todos los eslabones: los pedidos varían 9 %, 11 %, 12 % y 11 %, sin crecer hacia la planta. Una nota dice que corregir menos el inventario baja las cuatro barras todavía más. Para leerla, compara la altura de las barras de arriba con las de abajo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html#06-diagrama-4))

Lo notable de estas cifras es que las dos primeras palancas **no piden cambiar a nadie ni invertir en nada**: piden mirar otro dato y corregir con más calma. El costo de esa calma es que se tarda más en volver a la normalidad cuando la demanda cambió de verdad. Por eso la regla no es «nunca cambiar el plan», sino «cambiarlo en pasos y mirar el resultado».

## El quiebre de stock que se volvió exceso de inventario

Con las piezas en la mano, el comité vuelve al gráfico de Pasta corta. Ya no se leen dos historias, sino una.

*Diagrama: **El inventario de Pasta corta, de agosto de 2026 a febrero de 2027.** Gráfico del inventario del centro de distribución, con valores ilustrativos salvo el objetivo y el pico. La línea parte del objetivo de 9.600 cajas (dos semanas) y cae a cero con la parada de la línea del 10 al 23 de agosto. En septiembre hay quiebre y pedidos de más de las cadenas. El plan de producción sube 50 % durante ocho semanas y el inventario sube sin parar. En diciembre los pedidos se desploman y en enero de 2027 el inventario llega a 26.000 cajas, 5,4 semanas, con producto de fecha corta. Para leerla, sigue los números del ① al ④.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html#06-diagrama-5))

1. **La parada (① en la figura).** Del 10 al 23 de agosto la línea no produjo. Con una demanda de 4.800 cajas por semana, esas dos semanas dejaron un hueco de 9.600 cajas: justo el inventario que había de objetivo. A finales de agosto el inventario estaba en cero.
2. **El quiebre y el miedo (②).** En septiembre faltó producto. Cadenas y distribuidores, que dependen de Pasta corta, hicieron lo que haría cualquiera: pedir más para asegurarse un pedazo del poco que había. Es el juego del racionamiento. Los pedidos dejaron de medir lo que se vendía en las góndolas y empezaron a medir el miedo.
3. **El plan que respondió al miedo (③).** Planeación leyó los pedidos inflados como una demanda que había subido, porque no tenía otra información (no veía la venta en caja), y subió el plan 50 % durante ocho semanas. El plan pasó de 4.800 a 7.200 cajas por semana: unas 2.400 de más por semana, unas **19.200** en las ocho semanas. El hueco que había que cerrar era de 9.600. El plan produjo **el doble** de lo que faltaba, y eso es lo que hace una corrección fuerte con demora: no mide la brecha, mide el pedido, y sigue empujando hasta que llega el efecto.
4. **El desplome (④).** En diciembre los pedidos cayeron: las cadenas recibieron lo que habían pedido en exceso y dejaron de pedir. La producción ya estaba en marcha, el inventario del centro de distribución siguió subiendo y en enero de 2027 llegó a las 26.000 cajas, con producto que se acerca a su fecha de vencimiento. Un quiebre de stock se había convertido en su opuesto sin que nadie hubiera cambiado de opinión: cada eslabón había hecho lo razonable.

Una cuenta cierra la historia. Si la demanda real se hubiera mantenido en 4.800, un plan de **+20 %** (960 cajas más por semana) durante **diez semanas** habría repuesto las 9.600 cajas perdidas y nada más; un plan de +25 % durante ocho semanas habría llegado al mismo lugar. Era posible llegar al objetivo sin pasarse, a condición de corregir más suave y de mirar el inventario y no el pedido. De ahí sale la regla de Ricardo: el 20 % que se fija como máximo por vez.

La explicación de fondo es un ciclo de equilibrio con tres demoras (la figura 2) y, encima, un ciclo de refuerzo del miedo (entregas incumplidas, desconfianza, pedidos de más, escasez aparente, más entregas incumplidas). La estructura que falta, la que haría que Planeación viera la venta en caja y no solo los pedidos, es el tema de los capítulos [11](https://aaramirez.github.io/teoria-de-sistemas/11-sistema-viable.html) y [13](https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html). Y la forma de ponerle números a esa estructura, para probar el efecto de cada palanca antes de usarla, la da la simulación del [capítulo 8](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html). Lo que este capítulo deja es una pregunta que el comité empieza a hacer sola: **¿cuánto tarda esto en llegar y quién está corrigiendo mientras tanto?**

### Con qué se hace hoy

Las demoras de una cadena de suministro se miden con datos que ya existen. Los pedidos, las entregas y los inventarios están en el **ERP** (*Enterprise Resource Planning*, el sistema de gestión) y en el **WMS** (*Warehouse Management System*, el sistema de almacén); el **EDI** trae las ventas y los inventarios de las cadenas; y los módulos de planificación de la demanda y de ventas y operaciones de los ERP (SAP Integrated Business Planning, por ejemplo) ordenan esos datos para la planificación. Lo que falta casi siempre es la venta final al lado de los pedidos, en un mismo tablero. Para ver el efecto látigo en acción hay juegos de la cerveza en línea y software de dinámica de sistemas como Vensim, Stella, AnyLogic o Insight Maker, que el [capítulo 16](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html) revisa. Todas las marcas son ejemplos, no recomendaciones.

> **Un caso real.** Según cuentan Hau Lee y sus colegas, los ejecutivos de logística de Procter & Gamble notaron algo que no tenía sentido: los pañales desechables se vendían en las tiendas a un ritmo bastante estable, pero los pedidos de los distribuidores al fabricante, y los de este a sus proveedores, variaban mucho más. Nadie en la cadena estaba haciendo algo irracional. Lee y sus colegas estudiaron ese caso y otros en un artículo de 1997 que dio nombre al efecto látigo y mostró que sus causas (pronosticar con los pedidos, racionar, pedir por lotes y cambiar los precios) son comportamientos normales. La lección es la de la sesión: **cuando los pedidos oscilan más que las ventas, se busca la estructura antes que al culpable**, y el primer paso para amortiguarla es que quienes están arriba vean lo que se vende abajo.

> **En la práctica.** Antes de corregir un desvío con una acción grande (subir el plan, abrir veinte vacantes, cambiar un precio), Inés hace cuatro preguntas. **¿Cuánto tarda en llegar el efecto de lo que ya hice?** (si la corrección anterior no ha llegado, la brecha que se ve incluye algo que ya está en camino). **¿Cuánto hay en camino?** (los pedidos hechos y no recibidos, las vacantes abiertas, las campañas en curso). **¿La brecha es de hoy o es de un dato viejo?** **¿Puedo corregir un tercio ahora y mirar?** Si la demora es larga, se corrige en pasos y se espera antes del siguiente.

La idea clave: **Una demora en un ciclo de equilibrio convierte la corrección en oscilación.**

### Pruébate

- **¿Qué es una demora y cómo se marca en un diagrama causal?**
  Respuesta: El tiempo entre una acción y su efecto; con dos rayas cruzadas sobre la flecha.
- **¿Por qué un ciclo de equilibrio con demora oscila?**
  Respuesta: Porque se sigue corrigiendo mientras el efecto de las correcciones anteriores todavía está en camino; al llegar todo junto, el sistema se pasa de la meta y debe corregir hacia el otro lado.
- **Si la demora se alarga, ¿conviene corregir más fuerte o más suave?**
  Respuesta: Más suave: cuanto más larga la demora, menos fuerza de corrección tolera el ciclo sin dejar de calmarse.
- **Nombra los tres tipos de demora principales y da un ejemplo de cada uno.**
  Respuesta: De información (un informe mensual), de material (producir y despachar tarda dos semanas) y de percepción o decisión (esperar a creer que el cambio es real).
- **En el juego de la cerveza, ¿qué cambia en la demanda y qué pasa con los pedidos?**
  Respuesta: La demanda del consumidor sube una sola vez, de 4 a 8 cajas por semana; los pedidos oscilan cada vez más hacia la fábrica y casi todos los equipos pasan de faltantes a exceso.
- **¿Qué error de razonamiento encontró Sterman en los jugadores?**
  Respuesta: Ignoraban lo que ya habían pedido y todavía no llegaba, por lo que seguían pidiendo mientras la corrección anterior estaba en camino.
- **¿Qué es el efecto látigo y cuáles son sus cuatro causas?**
  Respuesta: La variación de los pedidos crece de la góndola a la fábrica. Causas: procesar la señal de demanda con pedidos, juego del racionamiento, pedidos por lotes y fluctuación de precios.
- **En Pasta corta, ¿por qué el plan de +50 % durante ocho semanas produjo exceso?**
  Respuesta: Porque respondió a pedidos inflados por el miedo y no a la venta real, y produjo unas 19.200 cajas cuando el hueco a cerrar era de 9.600: corrigió fuerte, con demora y sin mirar el inventario.
- **¿Cuál es la palanca más eficaz contra el efecto látigo?**
  Respuesta: Compartir con todos los eslabones la venta final del consumidor, para que nadie tenga que deducir la demanda del pedido del siguiente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué fue la distribución «justo a tiempo» que propuso Barilla a sus distribuidores y qué problema de pedidos quería resolver?
   Pista: busca «Barilla JITD case Harvard bullwhip».
2. ¿Qué es el inventario administrado por el proveedor (*vendor managed inventory*) y cómo ataca el efecto látigo?
   Pista: busca «vendor managed inventory bullwhip».
3. ¿Qué es un pronóstico con suavizamiento exponencial y por qué introduce una demora de información?
   Pista: busca «suavizamiento exponencial pronóstico demanda».
4. ¿Qué relación hay entre el tiempo de reposición y el inventario de seguridad?
   Pista: busca «inventario de seguridad tiempo de reposición desviación».
5. ¿Qué es el ciclo «cerdo» de los mercados agrícolas y qué tiene de parecido con este capítulo?
   Pista: busca «cobweb model hog cycle».
6. ¿Qué es el margen de fase y por qué la teoría de control dice que una demora larga exige corregir más suave?
   Pista: busca «delay margin phase margin feedback stability».

### Para saber más

- [Wikipedia: Beer distribution game](https://en.wikipedia.org/wiki/Beer_distribution_game) · las reglas, la historia y los resultados típicos del juego (en inglés)
- [Wikipedia: Bullwhip effect](https://en.wikipedia.org/wiki/Bullwhip_effect) · el efecto látigo, sus causas y sus remedios (en inglés)
- [Wikipedia: Efecto látigo](https://es.wikipedia.org/wiki/Efecto_l%C3%A1tigo) · la versión en español
- [Wikipedia: Jay Wright Forrester](https://en.wikipedia.org/wiki/Jay_Wright_Forrester) · el fundador de la dinámica de sistemas (en inglés)
- [Wikipedia: John Sterman](https://en.wikipedia.org/wiki/John_Sterman) · el investigador que estudió cómo juegan las personas (en inglés)
- [MIT OpenCourseWare: Introduction to System Dynamics](https://ocw.mit.edu/courses/15-871-introduction-to-system-dynamics-fall-2013/) · el curso introductorio del MIT, gratuito (en inglés)
- [Curso «Investigación de operaciones»: inventarios](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html) · de la misma biblioteca: cuánto inventario de seguridad conviene
