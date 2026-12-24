---
titulo: "Los arquetipos de sistemas: las historias que se repiten"
curso: "Teoría de sistemas: pensar la empresa como un sistema"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los arquetipos de sistemas: las historias que se repiten

*El jueves 20 de mayo de 2027, en la octava sesión del taller, Inés Benavides y Daniela Ortiz llegan a la sala del comité con ocho tarjetas, una por cada problema que Alimentos Ejemplo lleva meses sin resolver. Cada tarjeta lleva un dibujo con dos o tres ciclos, y todos los dibujos se parecen entre sí. Este capítulo explica por qué: los arquetipos de sistemas son las pocas historias que se repiten en casi toda organización (límites del crecimiento, desplazar la carga, arreglos que fallan, erosión de metas, escalada, éxito para los exitosos, la tragedia de los comunes y crecimiento con subinversión) y reconocerlas permite saber de antemano dónde falla la solución obvia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html.

Es el **jueves 20 de mayo de 2027**, a las 8:00, en la sala del comité de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano, con 1.000 empleados y 20 áreas. Es la octava sesión del taller que **Ricardo Benavides**, el director general, les pidió el 1 de febrero a **Inés Benavides**, ingeniera de calidad, y a **Daniela Ortiz**, jefa de planificación estratégica, para que el comité «deje de buscar culpables y empiece a ver estructuras». Todos los datos del curso son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar.

Durante siete sesiones el comité aprendió a mirar existencias y flujos, ciclos de realimentación, demoras y diagramas causales. Hoy Inés y Daniela reparten ocho tarjetas. Cada una trae el nombre de un problema que el comité conoce de memoria (la tienda en línea que se atasca, los turnos dobles, la ruta del sur) y un dibujo con flechas. **Marcela Bustos**, la jefa comercial, las mira un rato y dice lo que va a decir medio comité: «Estos dibujos son casi iguales». Tiene razón, y ese es el tema del capítulo.

## Qué es un arquetipo y para qué sirve reconocerlo

> **Imagínalo así.** Un jugador de ajedrez experimentado no calcula cada partida desde cero. Reconoce la **apertura**: «esto es una Siciliana», «esto es un gambito». Sabe qué jugadas suelen seguir, cuáles son trampas y cuál es la respuesta que parece natural y pierde una pieza. Hay millones de partidas posibles, pero unas pocas docenas de aperturas cubren casi todas las que de verdad se juegan. Con los problemas de una empresa pasa algo parecido: hay miles de situaciones distintas, pero la estructura que las produce se repite.

La analogía trae la definición. Un **arquetipo de sistema** (*system archetype*) es una estructura formada por pocas combinaciones de **ciclos de refuerzo** (*reinforcing loops*, R) y **ciclos de equilibrio** (*balancing loops*, B), a menudo con alguna **demora** (*delay*), que aparece una y otra vez en áreas, empresas y siglos distintos y produce siempre el mismo comportamiento. Los **arquetipos** los sistematizaron Peter Senge y sus colegas, a partir del trabajo de Jay Forrester sobre **dinámica de sistemas** (*system dynamics*), y los difundió el apéndice de *La quinta disciplina* (1990). Donella Meadows, en *Thinking in Systems* (2008), los llama **trampas de sistemas** (*system traps*) y los acompaña con las salidas de cada trampa, que es la parte que más interesa en una empresa.

Los diagramas de este capítulo usan la notación del capítulo 7 ([diagramas causales](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html)), que conviene tener a mano:

- Una flecha con **+** en la punta significa que las dos variables se mueven en el mismo sentido: si una sube, la otra sube.
- Una flecha con **−** significa que se mueven en sentido contrario.
- Dos rayas **//** sobre una flecha marcan una **demora**: el efecto tarda en llegar.
- La letra **R** con una flecha circular marca un ciclo de refuerzo (da un número par de signos «−» al recorrerlo) y la **B** un ciclo de equilibrio (un número impar). Los ciclos se explicaron en el capítulo 5 ([realimentación](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html)), y las demoras en el 6 ([demoras y oscilación](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html)).

*Diagrama: **Un arquetipo se arma con solo dos piezas.** A la izquierda, un ciclo de refuerzo R: más clientes traen más recomendaciones, y las recomendaciones traen más clientes. En el centro, un ciclo de equilibrio B: más pedidos producen entregas tardías, y las entregas tardías frenan los pedidos (signo −). A la derecha, la leyenda de la notación: signo + y signo −, dos rayas para la demora, y los símbolos R y B. Todos los arquetipos son combinaciones de estas dos piezas.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html#09-diagrama-1))

¿Para qué sirve reconocer un arquetipo? Para tres cosas:

1. **Prever el comportamiento.** Cada arquetipo tiene su curva característica: crecer y estancarse, mejorar y empeorar, oscilar, derrumbarse despacio. Si reconoces la estructura, sabes qué viene antes de que llegue.
2. **Saber dónde falla la solución obvia.** Todos los arquetipos tienen una solución que *parece* evidente, la que cualquier persona sensata propondría, y que empeora el problema o lo deja igual. Es lo más valioso: saber de antemano qué remedio no sirve.
3. **Ahorrar tiempo.** Dibujar un diagrama causal desde cero cuesta horas. Partir de un arquetipo es partir de un borrador que casi siempre hay que ajustar y casi nunca hay que inventar.

Hay también un riesgo, y Inés lo dice en voz alta antes de repartir las tarjetas: **un arquetipo es una hipótesis, no un veredicto**. A quien acaba de aprender los ocho le parece que todos los problemas se parecen a alguno, como a quien tiene un martillo todo le parece un clavo. La prueba es siempre la misma: ¿están realmente en la situación los ciclos y las demoras que el arquetipo dice? Si falta uno, la situación no es ese arquetipo, o es una variante que hay que dibujar a mano. Cuatro preguntas ordenan el trabajo:

- ¿Qué ciclo de refuerzo empuja el cambio?
- ¿Qué ciclo de equilibrio lo frena o lo compensa, y con qué demora?
- ¿Cuál es la solución obvia, y a quién le conviene a corto plazo?
- ¿Cuál es la solución de fondo, y por qué nadie la elige?

### Con qué se hace hoy

Los arquetipos se dibujan con las mismas herramientas que cualquier diagrama causal: Kumu, Loopy o una pizarra en línea para el dibujo, y Vensim, Stella o Insight Maker para pasar del dibujo a la simulación. Los datos que prueban que la estructura está ahí (inventarios, devoluciones, pedidos, ocupación) viven en el **ERP** (*Enterprise Resource Planning*, sistema de planificación de recursos de la empresa), el **WMS** (*Warehouse Management System*, sistema de gestión de almacenes), el **TMS** (*Transportation Management System*, sistema de gestión de transporte) y el **almacén de datos** (*data warehouse*) de la empresa, y casi siempre hay que mirarlos como series de varios años y no como la foto de un mes. Ninguna herramienta «detecta» un arquetipo por sí sola: puede ayudar a proponer un candidato, y el capítulo 16 ([herramientas e IA](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html)) explica qué hace bien una IA en esto y qué inventa.

## Límites del crecimiento y crecimiento con subinversión

Los dos primeros arquetipos hablan de lo que pasa cuando algo crece bien.

**Límites del crecimiento** (*limits to growth*). Un ciclo de refuerzo impulsa el crecimiento, y mientras funciona todo parece una buena noticia. Pero cada ciclo de refuerzo vive en un mundo finito: tarde o temprano aparece un ciclo de equilibrio que lo frena, porque el crecimiento consume algo que es limitado. La curva que resulta es la de crecimiento en S del capítulo 5: sube, se dobla y se aplana. La trampa es la **solución obvia**: cuando el crecimiento se frena, se empuja más fuerte el mismo ciclo de refuerzo (más publicidad, más promociones, más esfuerzo de venta). Eso aprieta más contra el límite y el resultado puede ser un retroceso. La salida es mirar el límite, no el motor.

**La tienda en línea de Alimentos Ejemplo** es el caso. Se relanzó en julio de 2025 y tenía **2.400 clientes** con compra en los últimos 90 días en junio de 2025; en diciembre de 2026 tenía **14.000**. Cada cliente hace unos **0,4 pedidos por mes** (5.600 pedidos en diciembre de 2026). El motor es el ciclo de refuerzo R «boca a boca»: más clientes recomiendan más, y las recomendaciones traen clientes nuevos. El reparto lo hace un operador tercerizado con un contrato de **6.000 pedidos por mes**. Con unos 15.800 clientes, en **febrero de 2027**, los pedidos llegan a unos 6.300 y se topa con el contrato. La ocupación del reparto sube, y las entregas tardías pasan de un **4 %** cuando el reparto está por debajo del 80 % de su capacidad a un **15 %** cuando está al 100 %. Las entregas tardías producen quejas, y las quejas apagan el boca a boca: ahí aparece el ciclo de equilibrio B «reparto». Hay un segundo límite más lejano, el **mercado potencial** de 35.000 hogares en las zonas con reparto, pero el reparto llega primero.

**Crecimiento con subinversión** (*growth and underinvestment*). Es una variante con una diferencia clave: **el límite se podía mover**. La capacidad se puede ampliar, y hay una presión natural para ampliarla cuando el servicio se deteriora. La subinversión aparece cuando esa presión se debilita: como las entregas tardías «no son tan graves», o «son un problema pasajero», no se invierte, el servicio se deteriora más, el crecimiento se frena, y el freno parece confirmar que no hacía falta ampliar. Es una profecía autocumplida. Dos rasgos la distinguen: la **demora** (ampliar un contrato, contratar o construir tarda) y una **tolerancia** que baja el estándar sin que nadie lo decida.

En la tienda, la capacidad de reparto no se amplió porque las entregas tardías se tomaron como un costo del crecimiento y no como una señal. La decisión de qué hacer con el contrato es del capítulo 15 ([puntos de palanca](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html)); aquí interesa el diagnóstico.

*Diagrama: **Dos arquetipos de crecimiento con la tienda en línea.** Arriba, límites del crecimiento: el ciclo de refuerzo R (clientes, boca a boca, clientes nuevos) y el ciclo de equilibrio B que aparece al llenarse el reparto (más clientes, más ocupación del reparto, más entregas tardías, menos boca a boca). Abajo, crecimiento con subinversión: la ocupación genera entregas tardías, que debilitan los pedidos y, con demora, producen presión para ampliar la capacidad; pero la tolerancia («no son tan graves») le resta fuerza a esa presión.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html#09-diagrama-2))

### Práctica (en el navegador): Prueba cuánto contrato de reparto necesita la tienda

Abre una hoja de cálculo gratuita: [LibreOffice Calc](https://www.libreoffice.org/download/download-libreoffice/), Excel en línea o Google Sheets. Vas a mover el contrato de reparto y ver qué pasa con la ocupación, con los clientes del modelo de Bass del capítulo 8.

1. En la columna A escribe los clientes de la tienda, en cinco filas: 9.000 (junio de 2026), 14.000 (diciembre de 2026), 15.800 (febrero de 2027), 19.500 (junio de 2027) y 28.500 (junio de 2028). Son los mismos números redondeados del capítulo 8, que supone que el reparto aguanta cualquier cantidad de pedidos.
2. En la columna B calcula los pedidos por mes: `=A2*0,4` (con punto decimal si tu hoja lo pide) y cópiala hacia abajo.
3. En la celda D2 escribe el contrato, 6.000. En la columna C calcula la ocupación: `=B2/$D$2`, con formato de porcentaje, y cópiala hacia abajo.
4. Cambia D2 a 8.000, luego a 12.000 y luego a 14.000, y anota la ocupación de cada fecha.

**Qué observar:** con 6.000 pedidos de contrato, la ocupación pasa de 100 % en febrero de 2027 (105 %) y llega a cerca de 190 % en junio de 2028. Con 8.000 el tope llega más tarde, después de junio de 2027 (97,5 %). Con 12.000 la ocupación de junio de 2028 es de 95 %, y con 14.000, de 81 %, apenas sobre el 80 % bajo el que las entregas tardías eran de 4 %. El contrato es un límite que se puede mover con solo cambiar una celda; el mercado potencial de 35.000 hogares no está en la hoja, y ninguna celda lo mueve. Es la diferencia entre subinversión y límite fijo.

¿Cómo distinguir los dos? Con una pregunta: **¿el límite es fijo o se puede mover invirtiendo?** El mercado de 35.000 hogares es un límite fijo; el contrato de reparto se puede ampliar. Si se puede mover y no se mueve, es subinversión; y la trampa de la subinversión es que casi siempre se ve en retrospectiva, cuando el cliente que se fue ya no vuelve.

## Desplazar la carga y arreglos que fallan

Los dos siguientes arquetipos hablan de remedios.

**Desplazar la carga** (*shifting the burden*). Hay un problema (el síntoma) con dos tipos de solución. Una es **sintomática**: rápida, barata, visible, y alivia el síntoma ya. La otra es **fundamental**: ataca la causa, pero es lenta, cara y no se nota hasta mucho después. Se elige la rápida, que funciona. Y aquí está la trampa: la solución rápida **debilita la solución de fondo**, con un efecto lateral que le quita capacidad. Con el tiempo el sistema se vuelve dependiente, como quien toma analgésicos para un dolor que tiene una causa. Meadows lo llama **adicción** (*addiction*), y cuando el que lo resuelve es de afuera (un consultor, un bombero, un héroe) la dependencia se llama «desplazar la carga hacia el interventor».

El caso son **los turnos dobles y las horas extra en la planta**. Las salidas se concentran allí: la rotación es de cerca del 20 % al año, unas 17 personas por mes en la empresa, y más de una de cada cuatro personas en la planta. Cuando faltan personas, la solución rápida es pedir turnos dobles a quienes se quedaron. Alivia el síntoma esa semana. La solución de fondo es **contratar y retener**, que tiene una demora de unos 3 meses (publicar, entrevistar, contratar) y requiere cambiar qué hace que la gente se quede. Pero los turnos dobles producen cansancio, el cansancio produce salidas, y las salidas debilitan la retención. El ciclo R «agotamiento» del capítulo 7 es el efecto lateral de este arquetipo, y por eso los dos remedios de enero (cambiar a dos supervisores y subir el sueldo de entrada) no lo tocaron: ninguno es la solución de fondo. El rediseño del sistema de personas es de «Equipos de alto desempeño», que parte de este mismo problema ([capítulo 1](https://aaramirez.github.io/equipos-de-alto-desempeno/01-que-es-un-sistema.html)).

**Arreglos que fallan** (*fixes that fail*). Parece lo mismo y es distinto. Aquí no hay una solución de fondo que se debilite: hay **un solo arreglo**, que funciona de verdad, pero que con una demora produce una **consecuencia no deseada** que empeora el problema que quería resolver y empuja a aplicar el arreglo otra vez. El arreglo se repite mientras el daño crece, y el daño llega tarde, así que quien aplica el arreglo ve primero la mejora y mucho después la factura. Una regla práctica para distinguirlos: en **desplazar la carga**, el efecto lateral golpea a *la otra solución*; en **arreglos que fallan**, golpea *al problema mismo*.

El caso es **la ruta del sur consolidada**. El 6 de julio de 2026 logística pasó de dos camiones chicos a un camión grande para el sur y subió los pallets a seis pisos. El flete bajó, unos **US$180.000 al año**. Pero el cartón se especificó para **cuatro pisos**: las devoluciones por caja aplastada pasaron de unas **308 a unas 346 cajas por semana**. El 30 de noviembre de 2026 se puso una regla de pisos en la orden de despacho y bajaron a unas 318; la semana del 11 de enero de 2027 empezaron las rutas urbanas, el transportista armó pallets nuevos por su cuenta y volvieron a 334. Entre septiembre y noviembre de 2026, las ventas del Sur cayeron un 8,8 % contra el mismo período de 2025, y la caída se concentra en las cuatro cadenas grandes del sur. El ahorro fue visible desde el primer mes; el costo, meses después. Las devoluciones y la reposición de lo dañado suben el costo total del despacho al sur, el mismo costo que la consolidación quería bajar, y eso empuja a buscar el ahorro por el mismo camino. El remedio de fondo (cajas reforzadas para el sur) es de «La voz del cliente y del usuario» ([causa raíz de los reclamos](https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html)).

*Diagrama: **Dos arquetipos de remedios que no resuelven.** Arriba, desplazar la carga con los turnos dobles: las personas que faltan activan los turnos dobles (ciclo B rápido) y también contratar y retener (ciclo B con demora); los turnos dobles aumentan el cansancio y las salidas, que debilitan contratar y retener y cierran un ciclo R. Abajo, arreglos que fallan con la ruta del sur: el costo total del despacho al sur activa la consolidación, que lo reduce (ciclo B), pero con demora produce cajas aplastadas, devoluciones y reposición, que vuelven a subir ese costo total y empujan a seguir por el mismo camino (ciclo R).* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html#09-diagrama-3))

El laboratorio siguiente deja repetir el arreglo y ver, mes a mes, cómo se separan lo que se ve y lo que cuesta de verdad.

> **Laboratorio interactivo: Arreglos que fallan**
>
> Aplica la solución rápida (consolidar las rutas del sur) una, dos, tres o cuatro veces, y mira dos gráficas: las cajas aplastadas por semana, que parten de 308 y suben 38 por cada aplicación, y el ahorro de flete por mes, que llega entero desde el primer mes. Cambia la demora del efecto no deseado: cuanto más tarda en llegar, más tiempo dura la ilusión de que el arreglo funciona. Luego suma la solución de fondo (cajas reforzadas) desde el mes 13. Un paso reproduce las cifras de este caso: US$15.000 de ahorro al mes (US$180.000 al año) y 346 cajas por semana. Las repeticiones y la forma de las curvas son ilustrativas. El costo total del despacho al sur se calcula en la visita de las cadenas, en el capítulo 12.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html#09-lab-2

## Erosión de metas y escalada

Estos dos arquetipos hablan de lo que se acepta y de lo que se compite.

**Erosión de metas** (*eroding goals* o *drifting goals*; Meadows lo llama **deriva hacia el bajo desempeño**, *drift to low performance*). Hay una meta y un resultado real, y la distancia entre los dos, la **brecha**, activa dos ciclos de equilibrio. Uno es el esfuerzo por mejorar el resultado, que es lento y cuesta. El otro es **bajar la meta**, que es inmediato y no cuesta nada. Cuando los dos compiten, gana el rápido: la meta se relaja un poco, la brecha se cierra en el papel, y como el resultado sigue igual, la meta se relaja otra vez. Nadie decide bajar el estándar: simplemente cada vez es un poco más cómodo mirar el resultado reciente que la meta original. Meadows agrega un detalle que explica la lentitud: la meta se fija mirando el desempeño *pasado reciente*, así que cada pequeño empeoramiento se vuelve el nuevo punto de partida.

El caso es **el plazo de entrega estándar de 48 horas**. Se definió así, y con el tiempo se volvió 72 «porque siempre se demora». El almacén tiene su propio estándar (de 12 horas pasó a 24). Ninguna reunión decidió relajar el plazo: un mes se aceptó un retraso, otro mes otro, y las nuevas cifras se volvieron la referencia. La salida es **anclar la meta**: fijarla contra algo externo o histórico que no se pueda mover sin que se note (el mejor desempeño pasado, la promesa al cliente) y dejar que cualquier cambio de meta pase por una decisión explícita, con evidencia. La definición de metas y umbrales con revisión periódica se explica en «Definir indicadores» ([metas y umbrales](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html)).

**Escalada** (*escalation*). Dos partes, cada una con su propio ciclo de equilibrio («si el otro me pasa, respondo»), se conectan de modo que la acción de una amenaza a la otra. El resultado es un **ciclo de refuerzo entre los dos**: cada ronda sube la apuesta, y las dos partes terminan gastando más de lo que ninguna quería gastar. Es la estructura de la carrera armamentista, que el matemático y meteorólogo Lewis Fry Richardson modeló con ecuaciones en la primera mitad del siglo XX, y es la de las guerras de precios, de promociones y de presupuestos entre áreas. La solución obvia, responder a la jugada del otro, es la que mantiene el ciclo andando. La salida pasa por **cambiar la meta**: dejar de «ganarle al competidor» y pasar a «ganar margen por cliente», o por **desescalar unilateralmente**, con una señal clara, para romper el ciclo.

El caso es **la guerra de descuentos con un competidor en las cadenas del sur**. El competidor baja el precio; Alimentos Ejemplo responde con un descuento mayor; el competidor responde, y así. Las cadenas, que no son tontas, aprenden a esperar la próxima ronda. Para Marcela la respuesta con descuento parece una defensa; en el diagrama es una de las dos mitades de un ciclo de refuerzo.

*Diagrama: **Dos arquetipos de metas y de competencia.** Arriba, erosión de metas: la brecha entre el plazo real y el estándar de 48 horas activa dos ciclos de equilibrio, mejorar el plazo real (lento, con demora) o relajar el estándar (inmediato); gana el cambio rápido y el estándar sube de 48 a 72 horas. Abajo, escalada: la amenaza para Alimentos Ejemplo provoca su descuento, que amenaza al competidor, cuyo descuento amenaza a Alimentos Ejemplo; es un ciclo de refuerzo entre dos.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html#09-diagrama-4))

## Éxito para los exitosos y la tragedia de los comunes

Los últimos dos arquetipos tienen que ver con **recursos que se reparten**.

**Éxito para los exitosos** (*success to the successful*). Hay dos actividades o dos grupos que compiten por los mismos recursos (presupuesto, horas de máquina, atención de la dirección). Cada uno tiene su ciclo de refuerzo: más recursos, más éxito, más recursos. Pero como los recursos son los mismos, **lo que recibe uno se resta al otro**. Cualquier ventaja pequeña del principio se amplifica: el que va un poco mejor recibe más, rinde más, recibe más, y el otro languidece. Se parece al **efecto Mateo** (*Matthew effect*) que el sociólogo Robert K. Merton describió en la ciencia en 1968: a quien tiene se le dará más. La trampa es que el resultado parece justo (los recursos van a quien rinde) cuando en realidad el rendimiento es en buena parte consecuencia del reparto.

El caso es **Galletas de avena contra Arvejas en conserva**. Galletas de avena se queda con el mejor horario de la planta y con la inversión. Arvejas en conserva, con menos horas buenas y sin inversión, rinde menos, y por eso recibe menos. No es que el producto sea malo: en la encuesta de Andrea Salas a 120 consumidores de Arvejas en conserva, el 73,3 % se declaró satisfecho con el sabor, aunque solo el 40,0 % con el precio. La salida es **romper el ciclo con una regla**: reservar un mínimo de recursos protegidos para el que va detrás, evaluar por potencial y no solo por resultado pasado, o decidir con evidencia, y a la vista de todos, que se va a abandonar una línea. Lo que no sirve es dejar que el reparto lo decida por inercia.

**La tragedia de los comunes** (*tragedy of the commons*). El nombre viene del ensayo que el ecólogo Garrett Hardin publicó en la revista *Science* en 1968. Un pastizal es de todos. Cada pastor gana por completo con cada vaca que suma y paga solo una parte del daño al pasto, que reparte entre todos. Todos razonan igual, suman vacas, y el pasto se agota. Es un ciclo de refuerzo (el uso crea más motivo para usar) sobre un recurso común que se agota o se degrada. La solución obvia, «yo sacaré más antes de que se acabe», es la que acelera el desastre.

El caso es **el equipo de TI de 12 personas**, al que todas las áreas le piden urgencias. Cada área gana marcando su pedido como urgente. Pero con todos los pedidos urgentes, la carga sobre TI sube, la capacidad efectiva baja (cambio de tarea, interrupciones, nada se termina), el tiempo de respuesta sube, y las áreas, para ser atendidas, marcan más cosas como urgentes. **Ricardo Sandoval** reconoce el patrón en cuanto lo ve: nadie es culpable, y cada área tiene razones.

La salida no es la que se espera. Elinor Ostrom, que recibió el premio Nobel de Economía en 2009, mostró que los recursos comunes se gestionan bien, sin que haga falta privatizarlos ni que mande el Estado, cuando se cumplen unas condiciones: **límites claros** sobre quién usa el recurso y cuánto, **reglas hechas con los propios usuarios**, **uso visible** para todos y **consecuencias graduadas** para quien se pasa. En TI eso se traduce en una cola única y visible, un presupuesto de horas por área y un criterio compartido de qué es urgente.

*Diagrama: **Dos arquetipos de recursos que se reparten.** Arriba, éxito para los exitosos: el éxito de Galletas de avena le da horario de planta e inversión, que refuerzan su éxito; Arvejas en conserva tiene un ciclo igual, pero los recursos que recibe Galletas se restan de los suyos. Abajo, tragedia de los comunes: las urgencias de cada área aumentan la carga sobre TI, que reduce su capacidad efectiva, lo que alarga el tiempo de respuesta y empuja a todas las áreas a pedir más urgencias (dos ciclos de refuerzo).* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html#09-diagrama-5))

> **Un caso real.** Las comunidades de pastores de los Alpes suizos, como la aldea de Törbel, administran sus pastos comunes desde hace siglos con reglas escritas: cuántas vacas puede subir cada familia en verano, quién vigila y qué multa paga quien se pasa. Los pastos no se agotaron. La lección para una empresa es que la tragedia de los comunes no es inevitable: aparece donde nadie ve quién usa cuánto y no hay regla, y desaparece cuando el uso se hace visible y las reglas las acuerdan quienes usan el recurso. El trabajo de campo en Törbel lo hizo el antropólogo Robert Netting (*Balancing on an Alp*, 1981), y Elinor Ostrom retomó ese caso en *Governing the Commons* (1990).

## Los arquetipos en el comité de Alimentos Ejemplo

Inés y Daniela ponen las ocho tarjetas sobre la mesa y piden a cada persona del comité que elija la que reconozca como suya. **Julieta Olmedo**, la gerenta de personas, toma la de los turnos dobles. Ricardo Sandoval toma la de TI. **Federico Lagos**, de operaciones, toma la de Galletas de avena y Arvejas en conserva, y se ríe cuando dice que en su planta «todos quieren el mejor horario». Marcela toma la de los descuentos y también la de la tienda en línea, que comparte con otros.

Lo que pasa a continuación es lo que Daniela esperaba: el comité empieza a hablar de las situaciones sin hablar de las personas. Nadie pregunta de quién fue la culpa de la ruta del sur; preguntan dónde falló la solución obvia y por qué falló. Los problemas dejan de ser anécdotas de cada área y se ven como lo que son: **ocho formas de una misma lógica**.

*Diagrama: **Los ocho arquetipos del comité del jueves 20 de mayo de 2027.** Tabla de cuatro columnas: el arquetipo, los ciclos que lo forman, el caso de Alimentos Ejemplo y la solución obvia que falla. Límites del crecimiento es la tienda en línea («vender más»); crecimiento con subinversión, el reparto de la tienda; desplazar la carga, los turnos dobles; arreglos que fallan, la ruta del sur consolidada; erosión de metas, el plazo de 48 horas que pasó a 72; escalada, la guerra de descuentos; éxito para los exitosos, Galletas de avena y Arvejas en conserva; tragedia de los comunes, el equipo de TI.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html#09-diagrama-6))

Una advertencia que Inés repite: los arquetipos de la tabla **no son excluyentes**. La tienda en línea es límites del crecimiento y también subinversión; la ruta del sur es arreglos que fallan y, mientras la regla de pisos sea el único remedio y las cajas reforzadas no lleguen, también desplazar la carga. Muchos problemas reales son dos o tres arquetipos enlazados, y el diagrama de uno es el punto de partida del otro.

Ahora tú. El laboratorio siguiente presenta ocho situaciones de empresas distintas, sin relación con Alimentos Ejemplo. Elige el arquetipo de cada una: al responder, el laboratorio dibuja el diagrama correcto y explica por qué.

> **Laboratorio interactivo: ¿Qué arquetipo es?**
>
> Lee cada situación y elige entre los ocho arquetipos. Al responder, el diagrama causal del arquetipo correcto aparece con sus ciclos R y B, sus signos y sus demoras, y una explicación corta de por qué la solución obvia falla. Fíjate, antes de elegir, en tres cosas: qué ciclo de refuerzo empuja, qué lo frena y si el problema tiene una solución rápida que alivia hoy y daña después.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html#09-lab-1

La decisión del día es sencilla. Ricardo decide que los ocho diagramas queden en la pared de la sala del comité, y que a partir de la próxima sesión, antes de aprobar un remedio para cualquiera de los ocho casos, el comité conteste una pregunta: **¿qué arquetipo es, y dónde falla la solución obvia?** El capítulo 15 ordena estos remedios según su fuerza de palanca, y el capítulo 16 convierte esa pregunta en un hábito del comité.

> **En la práctica.** Para trabajar con un arquetipo sin caer en el dibujo bonito, Daniela usa una ficha de una página con cuatro casillas. **El ciclo que empuja**: qué se refuerza y con qué datos se ve (una serie de varios años, no un mes). **El ciclo que frena**: qué es limitado, o qué corrige en sentido contrario, y con cuánta demora. **La solución obvia**: qué se hizo o se va a hacer, quién la propuso y a quién le conviene hoy. **La solución de fondo**: qué cambia la estructura, por qué nadie la eligió y cuánto tarda en notarse. Si no se puede llenar una casilla con un dato, el arquetipo sigue siendo una hipótesis.

La idea clave: **Reconocer el arquetipo es saber de antemano dónde falla la solución obvia.**

### Pruébate

- **¿Qué es un arquetipo de sistema y por qué es una hipótesis y no un veredicto?**
  Respuesta: Una combinación de ciclos R y B, a menudo con demoras, que se repite en situaciones distintas con el mismo comportamiento. Es una hipótesis porque hay que comprobar que los ciclos y las demoras de verdad estén en la situación; si falta uno, no es ese arquetipo.
- **En un diagrama causal, ¿qué indican los signos «+» y «−», las dos rayas «//» y las letras R y B?**
  Respuesta: El «+» significa que las variables se mueven en el mismo sentido y el «−», en sentido contrario; «//» marca una demora; R es un ciclo de refuerzo (número par de «−») y B un ciclo de equilibrio (impar).
- **¿Cómo se distinguen límites del crecimiento y crecimiento con subinversión?**
  Respuesta: En límites del crecimiento el límite es fijo (el mercado, por ejemplo); en subinversión el límite se puede mover ampliando la capacidad, pero la presión para hacerlo se debilita porque el deterioro se tolera.
- **¿Cómo se distinguen desplazar la carga y arreglos que fallan?**
  Respuesta: En desplazar la carga el efecto lateral de la solución rápida debilita la solución de fondo; en arreglos que fallan hay un solo arreglo y su consecuencia, con demora, empeora el problema mismo.
- **¿Por qué baja la meta en la erosión de metas, si nadie decide bajarla?**
  Respuesta: Porque bajar la meta cierra la brecha de inmediato y sin costo, mientras que mejorar el resultado tarda; con el tiempo gana el cambio rápido y la meta se toma del desempeño reciente.
- **¿Por qué la solución obvia de una escalada la mantiene andando?**
  Respuesta: Porque responder a la jugada del otro es la mitad del ciclo de refuerzo entre los dos: cada respuesta es la amenaza que dispara la siguiente.
- **¿Qué condiciones, según Ostrom, permiten gestionar bien un recurso común?**
  Respuesta: Límites claros de quién lo usa y cuánto, reglas hechas con los usuarios, uso visible para todos y consecuencias graduadas para quien se pasa.
- **En la ruta del sur, el flete bajó unos US$180.000 al año y las cajas aplastadas subieron de 308 a 346 por semana. ¿Por qué el arreglo parecía funcionar?**
  Respuesta: Porque el ahorro se ve desde el primer mes y el efecto no deseado llega con demora, así que quien aplica el arreglo ve la mejora mucho antes que la factura.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué críticas recibió el ensayo de Hardin de 1968, y por qué muchos autores dicen que describe un recurso de «acceso abierto» y no un bien común con reglas?
   Pista: busca «Hardin tragedy of the commons critics open access».
2. ¿Qué ejemplos del efecto Mateo hay en la educación o en los mercados, como la lectura en la escuela o las empresas que dominan un sector?
   Pista: busca «Matthew effect education Stanovich reading».
3. ¿Cómo modeló Lewis Fry Richardson la carrera armamentista y qué dicen sus ecuaciones sobre las guerras de precios?
   Pista: busca «Richardson arms race model differential equations».
4. ¿Qué otros arquetipos describen Senge y Daniel Kim, como «adversarios accidentales», «soluciones rápidas» o «el atractivo» (*attractiveness principle*)?
   Pista: busca «system archetypes Daniel Kim Systems Archetypes I».
5. ¿Qué ocho trampas de sistemas describe Donella Meadows en *Thinking in Systems* y cómo las nombra?
   Pista: busca «Meadows system traps policy resistance drift to low performance».

### Para saber más

- [Wikipedia: System archetype](https://en.wikipedia.org/wiki/System_archetype) · resumen de los arquetipos con sus diagramas (en inglés)
- [Wikipedia: The Fifth Discipline](https://en.wikipedia.org/wiki/The_Fifth_Discipline) · el libro de Peter Senge (1990) que los difundió (en inglés)
- [Wikipedia: Tragedy of the commons](https://en.wikipedia.org/wiki/Tragedy_of_the_commons) · el ensayo de Hardin y las críticas (en inglés)
- [Premio Nobel de Economía 2009: Elinor Ostrom](https://www.nobelprize.org/prizes/economic-sciences/2009/ostrom/facts/) · datos de su obra sobre los recursos comunes (en inglés)
- [Wikipedia: Matthew effect](https://en.wikipedia.org/wiki/Matthew_effect) · la acumulación de ventajas de Merton (en inglés)
- [Wikipedia: Lewis Fry Richardson](https://en.wikipedia.org/wiki/Lewis_Fry_Richardson) · su modelo de la carrera armamentista (en inglés)
- [Capítulo 1 de «Equipos de alto desempeño»](https://aaramirez.github.io/equipos-de-alto-desempeno/01-que-es-un-sistema.html) · de la misma biblioteca: el sistema de la rotación visto como estructura
