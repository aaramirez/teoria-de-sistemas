---
titulo: "Emergencia, jerarquía, apertura y equilibrio: las propiedades de los sistemas"
curso: "Teoría de sistemas: pensar la empresa como un sistema"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/teoria-de-sistemas/03-propiedades-de-los-sistemas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Emergencia, jerarquía, apertura y equilibrio: las propiedades de los sistemas

*El jueves 25 de febrero de 2027, segunda sesión del taller de Alimentos Ejemplo, Inés Benavides y Daniela Ortiz le muestran al comité que una misma empresa se puede mirar en tres niveles, la línea, la planta y la empresa, y que cada nivel tiene propiedades que los otros no tienen. Este capítulo las recorre con un atasco, una muñeca rusa, un terrario, un termostato y una cadena sin holguras: emergencia, jerarquía y holones, sistemas abiertos y cerrados, entropía, homeostasis, equifinalidad y resiliencia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-sistemas/03-propiedades-de-los-sistemas.html.

Es el **jueves 25 de febrero de 2027**, de 8:00 a 10:00, en la sala del comité de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados (todos los datos del curso son sintéticos). Es la segunda sesión del taller. En la primera, el [capítulo 1](https://aaramirez.github.io/teoria-de-sistemas/01-que-es-un-sistema.html), el comité vio las cajas aplastadas como un sistema; entre sesiones, **Daniela Ortiz** armó el mapa de las corrientes de la teoría de sistemas que se recorre en el [capítulo 2](https://aaramirez.github.io/teoria-de-sistemas/02-de-bertalanffy-a-hoy.html). Hoy **Inés Benavides** abre con una pregunta: «¿De qué tamaño es el problema que estamos mirando?».

Antes de contestarla, queda lo pendiente de las dos semanas anteriores. **Federico** y el jefe de logística traen las devoluciones semanales de tres años, como se acordó en la primera sesión, y Daniela las proyecta: la serie de tres años repite los cuatro niveles de las cajas aplastadas (308, 346, 318 y 334 por semana). Y cada miembro del comité entrega, en una frase y con una pregunta, el problema que se repite en su área, la tarea que Daniela dejó con el mapa del capítulo 2. Inés pega las frases en la pared: todas se van a ubicar, más abajo, en un nivel.

**Federico Lagos** (operaciones) responde que el problema está en la línea. **Marcela Bustos** (comercial) responde que está en la empresa, porque lo sufren los clientes. **Valeria Saavedra** (finanzas) dice que en la planta, donde se gasta el dinero. Los tres tienen razón y los tres hablan de cosas distintas. Inés cuelga en la pared una figura de tres rectángulos, uno dentro de otro: la **línea** de Galletas de avena dentro de la **planta**, y la planta dentro de la **empresa**. Cada rectángulo es un sistema, y cada uno tiene propiedades que el de adentro no tiene.

Lo que el comité decide al final de la sesión es concreto y modesto: **desde hoy, todo problema que llegue al comité se presenta en los tres niveles** (qué pasa en la línea, qué pasa en la planta, qué pasa en la empresa), y **Ricardo Benavides**, el director general, pide que en la tercera sesión se mire con ese método el inventario de Galletas de avena. Para llegar hasta ahí, este capítulo reúne las propiedades que la teoría general de sistemas, fundada por Ludwig von Bertalanffy, atribuye a todo sistema, sea una célula, una bandada o una fábrica.

## Emergencia: el atasco, la bandada y el equipo

> **Imagínalo así.** Una autopista sin accidente, sin obras y sin semáforos. Alguien frena un poco, el de atrás frena un poco más, el siguiente se detiene del todo, y a un kilómetro de ahí hay un atasco que ningún conductor quiso. Nada en un auto, ni en su motor ni en su conductor, es «un atasco»: el atasco aparece en las **relaciones** entre los autos, y además **viaja hacia atrás** mientras los autos avanzan.

Eso es la **emergencia** (*emergence*): una propiedad o un comportamiento del conjunto que no está en ninguna de sus partes y que aparece cuando las partes se relacionan. El [capítulo 1](https://aaramirez.github.io/teoria-de-sistemas/01-que-es-un-sistema.html) la presentó; aquí se mira con más cuidado.

Hay emergencia en lugares muy distintos:

- **El atasco.** Un grupo de físicos japoneses encabezado por Yuki Sugiyama la mostró en 2008 con autos reales en una pista circular: sin ningún obstáculo, una frenada pequeña creció hasta formar una onda de detención que recorría la pista hacia atrás ([la publicación](https://iopscience.iop.org/article/10.1088/1367-2630/10/3/033001) la llamó «atascos sin cuellos de botella»). En 1992, Kai Nagel y Michael Schreckenberg lo habían reproducido en una computadora con un modelo de cuatro reglas: acelerar si hay espacio, no chocar con el de adelante, frenar un poco al azar de vez en cuando y avanzar tantas celdas como la velocidad que quedó. El laboratorio de abajo es ese modelo.
- **La bandada.** Craig Reynolds mostró en 1987 que una bandada de pájaros de mentira (los *boids*) vuela como una bandada de verdad si cada uno sigue tres reglas: no acercarse demasiado al vecino, orientarse como los vecinos y mantenerse cerca de ellos. Ninguno sabe la forma de la bandada. La forma emerge.
- **La entrega a tiempo y completa.** En Alimentos Ejemplo, el **OTIF** (*On Time In Full*, pedidos completos a tiempo) no es una propiedad de ningún área: lo producen juntas la planificación de la demanda, las compras, la planta, el almacén y el transporte. Cuando el OTIF cae, es inútil preguntar «¿de quién es?»: la propiedad vive en las relaciones, y por eso el comité lo mide como estrella del norte, como se verá en el [capítulo 15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html).
- **La cultura y la reputación.** Nadie las escribe. Emergen de lo que se premia, se tolera y se repite todos los días.

Para saber si algo es emergente sirve una prueba práctica de tres preguntas: ¿Aparece cuando las partes se relacionan y desaparece si se las separa? ¿Es imposible señalar a una de las partes como «la responsable»? ¿Se puede entender cada parte por separado y aun así no se explica el conjunto? Tres respuestas afirmativas indican emergencia. La consecuencia incómoda es la que ya conocías: **no se puede entender un sistema solo desarmándolo**. Revisar a cada conductor no explica el atasco, y revisar a cada área no explica el OTIF.

*Diagrama: **El atasco que nadie causó.** A la izquierda, una pista circular vista desde arriba con unos veinte autos; la mayoría avanza y un grupo de autos en rojo, juntos, está casi detenido. Una flecha curva marca el sentido de los autos y otra, hacia atrás, indica que el atasco recorre la pista en sentido contrario. A la derecha, el mismo hecho en un diagrama de espacio contra tiempo: las trayectorias de los autos son líneas inclinadas hacia adelante y la zona del atasco es una franja que se inclina hacia atrás. Debajo, las cuatro reglas del modelo de Nagel y Schreckenberg. Para leerla, sigue la franja roja hacia atrás: es una propiedad del conjunto, no de un auto.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/03-propiedades-de-los-sistemas.html#03-diagrama-1))

> **Laboratorio interactivo: Suelta autos en una calle circular**
>
> Una calle circular de 100 celdas, con la regla de que cada auto acelera hasta 5 celdas por paso, nunca choca con el de adelante y, con cierta probabilidad, frena un poco al azar. Mueve el número de autos y la probabilidad de frenar al azar. El diagrama de espacio contra tiempo (el tiempo corre hacia abajo) muestra en rojo los autos detenidos: busca las franjas que se inclinan hacia atrás. Prueba con pocos autos y sin frenadas al azar, y después aumenta las dos cosas: el atasco aparece sin que nadie lo cause.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/03-propiedades-de-los-sistemas.html#03-lab-1

El laboratorio deja ver dos cosas. Primera: **hay una densidad crítica**. Con pocos autos el tráfico fluye aunque algunos frenen al azar; con más autos, una frenada pequeña se amplifica y no se disuelve. Segunda: aun sin frenadas al azar, con suficientes autos el tráfico se vuelve lento, pero nadie se detiene: el atasco de detenciones y arranques necesita las dos cosas, la densidad y la pequeña perturbación. Es una idea para llevar a la planta: un sistema con muy poca holgura convierte pequeñas perturbaciones en detenciones, un tema que vuelve en la sección de resiliencia.

### Práctica (en el navegador): Una bandada sin jefe en NetLogo Web

Abre el modelo [Flocking de NetLogo Web](https://www.netlogoweb.org/launch#https://www.netlogoweb.org/assets/modelslib/Sample%20Models/Biology/Flocking.nlogo), gratis y sin registro (NetLogo es un entorno de simulación de agentes, de la Universidad Northwestern). Es la bandada de *boids* de la sección anterior. Pulsa el botón `setup` para crear los pájaros y `go` para que vuelen. Los deslizadores son: `population` (cuántos pájaros, 300 de partida), `vision` (a cuántas casillas ve cada uno, 5), `minimum-separation` (la distancia mínima al vecino, 1), y las tres reglas: `max-align-turn` (cuánto gira para orientarse como sus vecinos, 5 grados), `max-cohere-turn` (cuánto gira para acercarse a ellos, 3) y `max-separate-turn` (cuánto gira para alejarse del que está demasiado cerca, 1,5).

1. Con los valores de partida, deja correr el modelo un minuto. Mira cómo se forman y se deshacen bandadas, y pregúntate si algún pájaro «sabe» la forma del grupo.
2. Sin detener el modelo, lleva `max-align-turn` a 0 y mira un minuto. Vuelve a 5.
3. Haz lo mismo con `max-cohere-turn` (a 0) y con `max-separate-turn` (a 0), una regla a la vez.

**Qué observar:** cada pájaro solo mira a los vecinos que tiene a la vista, y con tres reglas sencillas aparece una forma de conjunto que ninguna regla describe: es emergencia. Anota qué pasa con la bandada al quitar cada una de las tres reglas y cuál de ellas, al quitarla, desarma más el grupo. Después piensa en tu empresa: ¿qué regla sencilla, repetida por muchas personas, produce un comportamiento de conjunto que nadie diseñó?

## Jerarquía y holones: sistemas dentro de sistemas

> **Imagínalo así.** Las muñecas rusas, o mejor, el cuerpo: las células forman tejidos, los tejidos forman órganos, los órganos forman sistemas y los sistemas forman una persona. Cada nivel es un todo con su propio comportamiento (un corazón late) y, a la vez, una parte de un todo más grande (el corazón sirve a la persona). No hay un nivel «verdadero»: todos lo son.

Casi todo sistema está dentro de otro y contiene otros: es una **jerarquía** (*hierarchy*). Herbert Simon, premio Nobel de Economía, escribió en 1962 «La arquitectura de la complejidad», con una parábola de dos relojeros, Hora y Tempus, que armaban relojes de mil piezas. Tempus las ensamblaba una por una, y si lo interrumpían el reloj a medio armar se deshacía; Hora armaba módulos de diez piezas, luego módulos de diez módulos, y una interrupción solo le costaba el módulo en curso. Hora terminaba más relojes. La moraleja de Simon: los sistemas complejos que sobreviven suelen estar organizados en niveles estables, porque los módulos aguantan los golpes y permiten construir y cambiar por partes.

Arthur Koestler puso nombre a cada nivel en *The Ghost in the Machine* (1967): el **holón** (*holon*), del griego *holos* («todo») más el sufijo de «partícula»: algo que es a la vez un todo, con su identidad y sus reglas, y una parte de un todo mayor. Una estación de la línea es un holón: tiene su propia capacidad y su propio operario, y es parte de la línea. La línea lo es de la planta, y la planta de la empresa.

La jerarquía tiene dos efectos, uno hacia arriba y otro hacia abajo, y conviene tener presentes los dos:

- **Hacia arriba aparece la emergencia.** Cada nivel tiene propiedades que no están en el nivel de abajo: el ritmo de una línea no es el de ninguna de sus estaciones, y el OTIF no es de ninguna de las áreas.
- **Hacia abajo aparecen las restricciones.** Cada nivel limita lo que pueden hacer los de abajo: la regla de pisos del pallet, que se decide en logística, limita a quien arma el pallet; la meta de la empresa limita lo que cada área puede prometer.

Mirar un problema en el nivel equivocado es la fuente más común de desacuerdos. En la sesión, Federico mira la línea, Valeria mira la planta y Marcela mira la empresa: ninguno se equivoca, pero cada uno ve propiedades que el otro no ve. El método que el comité adopta consiste en **dibujar siempre tres niveles**: uno por debajo del problema (qué lo causa), el del problema, y uno por encima (qué lo limita). En el [capítulo 11](https://aaramirez.github.io/teoria-de-sistemas/11-sistema-viable.html), el modelo de sistema viable (*viable system model*, VSM) de Stafford Beer le da a esta idea el nombre de **recursión** (*recursion*): el mismo modelo dentro del modelo.

*Diagrama: **Holones de Alimentos Ejemplo.** Tres rectángulos concéntricos y, adentro, cinco cajas pequeñas. El mayor es la empresa (1.000 personas, 20 áreas); dentro, la planta (520 personas, tres turnos); dentro, la línea de Galletas de avena (dos turnos, 80 horas por semana); y en el centro las cinco estaciones en fila: mezcla, laminado y corte, horno, enfriamiento y envasado. A la derecha de cada nivel, una etiqueta con lo que emerge allí: el OTIF y la reputación (empresa), la capacidad de cambiar de producto (planta) y el ritmo de la línea (línea). Una flecha que sube dice «emergencia» y otra que baja dice «restricciones». Para leerla, elige un nivel y pregunta qué le impone el de arriba y qué produce el de abajo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/03-propiedades-de-los-sistemas.html#03-diagrama-2))

## Sistemas abiertos y cerrados: entradas, salidas y entorno

> **Imagínalo así.** Un frasco de vidrio sellado con agua, plantas y unos caracoles (un terrario) y, al lado, un río. El frasco recibe luz y poco más: con el tiempo se agota lo que tiene adentro. El río recibe agua, nutrientes y luz todo el tiempo, y entrega agua y sedimentos; mientras corra, se mantiene. El frasco intercambia casi nada con su entorno, y el río intercambia todo.

Bertalanffy dio su mayor aporte cuando observó que **los organismos vivos son sistemas abiertos** (*open systems*): intercambian materia, energía e información con su entorno, y por eso pueden mantenerse en un estado estable lejos del equilibrio. Un **sistema cerrado** (*closed system*), en cambio, no intercambia materia con el exterior (en física, uno **aislado** tampoco intercambia energía). Son idealizaciones: ningún sistema es totalmente cerrado ni totalmente abierto, y toda empresa está abierta en alguna medida. Lo útil es mirar a cuántas cosas del entorno responde.

Un sistema abierto se describe con tres piezas, que se corresponden con el límite del capítulo 1:

- **Entradas** (*inputs*): lo que entra desde el entorno. En la planta: materias primas (avena, harina, aceite), envases, energía, agua, personas y órdenes de producción.
- **Salidas** (*outputs*): lo que sale al entorno. Cajas de producto terminado, pero también merma, residuos, calor y datos.
- **Entorno** (*environment*): lo que queda afuera del límite y condiciona al sistema: proveedores, clientes, el regulador, el mercado laboral, la competencia.

La planta de Alimentos Ejemplo es un sistema abierto: sin materia prima, no hay cajas, y sin clientes, no hay órdenes. La diferencia útil entre una empresa «más abierta» y una «más cerrada» no es la cantidad de intercambios, sino **cuánto percibe y cuánto responde a lo que pasa afuera**. Una empresa cerrada en la práctica es la que mira solo sus propios indicadores y se entera de los cambios del entorno cuando ya la afectaron. Alimentos Ejemplo tiene un caso a la vista: la ley de etiquetado frontal que entra en vigor el 1 de julio de 2028 no depende de ninguna decisión de la empresa, pero la obliga a cambiar sus recetas. El capítulo 11 mostrará que vigilar el entorno es una función completa del sistema viable, y que en la empresa es una de las más débiles.

## Entropía y orden: por qué todo se desordena si nadie lo mantiene

> **Imagínalo así.** Una cocina después de una semana sin que nadie la ordene: los platos se acumulan, las cosas cambian de lugar y se pierde la cuchara que se necesita. Nadie decidió el desorden: apareció solo. Para tener la cocina en orden hay que gastar energía todos los días.

En termodinámica, la **entropía** (*entropy*) es la medida del desorden de un sistema. La segunda ley dice que, en un sistema aislado, la entropía no disminuye: tiende a su máximo, el equilibrio donde ya no ocurre nada. Es la razón por la que el café caliente se enfría y nunca se calienta solo.

En la teoría de sistemas se usa como una **analogía** (no como física literal): un sistema cerrado se desordena y se apaga con el tiempo, mientras que un sistema abierto puede mantener su orden mientras reciba energía y exporte desorden. Es lo que Erwin Schrödinger decía de la vida en *¿Qué es la vida?* (1944): un organismo se mantiene «alimentándose de entropía negativa», es decir, tomando orden del entorno y entregando desorden. Bertalanffy lo adoptó para sus sistemas abiertos.

La analogía tiene una traducción práctica para una empresa: **el orden es una existencia** (*stock*, algo que se acumula y se gasta) **que se vacía sola** y hay que reponer. El mejor ejemplo está en los **datos maestros** (*master data*), el catálogo de productos, proveedores y clientes. Si nadie lo cuida, se llena de códigos duplicados, descripciones distintas del mismo producto y registros a medio llenar. **Diana Cuevas**, la responsable de los datos maestros, lo sabe: un catálogo limpio se logra con revisión periódica y reglas para crear códigos, y sin ese trabajo se degrada solo. Lo mismo pasa con los procedimientos que nadie actualiza, los manuales que ya no describen el proceso real, las reuniones que nadie recuerda por qué existen y el conocimiento que se va con quien se jubila.

*Diagrama: **Abierto, cerrado y el orden que se mantiene.** A la izquierda, un sistema cerrado: un recuadro sin flechas hacia afuera, y debajo un gráfico en que el orden baja con el tiempo hasta un piso. En el centro, un sistema abierto: la planta con flechas de entrada (materias primas, energía, personas, información) y de salida (cajas, merma, residuos), dentro del entorno (proveedores, clientes, regulador). A la derecha, el gráfico del orden de un catálogo de datos maestros: sin mantenimiento, baja sin parar; con una revisión periódica, sube y baja en dientes de sierra alrededor de un nivel aceptable. Para leerla, observa que el orden se mantiene solo mientras algo entra para sostenerlo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/03-propiedades-de-los-sistemas.html#03-diagrama-3))

Entropía no significa que lo ordenado sea imposible: significa que **mantener el orden cuesta y hay que presupuestarlo**. Una empresa que recorta el mantenimiento, la actualización de procedimientos o la limpieza de datos «porque no genera ventas» está retirando la entrada de energía de un sistema abierto, y el orden se pierde de a poco, sin ningún evento que lo anuncie.

## Homeostasis y equifinalidad: mantener el rumbo y llegar por varios caminos

> **Imagínalo así.** Tu cuerpo a 37 °C. Haga frío o calor afuera, la temperatura se queda casi igual: si sube, sudas; si baja, tiritas. Nadie decide hacerlo: hay un mecanismo que compara la temperatura con una referencia y corrige. Y dos personas que llegaron a un mismo estado de salud, una por la dieta y otra por el ejercicio, llegaron por caminos distintos.

La **homeostasis** (*homeostasis*) es la capacidad de un sistema de mantener estable una variable esencial frente a perturbaciones. El fisiólogo Walter Cannon acuñó la palabra en 1926 y la desarrolló en *La sabiduría del cuerpo* (1932), a partir de la idea de Claude Bernard sobre la constancia del «medio interior». El mecanismo es siempre el mismo y es el de un termostato: algo mide la variable, la compara con una referencia y corrige la diferencia. Es un **ciclo de equilibrio** (*balancing loop*), que el [capítulo 5](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html) estudia y que el [capítulo 10](https://aaramirez.github.io/teoria-de-sistemas/10-cibernetica.html) desarrolla como control.

En una empresa hay homeostasis diseñada y homeostasis accidental:

- **La diseñada:** el horno que mantiene su temperatura, el inventario de seguridad que se repone cuando baja del mínimo, el presupuesto que se corrige cuando el gasto se sale.
- **La accidental:** una estructura que se defiende de los cambios. Piensa en la rotación de la planta, con dos remedios en marcha: el cambio de supervisores de enero y el aumento del sueldo de entrada, que rige desde el 1 de marzo. Si esos remedios bajaran la rotación un par de meses y después ella volviera a su nivel, sería probable que el sistema la estuviera devolviendo a donde estaba (el [capítulo 7](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html) dibuja ese sistema y mira qué pasó). La homeostasis protege los estados buenos y también los malos, y eso la convierte en una de las razones de la «resistencia al cambio».

La **equifinalidad** (*equifinality*) es la otra cara: un sistema abierto puede llegar al mismo estado final desde condiciones iniciales distintas y por caminos distintos. Bertalanffy la tomó de los experimentos del embriólogo Hans Driesch, que a fines del siglo XIX separó las dos primeras células de un embrión de erizo de mar y vio que cada una daba un erizo completo. Su contraparte práctica es la **multifinalidad** (*multifinality*): el mismo punto de partida y las mismas acciones pueden terminar en lugares distintos.

Para la gestión, esto tiene dos consecuencias. La primera: **no hay un solo camino hacia la meta**. Alimentos Ejemplo se ha fijado un OTIF de 92 % para el tercer trimestre de 2027, y se puede acercar a ese número por varias rutas (más inventario, mejor planificación, menos cambios de ruta de las entregas), cada una con costos y efectos secundarios distintos. La segunda: **copiar la ruta de otra empresa no garantiza el resultado**, porque depende de la estructura donde se aplica.

*Diagrama: **Mantener el rumbo y llegar por varios caminos.** A la izquierda, un ciclo de homeostasis dibujado como termostato: un sensor mide la temperatura del horno, un comparador la confronta con la temperatura de referencia, y un actuador sube o baja el calor; una perturbación (una puerta abierta) empuja la temperatura y el ciclo la devuelve. A la derecha, la equifinalidad: tres puntos de partida distintos (poco inventario, muchas rutas, equipo nuevo) y tres caminos de colores distintos que terminan en el mismo destino, el OTIF de 92 %; debajo, una flecha en el sentido contrario, la multifinalidad, que sale de un solo punto y termina en tres lugares. Para leerla, sigue cada camino con el dedo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/03-propiedades-de-los-sistemas.html#03-diagrama-4))

## Resiliencia, autoorganización y lo que se pierde al optimizar

La **resiliencia** (*resilience*) es la capacidad de un sistema de absorber una perturbación y seguir funcionando. El ecólogo C. S. Holling, en un artículo de 1973 sobre la estabilidad de los sistemas ecológicos, distinguió dos ideas que se confunden: la estabilidad, que es qué tan rápido el sistema vuelve a su estado tras una perturbación, y la resiliencia, que es **cuánta perturbación puede absorber** antes de cambiar a otro régimen. Donella Meadows la define como la capacidad de un sistema de recuperarse y señala que casi siempre es **invisible hasta que falla**.

La resiliencia no sale gratis ni se ve en los informes: sale de lo que el sistema tiene «de sobra». Las **holguras** (*slack*) son capacidad que no se usa todos los días: un inventario de seguridad, capacidad de planta sin utilizar, personas formadas para cubrir varios puestos, caja de reserva. Estas holguras parecen desperdicio en un balance. Cuando se las quita para ahorrar, el sistema rinde más hasta que llega el golpe, y entonces se rompe de golpe. Esta es la tensión entre **eficiencia y resiliencia**: la optimización recorta justo lo que sostiene la resiliencia.

El golpe existió en Alimentos Ejemplo. Del 10 al 23 de agosto de 2026, la línea de pastas estuvo parada dos semanas: las ventas totales de ese mes fueron de US$8,25 M contra 8,45 M en julio (−2,4 %). La parada dejó sin producir unas 9.600 cajas, y el capítulo 6 mostrará cómo esa falta se convirtió, unos meses después, en un exceso de inventario de Pasta corta. Lo que muestra el laboratorio es lo que habría pasado con otras holguras.

> **Laboratorio interactivo: Quita holguras y mira qué pasa con el golpe**
>
> Una cadena de Pasta corta con demanda de 4.800 cajas por semana, que durante 40 semanas recibe dos golpes: una parada de la línea en la semana 8 y otra en la semana 32. Mueve las dos holguras, el inventario de seguridad (en semanas de demanda) y la capacidad de la línea por encima de la demanda, y la duración de cada parada, que es el golpe. Mira qué pasa con el inventario, con las ventas perdidas y con el costo de mantener el inventario. Prueba «Sin holguras» y «Con holguras».
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/03-propiedades-de-los-sistemas.html#03-lab-2

Lo que el laboratorio muestra es una asimetría. **Sin holguras, el sistema es más barato y más frágil**: el costo de mantener el inventario es cero o casi, pero cada parada se traduce en ventas perdidas. **Con holguras, el costo es visible todos los días y el beneficio aparece solo el día del golpe**, y por eso las holguras son siempre las primeras en recortarse. Además, el laboratorio deja ver algo menos obvio: un inventario de dos semanas aguanta una parada de dos semanas, pero **si la línea no tiene capacidad sobrante, el inventario no se vuelve a llenar**, y la segunda parada encuentra el colchón vacío. La resiliencia necesita las dos cosas: la reserva y la capacidad de reconstruirla.

La otra cara de la resiliencia es la **autoorganización** (*self-organization*): la capacidad de un sistema de crear o cambiar su propia estructura sin que nadie desde afuera la dirija. William Ross Ashby usó la expresión desde 1947. La bandada de los *boids* la muestra, y las empresas la tienen: el operario que inventa una manera de cambiar de turno sin detener la línea, el equipo que se reparte las tareas sin que nadie se lo pida. Un sistema que solo funciona si cada decisión baja desde arriba es frágil; uno que puede reorganizarse con reglas simples y buena información aguanta mejor los golpes. Es el nivel 4 de las palancas de Meadows, que el [capítulo 15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html) estudia, y la base de los experimentos del [capítulo 13](https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html).

*Diagrama: **Eficiencia contra resiliencia.** Un eje horizontal con las holguras (de ninguna a muchas) y uno vertical con dos curvas. La del costo de mantener las holguras sube en línea recta: más holguras, más costo cada día. La de las ventas perdidas cuando llega un golpe baja con fuerza al principio y se aplana después: las primeras holguras sirven mucho, las últimas poco. La suma de las dos curvas dibuja una «U» y marca una zona razonable en el medio, y los dos extremos aparecen etiquetados: «sin holguras: barato y frágil» y «demasiadas holguras: robusto y caro». Para leerla, ubica en la «U» el punto donde cree estar tu área.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/03-propiedades-de-los-sistemas.html#03-diagrama-5))

## Alimentos Ejemplo en tres niveles: la línea, la planta y la empresa

Con las propiedades del capítulo, el método del comité se puede aplicar. La tabla resume los tres niveles de Alimentos Ejemplo.

| Nivel | Qué contiene | Entradas y salidas | Qué emerge | Qué lo limita desde arriba |
|---|---|---|---|---|
| **La línea de Galletas de avena** | Cinco estaciones (mezcla, laminado y corte, horno, enfriamiento, envasado), dos turnos, 80 horas por semana | Entran masa, envases y energía; salen cajas por semana | El ritmo de la línea, que no es el de ninguna estación | La planificación de la planta: qué producto toca y cuándo |
| **La planta** | 520 personas en tres turnos, varias líneas, mantenimiento y calidad | Entran materias primas y órdenes; salen cajas, merma y datos | La capacidad de cambiar de producto, la calidad, el clima de trabajo | Las metas y los presupuestos de la empresa |
| **La empresa** | 1.000 personas, 20 áreas, tres regiones, un centro de distribución | Entran dinero, proveedores y pedidos; salen producto y servicio | El OTIF, la reputación, la cultura, el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización) | El mercado, el regulador y la competencia |

La parada de la línea de pastas de agosto de 2026 se ve distinta en cada nivel, y esa es la gracia del método. En la **línea**, es una falla técnica con una reparación. En la **planta**, es un rompecabezas de turnos: qué se hace con las personas de esa línea durante dos semanas y qué otras líneas se adelantan. En la **empresa**, es un faltante en las cadenas, ventas totales un 2,4 % menores que en julio y una reacción de los clientes que se verá meses después. Quien solo mira un nivel arregla lo que ve, y el problema reaparece en otro.

Esto vale para lo que el comité trae a la mesa. Las cajas aplastadas del capítulo 1: en la línea de despacho es un pallet armado a seis pisos; en la planta, una regla de pisos que hubo que agregar a la orden de despacho; en la empresa, devoluciones, clientes molestos y un premio de despacho que se paga por camión lleno. El inventario de Galletas de avena de la próxima sesión se mirará igual.

Para el siguiente paso, el [capítulo 4](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html) da el vocabulario con que se describe un nivel que cambia en el tiempo: existencias y flujos.

### Con qué se hace hoy

Cada nivel tiene sus fuentes de datos. La línea las tiene en los **sensores de planta** y en el **MES** (*Manufacturing Execution System*, el sistema de ejecución de fabricación), que registra el ritmo, las paradas y los cambios de producto; la planta, en el **ERP** (*Enterprise Resource Planning*, el sistema de gestión de la empresa) y en el **WMS** (*Warehouse Management System*, el sistema de almacén); y la empresa, en el **almacén de datos** (*data warehouse*) y los tableros de **BI** (*Business Intelligence*, inteligencia de negocios), donde aparecen el OTIF y las ventas. El problema habitual es que cada nivel tiene su propio sistema y su propio tablero, y nadie los junta. Para estudiar emergencia hay software de simulación basada en agentes como NetLogo (gratuito, de la Universidad Northwestern) o AnyLogic, y para dibujar los niveles bastan las pizarras en línea. Las herramientas completas están en el [capítulo 16](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html). Todas las marcas son ejemplos, no recomendaciones.

> **Un caso real.** Después de las grandes crisis de suministro de los años recientes, muchas empresas manufactureras revisaron su manera de operar. Habían reducido inventarios y proveedores durante años para bajar costos y capital de trabajo, y cada recorte, por separado, tenía sentido. El resultado agregado fue una cadena sin holguras: una parada en un solo proveedor se convertía en una parada de toda la línea. Algunas pasaron de tener un único proveedor por insumo crítico a tener dos, y de operar con el mínimo de inventario a guardar reservas de los insumos que más tardan en llegar. No fue por moda: reconocieron que la eficiencia que se medía y la resiliencia que no se medía eran las dos caras de la misma decisión.

> **En la práctica.** Antes de discutir una causa, el comité de Alimentos Ejemplo escribe cuatro líneas en una hoja: **¿en qué nivel ocurre?** (línea, planta o empresa), **¿qué hay un nivel más arriba que lo limita?**, **¿qué hay un nivel más abajo que lo produce?** y **¿qué holgura tenía el sistema antes de este golpe y quién la recortó?**. La cuarta pregunta es la que más sorprende: casi siempre alguien tomó, un año antes, una decisión razonable que quitó una holgura.

La idea clave: **Lo importante de un sistema emerge de las relaciones y no está en ninguna de sus partes.**

### Pruébate

- **¿Qué es la emergencia y cómo se reconoce?**
  Respuesta: Un comportamiento del conjunto que no está en ninguna parte y aparece por sus relaciones; se reconoce porque no se puede señalar una parte responsable y porque desaparece al separar las partes.
- **¿Qué es un holón?**
  Respuesta: Algo que es a la vez un todo, con identidad y reglas propias, y una parte de un todo mayor, como una estación dentro de la línea.
- **¿Qué efectos tiene la jerarquía hacia arriba y hacia abajo?**
  Respuesta: Hacia arriba, aparece la emergencia en cada nivel; hacia abajo, cada nivel impone restricciones al de abajo.
- **¿Por qué un sistema abierto puede mantener su orden y uno cerrado no?**
  Respuesta: Porque el abierto recibe energía, materia e información del entorno y exporta desorden; el cerrado se desordena hacia el equilibrio.
- **¿Por qué decimos que el orden de un catálogo de datos maestros es una existencia que se vacía sola?**
  Respuesta: Porque sin revisión periódica se llena de duplicados y errores: mantener el orden cuesta y hay que presupuestarlo.
- **¿Qué diferencia hay entre homeostasis y equifinalidad?**
  Respuesta: La homeostasis mantiene estable una variable frente a perturbaciones; la equifinalidad es llegar al mismo estado final por caminos y desde puntos de partida distintos.
- **¿Por qué quitar holguras hace un sistema más eficiente y más frágil?**
  Respuesta: Porque las holguras cuestan todos los días y ayudan solo el día del golpe; al quitarlas se ahorra hasta que llega la perturbación.
- **¿Por qué un inventario de seguridad no basta si la línea no tiene capacidad sobrante?**
  Respuesta: Porque después del golpe el inventario no se vuelve a llenar, y el siguiente encuentra el colchón vacío.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se usan hoy reglas sencillas parecidas a las de los *boids* en enjambres de robots o de drones, y qué logran sin un controlador central?
   Pista: busca «swarm robotics simple rules».
2. ¿Qué es una transición de fase en el tráfico y cómo muestra el diagrama fundamental (flujo contra densidad) el paso de tráfico fluido a atasco?
   Pista: busca «fundamental diagram traffic flow density phase transition».
3. ¿Qué relación hay entre la entropía de Boltzmann, que cuenta las formas de ordenar las partes, y la entropía de la información de Shannon?
   Pista: busca «Boltzmann entropy Shannon entropy relation».
4. ¿Cómo se mide la resiliencia de una cadena de suministro: qué indicadores, como el tiempo de recuperación y el tiempo de supervivencia, usa la literatura?
   Pista: busca «supply chain resilience time to recover time to survive».
5. ¿Qué es la autoorganización y qué ejemplos hay en la naturaleza?
   Pista: busca «autoorganización ejemplos naturaleza bandadas termitas».

### Para saber más

- [Sugiyama y otros (2008): Traffic jams without bottlenecks](https://iopscience.iop.org/article/10.1088/1367-2630/10/3/033001) · el experimento del atasco en la pista circular (en inglés)
- [Wikipedia: Emergence](https://en.wikipedia.org/wiki/Emergence) · el concepto en filosofía, ciencia y sistemas (en inglés)
- [Wikipedia: Holon](https://en.wikipedia.org/wiki/Holon_(philosophy)) · Koestler y los sistemas que son todo y parte (en inglés)
- [Wikipedia: Homeostasis](https://en.wikipedia.org/wiki/Homeostasis) · Cannon, Bernard y la regulación de las variables esenciales (en inglés)
- [Wikipedia: Ecological resilience](https://en.wikipedia.org/wiki/Ecological_resilience) · la resiliencia según Holling (en inglés)
- [Wikipedia: Self-organization](https://en.wikipedia.org/wiki/Self-organization) · orden que aparece sin dirección externa (en inglés)
- [Curso «Teoría de sistemas»: capítulo 1](https://aaramirez.github.io/teoria-de-sistemas/01-que-es-un-sistema.html) · elementos, relaciones y propósito
