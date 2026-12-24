---
titulo: "Diagramas causales: dibujar un sistema con flechas, signos y ciclos"
curso: "Teoría de sistemas: pensar la empresa como un sistema"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Diagramas causales: dibujar un sistema con flechas, signos y ciclos

*El jueves 22 de abril de 2027, en la sexta sesión del taller, Inés Benavides y Daniela Ortiz dibujan con el comité de dirección de Alimentos Ejemplo el diagrama de un problema que ya se intentó resolver dos veces: la rotación en la planta. Este capítulo enseña la notación con que se dibuja un sistema (variables, flechas con signo, ciclos que refuerzan o equilibran, demoras), cómo se cuentan los signos para saber de qué tipo es cada ciclo, los errores que más se repiten y cómo se pasa del diagrama causal al de existencias y flujos que se simula en el siguiente capítulo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html.

Es el jueves 22 de abril de 2027, sexta sesión del taller, en la sala del comité de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano, con 1.000 empleados y 20 áreas. Todo en este curso es **sintético**: la empresa, las personas y las cifras son inventadas para enseñar. **Ricardo Benavides**, el director general, pidió el taller para que el comité «deje de buscar culpables y empiece a ver estructuras». **Inés Benavides**, ingeniera de alimentos en calidad, y **Daniela Ortiz**, jefa de planificación estratégica, lo conducen. Hasta hoy el comité aprendió a mirar existencias y flujos, ciclos y demoras. Hoy tiene que aprender a dibujarlos.

Daniela elige el problema con el que nadie del comité quedó conforme: la rotación. Cada año se va cerca de una quinta parte de la empresa, unas 200 personas, casi 17 por mes, y las salidas se concentran en la planta, donde se va más de una de cada cuatro personas al año. En enero de 2027 se decidieron dos remedios: **Federico Lagos** cambió a dos supervisores de planta (en enero) y **Julieta Olmedo** subió 8 % el sueldo de entrada de planta, desde el 1 de marzo. A hoy, 22 de abril, todavía no se ve efecto en la rotación. Daniela se para frente a la pizarra con un marcador y no escribe una causa: escribe una variable, «Plantilla».

«Hasta ahora hablamos de ciclos con palabras», dice Inés. «Hoy los vamos a dibujar, con una notación que se lee igual en cualquier empresa del mundo. Si el dibujo está bien hecho, cualquiera del comité puede recorrerlo con el dedo y decir qué empuja a qué».

Este capítulo es el dueño de esa notación en el curso: los siguientes capítulos la usan sin volver a explicarla. Los ciclos de refuerzo y de equilibrio se vieron en [Realimentación](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html) y las demoras en [Demoras y oscilación](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html). Aquí se aprende a dibujarlos y a revisarlos.

## Variables, enlaces y polaridad

> **Imagínalo así.** El mapa del metro. No dibuja las calles, ni las distancias, ni el color de los edificios: solo las estaciones y qué línea conecta con cuál. Por eso un visitante, con el mapa en la mano, entiende en un minuto cómo llegar a cualquier parte de una ciudad que no conoce. Un diagrama causal hace lo mismo con un problema de la empresa: deja de lado el detalle y dibuja solo las **variables** y **qué empuja a qué**. Pierde exactitud y gana algo más valioso: que todos miren el mismo dibujo.

Un **diagrama de ciclos causales** (*causal loop diagram*, CLD) tiene tres piezas:

- Una **variable** (*variable*) es una cantidad que puede subir o bajar con el tiempo: la plantilla, las vacantes, el cansancio. Se escribe dentro de un recuadro o simplemente como un rótulo.
- Un **enlace** (*link*) es una flecha que va de una variable a otra y dice que la primera **influye** en la segunda. La flecha sale de la causa y llega al efecto.
- Una **polaridad** (*polarity*) es el signo que lleva cada enlace, junto a la punta de la flecha, y dice en qué sentido se mueve el efecto.

La polaridad es la parte que más se confunde, así que conviene decirla despacio:

- **«+»** (signo más): las dos variables se mueven **en el mismo sentido**. Si la causa sube, el efecto sube más de lo que habría subido; si la causa baja, el efecto baja más de lo que habría bajado. Más horas extra, más cansancio. Menos horas extra, menos cansancio.
- **«−»** (signo menos): las dos variables se mueven **en sentido contrario**. Si la causa sube, el efecto baja; si la causa baja, el efecto sube. Más plantilla, menos vacantes. Menos plantilla, más vacantes.

La frase «más de lo que habría subido» importa. Quiere decir que la polaridad compara contra lo que habría pasado **sin esa causa**, con todo lo demás igual. Así lo formula John Sterman, de la escuela de dinámica de sistemas del MIT, en su libro *Business Dynamics* (2000). Cuando la causa es una existencia que se acumula, el signo se lee de otra manera: un «+» quiere decir que la causa **suma** a la existencia, y un «−» que **resta**. Cada contratación suma a la plantilla (+) y cada salida resta (−).

Dos advertencias que ahorran discusiones inútiles:

1. **El signo no dice si algo es bueno o malo.** Dice si dos variables se mueven juntas o al revés. «Más cansancio, más salidas» lleva un «+» y es malo; «más contrataciones, más plantilla» lleva un «+» y es bueno.
2. **El signo es una afirmación sobre una causa.** Antes de dibujar la flecha se hace la pregunta de prueba: si cambiara solo la primera variable, ¿cambiaría la segunda, y en qué sentido?

*Diagrama: **La polaridad y el nombre de las variables.** Arriba, dos flechas con su signo junto a la punta: de «Horas extra» a «Cansancio» un «+» (las dos se mueven juntas) y de «Plantilla» a «Vacantes» un «−» (se mueven al revés). Abajo, tres pares de nombres: lo de la izquierda es una acción o un problema vago («Contratar más gente», «Mejorar la calidad», «Problemas con el reparto») y lo de la derecha es una cantidad que sube y baja («Contrataciones por mes», «Defectos por mil cajas», «Entregas tardías (%)»). Para leerla, comprueba que a cada variable de la derecha le puedes preguntar «¿sube o baja?».* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html#07-diagrama-1))

También importa **cómo se nombran las variables**. Una variable es una cantidad, no una acción: «Contrataciones por mes» sirve y «Contratar más gente» no, porque una acción no sube ni baja y no se le puede poner un signo. Tampoco sirve un nombre que ya trae una dirección («Mejorar la calidad»): se escribe la cantidad neutra («Defectos por mil cajas») y la flecha dirá si sube o baja. Un buen nombre es corto, es un sustantivo y se podría medir, aunque hoy nadie lo mida.

## Identificar ciclos: contar los signos menos

Un enlace suelto solo propaga un cambio: la causa mueve al efecto y ahí termina. Lo interesante aparece cuando las flechas **vuelven al punto de partida** y forman un **ciclo de realimentación** (*feedback loop*): el efecto, a su vez, influye en su propia causa. Para encontrar un ciclo se elige una variable, se sigue la flecha que sale de ella, luego la siguiente, y se continúa hasta llegar otra vez a la primera.

Ya se vio que hay dos tipos. Un **ciclo de refuerzo** (*reinforcing loop*, **R**) amplifica lo que pasa: lo que sube hace subir más, lo que baja hace bajar más. Un **ciclo de equilibrio** (*balancing loop*, **B**) corrige: compara el estado de una variable con una meta y empuja para cerrar la diferencia. Para saber de cuál se trata **no hace falta simular nada**: se cuentan los signos menos de la vuelta completa.

- **Cero o un número par de «−»: ciclo de refuerzo (R).**
- **Un número impar de «−»: ciclo de equilibrio (B).**

La razón es simple si se piensa en un empujón que da la vuelta. Cada «+» entrega el empujón en el mismo sentido y cada «−» lo invierte. Después de un número par de inversiones, el empujón vuelve en el sentido en que salió y se suma al original: el cambio se amplifica. Después de un número impar, vuelve invertido y se opone al original: el cambio se corrige.

Dos ejemplos que ya conoce el comité, ambos de la tienda en línea que se estudió en [Realimentación](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html). El **boca a boca**: más clientes, más recomendaciones (+), más clientes nuevos (+), más clientes (+). Cero signos «−», número par: refuerzo. La **reposición** de la plantilla: más plantilla, menos vacantes (−); más vacantes, más contrataciones (+); más contrataciones, más plantilla (+). Un solo signo «−», número impar: equilibrio.

*Diagrama: **Contar los signos de la vuelta.** A la izquierda, el ciclo R «boca a boca» de la tienda en línea: Clientes, Recomendaciones y Clientes nuevos, con tres enlaces «+» y ningún «−»: refuerzo. A la derecha, el ciclo B «reposición» de la plantilla: Plantilla, Vacantes y Contrataciones, con un enlace «−» y dos «+»; la flecha de Vacantes a Contrataciones lleva dos rayas cruzadas, la marca de una demora de unos tres meses. Abajo, la regla: 0 o par es refuerzo, impar es equilibrio. Para leerla, sigue cada círculo con el dedo y cuenta los menos.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html#07-diagrama-2))

Un ciclo se marca con una letra, **R** o **B**, en el centro, rodeada de una flecha circular que indica el sentido de la vuelta. Esa pequeña marca ahorra explicaciones: quien mira el diagrama ve de inmediato dónde hay amplificación y dónde hay corrección.

> **Laboratorio interactivo: Arma el diagrama**
>
> Seis variables de la rotación (plantilla, salidas, vacantes, contrataciones, turnos dobles y cansancio) y diez flechas posibles. Elige el signo de cada una y mira qué ciclos aparecen, de qué tipo son y cuántos signos «−» tiene cada vuelta. Después compara con el diagrama de la rotación: cambia un solo signo y mira cómo un ciclo de refuerzo se vuelve de equilibrio.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html#07-lab-1

Dos precisiones para no equivocarse al contar. Primera: el tipo de un ciclo **no depende del punto de partida**; se llega al mismo resultado empezando por cualquier variable. Segunda: **R no quiere decir «malo» ni B «bueno»**. Un refuerzo puede ser un círculo virtuoso (el boca a boca que trae clientes) o vicioso (el agotamiento que trae renuncias). Un equilibrio puede ser sano (el termostato) o puede frenar algo que se quería que creciera.

## Marcar las demoras y nombrar los ciclos

Una **demora** (*delay*) es el tiempo que pasa entre la causa y su efecto. En el diagrama se marca con **dos rayas cruzadas «//»** sobre la flecha que la tiene, como se ve en el ciclo de reposición. No se marcan todas las flechas: solo las que tardan lo bastante como para cambiar el comportamiento, como los tres meses que pasan entre abrir una vacante y que la persona nueva esté trabajando (publicar el aviso, entrevistar, decidir, cumplir el preaviso y aprender el puesto).

Marcar la demora importa porque, como se vio en [Demoras y oscilación](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html), un ciclo de equilibrio con demora no se acerca tranquilo a su meta: se pasa, corrige de más y oscila. Un diagrama que no marca las demoras hace que el equilibrio parezca más dócil de lo que es. La regla práctica es preguntarse, en cada flecha de un ciclo B: **¿cuánto tarda en notarse este efecto, comparado con el tiempo que tarda el problema en cambiar?** Si la respuesta es «mucho», lleva «//».

El último gesto de un buen diagrama es **darle nombre a cada ciclo**. El nombre es una palabra o dos que cuentan la historia del ciclo, sin usar el signo: «boca a boca», «saturación del mercado», «reposición», «agotamiento». Un ciclo con nombre se puede mencionar en una reunión («esto es el agotamiento que empuja a la reposición»); un ciclo sin nombre queda como un círculo de flechas que nadie recuerda. Cuando un comité se acostumbra a esos nombres, empieza a reconocer los ciclos en cada problema nuevo, que es el primer paso hacia los arquetipos del [capítulo 9](https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html).

En resumen, un ciclo bien dibujado lleva cuatro cosas: variables que son cantidades, un signo en la punta de cada flecha, «//» donde hay demora y, en el centro, su letra (R o B) con la flecha circular y su nombre.

## Errores frecuentes: acciones en vez de variables, flechas que no son causas y diagramas que lo explican todo

Los errores de los diagramas causales son pocos y se repiten tanto que conviene tener la lista a mano. Daniela la escribe en una esquina de la pizarra, porque el comité los va a cometer apenas tome el marcador.

**1. Acciones en lugar de variables.** «Contratar más gente», «Mejorar la comunicación», «Reducir costos». Una acción no es una cantidad: no sube ni baja. La corrección es nombrar lo que se mide («Contrataciones por mes», «Reuniones de coordinación por semana», «Costo por caja»). Cuando uno se sorprende escribiendo un verbo, es una acción.

**2. Signos equivocados.** Es el error más peligroso, porque un solo signo al revés cambia el tipo de un ciclo y, con él, la conclusión. Si en el ciclo del agotamiento alguien pone «−» entre turnos dobles y cansancio, el diagrama cuenta tres signos menos y el agotamiento sale como un ciclo de equilibrio que se corrige solo, cuando en la planta ocurre lo contrario. Para revisar un signo se repite la pregunta de prueba: «si suben los turnos dobles, y todo lo demás queda igual, ¿el cansancio sube o baja?».

**3. Flechas que no son causas.** Dos cosas que suben y bajan juntas no se causan entre sí. Las ventas de helado y los ahogamientos suben juntas en verano, y nadie piensa que el helado ahoga: las dos las mueve el calor, que es una **causa común**. En una empresa pasa igual: las devoluciones por caja aplastada y los reclamos por entrega tardía suben en temporada alta, y dibujar una flecha de una a otra sería un error. Se busca la variable que mueve las dos, o se deja sin flecha.

**4. Falta una demora.** El diagrama de la reposición sin «//» parece decir que una vacante se cubre al instante. Quien lo lee concluye que basta con abrir más vacantes, y no ve venir la oscilación.

**5. Diagramas que lo explican todo.** Un diagrama de 30 variables y 80 flechas parece muy completo y no sirve para nada: nadie puede contar sus ciclos ni discutirlos. Un buen diagrama es una **respuesta a una pregunta**, no un inventario del mundo. Se empieza por la pregunta («¿por qué sube la rotación en la planta?»), se dejan las variables que cierran ciclos y se agrega una más solo cuando alguien del comité muestra que hace falta. Entre 4 y 10 variables suele ser suficiente.

**6. Flechas sin ciclo.** Un diagrama que es solo un árbol de causas, sin vueltas, describe una cadena de reacciones, no un sistema. Lo que distingue a un diagrama de ciclos causales de una lista de causas es que las flechas **vuelven**.

*Diagrama: **Tres errores y su corrección.** Tres filas, cada una con el error a la izquierda (sobre fondo rojizo) y la corrección a la derecha (sobre fondo verdoso). Primero, un signo equivocado: «Turnos dobles» con «−» hacia «Cansancio» se corrige con «+», y entonces el ciclo es R. Segundo, una correlación dibujada como causa: una flecha de «Ventas de helado» a «Ahogamientos» se reemplaza por la causa común «Calor», que mueve las dos. Tercero, un diagrama que lo explica todo, una maraña de variables y flechas, frente a un diagrama de seis variables y dos ciclos. Para leerla, busca cuál de los tres errores aparece en tus propios dibujos.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html#07-diagrama-3))

> **Laboratorio interactivo: Encuentra el error**
>
> Cinco diagramas con una falla cada uno: una acción en vez de variable, un signo equivocado, una correlación dibujada como causa, una demora que falta y un diagrama que lo explica todo. Elige cuál es la falla de cada caso y mira el diagrama corregido. Cuando cambia un signo, mira también cómo cambia la letra del ciclo.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html#07-lab-2

## Del diagrama causal al de existencias y flujos

El diagrama causal sirve para **pensar y conversar**: es rápido de dibujar, se lee en un minuto y deja ver los ciclos. Tiene un límite: no distingue entre lo que **se acumula** y lo que **fluye**, y sin esa diferencia no se puede calcular cuánto cambia cada cosa en el tiempo. En «Plantilla → Vacantes → Contrataciones», todas las flechas parecen del mismo tipo, y no lo son: la plantilla es una cantidad que se acumula y las contrataciones son un caudal.

El paso siguiente es el **diagrama de existencias y flujos** (*stock and flow diagram*), que se vio en [Existencias y flujos](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html) y que es la base de la **dinámica de sistemas** (*system dynamics*), la técnica que Jay Forrester desarrolló en el MIT desde fines de los años cincuenta para modelar empresas. Para pasar de uno a otro se clasifica cada variable del diagrama causal:

- Las que **se acumulan** son **existencias** (*stock*): la plantilla, los clientes, el inventario. Se dibujan como cajas.
- Las que **cambian a las existencias** son **flujos** (*flow*): las contrataciones y las salidas. Se dibujan como tubos con válvula, y llevan unidades por tiempo (personas por mes).
- Las que **se calculan** a partir de otras son **variables auxiliares**: las vacantes, que son la diferencia entre la plantilla que se quiere y la que hay. Se dibujan con línea punteada, y las flechas punteadas muestran qué dato abre o cierra cada válvula.

Cada flecha del diagrama causal se convierte en algo concreto. «Contrataciones → Plantilla (+)» es el tubo de entrada de la caja. «Salidas → Plantilla (−)» es el tubo de salida. «Plantilla → Vacantes (−)» es un cálculo (las vacantes son la meta menos la plantilla), y «Vacantes → Contrataciones (+, con demora)» es la regla que abre la válvula de las contrataciones, con el retraso que tarda el proceso de selección.

*Diagrama: **Del diagrama causal al de existencias y flujos.** Arriba, el ciclo B «reposición» en notación causal: Plantilla, Vacantes y Contrataciones con sus signos y la demora «//» entre vacantes y contrataciones. Abajo, lo mismo como existencias y flujos: una nube («mercado laboral»), el flujo de contrataciones con su válvula, la caja de la plantilla y el flujo de salidas hacia otra nube. «Vacantes» es una variable auxiliar con línea punteada: se calcula con la plantilla (flecha «−») y abre la válvula de las contrataciones (flecha «+», con la demora). Para leerla, sigue el agua: la caja solo cambia por sus tubos.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html#07-diagrama-4))

La ganancia es doble. El diagrama de existencias y flujos obliga a **ponerles unidad a las cosas** y a distinguir lo que se acumula de lo que fluye. Y, sobre todo, se puede **convertir en ecuaciones y simular**, que es lo que hace el [capítulo 8](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html). La práctica habitual es empezar con el diagrama causal, que es barato, para ponerse de acuerdo sobre la estructura, y pasar al de existencias y flujos solo cuando hay una pregunta que pide números.

### Con qué se hace hoy

Los diagramas causales se dibujan en herramientas gratuitas del navegador, como [Loopy](https://ncase.me/loopy/) (animada, ideal para enseñar), mapas de relaciones como Kumu, o en cualquier pizarra en línea. Los programas de dinámica de sistemas, como Vensim, Stella, AnyLogic o Insight Maker, dibujan el diagrama causal y también el de existencias y flujos, y pasan del uno al otro en el mismo archivo. Las variables que se van a medir salen de las fuentes de siempre: el sistema de recursos humanos para la plantilla y las altas y bajas, el **ERP** (*Enterprise Resource Planning*, el sistema de gestión de la empresa) y el **almacén de datos** (*data warehouse*, donde se juntan los datos de todos los sistemas) para ventas e inventario, y los sensores de planta para las horas de máquina. Las herramientas completas son el tema del [capítulo 16](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html). Todas las marcas son ejemplos, no recomendaciones.

## El diagrama de la rotación de Alimentos Ejemplo

Con la lista de errores a un lado, Daniela y Inés dibujan, entre todo el comité, el diagrama de la rotación. Empiezan por una variable, **Plantilla**, porque es la existencia que todos entienden: mil personas, de las que se van unas 17 por mes. Después preguntan «¿qué la baja?» y escriben **Salidas**, con un «−». Preguntan «¿qué pasa cuando baja?» y el jefe de planta, que Federico invitó a la sesión, dice lo que vive: «Cuando falta gente, los que quedan hacen turnos dobles». Así aparecen dos ciclos que comparten la plantilla.

**El ciclo R «agotamiento».** Menos plantilla, más turnos dobles (−); más turnos dobles, más cansancio (+); más cansancio, más salidas (+); más salidas, menos plantilla (−). Dos signos «−», número par: refuerzo. Es el círculo vicioso de la planta: cada persona que se va hace más probable que se vaya la siguiente. Es el mismo ciclo que se cuenta sin pasar por la plantilla (más salidas, más turnos dobles, más cansancio, más salidas, todo con «+»), escrito aquí pasando por ella para que se vea dónde se cruza con la reposición.

**El ciclo B «reposición».** Menos plantilla, más vacantes (−); más vacantes, más contrataciones (+), con una **demora de unos tres meses**; más contrataciones, más plantilla (+). Un solo signo «−», número impar: equilibrio. Es la corrección que trata de devolver la plantilla a sus mil personas.

Como se van unas 17 personas por mes y cada reemplazo tarda unos tres meses, en cualquier momento faltan unas 51 personas que ya se fueron y todavía no tienen reemplazo, aunque la empresa reponga a todas. Esa diferencia la cubren los que se quedan, con turnos dobles, que alimentan el ciclo R. Los dos ciclos se tocan en la plantilla, y por la demora el equilibrio llega tarde y el refuerzo sigue girando.

*Diagrama: **El diagrama de la rotación de Alimentos Ejemplo.** La plantilla en el centro. A la derecha, el ciclo R «agotamiento»: plantilla, turnos dobles (−), cansancio (+), salidas (+) y de nuevo plantilla (−); dos signos menos, refuerzo. A la izquierda, el ciclo B «reposición»: plantilla, vacantes (−), contrataciones (+, con demora «//» de unos tres meses) y de nuevo plantilla (+); un signo menos, equilibrio. Dos marcas numeradas señalan lo que se decidió en enero de 2027: ① el cambio de dos supervisores (en enero), que cambia un elemento, y ② el aumento de 8 % del sueldo de entrada (desde el 1-3-2027), que cambia un parámetro. Para leerla, recorre cada círculo y cuenta los menos.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html#07-diagrama-5))

Ahora el comité puede mirar los remedios de enero con otros ojos. El **cambio de dos supervisores** cambió un elemento: quién conduce a la gente. Pero ni el cansancio ni los turnos dobles ni la demora son de los supervisores; los dos ciclos quedaron intactos y los supervisores nuevos reciben la misma estructura. La **subida del 8 % del sueldo de entrada** cambió un parámetro: un número que la gente tiene en cuenta al irse o al llegar, pero que no toca ninguna flecha del diagrama. Es lo que muestra la figura con las dos marcas: ningún remedio tocó un ciclo. Por eso no sorprende que, al 22 de abril, la rotación todavía no muestre el efecto que se esperaba.

«Entonces nadie tiene la culpa», dice **Sebastián Prieto**. «Casi nadie», contesta Inés. «Pero tampoco hay un villano que echar. Hay una estructura que produce este resultado con cualquiera de nosotros adentro». Ricardo toma la decisión de la sesión: el diagrama queda dibujado en la pared de la sala y **Julieta y Federico traerán a la próxima sesión las horas extra por mes de la planta**, para que el ciclo del agotamiento tenga datos y no solo opiniones. No se resuelve la rotación hoy: lo que se aprende es a verla. El rediseño del sistema de personas queda para más adelante, y de él se ocupa el curso [«Equipos de alto desempeño»](https://aaramirez.github.io/equipos-de-alto-desempeno/), donde Julieta lo toma en noviembre de 2027 con este mismo diagrama.

### Práctica (en el navegador): Dibuja el diagrama causal de un problema recurrente de tu área

Abre [Loopy](https://ncase.me/loopy/), una herramienta gratuita de Nicky Case para dibujar y animar ciclos causales, sin registro (está en inglés). Elige un problema que se repita en tu área: un reclamo que vuelve, un trabajo que siempre se atrasa, un inventario que falta y luego sobra. Con el lápiz, dibuja un círculo por variable y escribe su nombre como una cantidad (no una acción). Une las variables con flechas, marca cada flecha como «+» o «−» con el control que aparece al seleccionarla y cierra al menos un ciclo. Después pulsa **Play** y haz clic en una variable para subirla o bajarla, y mira cómo se propaga el cambio. No hace falta guardar nada; si quieres conservarlo, Loopy da un enlace o puedes hacer una captura.

**Qué observar:** cuenta los signos «−» de tu ciclo, anota si es R o B y comprueba que el comportamiento animado coincide con la regla (crece o se hunde si es R, busca una meta si es B). Revisa la lista de errores: ¿alguna variable es una acción? ¿alguna flecha es correlación y no causa? ¿pusiste menos de diez variables? Si alguna flecha tarda en notarse, anota dónde iría la marca «//».

> **Un caso real.** A mediados de los años cincuenta, los gerentes de General Electric no entendían por qué el empleo en sus plantas de electrodomésticos de Kentucky subía y bajaba en un ciclo de unos tres años. El ciclo económico del país no alcanzaba para explicarlo. Jay Forrester, que los asesoraba, dibujó cómo se acumulaban el inventario y los trabajadores, y cómo las reglas de la empresa para contratar y despedir realimentaban esas existencias. Con cálculos hechos a mano mostró que la inestabilidad nacía de la propia estructura de la compañía y no de una fuerza externa. Esos cálculos fueron el comienzo de la dinámica de sistemas. La lección para un comité es la misma de este capítulo: antes de culpar al mercado o a una persona, se dibujan las existencias, las reglas y las flechas que las unen.

> **En la práctica.** Antes de una reunión donde se discute un problema que se repite, dibuja en una hoja el diagrama de una página: de cuatro a diez variables escritas como cantidades, un signo en la punta de cada flecha, la letra R o B con un nombre en cada ciclo y «//» donde hay demora. Muéstralo primero a alguien que no estuvo en el problema: si puede recorrerlo con el dedo y contar la historia sin tu ayuda, está bien dibujado. Si no, sobran variables o faltan nombres. Un diagrama de una página no reemplaza los datos: indica qué datos hay que ir a buscar.

La idea clave: **Un buen diagrama causal tiene pocas variables, signos claros y los ciclos con nombre.**

### Pruébate

- **¿Qué significa un «+» y qué un «−» en un enlace?**
  Respuesta: «+»: las dos variables se mueven en el mismo sentido. «−»: se mueven en sentido contrario. No dicen si algo es bueno o malo.
- **Un ciclo tiene cuatro flechas con los signos +, −, +, −. ¿De qué tipo es?**
  Respuesta: De refuerzo (R): tiene dos signos «−», un número par.
- **Un ciclo tiene tres flechas con los signos −, +, +. ¿De qué tipo es?**
  Respuesta: De equilibrio (B): tiene un solo signo «−», un número impar.
- **¿Por qué «Contratar más gente» es una mala variable y qué se escribe en su lugar?**
  Respuesta: Porque es una acción: no sube ni baja y no admite signo. Se escribe una cantidad, como «Contrataciones por mes».
- **Las ventas de helado y los ahogamientos suben juntas en verano. ¿Se dibuja una flecha entre ellas?**
  Respuesta: No: es correlación por una causa común, el calor. Se dibuja el calor moviendo a las dos variables.
- **¿Qué se dibuja sobre una flecha que tiene demora y por qué importa?**
  Respuesta: Dos rayas cruzadas «//». Importa porque un ciclo de equilibrio con demora oscila en vez de acercarse tranquilo a su meta.
- **En el diagrama de la rotación, ¿por qué el cambio de supervisores y la subida del sueldo no resolvieron el problema?**
  Respuesta: Cambiaron un elemento y un parámetro, pero ningún ciclo: los turnos dobles, el cansancio y la demora de la reposición siguieron igual.
- **En el paso de un diagrama causal a uno de existencias y flujos, ¿qué se hace con la plantilla y con las contrataciones?**
  Respuesta: La plantilla es una existencia (una caja) y las contrataciones son un flujo (un tubo con válvula, en personas por mes).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un experimento controlado aleatorizado y por qué permite distinguir una causa de una simple correlación?
   Pista: busca «randomized controlled trial causalidad».
2. ¿Qué es un grafo dirigido y qué es un ciclo en un grafo?
   Pista: busca «grafo dirigido ciclo teoría de grafos».
3. ¿Qué es el ceteris paribus y por qué lo usan los economistas al leer un efecto?
   Pista: busca «ceteris paribus economía».
4. ¿Qué son los diagramas de influencia y los mapas cognitivos causales, y en qué se parecen a un diagrama de ciclos causales?
   Pista: busca «causal map diagrama de influencia».
5. ¿Qué es la modelación en grupo (*group model building*) y cómo se construye un diagrama causal con un equipo?
   Pista: busca «group model building system dynamics».

### Para saber más

- [LOOPY, de Nicky Case](https://ncase.me/loopy/) · dibujar y animar ciclos causales en el navegador, sin registro (en inglés)
- [Wikipedia: Causal loop diagram](https://en.wikipedia.org/wiki/Causal_loop_diagram) · la notación, la polaridad y sus ejemplos (en inglés)
- [MIT OpenCourseWare: Introduction to System Dynamics](https://ocw.mit.edu/courses/15-871-introduction-to-system-dynamics-fall-2013/) · el curso introductorio del MIT, gratuito (en inglés)
- [Wikipedia: Spurious relationship](https://en.wikipedia.org/wiki/Spurious_relationship) · correlaciones que no son causas, con ejemplos (en inglés)
- [Insight Maker](https://insightmaker.com/) · herramienta gratuita en el navegador para diagramas causales y de existencias y flujos (en inglés)
- [Curso «Equipos de alto desempeño»](https://aaramirez.github.io/equipos-de-alto-desempeno/) · de la misma biblioteca: el sistema de personas, con la rotación de este capítulo
