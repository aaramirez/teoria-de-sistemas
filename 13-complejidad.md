---
titulo: "Complejidad: sistemas adaptativos, redes y el marco Cynefin"
curso: "Teoría de sistemas: pensar la empresa como un sistema"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Complejidad: sistemas adaptativos, redes y el marco Cynefin

*El jueves 1 de julio de 2027, en la primera hora de la sesión 11, el comité de Alimentos Ejemplo se da cuenta de que la mayoría de sus problemas recurrentes no se resuelven con más análisis, porque no son complicados: son complejos. Este capítulo explica la diferencia con un avión y una selva, los sistemas adaptativos complejos, la sensibilidad y el caos, las redes y el marco Cynefin, y termina con la decisión del comité: tres experimentos pequeños, reversibles y seguros para fallar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html.

Es el **jueves 1 de julio de 2027**, la sesión 11 del taller, de 8:00 a 10:00 en la sala del comité. **Alimentos Ejemplo** es un fabricante ficticio de alimentos envasados de un país latinoamericano, con 1.000 empleados y 20 áreas. Todos los datos de este curso son **sintéticos**. Hoy toca la primera hora.

**Inés Benavides**, ingeniera de alimentos en calidad, y **Daniela Ortiz**, jefa de planificación estratégica, llevan once sesiones enseñando a ver estructuras: existencias, ciclos, demoras, arquetipos. El comité ya sabe que las cajas aplastadas, el quiebre que se vuelve exceso y la rotación tienen una estructura detrás. Pero hoy aparece un reflejo conocido. **Federico Lagos**, de operaciones, propone: «Para decidir si entregamos al día siguiente en la tienda en línea, contratemos un estudio de seis meses, con un plan y con el mejor consultor». **Sebastián Prieto**, de compras, agrega: «Y para la reposición con las cadenas, un diseño completo antes de tocar nada».

Daniela pone una pregunta en la pizarra: **«¿Qué tipo de problema es este?»**. Casi todo lo que el comité trae a la mesa lo trata como un problema **complicado**: se analiza, se diseña un plan, se ejecuta y se espera que salga lo previsto. Inés tiene una tesis distinta: en la mayoría de esos problemas, **lo que se hace cambia a quienes lo reciben, y estos reaccionan**. Eso es otra clase de problema. La decisión de la hora es concreta: **¿qué se prueba, en qué tamaño y con qué criterio para ampliarlo o apagarlo?**

Este capítulo arma las herramientas para responderla. Lo anterior: el [capítulo 6](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html) mostró cómo una demora desordena una cadena, y el [capítulo 12](https://aaramirez.github.io/teoria-de-sistemas/12-sistemas-blandos.html), cómo cada punto de vista define el problema de otra manera. Lo que viene: el [capítulo 14](https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html) trata, en la segunda hora, un problema que sí es complicado, y el [capítulo 15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html) ordena el plan de Ricardo por puntos de palanca.

## Complicado no es complejo: el avión y la selva

> **Imagínalo así.** Un avión de pasajeros tiene millones de piezas. Aun así, cada una está en un plano, cada unión tiene una función conocida y el mismo conjunto de piezas, armado por el mismo método, produce el mismo avión. Si falla algo, un experto puede abrir el panel, seguir la causa hasta una pieza y cambiarla. Una selva también tiene millones de elementos (árboles, insectos, hongos, aves, lluvia), pero **nadie tiene el plano**, no hay dos selvas iguales y, si quitas una especie, no sabes qué pasará: quizás nada, quizás cambie el curso de un río. En el avión, el todo es la suma ordenada de las partes. En la selva, las partes se adaptan unas a otras todo el tiempo.

La analogía trae la distinción central del capítulo. Un sistema **complicado** (*complicated*) tiene muchas partes, pero sus relaciones son conocidas y estables: se puede descomponer, analizar y repetir. Un sistema **complejo** (*complex*) tiene partes que **interactúan y se adaptan**, de modo que el comportamiento del conjunto no se deduce de un plano. El matemático Warren Weaver ya lo había planteado en 1948 en un ensayo sobre ciencia y complejidad: distinguió los problemas de **complejidad organizada** (muchos factores que dependen unos de otros, como la vida o una economía) de los de simplicidad y de los de complejidad desordenada, que se tratan con estadística. Décadas después, Glouberman y Zimmerman (2002), en un estudio para la reforma de la salud en Canadá, contrastaron dos casos que quedaron como referencia: mandar un cohete a la Luna (complicado: difícil, pero con un método que se repite) y criar a un hijo (complejo: cada hijo es distinto y reacciona a lo que haces).

La diferencia práctica se ve en seis preguntas:

| Pregunta | Sistema complicado (el avión) | Sistema complejo (la selva) |
|---|---|---|
| ¿Quién manda? | Un diseño central | Nadie: el patrón surge de las interacciones |
| ¿Las partes cambian? | No: una pieza hace siempre lo mismo | Sí: cada agente aprende y se adapta |
| ¿Se repite? | Sí: la misma receta da el mismo resultado | No del todo: el mismo plan da resultados distintos |
| ¿Quién sabe? | Un experto que analiza | Nadie del todo: se aprende actuando |
| ¿Sirve descomponer? | Sí: se estudia parte por parte | No: al separar las partes se pierde lo que importa |
| ¿Cómo se actúa? | Se analiza, se planifica y se ejecuta | Se prueba, se observa y se ajusta |

*Diagrama: **El avión y la selva.** A la izquierda, un sistema complicado: piezas con relaciones fijas y un plano, de modo que el experto sigue la causa de una falla hasta una pieza. A la derecha, un sistema complejo: agentes con relaciones que cambian, sin plano, donde una intervención se propaga por caminos que nadie previó. Debajo, la regla práctica de cada uno.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html#13-diagrama-1))

Los dos tipos de sistemas conviven en la misma empresa, y confundirlos es caro. Un **horno** de la línea de Galletas de avena es complicado: tiene una capacidad, un tiempo de ciclo y una forma de pararse que un ingeniero puede medir, y el [capítulo 14](https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html) lo analiza justo así. La **rotación de la planta** es compleja: cada persona que se va cambia el trabajo de quienes se quedan, y ellos reaccionan (turnos dobles, más cansancio, más salidas). Tratar la rotación como un horno, con un análisis de causa única y un remedio, es lo que el comité hizo en enero de 2027, cuando cambió a dos supervisores y subió el sueldo de entrada: dos remedios de «avión» para un problema de «selva». La rotación bajó un poco y volvió.

La confusión inversa también existe, aunque se ve menos: tratar como si fuera una selva algo que es un avión. Si el horno limita la línea, no hace falta «explorar»: hay que medir y ejecutar. La habilidad es **distinguir**.

## Sistemas adaptativos complejos: agentes, reglas y aprendizaje

> **Imagínalo así.** Un hormiguero. Ninguna hormiga sabe cómo se construye un hormiguero, y ninguna da órdenes. Cada una sigue reglas locales muy simples: si encuentra una pista de olor, la sigue y la refuerza; si encuentra comida, vuelve cargada y deja olor; si hay un obstáculo, rodea. De esas reglas, repetidas por miles de individuos que se cruzan, aparecen caminos eficientes hasta la comida, una división del trabajo y una colonia que reacciona al clima. El orden no viene de arriba: **emerge** de abajo.

Esa forma de organización tiene nombre. Un **sistema adaptativo complejo** (*complex adaptive system*, CAS) es un sistema formado por muchos **agentes** (*agents*: partes que toman decisiones propias, sean personas, empresas, programas o células) que siguen **reglas** locales, interactúan entre sí y con su entorno y **aprenden**: cambian sus reglas según lo que les pasa. El resultado global, la **emergencia** (*emergence*, que el [capítulo 1](https://aaramirez.github.io/teoria-de-sistemas/01-que-es-un-sistema.html) presentó), no está planeado por nadie. La idea se desarrolló sobre todo desde el **Instituto Santa Fe**, un centro de investigación de Nuevo México fundado en 1984 para estudiar la complejidad, con aportes como los de John Holland, que formalizó los sistemas adaptativos complejos.

Un ejemplo célebre muestra cuán poco hace falta. En 1986, Craig Reynolds hizo en computadora una bandada de aves artificiales, los *boids*, con solo tres reglas por individuo: **no chocar** con los vecinos, **volar en la misma dirección** que ellos y **mantenerse cerca** de ellos. No hay líder ni coreografía. Aun así, el conjunto se mueve como una bandada de verdad: gira, se divide y se junta. Otro, de Thomas Schelling (1971), lo muestra en una ciudad: si cada vecino se siente a gusto con que al menos un tercio de los suyos sea parecido a él y se muda cuando no lo logra, el resultado después de muchas mudanzas es una ciudad casi totalmente segregada, aunque nadie la quiera así. La práctica que sigue lo prueba en el navegador.

Los sistemas adaptativos complejos comparten cinco rasgos:

1. **Muchos agentes** que interactúan, cada uno con información local.
2. **Reglas simples** que cada agente sigue y modifica.
3. **Adaptación**: los agentes aprenden de lo que les pasa y cambian su conducta.
4. **Sin control central** del resultado: el patrón emerge.
5. **Coevolución**: el entorno cambia por lo que hacen los agentes, y los agentes cambian por el entorno.

Una empresa es un sistema adaptativo complejo, y el taller ya mostró varias pruebas. El área de despacho, cuyo premio se paga por ocupación del camión, se adaptó y llena camiones ([capítulo 1](https://aaramirez.github.io/teoria-de-sistemas/01-que-es-un-sistema.html)). Las cadenas y los distribuidores, que temían quedarse sin Pasta corta, se adaptaron pidiendo de más ([capítulo 6](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html)). Y la supervisora de la línea de galletas que cubre un turno con un compañero cansado se adapta con sus propias reglas, que ningún procedimiento escribió.

La lección de gestión es incómoda: **cada regla que pones es un dato para que los agentes se adapten**. No se puede dar una instrucción y contar con que nada más cambie, porque quien la recibe la interpreta y reacciona. Por eso en un sistema complejo se mira qué reglas locales producen qué patrones y se experimenta con ellas, en lugar de dibujar el resultado deseado y exigirlo.

### Práctica (en el navegador): Prueba el modelo de Schelling con «La parábola de los polígonos»

Abre [La parábola de los polígonos](https://ncase.me/polygons/) (*Parable of the Polygons*), de Vi Hart y Nicky Case, una página gratuita y sin registro, en inglés, que simula el modelo de Schelling con cuadrados y triángulos. Es un ensayo con varias simulaciones pequeñas: usa una que traiga el deslizador «bias» y ponlo cerca de un tercio, de modo que cada figura se mude si menos de un tercio de sus vecinos se le parece. Pulsa el botón de iniciar y, cuando las figuras dejen de moverse, pausa y mira cómo se agrupan. Después pulsa «reset», baja el deslizador casi a cero y repite.

**Qué observar:** cuánta separación aparece con una preferencia que cualquiera llamaría «leve», y que ninguna figura la buscó. Anota qué regla local tiene cada figura y qué patrón global resulta, y pregúntate qué regla de tu empresa (un premio, una cuota, una forma de asignar turnos) produce un patrón que nadie quiso.

## No linealidad, sensibilidad y caos: el efecto mariposa en una línea

> **Imagínalo así.** Dos gotas de lluvia caen sobre el techo de una casa con un centímetro de diferencia, una a cada lado de la cumbre. Una baja por la vertiente de la izquierda y termina en un río que va a un océano; la otra baja por la derecha y termina en otro. Su punto de partida era casi idéntico, y su destino, completamente distinto. Un sistema **sensible** es el que tiene muchas cumbres de este tipo.

Para hablar con precisión hacen falta tres ideas.

**No linealidad** (*nonlinearity*). En un sistema lineal, el efecto es proporcional a la causa: el doble de esfuerzo, el doble de resultado. En un sistema complejo casi nunca es así. Un dato del [capítulo 5](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html): en la tienda en línea, las entregas tardías son del 4 % cuando el reparto trabaja por debajo del 80 % de su ocupación y del 15 % cuando llega al 100 %. No sube de a poco: a partir de cierto punto la curva se dobla hacia arriba. Un cambio pequeño puede no hacer nada, o desencadenar un cambio enorme, según dónde se esté.

**Sensibilidad a las condiciones iniciales** (*sensitive dependence on initial conditions*). Dos situaciones casi iguales pueden separarse con el tiempo. Lo descubrió Edward Lorenz, meteorólogo del MIT, a principios de los años sesenta: al repetir una simulación del clima, escribió un número con tres decimales (0,506) en lugar de los seis que tenía la computadora (0,506127). Esa diferencia mínima bastó para que, a las pocas semanas simuladas, el tiempo fuera otro. Publicó el modelo en 1963, y en 1972 una charla suya, que preguntaba si el aleteo de una mariposa en Brasil podía desatar un tornado en Texas, dio nombre popular al fenómeno: el **efecto mariposa** (*butterfly effect*).

**Caos determinista** (*deterministic chaos*). Es el nombre del comportamiento que combina ambas cosas: un sistema con reglas **completamente fijas**, sin azar, que aun así es **imposible de pronosticar a largo plazo**, porque cualquier error mínimo de medición se agranda. No es desorden: es un orden que no se puede predecir lejos.

El laboratorio 2 lo muestra con un modelo de juguete en el que una cantidad crece cuando hay espacio y se frena cuando se acerca a su tope, una especie de «mercado» que se llena. Tiene una sola perilla, la **fuerza de la reacción**. Con una reacción débil, el sistema se calma en un valor fijo. Con una reacción media, oscila entre dos valores. Con una reacción fuerte, se vuelve caótico: dos corridas que parten con una diferencia de una millonésima caminan juntas unas semanas y luego se separan por completo.

> **Laboratorio interactivo: Sensibilidad: dos corridas, una diferencia mínima**
>
> Corre dos veces el mismo modelo, una con el valor inicial 0,4 y otra con 0,4 más una diferencia que tú eliges. Mueve la fuerza de la reacción de 2,8 (calma) a 3,9 (caos) y mira en qué semana se separan las dos líneas. Después reduce la diferencia a una millonésima y observa que la separación apenas se retrasa unas semanas.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html#13-lab-2

Hay tres consecuencias para quien decide. Primera: **no todo sistema complejo es caótico**; con una reacción débil, el pronóstico funciona bien. Segunda: donde sí hay sensibilidad, el **horizonte de pronóstico** es corto, y mejorar la medición lo alarga solo un poco (en el laboratorio, mil veces menos diferencia no da mil veces más tiempo, sino apenas unas semanas más). Tercera: en lugar de una cifra puntual a doce meses, conviene trabajar con **rangos y escenarios**, que es el tema de [Planificación estratégica en América Latina](https://aaramirez.github.io/planificacion-estrategica/), y confiar en el corto plazo, donde el pronóstico aún funciona. La matemática del caos, con los exponentes de Lyapunov y los diagramas de bifurcación, está en [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/temario.html); aquí basta la idea.

*Diagrama: **Dos corridas, una diferencia de una millonésima.** La línea gruesa es una corrida con valor inicial 0,4 y la fina, otra con 0,400001, del mismo modelo con reacción 3,9. Las dos se superponen durante unas veinte semanas y luego se separan: la diferencia pasa de una millonésima a casi el tamaño de la propia cantidad. Debajo, la diferencia entre ellas en cada semana.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html#13-diagrama-2))

## Redes: nodos, enlaces, centralidad y contagio

> **Imagínalo así.** Una planta con tres turnos, 520 personas y un rumor que empieza un martes en el turno de la mañana: «van a cerrar la línea de pastas». El rumor no avanza al azar. Corre por la conversación en la cocina del comedor, por el compañero que cubre a otro de otro turno, por el supervisor de relevo que conoce a todos. En tres días lo sabe la planta entera, y en la oficina nadie se enteró. Lo que importó no fue cuánta gente había, sino **cómo estaba conectada**.

Esa es la idea de **red** (*network*): un conjunto de **nodos** (*nodes*: personas, equipos, proveedores, sistemas) unidos por **enlaces** (*links*: conversaciones, entregas, dependencias). Una red se describe con pocas medidas. El **grado** (*degree*) de un nodo es cuántos enlaces tiene. La **centralidad** (*centrality*) dice cuánto pesa un nodo: por cuántos enlaces tiene o por cuántos caminos entre otros pasan por él, a lo que Linton Freeman llamó **intermediación** (*betweenness*) en 1977. El **agrupamiento** (*clustering*) mide si mis conocidos se conocen entre sí. La **distancia** es el número de saltos para llegar de un nodo a otro.

Tres formas de red explican casi todo lo que importa en la gestión:

- **Red local (vecindario).** Cada nodo se conecta solo con sus vecinos cercanos. Hay mucho agrupamiento y distancias largas: una idea tarda en cruzar.
- **Mundo pequeño** (*small world*). Es la red local con **unos pocos atajos** entre grupos lejanos. Duncan Watts y Steven Strogatz mostraron en 1998 que bastan unos pocos atajos para que la distancia promedio caiga muchísimo y el agrupamiento casi no cambie. Es lo que Stanley Milgram había rozado en 1967 con sus cartas de «seis grados de separación», y lo que Mark Granovetter había descrito en 1973 como la **fuerza de los lazos débiles**: las novedades viajan por conocidos lejanos más que por los amigos íntimos.
- **Red con centros (*hubs*).** Unos pocos nodos tienen muchísimos enlaces y la mayoría tiene pocos. Albert-László Barabási y Réka Albert mostraron en 1999 que se forman cuando los nodos nuevos prefieren conectarse con los que ya tienen muchos enlaces. Estas redes son **robustas ante fallos al azar** y **frágiles ante el fallo de un centro**.

El laboratorio 1 las pone una al lado de la otra. El **contagio** (*contagion*) es el proceso por el que una idea, un rumor, una práctica o un fallo pasa de nodo a nodo, y su velocidad depende de la forma de la red y de la probabilidad de que cada contacto transmita.

> **Laboratorio interactivo: Contagio en una red: cambia su forma y mira cómo se propaga una idea**
>
> Elige una red (vecindario, mundo pequeño o con centros), la probabilidad de que cada contacto contagie y dónde empieza la idea. Mira cómo se pinta la red paso a paso y cuántos pasos tarda en llegar a la mitad y a todos, promediado en 200 corridas. Compara el vecindario con el mundo pequeño sin cambiar nada más que cinco atajos.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html#13-lab-1

*Diagrama: **Tres formas de red con los mismos nodos.** A la izquierda, un vecindario: cada nodo se une a sus cuatro vecinos más cercanos. En el centro, un mundo pequeño: el mismo vecindario con unos pocos atajos entre puntos lejanos. A la derecha, una red con centros: unos pocos nodos concentran muchos enlaces. Debajo de cada una, qué le pasa a una idea que entra por un nodo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html#13-diagrama-3))

En una empresa, las redes están en todos lados y casi nunca están dibujadas. La **red de proveedores** de avena de las galletas depende de tres nombres: Granos del Valle, Cereales Andinos y AgroSur, que el curso «Artefactos interactivos en Claude» usó para comparar proveedores. La **red informal** de la planta decide qué cambio se adopta y cuál se ignora, sin importar lo que diga el organigrama. Y la **red de sistemas de información** (el **ERP**, *Enterprise Resource Planning*, el sistema de gestión de la empresa; el **almacén de datos**, *data warehouse*, donde se juntan los datos de todos los sistemas; la tienda en línea) tiene centros cuya caída paraliza a varios procesos a la vez; ese tema es de [Sistemas de información](https://aaramirez.github.io/sistemas-de-informacion/temario.html). Tres consecuencias:

1. **Los puentes entre grupos valen más que los más populares.** En una planta de tres turnos, la información cruza de un turno a otro por muy pocas personas (los supervisores de relevo y quienes cubren a otros). Son atajos. Si se ausentan, cada turno vuelve a ser un vecindario cerrado.
2. **Para que una práctica se propague**, conviene sembrarla en nodos con muchos enlaces o en puentes, no al azar. Para frenar algo malo, se actúa sobre los mismos nodos.
3. **Los centros son riesgo y palanca a la vez.** Un jefe de logística de quien todos dependen, o un proveedor único, son eficientes mientras funcionan y un punto único de falla cuando no.

## El marco Cynefin: claro, complicado, complejo, caótico y confuso

> **Imagínalo así.** Un médico de urgencias tiene cuatro pacientes. Al primero, con una fractura simple, le aplica el protocolo de siempre. Al segundo, con síntomas raros, le pide estudios y llama a un especialista. Al tercero, con un cuadro que no coincide con ningún libro, le prueba un tratamiento prudente, mira cómo reacciona y ajusta. Al cuarto, que llega sangrando sin pulso, no le pide estudios: actúa primero y diagnostica después. Cuatro situaciones, cuatro maneras de decidir. El error de un mal médico no es ser lento o rápido; es **usar el método de uno con el paciente de otro**.

Ese es el espíritu del **marco Cynefin** (*Cynefin framework*), de Dave Snowden, que él y Mary Boone divulgaron entre gerentes en un artículo de la *Harvard Business Review* de noviembre de 2007, «A Leader's Framework for Decision Making». *Cynefin* es una palabra galesa que sugiere «hábitat» o «lugar al que perteneces». El marco no clasifica empresas ni personas: clasifica **situaciones**, y para cada una propone cómo actuar. Tiene cinco dominios.

| Dominio | Relación entre causa y efecto | Cómo se actúa | Práctica |
|---|---|---|---|
| **Claro** (*clear*; antes llamado «simple») | Evidente para cualquiera | Percibir, categorizar, responder | Mejor práctica: se aplica el procedimiento |
| **Complicado** (*complicated*) | Existe, pero requiere análisis o experiencia | Percibir, analizar, responder | Buenas prácticas: se consulta a expertos |
| **Complejo** (*complex*) | Solo se ve en retrospectiva; los agentes se adaptan | Sondear, percibir, responder | Práctica emergente: se experimenta |
| **Caótico** (*chaotic*) | No hay relación que se pueda ver | Actuar, percibir, responder | Práctica nueva: se estabiliza primero |
| **Confuso** (*confusion*; antes «desorden») | No se sabe en cuál dominio se está | Separar la situación en partes y ubicar cada una | Pasar a otro dominio |

*Diagrama: **El marco Cynefin con ejemplos de Alimentos Ejemplo.** Cuatro dominios alrededor de un centro «confuso». Claro: el cierre contable de rutina. Complicado: la capacidad del horno de la línea de Galletas de avena. Complejo: la rotación de la planta y el boca a boca de la tienda en línea. Caótico: la parada de la línea de pastas del 10 de agosto de 2026. Cada dominio lleva su secuencia de acción. Entre claro y caótico hay un borde: lo que se da por obvio puede caer de golpe.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html#13-diagrama-4))

Dos advertencias de los autores valen oro. La primera: el **borde entre claro y caótico** es un precipicio. Quien trata todo como claro, y deja de mirar porque «siempre se hizo así», puede caer de golpe en el caos cuando el contexto cambia. La segunda: es tentador **tratar como complicado lo que es complejo**, porque dar la tarea a un experto y esperar un informe es cómodo y conocido. Esa fue la trampa del comité.

La tabla siguiente ubica los problemas que Daniela y Inés recogieron en las sesiones anteriores:

| Problema del comité | Dominio | Cómo se había tratado | Cómo conviene tratarlo |
|---|---|---|---|
| Cierre contable mensual | Claro | Procedimiento | Procedimiento (y revisarlo cada tanto) |
| Capacidad del horno de Galletas de avena | Complicado | Más horas extra | Medir y analizar (capítulo 14) |
| Rotación de planta | Complejo | Cambiar jefes, subir sueldos | Experimentos sobre la estructura |
| Entregas tardías al crecer la tienda en línea | Complejo | «Que el operador se las arregle» | Probar una zona con otro plazo |
| Reposición con las cadenas | Complejo | Plan de producción sobre el pedido | Probar con datos de venta en caja |
| Producto sin sellos para 2028 | Complejo | Un lanzamiento grande al final | Un prototipo con familias reales |
| Parada de la línea de pastas del 10 al 23-8-2026 | Caótico al principio | Reacción desordenada | Estabilizar primero, y después aprender |

Hay una lección más. En el dominio **complejo**, la secuencia es **sondear, percibir, responder**: se hacen **sondeos** (*probes*), que son experimentos pequeños; se **percibe** qué pasa y se **responde** ampliando lo que funciona y apagando lo que no. Eso exige que los sondeos sean **seguros para fallar** (*safe-to-fail*): tan chicos y reversibles que un fracaso cueste poco. Es el contrario de un proyecto grande que se planifica a fondo, se lanza y no puede deshacerse (*fail-safe*, hecho para no fallar). La siguiente sección aplica la idea.

## Experimentos seguros para fallar en Alimentos Ejemplo

Daniela le propone a Ricardo Benavides y al comité, en lugar del estudio de seis meses, tres experimentos de **seis semanas** cada uno. Ya los tiene diseñados desde junio con sus dueños y se ejecutan entre el lunes 5 de julio y el viernes 13 de agosto de 2027, uno por cada gran duda que el comité tiene abierta. Los tres comparten reglas que Inés escribe en la pizarra:

1. **Pequeños**: un pedazo del negocio, no todo.
2. **Reversibles**: se pueden apagar un viernes sin dejar secuelas.
3. **Con límite de daño** fijado antes de empezar.
4. **Con criterio de ampliar o apagar escrito de antemano**, para no decidir según el ánimo del momento ni por orgullo con el experimento propio.
5. **Con un dueño y con datos que ya existen** (ERP, tienda en línea), para no armar un sistema nuevo solo para medir.
6. **Diversos**: se prueban cosas distintas en paralelo, porque en un sistema complejo no se sabe cuál funcionará.

Los tres experimentos, con los umbrales que el comité adopta como **propuesta ilustrativa** (se ajustan al arrancar):

|  | **1. Entrega al día siguiente** | **2. Reposición con datos de caja** | **3. Prototipo de galleta sin sellos** |
|---|---|---|---|
| **Qué se prueba** | La tienda en línea promete entrega al día siguiente en **una zona del Centro** | Planeación repone a **5 tiendas de Supermercados La Plaza** con sus ventas en caja, que llegan por **EDI** (*Electronic Data Interchange*, intercambio electrónico de pedidos y datos entre empresas) | Un prototipo de una galleta de la **Línea Balance** (sin sellos de advertencia) con **200 familias** |
| **Hipótesis** | La entrega rápida sube los pedidos por cliente sin empeorar las tardías | Ver la venta real de la tienda reduce los pedidos exagerados (el **efecto látigo**, *bullwhip effect*, del capítulo 6) | Las familias aceptan el sabor y repiten la compra sin los sellos |
| **Límite de daño** | Un repartidor aparte para unos **300 pedidos al mes**, fuera del contrato de 6.000, para no mover la ocupación del reparto contratado | Solo esas 5 tiendas; el resto sigue con el proceso de hoy | 200 familias y un solo lote pequeño |
| **Ampliar si…** | Las entregas tardías de la zona quedan en 8 % o menos, por debajo de las del resto de la tienda (que rondan 15 %), y los pedidos por cliente suben de 0,4 al mes | La variación semanal de los pedidos de esas tiendas baja de 11 % a 8 % o menos y no sube el quiebre | Al menos 6 de cada 10 familias piden otra caja y la califican con 4 o más de 5 |
| **Apagar si…** | Las tardías de la zona pasan del 12 %, o el repartidor aparte no da abasto | Los pedidos se vuelven más irregulares o el quiebre sube | Menos de 4 de cada 10 familias repiten |
| **Dueño** | Marcela Bustos, con el jefe de logística | El jefe de planeación de la demanda, con Ricardo Sandoval (TI) para el EDI | Andrea Salas, con Inés para la inocuidad |

*Diagrama: **Tres experimentos seguros para fallar.** Una línea de tiempo desde el diseño en junio hasta el 13 de agosto de 2027, con los tres experimentos de seis semanas corriendo en paralelo desde el lunes 5 de julio. Cada uno termina en la misma bifurcación: un criterio escrito de antemano que lleva a ampliar o a apagar. Abajo, el ciclo que sigue: sondear, percibir, responder.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html#13-diagrama-5))

Las cifras salen de los datos del taller (0,4 pedidos por cliente al mes, 4 % y 15 % de tardías, 11 % de variación de los pedidos de la cadena); los umbrales son propuestas, no resultados. **Ningún resultado de estos experimentos se da por conocido en este curso.** El primero usa un repartidor aparte para unos 300 pedidos al mes, fuera del contrato de 6.000 que ya está en su tope, de modo que no empuja al reparto de la tienda hacia más entregas tardías: un buen experimento no repite el problema que quiere estudiar. Su criterio se mide contra el resto de la tienda y no contra el 4 % de antes del tope, que hoy no existe.

A cada dueño Daniela le pide una hoja con tres cosas: **qué esperaba**, **qué vio** y **qué lo sorprendió**; la tercera es la más útil, porque lo que sorprende es lo que el modelo mental no incluía. Esa es la **autoorganización** (*self-organization*) del plan de Ricardo del [capítulo 15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html): dejar que surjan prácticas desde abajo, con una forma barata de saber cuáles sirven.

### Con qué se hace hoy

La complejidad se estudia con **simulación basada en agentes** (*agent-based modeling*): se programa a cada agente con sus reglas y se mira qué emerge. Herramientas públicas del mercado: **NetLogo** (gratuita, de la Universidad Northwestern, la más usada para enseñar), **Mesa** (biblioteca de Python) y **AnyLogic**, que combina agentes y **dinámica de sistemas** (*system dynamics*). Las redes se analizan con **NetworkX** (Python) o con **Gephi** (programa de escritorio para dibujar y medir redes). Para los experimentos, los datos salen de lo que la empresa ya tiene: ventas en caja por **EDI**, pedidos del **ERP**, entregas de la tienda en línea y el almacén de datos; el capítulo 16 reúne las herramientas.

> **Un caso real.** El modelo de segregación de Thomas Schelling (1971) partió de una pregunta simple: ¿cuánto prejuicio hace falta para que una ciudad quede segregada? Con fichas sobre un tablero, Schelling mostró que no hace falta casi ninguno. Si cada habitante solo pide que una parte moderada de sus vecinos sea parecida (por ejemplo, un tercio) y se muda cuando no la tiene, el resultado de muchas mudanzas es un tablero con grandes bloques separados, más segregado que la preferencia de cada uno. La lección para una empresa es directa: un patrón colectivo indeseable no prueba una mala intención individual, y corregir a cada agente no lo cambia; hay que cambiar las reglas locales que lo producen.

> **En la práctica.** Antes de escoger el método, Inés se hace tres preguntas sobre el problema que tiene delante. **¿Un experto puede decir de antemano qué causa produce qué efecto?** Si sí, es complicado: se analiza. **¿Quienes reciben la intervención van a reaccionar y cambiar su conducta?** Si sí, es complejo: se sondea con algo pequeño. **¿Hay una emergencia que no admite esperar?** Si sí, es caótico: se actúa para estabilizar y recién después se aprende. Las tres preguntas caben en un renglón de la ficha de cualquier iniciativa nueva, y evitan que un problema de selva entre al comité con método de avión.

La idea clave: **En un sistema complejo no se planifica el resultado: se prueba, se observa y se amplifica lo que funciona.**

### Pruébate

- **¿Cuál es la diferencia entre un sistema complicado y uno complejo?**
  Respuesta: En el complicado hay muchas partes con relaciones conocidas y estables, y se puede analizar y repetir; en el complejo las partes interactúan y se adaptan, y el resultado no se deduce de un plano.
- **Da un ejemplo de Alimentos Ejemplo de cada uno.**
  Respuesta: Complicado: la capacidad del horno de la línea de Galletas de avena. Complejo: la rotación de la planta.
- **¿Qué es un sistema adaptativo complejo?**
  Respuesta: Un sistema de muchos agentes con reglas locales que interactúan, aprenden y cambian su conducta, sin control central del resultado.
- **¿Qué muestran los *boids* de Reynolds y el modelo de Schelling?**
  Respuesta: Que reglas locales muy simples producen patrones globales que nadie diseñó: una bandada con tres reglas y una ciudad segregada con una preferencia leve.
- **¿Qué es la sensibilidad a las condiciones iniciales y qué consecuencia tiene para pronosticar?**
  Respuesta: Que dos situaciones casi iguales se separan con el tiempo; el pronóstico sirve a corto plazo y falla a largo, por lo que conviene usar rangos y escenarios.
- **¿Por qué un mundo pequeño propaga una idea más rápido que un vecindario?**
  Respuesta: Porque unos pocos atajos entre grupos lejanos acortan mucho la distancia promedio, sin cambiar el agrupamiento local.
- **¿Cómo se actúa en cada dominio de Cynefin?**
  Respuesta: Claro: percibir, categorizar, responder; complicado: percibir, analizar, responder; complejo: sondear, percibir, responder; caótico: actuar, percibir, responder. En el confuso primero se separa la situación en partes.
- **¿Qué hace que un experimento sea «seguro para fallar»?**
  Respuesta: Que sea pequeño, reversible, con un límite de daño y con un criterio de ampliar o apagar escrito de antemano.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calcula el coeficiente de agrupamiento (*clustering coefficient*) de un nodo?
   Pista: busca «clustering coefficient network triangles».
2. ¿Qué es una ley de potencias y por qué aparece en las redes con centros?
   Pista: busca «power law degree distribution scale-free».
3. ¿Qué es un exponente de Lyapunov y cómo mide la sensibilidad de un sistema?
   Pista: busca «Lyapunov exponent chaos sensitive dependence».
4. ¿Qué es el «borde del caos» (*edge of chaos*) y por qué se dice que los sistemas adaptativos viven cerca de él?
   Pista: busca «edge of chaos Kauffman Langton complex systems».
5. ¿Qué es la «zona de complacencia» de Cynefin y cómo se cae de ella al caos?
   Pista: busca «Cynefin complacent zone Snowden».

### Para saber más

- [Snowden y Boone: A Leader's Framework for Decision Making](https://hbr.org/2007/11/a-leaders-framework-for-decision-making) · el artículo de Harvard Business Review de 2007 (en inglés)
- [Watts y Strogatz: Collective dynamics of «small-world» networks](https://www.nature.com/articles/30918) · el artículo de 1998 en Nature (en inglés)
- [Wikipedia: Cynefin framework](https://en.wikipedia.org/wiki/Cynefin_framework) · los dominios y su historia (en inglés)
- [Wikipedia: Butterfly effect](https://en.wikipedia.org/wiki/Butterfly_effect) · el origen del nombre y la historia de Lorenz (en inglés)
- [Wikipedia: Scale-free network](https://en.wikipedia.org/wiki/Scale-free_network) · las redes con centros y su origen (en inglés)
- [Instituto Santa Fe](https://www.santafe.edu/about/overview) · el centro de investigación de la complejidad
- [NetLogo](https://ccl.northwestern.edu/netlogo/) · modelado basado en agentes, gratuito
- [Complexity Explorer](https://www.complexityexplorer.org/) · cursos gratuitos de complejidad (en inglés)
- [La parábola de los polígonos](https://ncase.me/polygons/) · el modelo de Schelling para jugar, de Vi Hart y Nicky Case (en inglés)
- [Curso «Teoría de sistemas»](https://aaramirez.github.io/teoria-de-sistemas/temario.html) · de la misma biblioteca: la teoría completa, de Bertalanffy a la IA
