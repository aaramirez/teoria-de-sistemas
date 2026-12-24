---
titulo: "Realimentación: ciclos que refuerzan y ciclos que equilibran"
curso: "Teoría de sistemas: pensar la empresa como un sistema"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Realimentación: ciclos que refuerzan y ciclos que equilibran

*El jueves 25 de marzo de 2027, cuarta sesión del taller, Tomás Quintero muestra la curva de clientes de la tienda en línea de Alimentos Ejemplo: subió como una rampa hasta diciembre y desde febrero se dobla. Marcela Bustos y Andrea Salas quieren lanzar en abril una campaña para que cada cliente traiga a un amigo. Este capítulo explica la curva con dos piezas: el ciclo que refuerza, como el interés compuesto o el boca a boca, y el ciclo que equilibra, como el termostato. Juntos dibujan el crecimiento en forma de S, y cuando el límite aparece el ciclo que mandaba deja de mandar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html.

Es el **jueves 25 de marzo de 2027**, de 8:00 a 10:00, en la sala del comité de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados (todos los datos del curso son sintéticos). Es la cuarta sesión del taller que **Inés Benavides** y **Daniela Ortiz** conducen para que el comité de dirección «deje de buscar culpables y empiece a ver estructuras». Hace dos semanas el comité aprendió a mirar el inventario de Galletas de avena como una bañera, con sus entradas y salidas (el [capítulo anterior](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html)). Una bañera, sin embargo, tiene alguien que abre y cierra las llaves. Hoy toca el caso en que **la propia existencia abre y cierra sus llaves**.

**Tomás Quintero**, del equipo de **BI** (*Business Intelligence*, inteligencia de negocios, los tableros que ordenan los datos de la empresa), proyecta la curva de la tienda en línea, el sitio donde Alimentos Ejemplo vende directo a los hogares. Los clientes con alguna compra en los últimos 90 días eran **2.400 en junio de 2025**, poco antes del relanzamiento, y **14.000 en diciembre de 2026**. Cada cliente hace unos 0,4 pedidos por mes. En febrero de 2027 la tienda llegó a unos 15.800 clientes y 6.300 pedidos, justo el tope del contrato con el operador que reparte, que es de **6.000 pedidos por mes**. Desde entonces la curva ya no sube como rampa: se dobla.

**Andrea Salas**, de mercadeo, y **Marcela Bustos**, de ventas, traen la reacción natural: «Si el boca a boca está funcionando, hay que empujarlo». Proponen una campaña de abril, «trae a un amigo», con descuento para quien recomiende. **Federico Lagos**, de operaciones, cuenta algo que le preocupa: con la ocupación del reparto por debajo del 80 %, las entregas tardías eran el 4 %; con la ocupación al 100 %, son el **15 %**. Marcela responde con una frase razonable: «Quince por ciento no es tan grave: los clientes siguen comprando».

Inés no discute la cifra. Pide papel y dibuja dos círculos con flechas. La decisión de la sesión es concreta: **Ricardo Benavides**, el director general, **pospone la campaña «trae a un amigo»** hasta que el tablero muestre, semana a semana, los pedidos, la ocupación del reparto y las entregas tardías, y le pide a Tomás que lo arme. Los dibujos de Inés son lo que explica por qué. Este capítulo los reconstruye: primero cada pieza por separado, después cómo se combinan.

## El ciclo de refuerzo: el interés compuesto, el boca a boca y el círculo vicioso

> **Imagínalo así.** Una bola de nieve que baja por una ladera. Cuanto más nieve tiene, más nieve recoge en cada vuelta, y cuanto más recoge, más grande es y más recoge. Al principio apenas se nota: un puñado, otro puñado. Después de un rato, la bola ya no se puede parar con las manos. Nadie la empuja cada vez más fuerte: **ella misma se alimenta**.

La bola de nieve es un **ciclo de realimentación** (*feedback loop*): una cadena de causas que sale de una existencia, da la vuelta y vuelve a ella. La existencia cambia un flujo, y el flujo cambia la existencia. Cuando el efecto de la vuelta es **empujar en la misma dirección en que ya iba**, se llama **ciclo de refuerzo** (*reinforcing loop*, que se dibuja con una **R**). Lo que crece hace crecer más, y lo que baja hace bajar más.

Los ejemplos de refuerzo se reconocen por una frase: «cuanto más…, más…».

- **El interés compuesto.** Cuanto más dinero hay en la cuenta, más intereses entran, y cuanto más intereses entran, más dinero hay. A una tasa de 6 % anual el dinero se duplica en unos 12 años, y eso se calcula con la regla del 72: se divide 72 entre la tasa. US$1.000 se vuelven unos US$2.000 en 12 años y unos US$4.000 en 24. El segundo duplicado suma el doble de dólares que el primero, sin que la tasa haya cambiado.
- **El boca a boca.** Cuanto más clientes tiene la tienda en línea, más recomendaciones hay, y cuantas más recomendaciones, más clientes nuevos llegan cada mes. Es el ciclo que Inés dibuja primero en la pizarra.
- **El círculo vicioso.** El mismo ciclo funciona hacia abajo. Un ejemplo conocido en las empresas es el agotamiento: cuantas más personas se van, más turnos dobles les tocan a quienes se quedan, y cuanto más cansados están, más se van. Se lo ve con calma en el [capítulo 7](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html), y en el [capítulo 1 de «Equipos de alto desempeño»](https://aaramirez.github.io/equipos-de-alto-desempeno/01-que-es-un-sistema.html) en su versión de personas.

*Diagrama: **El ciclo de refuerzo y lo que produce.** A la izquierda, el boca a boca de la tienda en línea como un ciclo de tres variables: los clientes hacen recomendaciones, las recomendaciones traen clientes nuevos por mes y los clientes nuevos suman a los clientes. Las tres flechas llevan signo «+» y en el centro hay una **R** con una flecha que gira. A la derecha, la curva que ese ciclo produce: crece cada vez más rápido, sin freno, como el interés compuesto. Para leerla, recorre el círculo con el dedo y verifica que cada flecha empuja en el mismo sentido.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html#05-diagrama-1))

Hay tres cosas que conviene retener del ciclo de refuerzo.

**Primera: crece por un porcentaje, no por una cantidad.** Un ciclo de refuerzo agrega cada período un porcentaje de lo que ya hay, así que lo que agrega es cada vez mayor. Esa forma se llama **crecimiento exponencial** (*exponential growth*). La tienda de Alimentos Ejemplo creció entre junio de 2025 y diciembre de 2026 de 2.400 a 14.000 clientes: casi seis veces en 18 meses, que equivale a un 10 % más cada mes, en promedio. Al principio sumaba unos 375 clientes por mes; a finales de 2026, unos 900, más del doble, aunque el porcentaje ya iba bajando porque el límite empezaba a notarse.

**Segunda: engaña porque al comienzo parece lento.** Con 2.400 clientes, el boca a boca suma unos 375 al mes (un 16 %): poco para llamar la atención en un tablero de la empresa. Quien mira solo el mes no ve venir lo que viene. Es lo mismo de la regla del 72: lo notable pasa en el último tramo.

**Tercera: ningún ciclo de refuerzo crece para siempre.** El crecimiento exponencial necesita recursos que no son infinitos: hogares que no hayan comprado todavía, personas que atiendan los pedidos, camiones. Todo ciclo de refuerzo del mundo real termina chocando con un límite. Lo que cambia es qué límite y cuándo.

## El ciclo de equilibrio: el termostato, la meta y la brecha

> **Imagínalo así.** Un termostato en una sala fría. Tú pides 21 °C. La sala está a 15 °C, así que la calefacción se enciende. A medida que la sala se calienta, la diferencia se achica, la calefacción trabaja menos, y cuando la sala llega a 21 °C la calefacción deja de empujar. Si alguien abre una ventana, la temperatura baja, la diferencia reaparece y la calefacción vuelve a encenderse. El sistema **no sube ni baja sin fin: busca un valor y se queda cerca de él**.

Un **ciclo de equilibrio** (*balancing loop*, que se dibuja con una **B**) hace lo contrario del de refuerzo: **empuja contra el cambio**. Tiene tres piezas que se reconocen en cualquier ejemplo:

- una **meta** (*goal*): el valor que se quiere, como los 21 °C;
- una **brecha** (*gap*): la diferencia entre la meta y lo que hay, como los 6 °C que faltan;
- una **corrección**: la acción que se toma por la brecha, como encender la calefacción.

Cuanto mayor la brecha, más fuerte la corrección, y la corrección achica la brecha. Por eso la curva de un ciclo de equilibrio se acerca a la meta **cada vez más despacio**: al principio corrige mucho, al final casi nada. Los termostatos reales encienden y apagan la calefacción en lugar de graduarla, pero la lógica es la misma. Es también la idea del regulador de bolas de las máquinas de vapor de James Watt, de fines del siglo XVIII, que abría o cerraba la entrada de vapor según la velocidad: la realimentación nació en la ingeniería y la teoría de sistemas la tomó de ahí (la historia está en el [capítulo 2](https://aaramirez.github.io/teoria-de-sistemas/02-de-bertalanffy-a-hoy.html) y el control, en el [capítulo 10](https://aaramirez.github.io/teoria-de-sistemas/10-cibernetica.html)).

*Diagrama: **El ciclo de equilibrio y lo que produce.** A la izquierda, un termostato como ciclo de tres variables: la temperatura de la sala se resta de la meta de 21 °C y da la brecha (flecha con signo «−»), la brecha enciende la calefacción («+») y la calefacción sube la temperatura («+»). Hay un signo menos y en el centro hay una **B**. A la derecha, la curva que produce: se acerca a la meta cada vez más despacio y se queda cerca. Para leerla, cuenta los signos «−» del círculo: uno solo, impar, es equilibrio.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html#05-diagrama-2))

La regla que reconoce el tipo de ciclo sin pensarlo mucho es la de los signos. Cada flecha del círculo tiene un **signo** (la **polaridad**, *polarity*): «+» si las dos variables se mueven en la misma dirección, «−» si se mueven al revés. Se cuentan los signos «−» de todo el círculo: **un número par (o cero) es un ciclo de refuerzo, un número impar es un ciclo de equilibrio**. En el termostato hay un solo «−», entre la temperatura y la brecha, así que es de equilibrio. En el boca a boca no hay ninguno, así que es de refuerzo. La notación completa, con sus errores comunes, se estudia en el [capítulo 7](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html).

Los ciclos de equilibrio están por todas partes en una empresa, casi siempre sin que nadie los llame así. Un **objetivo de inventario** es una meta, el inventario real menos esa meta es la brecha, y los pedidos de reposición son la corrección. En el [capítulo 4](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html) los sábados de horas extra de la línea de Galletas de avena son la corrección: el inventario baja de las 12.000 cajas objetivo, se abre una brecha y la planta responde con 290 cajas más por sábado. Una persona que ajusta el gasto cuando el saldo baja, un jefe que contrata cuando hay vacantes, una cadena que pide más cuando se acaba el producto: todos son ciclos que cierran una brecha.

> **Laboratorio interactivo: Refuerza o equilibra**
>
> Elige uno de los cuatro ciclos y toca el signo de cada flecha para cambiarlo. Mira qué letra aparece en el centro (R o B) y cómo se comporta la primera variable cuando le das un empujón inicial. Después mueve la demora en la última flecha y mira qué le pasa a un ciclo de equilibrio: el capítulo siguiente es todo sobre eso.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html#05-lab-1

El laboratorio muestra algo que el recuadro de signos solo anuncia: **el tipo de ciclo lo decide la cantidad de signos «−», no el nombre de las variables**. El mismo círculo de clientes, recomendaciones y clientes nuevos pasa de refuerzo a equilibrio con cambiar un signo. Y un ciclo de refuerzo con un empujón negativo es un círculo vicioso, no un fracaso del método: es el mismo mecanismo hacia el otro lado.

## Cómo se combinan: el crecimiento en forma de S

En la vida real casi nunca hay un ciclo solo. Casi siempre hay uno de refuerzo que impulsa el crecimiento y uno de equilibrio que, tarde o temprano, lo frena. Esa pareja es la explicación de la curva más famosa de la dinámica de sistemas: el **crecimiento en forma de S**.

> **Imagínalo así.** Una gota de tinta en un vaso de agua quieta. Al principio la mancha se ve pequeña y casi no crece. Luego se expande rápido, porque hay agua limpia por todos lados. Pero el vaso es finito: cuando la tinta ya ocupa casi todo, la mancha apenas avanza, porque no queda dónde. La curva del tamaño de la mancha tiene una **S**: lenta al comienzo, rápida en el medio y lenta al final.

La tienda en línea de Alimentos Ejemplo es la misma historia. Su mercado potencial, los hogares de las zonas donde hay reparto, es de **35.000**. El ciclo de refuerzo del boca a boca empuja la curva hacia arriba. A medida que más hogares ya compraron, hay menos hogares nuevos a quienes recomendar, y eso es un ciclo de equilibrio (**B «saturación del mercado»**): cuantos más clientes, menos hogares sin comprar, menos clientes nuevos por mes.

La forma que resulta tiene nombre. En 1838 el matemático belga Pierre-François Verhulst propuso para el crecimiento de una población una ecuación en que el crecimiento se frena a medida que la población se acerca a un máximo: la **curva logística** (*logistic curve*). Su idea es sencilla de decir con palabras: **cada cliente trae clientes a un ritmo proporcional a lo que queda por llenar**. Al principio, cuando la tienda está casi vacía respecto del mercado, la restricción es mínima y manda el refuerzo. Cuando la tienda va por la mitad, la restricción ya pesa tanto como el impulso. La tienda sigue una variante de esa curva, el modelo de Bass del [capítulo 8](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html), que además cuenta a quienes compran por su cuenta: la S es la misma en lo esencial.

*Diagrama: **El crecimiento en forma de S de la tienda en línea.** Un gráfico de clientes con compra en los últimos 90 días, de junio de 2025 a junio de 2028. La curva parte de 2.400, pasa por 14.000 en diciembre de 2026 y se acerca al límite punteado de 35.000 hogares con reparto. El fondo está dividido en dos zonas: a la izquierda, mientras manda el ciclo de refuerzo del boca a boca, la curva se acelera; a la derecha del punto de inflexión, cerca de la mitad del mercado (unos 17.000 clientes, hacia abril de 2027), manda el ciclo de equilibrio de la saturación y la curva se frena. Abajo, una leyenda con la **R** y la **B**. Para leerla, busca dónde cambia la pendiente.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html#05-diagrama-3))

Dos puntos de la S sirven para conversar con un comité:

1. **El punto de inflexión** (*inflection point*). Es donde la curva pasa de curvarse hacia arriba a curvarse hacia abajo. En una S simple está justo a la mitad del límite, y en la tienda en línea cae cerca de la mitad, con unos 17.000 clientes, hacia abril de 2027. Es el momento en que la tienda suma más clientes nuevos por mes (unos 920), y desde ahí suma menos cada mes aunque el total siga creciendo.
2. **El límite no siempre es el que se ve.** El mercado potencial de 35.000 hogares es el límite de la saturación. Pero puede haber otros, más cercanos y menos visibles: capacidad de atención, de reparto, de inventario. La S se dobla en el primer límite que se alcance, y ese es el que decide el ciclo de equilibrio que entra en juego.

### Práctica (en el navegador): Dibuja la S con una calculadora gráfica

Abre [Desmos](https://www.desmos.com/calculator), una calculadora gráfica gratuita que funciona en el navegador y sin registro. En la primera línea escribe o pega `y = L / (1 + e^(-k * (x - a)))`: es una curva logística genérica, la S en general, y no el modelo de la tienda. Desmos propone crear deslizadores para `L`, `k` y `a`: acepta. Ajusta `L` = 100, `k` = 0.4 (Desmos usa el punto como separador decimal) y `a` = 20, y amplía la vista hasta ver toda la curva (`x` de 0 a 40). Después mueve cada deslizador por separado.

**Qué observar:** `L` es el techo: la curva nunca lo pasa. `a` es el punto de inflexión: en `x = a` la curva vale justo `L / 2` y ahí sube más rápido. `k` es la fuerza del ciclo de refuerzo: con `k` chico la S es suave y con `k` grande se parece a un escalón. Baja `L` a 60 y verifica que el techo manda, aunque `k` no haya cambiado: es la idea de que el límite decide dónde se dobla la curva.

Una advertencia sobre lo que la S no promete. Es un modelo de dos ciclos, y la realidad tiene más. Para proyectar clientes reales el [capítulo 8](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html) escribe las ecuaciones del modelo de Bass, que distingue a quienes compran por su cuenta de quienes compran por recomendación. Aquí la S se usa para **ver la estructura**, no para pronosticar.

## El cambio de dominio: cuando el ciclo que manda deja de mandar

En un sistema con un ciclo de refuerzo y uno de equilibrio, no manda siempre el mismo. Cuando la tienda tiene 2.400 clientes, manda el boca a boca: cada nuevo cliente ayuda a traer otros y el freno de la saturación es casi nulo. Cuando tiene 30.000, manda la saturación: quedan pocos hogares nuevos y cada cliente trae menos. Esa transición se llama **cambio de dominio** (*shifting loop dominance*): el comportamiento del sistema cambia, sin que nadie haya cambiado nada, porque cambia cuál de los ciclos pesa más.

Es una de las ideas más útiles y menos intuitivas de la teoría. Los números de la tienda lo muestran. Con la curva que se ve en la figura, la tienda suma unos 375 clientes nuevos por mes en junio de 2025 y unos 920 en el punto de inflexión, hacia abril de 2027. A partir de ahí el ritmo baja: con 30.000 clientes serían unos 430 por mes. Todo con la misma fuerza de boca a boca; lo que cambió fue el espacio que queda.

*Diagrama: **El cambio de dominio de la tienda en línea.** Un gráfico de los clientes nuevos netos por mes, de junio de 2025 a junio de 2028. La curva sube mientras manda el ciclo de refuerzo, llega a su máximo en el punto de inflexión, hacia abril de 2027, y baja después, cuando manda el ciclo de equilibrio de la saturación. Una línea vertical roja marca febrero de 2027, cuando la tienda llegó al tope del reparto: ese tercer ciclo de equilibrio adelanta el cambio de dominio. Para leerla, nota que la tienda sigue creciendo en toda la curva, solo que cada vez agrega menos.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html#05-diagrama-4))

El cambio de dominio explica un error frecuente en las empresas: **extrapolar**. Quien vio la tienda crecer casi seis veces en año y medio concluye que seguirá así. Si lo que pasó fue un ciclo de refuerzo sin freno visible, la proyección es una línea que sube cada vez más rápido. Pero el freno ya estaba en la estructura, solo que tardó en notarse. Lo mismo vale al revés: una empresa en caída que se rescata con un ciclo de refuerzo (la reputación que se recupera) puede esperar un tiempo largo sin señales, y de pronto aparece el crecimiento.

También explica por qué una intervención que funcionó deja de funcionar. Una campaña que traía clientes con un descuento puede ser muy eficaz cuando manda el refuerzo y apenas notarse cuando manda la saturación. Si no se mira qué ciclo manda, se atribuye al equipo comercial un cambio que fue de estructura.

## Ciclos en la empresa: clientes, reputación, rotación y capacidad

Lo útil de los dos ciclos es que sirven de **lupa** para cualquier tema recurrente de la empresa: se busca la existencia, se pregunta qué la alimenta y qué la vacía, y se mira si lo que la alimenta depende de la propia existencia (refuerzo) o si lo que la vacía depende de ella (equilibrio). La tabla recorre las existencias de Alimentos Ejemplo con sus ciclos.

| Existencia | Ciclo que refuerza (R) | Ciclo que equilibra (B) | En Alimentos Ejemplo |
|---|---|---|---|
| **Clientes** | Boca a boca: más clientes, más recomendaciones, más clientes nuevos | Bajas y saturación: más clientes, más bajas y menos hogares por conquistar | 200.000 clientes activos con 2 % de bajas al mes (4.000) y 4.700 altas: el nivel tiende a 235.000, donde altas y bajas se igualan |
| **Reputación** | Servicio confiable: más pedidos completos, más confianza de las cadenas, más volumen y más información compartida | Reclamos: más reclamos, más atención y corrección | Las cadenas del sur y las cajas aplastadas (capítulos [1](https://aaramirez.github.io/teoria-de-sistemas/01-que-es-un-sistema.html) y [9](https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html)) |
| **Plantilla** | **R «agotamiento»**: más salidas, más turnos dobles, más cansancio, más salidas | **B «reposición»**: más vacantes, más contrataciones, más plantilla; con una demora de unos tres meses | La rotación de planta, que dibuja el [capítulo 7](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html) |
| **Capacidad** | Inversión en lo que se vende bien: más ventas, más ingresos, más inversión | Ocupación: más pedidos, más ocupación, más entregas tardías, menos demanda | El reparto de la tienda en línea, con su operador de 6.000 pedidos por mes |
| **Inventario** | (casi ninguno) | Meta de inventario: bajo la meta, más producción, hasta cerrar la brecha | Galletas de avena: 12.000 cajas de objetivo y sábados de horas extra |

La tabla tiene una lectura de conjunto. **Casi todas las existencias de una empresa tienen un ciclo de equilibrio que las mantiene cerca de lo esperado y, a veces, un ciclo de refuerzo que, mientras no tope, las hace crecer o caer.** El 235.000 de los clientes sale de una cuenta de la bañera: si cada mes entran 4.700 y se va el 2 % de los que hay, el nivel deja de cambiar cuando el 2 % del total es igual a 4.700, es decir, a 235.000. Si las altas se mantuvieran así, la empresa no crecería sin fin sino que se iría a ese equilibrio. Ese es un ciclo de equilibrio puro.

Una segunda lectura es que **los ciclos son más fáciles de ver en lo que se vive que en lo que se mide**. Nadie dice «hay un ciclo de refuerzo entre la reputación y el volumen», pero casi todos los gerentes saben que una cadena que confía comparte sus ventas, y que con esa información se sirve mejor. Dibujar el ciclo no agrega conocimiento nuevo, lo que agrega es **la posibilidad de conversar sobre él con las mismas palabras**.

## La tienda en línea de Alimentos Ejemplo: crecer hasta el límite

Con las dos piezas, Inés dibuja en la pizarra el diagrama completo de la tienda: tres ciclos que comparten las mismas variables.

*Diagrama: **Los tres ciclos de la tienda en línea.** Un diagrama causal con siete variables y tres ciclos. **R «boca a boca»** (arriba a la derecha): los clientes hacen recomendaciones, las recomendaciones traen clientes nuevos por mes y estos suman a los clientes, todo con signo «+». **B «saturación»** (abajo a la derecha): los clientes reducen los hogares sin comprar, signo «−», y los hogares sin comprar alimentan a los clientes nuevos, «+». **B «reparto»** (a la izquierda): los clientes generan pedidos, los pedidos suben la ocupación del reparto y la ocupación sube las entregas tardías, todo «+»; las entregas tardías bajan las recomendaciones, signo «−» y con dos rayas cruzadas por la demora. Para leerla, recorre cada ciclo y cuenta los signos «−».* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html#05-diagrama-5))

Cada ciclo tiene un solo signo «−», así que los dos nuevos son de equilibrio. Pero hay una diferencia entre ellos que importa para decidir.

- **B «saturación del mercado»** es un freno lejano. Hay 35.000 hogares; la tienda tiene 15.800. Falta mucho para que actúe con toda su fuerza.
- **B «reparto»** es un freno cercano. Mientras la ocupación del reparto está por debajo del 80 %, las entregas tardías son el 4 % y casi no afectan al boca a boca. Cuando la ocupación llega a 100 %, el 15 % de las entregas llegan tarde, y el cliente que recibe tarde **recomienda menos** (o recomienda para mal). Además actúa con **demora**: el comentario negativo aparece semanas después de la entrega, cuando el tablero de ventas ya mostró otro mes de crecimiento. La demora es el tema del [capítulo siguiente](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html).

Esa es la razón de la decisión. La campaña «trae a un amigo» **fortalece el ciclo R**: más recomendaciones, más clientes nuevos, más pedidos. Pero los pedidos de más empujan la ocupación del reparto por encima del tope, y el ciclo B «reparto» frena al propio boca a boca con entregas tardías. Es posible que la campaña funcione un mes y que después haga caer lo que se ganó. Una intervención que empuja un ciclo de refuerzo sin mirar el límite más cercano se parece a apretar el acelerador con la mano en el freno.

La reacción de Marcela («no es tan grave, siguen comprando») es típica y comprensible: los clientes siguen comprando mientras el efecto de las tardías está en camino. Inés lo dice sin acusar a nadie: «El 15 % de tardías no es el problema de hoy; es el boca a boca de dentro de tres meses». Ese razonamiento, que a los problemas de crecimiento se les mira el límite y no el éxito, vuelve en el [capítulo 9](https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html) con nombre propio: el arquetipo de los límites del crecimiento y el de la subinversión. Por ahora, la decisión es no actuar hasta ver: el tablero de Tomás.

> **Laboratorio interactivo: Crecimiento en S: el límite y el boca a boca**
>
> La tienda parte de 2.400 clientes en junio de 2025. Mueve el límite del mercado y la fuerza del boca a boca, y mira dónde se dobla la curva y en qué mes la tienda suma más clientes nuevos. Después activa el tope del reparto y mueve el contrato del operador: con 6.000 pedidos por mes, la ocupación llega al 100 % en febrero de 2027. Compara la curva con la línea gris, que es la tienda sin el tercer ciclo. Es el mismo modelo de Bass que el [capítulo 8](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html) escribe con ecuaciones, así que las cifras coinciden. La fuerza de las entregas tardías sobre el boca a boca (al llegar al tope, el boca a boca se reduce a la mitad) es un supuesto del laboratorio, no un dato.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html#05-lab-2

El laboratorio tiene una cuenta que vale la pena guardar. Con los valores del caso, el modelo pasa por unos 14.000 clientes en diciembre de 2026, como el dato real, y llega a unos 15.800 en febrero de 2027, cuando los pedidos (0,4 por cliente) alcanzan el contrato de 6.000. Sin tope de reparto, la tienda tendría unos 19.500 clientes en junio de 2027 y unos 28.500 en junio de 2028. Con el tope, la curva se aplana antes y queda por debajo: unos 17.800 y unos 23.500. Ampliar el contrato del operador a 9.000 pedidos **mueve el límite del tercer ciclo**: sube la curva a unos 26.200 en junio de 2028, pero no elimina la S, porque el próximo límite sería la saturación del mercado. Esa discusión (si conviene ampliar, cuánto y con qué dato) no se resuelve en este capítulo. El [capítulo 8](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html) arma el modelo de la tienda para probar esas preguntas con números, y el [capítulo 15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html) pone la decisión sobre la mesa con el resto del plan.

### Con qué se hace hoy

Los datos para ver los ciclos de una empresa ya existen. Los clientes activos, las altas y las bajas están en el **CRM** (*Customer Relationship Management*, el sistema de clientes) y en la plataforma de la tienda en línea; los pedidos y las entregas, en el **ERP** (*Enterprise Resource Planning*, el sistema de gestión), en el **TMS** (*Transportation Management System*, el sistema de transporte) o en el seguimiento del operador de reparto; el **almacén de datos** (*data warehouse*) los junta y la herramienta de BI los muestra. Lo que suele faltar no es el dato, sino ponerlos juntos en un mismo tablero: pedidos, ocupación y entregas tardías, como pide Ricardo. Para dibujar los ciclos hay herramientas gratuitas como LOOPY o Kumu; para simularlos, software de dinámica de sistemas como Vensim, Stella, AnyLogic o Insight Maker, que el [capítulo 16](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html) revisa con calma. Todas las marcas son ejemplos, no recomendaciones.

> **Un caso real.** En 1972 un equipo del MIT dirigido por Donella y Dennis Meadows publicó, por encargo del Club de Roma, *Los límites del crecimiento*. Usaba un modelo de computadora, llamado World3, para preguntar qué pasa cuando una población y una economía que crecen con ciclos de refuerzo (más capital, más producción, más capital; más población, más nacimientos) chocan con recursos y contaminación que se agotan con ciclos de equilibrio lentos. El libro se discutió mucho, y muchas veces se lo resume mal: no era un pronóstico de una fecha, sino una serie de escenarios en que la forma de la curva dependía de cuánto tardaban los límites en aparecer. Una de las ideas que más sobrevive es la de esta sesión: **cuando un ciclo de refuerzo y su límite se separan por una demora, el crecimiento no se frena suavemente, sino que se pasa**. De eso trata el capítulo siguiente.

> **En la práctica.** Antes de lanzar una acción que impulsa un crecimiento (una campaña, una promoción, una contratación masiva), Inés hace tres preguntas. **¿Qué ciclo de refuerzo está empujando?** (el boca a boca, la reputación, la escala). **¿Cuál es el límite más cercano?** (el reparto, la planta, el equipo de atención; no el mercado de la presentación, sino el cuello de botella de este trimestre). **¿Qué tan atrás va el indicador de ese límite?** (las entregas tardías aparecen semanas después; el cansancio, meses). Si el límite está cerca y su indicador llega tarde, primero se amplía o se vigila el límite, y después se empuja el crecimiento.

La idea clave: **Todo comportamiento dinámico sale de ciclos que refuerzan y ciclos que equilibran.**

### Pruébate

- **¿En qué se diferencia un ciclo de refuerzo de uno de equilibrio?**
  Respuesta: El de refuerzo empuja en la misma dirección en que ya va la variable (crece o cae cada vez más rápido); el de equilibrio empuja contra el cambio y busca una meta.
- **Un ciclo tiene cuatro flechas con los signos +, +, −, −. ¿De qué tipo es?**
  Respuesta: De refuerzo: tiene dos signos «−», un número par.
- **Un ciclo tiene tres flechas con los signos −, +, +. ¿De qué tipo es?**
  Respuesta: De equilibrio: tiene un solo signo «−», un número impar.
- **¿Qué forma tiene la curva de un ciclo de refuerzo, la de uno de equilibrio y la de los dos juntos?**
  Respuesta: Exponencial (cada vez más rápido), de búsqueda de una meta (cada vez más despacio) y de S (se acelera y después se frena contra un límite).
- **¿Qué es el cambio de dominio y qué error ayuda a evitar?**
  Respuesta: Es el momento en que un ciclo deja de pesar más que otro y el comportamiento cambia sin que nadie haya cambiado nada. Ayuda a no extrapolar: lo que crece a ritmo creciente no seguirá así si hay un límite cerca.
- **Con 4.700 altas por mes y un 2 % de bajas mensuales, ¿a qué nivel tiende la cartera de clientes?**
  Respuesta: A 235.000: es el nivel en que las bajas (2 % del total) igualan las altas (4.700 ÷ 0,02).
- **¿Por qué se pospuso la campaña «trae a un amigo»?**
  Respuesta: Porque fortalecía el ciclo de boca a boca, pero la tienda ya estaba en el tope del reparto: más pedidos subirían las entregas tardías, que frenan el boca a boca (ciclo B «reparto»), con una demora de semanas.
- **¿Qué límite de la tienda en línea es lejano y cuál es cercano?**
  Respuesta: La saturación del mercado (35.000 hogares) es lejana; el tope del contrato de reparto (6.000 pedidos por mes) es cercano.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se ajusta una curva logística a datos reales y qué tres números la definen?
   Pista: busca «ajuste curva logística capacidad de carga tasa de crecimiento».
2. ¿Qué es un *thermostat* con histéresis y por qué no oscila en cada grado?
   Pista: busca «histéresis termostato».
3. ¿Por qué el regulador de Watt a veces oscilaba (*hunting*) en lugar de mantener la velocidad?
   Pista: busca «centrifugal governor hunting instability Maxwell».
4. ¿Por qué la regla del 72 usa 72 y no 69 ni 70?
   Pista: busca «regla del 72 logaritmo natural de 2».
5. ¿Cuántos escenarios mostró *Los límites del crecimiento* y qué cambiaba entre el «estándar» y el «estabilizado»?
   Pista: busca «limits to growth standard run stabilized world scenarios».
6. ¿Cuándo una curva en forma de S no es una S sino un «sobrepaso y colapso»?
   Pista: busca «overshoot and collapse system dynamics».

### Para saber más

- [Wikipedia: Función logística](https://es.wikipedia.org/wiki/Funci%C3%B3n_log%C3%ADstica) · la curva en S y su historia
- [Wikipedia: The Limits to Growth](https://en.wikipedia.org/wiki/The_Limits_to_Growth) · el libro de 1972 y su modelo World3 (en inglés)
- [Wikipedia: Rule of 72](https://en.wikipedia.org/wiki/Rule_of_72) · cuánto tarda en duplicarse algo que crece a una tasa fija (en inglés)
- [Donella Meadows: Leverage Points: Places to Intervene in a System](https://donellameadows.org/wp-content/userfiles/Leverage_Points.pdf) · los ciclos de refuerzo y equilibrio como puntos de palanca (en inglés)
- [LOOPY, de Nicky Case](https://ncase.me/loopy/) · dibujar y animar ciclos de refuerzo y equilibrio en el navegador
- [MIT OpenCourseWare: Introduction to System Dynamics](https://ocw.mit.edu/courses/15-871-introduction-to-system-dynamics-fall-2013/) · el curso introductorio del MIT, gratuito (en inglés)
- [Curso «Sistemas dinámicos»](https://aaramirez.github.io/mate-sistemas-dinamicos/temario.html) · de la misma biblioteca: la matemática de la curva logística y de los ciclos
