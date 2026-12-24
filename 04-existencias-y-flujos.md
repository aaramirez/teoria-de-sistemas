---
titulo: "Existencias y flujos: la bañera, el inventario y la plantilla"
curso: "Teoría de sistemas: pensar la empresa como un sistema"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Existencias y flujos: la bañera, el inventario y la plantilla

*El jueves 11 de marzo de 2027, tercera sesión del taller, Federico Lagos trae un gráfico que no encaja: la línea de Galletas de avena trabaja a plena marcha todos los días y, aun así, el inventario del centro de distribución baja 200 cajas por semana. Este capítulo explica por qué con una bañera: lo que se acumula, lo que entra y sale, el equilibrio dinámico, la inercia que dan las existencias y el error más común al razonar sobre ellas, que es confundir el flujo con la existencia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html.

Es el **jueves 11 de marzo de 2027**, de 8:00 a 10:00, en la sala del comité de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados (todos los datos del curso son sintéticos). Es la tercera sesión del taller que **Inés Benavides** y **Daniela Ortiz** conducen para que el comité de dirección «deje de buscar culpables y empiece a ver estructuras». Dos semanas atrás, en la sesión anterior, el comité miró la empresa en tres niveles (la línea, la planta y la empresa, en el [capítulo anterior](https://aaramirez.github.io/teoria-de-sistemas/03-propiedades-de-los-sistemas.html)); hoy toca mirar con lupa una sola cosa.

**Federico Lagos**, director de operaciones, abre el tablero. «La línea de Galletas de avena produce todos los días, a plena marcha, dos turnos, cinco días por semana. La demanda no ha cambiado: 6.000 cajas por semana. Y el inventario en el centro de distribución bajó de 12.000 cajas a 9.600 en doce semanas. Nadie ha dejado de producir. No lo entiendo».

**Valeria Saavedra**, de finanzas, lo dice de otra forma: «Producir a plena marcha es bueno. ¿Por qué el inventario cae?». **Marcela Bustos**, de ventas, no está tranquila: si el inventario sigue bajando, un día no habrá galletas para las cadenas. Y alguien propone el reflejo de siempre: «Que la línea trabaje más rápido».

Daniela no responde con una opinión. Dibuja una bañera en la pizarra. La decisión de la sesión es sencilla y concreta: **Ricardo Benavides**, el director general, aprueba mantener por ahora los sábados de horas extra en la línea y pide que cada semana el tablero muestre tres cifras juntas (producción, demanda y existencia), no solo la producción. La causa de fondo se busca en la sesión del 1 de julio (el [capítulo 14](https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html)). Este capítulo da el vocabulario para entender por qué la pizarra de Daniela basta para ver el problema.

## Existencias y flujos: lo que se acumula y lo que lo cambia

> **Imagínalo así.** Una bañera con la canilla abierta y el desagüe destapado. En cualquier instante se puede preguntar dos cosas distintas: **cuánta agua hay** (un número en litros que se mide fotografiando la bañera) y **cuánta entra y cuánta sale por minuto** (un ritmo, que solo se ve mientras corre el agua). Las dos preguntas no son lo mismo. Con la bañera casi vacía se puede estar llenándola a toda velocidad, y con la bañera casi llena se puede estar vaciándola.

Esa diferencia es la base de la **dinámica de sistemas** (*system dynamics*). Una **existencia** (*stock*, también llamada acumulación o nivel) es lo que se acumula en un momento dado y se puede contar si se detiene el reloj: litros en la bañera, cajas en el almacén, dólares en la cuenta, personas en la plantilla. Un **flujo** (*flow*) es lo que **cambia** una existencia, y solo se mide a lo largo del tiempo: litros por minuto, cajas por semana, dólares por mes, personas por mes. La existencia se mide en unidades; el flujo, en unidades por tiempo.

Una regla de lectura ayuda a distinguirlos: **si se detiene el reloj y todavía se puede medir, es una existencia; si al detenerlo desaparece, es un flujo.** Las ventas del mes son un flujo (al detener el reloj, no hay «ventas» que contar), pero el inventario es una existencia (se cuenta cajas en el almacén). La otra pista es la unidad: si lleva «por semana» o «por mes», es un flujo.

La relación entre las dos piezas es una cuenta de contabilidad, sin misterio:

**existencia de hoy = existencia de ayer + lo que entró − lo que salió**

En palabras: la existencia solo cambia por sus flujos. No hay otra manera. Ese es el mensaje del capítulo y el patrón de su cierre, y por eso en un sistema que cambia en el tiempo conviene preguntar primero «¿qué se acumula aquí?» y después «¿qué lo llena y qué lo vacía?».

*Diagrama: **La bañera, el inventario y las tres posibilidades.** Arriba, el diagrama de existencias y flujos del inventario de Galletas de avena: una nube a la izquierda (la línea, fuera del límite del estudio), un tubo con una válvula que lleva la producción hacia una caja grande (el inventario) y otro tubo con otra válvula que lleva la demanda hacia una nube a la derecha. Abajo, tres pequeños gráficos del nivel contra el tiempo: cuando entra más de lo que sale, la existencia sube; cuando entra lo mismo que sale, se queda quieta; cuando sale más de lo que entra, baja. Para leerla, sigue el tubo: la caja solo cambia por lo que pasa por sus tubos.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html#04-diagrama-1))

Este dibujo se llama **diagrama de existencias y flujos** (*stock and flow diagram*): la existencia es una caja, el flujo es un tubo con una válvula (alguien o algo puede abrirla o cerrarla) y las nubes son los lugares de donde viene el material o adonde va, fuera del límite del sistema que se estudia. Más adelante se le agregan los **ciclos de realimentación** (*feedback loops*) que conectan la caja con las válvulas (capítulos [5](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html) y [7](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html)), y en el [capítulo 8](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html) se convierte en un modelo que se simula.

## La bañera: llenar, vaciar y equilibrio dinámico

De la cuenta anterior salen tres resultados, y todos aparecen en cualquier empresa:

1. **Si entra más de lo que sale, la existencia sube.** Aunque el flujo de entrada sea chico y esté bajando, mientras supere al de salida, el nivel sigue subiendo.
2. **Si sale más de lo que entra, la existencia baja.** Aunque la salida sea modesta, la existencia se vacía despacio, pero se vacía.
3. **Si entra lo mismo que sale, la existencia se queda quieta.** Esto se llama **equilibrio dinámico** (*dynamic equilibrium*): el nivel no cambia, pero no porque no pase nada. El agua se renueva todo el tiempo.

La plantilla de Alimentos Ejemplo es un ejemplo de equilibrio dinámico. Tiene 1.000 personas y salen unas 17 por mes; para que el nivel no cambie, deben entrar otras 17. Por dentro, la empresa renueva una quinta parte de su gente cada año, y por fuera todo parece quieto.

Con la bañera se pueden hacer predicciones que ningún informe de producción da. La línea de Galletas de avena produce en promedio **5.800 cajas por semana** (80 horas por semana: dos turnos, cinco días). La demanda es de **6.000 cajas por semana**. La cuenta es de aritmética básica: entran 5.800, salen 6.000, el inventario baja **200 cajas por semana**. En 12 semanas: 12 × 200 = 2.400 cajas, de 12.000 a 9.600. No hay misterio ni error del almacén: la bañera pierde 200 litros por semana porque la canilla da 5.800 y el desagüe se lleva 6.000.

> **Laboratorio interactivo: La bañera de Galletas de avena**
>
> El inventario de Galletas de avena arranca en 12.000 cajas, el objetivo de 2 semanas de demanda. Mueve la producción por semana (5.800 de partida), la demanda (6.000) y los sábados de horas extra por mes (cada sábado de 4 horas agrega unas 290 cajas), y mira cómo cambian el nivel de la bañera y la curva de 26 semanas. Prueba tres cosas: dejar la producción igual a la demanda (equilibrio dinámico), poner un sábado de horas extra cada semana y subir la demanda a 6.500.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html#04-lab-1

Dos hechos aparecen al jugar con el laboratorio. El primero: **para mover un nivel hay que mover un flujo**, y no hay otra forma. Pedirle al almacén que «suba el inventario» no sirve de nada si no cambia la producción o la demanda. El segundo: **una pequeña diferencia entre dos flujos grandes mueve la existencia por completo**. El 3,3 % que separa 5.800 de 6.000 parece poco, pero acumulado semana tras semana vacía el inventario en pocos meses: en 60 semanas llega a cero.

## Las existencias dan inercia y amortiguan

> **Imagínalo así.** Una bañera grande y una canilla que gotea. Cierras la canilla de golpe, y el nivel casi no se mueve: el agua que ya está adentro sigue ahí. Al revés, si de pronto entra un chorro enorme durante un minuto, la bañera lo absorbe sin desbordarse. La bañera suaviza lo que le pasa: **sus cambios son lentos aunque sus flujos cambien de golpe**.

Esa propiedad tiene dos nombres. **Inercia** (*inertia*): la existencia cambia despacio porque hay que acumular o vaciar mucho para moverla. **Amortiguación** (*buffering*): la existencia absorbe las diferencias entre lo que entra y lo que sale y evita que el cambio en uno se note de inmediato en el otro. Meadows, en *Thinking in Systems* (2008), las llama «amortiguadores» (*buffers*) y las pone entre los lugares donde se interviene un sistema: [«Leverage Points»](https://donellameadows.org/wp-content/userfiles/Leverage_Points.pdf) ubica el tamaño de las existencias amortiguadoras en el puesto 11 de 12. Son muy influyentes, pero difíciles de cambiar.

En Alimentos Ejemplo hay muchos ejemplos:

- **El inventario de Galletas de avena** absorbe las diferencias entre la producción de la línea y los pedidos de las cadenas, que cambian de semana en semana. Gracias a él, la línea no tiene que producir según el humor de cada día.
- **La plantilla con experiencia** es una existencia que se llena en años (formar a una persona nueva toma meses) y se vacía en un día cuando alguien renuncia. El tiempo que tarda en llenarse es mucho mayor que el que tarda en vaciarse: esa asimetría pesa más de lo que parece.
- **La reputación con las cadenas** se acumula con entregas buenas y se vacía con una mala racha. Nadie la ve en el ERP, pero existe.
- **La confianza dentro de un equipo**, la **caja** y el **conocimiento** de cómo ajustar el horno cuando la masa viene distinta son existencias del mismo tipo.

La inercia explica por qué los cambios tardan en notarse y por qué las existencias son una de las fuentes de las **demoras** (*delays*) que el [capítulo 6](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html) estudia. Un buen cambio demora en llegar a los números, y uno malo también: una existencia grande puede ocultar un deterioro durante meses. En el inventario de Galletas de avena, la bajada de 200 cajas por semana no preocupaba a nadie en enero: 11.800, 11.600, 11.400 siguen pareciendo muchas. Pero la bañera no se queja, solo se vacía: cada semana la reserva es 200 cajas más chica, y nadie lo nota hasta que el hueco es grande.

*Diagrama: **El amortiguador.** Un gráfico de 12 semanas con dos líneas arriba: la demanda de las cadenas, que sube y baja de una semana a otra alrededor de 6.000 cajas, y la producción de la línea, casi plana. Debajo, la existencia (el inventario) absorbe la diferencia: sube las semanas en que la producción supera a la demanda y baja las semanas en que no. Las flechas sobre la existencia indican «absorbe el exceso» y «cubre el faltante». Para leerla, mira que la línea de producción no sigue a la demanda: es el inventario quien se mueve para que las dos puedan ser distintas.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html#04-diagrama-2))

El amortiguador tiene un precio, que el capítulo 3 ya mostró con la resiliencia: una existencia grande cuesta capital, espacio, riesgo de producto vencido y, en la empresa de alimentos, vida útil. Por eso las empresas la tratan como un parámetro a optimizar y se equivocan en dos direcciones: o piensan que una reserva más pequeña no cuesta nada, o creen que una reserva más grande lo resuelve todo.

## El error de las acumulaciones: confundir el flujo con la existencia

Si todo esto parece evidente, hay una mala noticia: las personas fallan con regularidad en problemas de acumulación, incluso con estudios universitarios. En 2000, Linda Booth Sweeney y John Sterman, del MIT, publicaron «Bathtub Dynamics», un estudio en el que daban a estudiantes de posgrado un gráfico con el flujo de entrada y el de salida de una bañera (o de una tienda con clientes que entran y salen) y les pedían dibujar la existencia. Una proporción grande falló, y los autores lo repitieron más tarde con otros problemas: Cronin, González y Sterman (2009) lo titulan con una pregunta, [«¿Por qué los adultos con buena formación no entienden la acumulación?»](https://doi.org/10.1016/j.obhdp.2008.11.001). El error típico es el de la **heurística de correlación** (*correlation heuristic*): la gente dibuja una existencia que se parece al flujo, como si el nivel subiera cuando el flujo sube y bajara cuando el flujo baja.

Dicho de otra manera: **se confunde que el flujo baje con que la existencia baje.** Un ejemplo de la empresa:

- Supongamos que las altas de clientes bajan de 4.700 (el dato de partida de la tabla de más abajo) a 4.000 por mes a lo largo de un año, mientras las bajas se mantienen en 4.000. Un gerente mira el gráfico de altas, que cae, y concluye: «estamos perdiendo clientes». Pero mientras las altas superen a las bajas, **la cartera crece**: lo que cae es el ritmo de crecimiento. La cartera de 200.000 clientes termina el año en unos 204.200, mayor de lo que empezó, y solo se aplana.

Hay tres variantes del mismo error:

1. **Flujo contra existencia.** «Este mes contratamos 30 personas» dice poco si no se dice cuántas salieron. «Producimos 5.800 cajas» dice poco sin la demanda. Un informe que solo muestra un flujo engaña.
2. **Una existencia que sube no prueba que el flujo suba.** El inventario de Pasta corta pasó de casi cero, por el quiebre de septiembre, a 26.000 cajas en enero (capítulo 6), frente a un objetivo de 9.600, pero eso no prueba que hoy se esté produciendo demasiado, y puede que ya se haya corregido: la existencia sigue llena aunque el flujo ya esté en orden.
3. **El tiempo que tarda en vaciarse.** El inventario alto de Pasta corta no desaparece porque se corrija el plan de producción: sale solo con las ventas, semana a semana. La existencia tiene memoria del pasado.

*Diagrama: **Lo que cae no es lo que baja.** A la izquierda, el gráfico de los flujos de un año de clientes: las altas por mes bajan de 4.700 a 4.000 y las bajas por mes se quedan en 4.000. A la derecha, la cartera de clientes que resulta: sube durante todo el año, cada vez más despacio, hasta aplanarse cuando las altas igualan a las bajas. Un recuadro marca el error («la entrada cae, entonces la cartera cae») y otro la lectura correcta («mientras la entrada supere a la salida, la existencia sube»). Para leerla, compara la forma de las dos curvas: no se parecen.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html#04-diagrama-3))

> **Laboratorio interactivo: ¿Sube o baja?**
>
> Aparece un gráfico con el flujo de entrada y el de salida de una existencia de Alimentos Ejemplo (el inventario de Galletas de avena, un producto de temporada, la cartera de clientes, la plantilla y el inventario de Pasta corta). Antes de ver la respuesta, elige la forma que crees que tiene la existencia: sube, baja, sube y baja, baja y sube, sube cada vez más despacio, sube y se queda quieta, o sube, se aplana y vuelve a subir. Después revela la curva real y compara. Son cinco casos: cuenta cuántos aciertas. Los que dicen «supuesto» parten de un dato del capítulo y cambian una condición.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html#04-lab-2

La buena práctica contra este error es una sola: **ante cualquier gráfico de un flujo, preguntar por la existencia que lo acompaña**, y viceversa. Si el informe dice «ventas mensuales», pregunta cuántos clientes hay y cuántos se fueron. Si dice «producción», pregunta cuánto hay en el almacén.

## Existencias de una empresa: inventario, caja, clientes, plantilla y reputación

La plantilla, la caja y el inventario son existencias porque cualquiera las puede contar. Hay otras que no figuran en ningún informe pero se llenan y se vacían igual, y las decisiones de una empresa se entienden mejor si se les da a todas un lugar en el dibujo. La tabla recorre las de Alimentos Ejemplo, con sus flujos y con el tiempo medio que un elemento permanece en la existencia (que sale de dividir la existencia por el flujo de salida, y que es la idea de la ley de Little, de las colas, que el curso [«Investigación de operaciones»](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html) desarrolla).

| Existencia | Nivel | Lo que la llena | Lo que la vacía | Permanencia media |
|---|---|---|---|---|
| Inventario de Galletas de avena | 12.000 cajas | Producción, 5.800 por semana | Demanda, 6.000 por semana | Unas 2 semanas |
| Clientes activos | 200.000 | Altas, unas 4.700 por mes | Bajas (*churn*, 2,0 % mensual), unas 4.000 por mes | Unos 50 meses (cuatro años) |
| Plantilla | 1.000 personas | Contrataciones, unas 17 por mes | Salidas, unas 17 por mes | Unos 59 meses (cinco años) |
| Caja | Sin cifra | Cobros | Pagos | Días a semanas |
| Reputación con las cadenas | Sin unidad | Entregas a tiempo y completas | Entregas tardías, faltantes | Se llena en meses, se vacía en semanas |
| Experiencia acumulada | Años-persona | Formación, práctica | Salidas de personas | Años |

Dos lecciones salen de la tabla. La primera es que **el tiempo de permanencia mide la inercia**: una existencia que tarda cuatro o cinco años en renovarse no se mueve con una campaña de un mes. Subir las altas de clientes de 4.700 a 5.000 por mes mueve la cartera 300 clientes cada mes, sobre 200.000. La segunda es que **las existencias intangibles tienen la misma lógica que las tangibles**, solo que cuesta más medirlas. La reputación, la confianza y la experiencia se llenan despacio, se vacían rápido, y casi nadie las mira hasta que se acaban.

*Diagrama: **Las existencias de Alimentos Ejemplo.** Seis cajas, cada una con una flecha de entrada a la izquierda y otra de salida a la derecha, y debajo de cada una su nivel y su ritmo. Inventario de Galletas de avena: 12.000 cajas, entran 5.800 por semana y salen 6.000. Clientes activos: 200.000, entran unos 4.700 por mes y salen unos 4.000. Plantilla: 1.000 personas, entran y salen unas 17 por mes. Reputación con las cadenas, experiencia acumulada y caja: sin cifra, con sus flujos nombrados. Las tres primeras llevan un sello «se cuenta», las otras tres «cuesta medirla». Para leerla, elige una caja y pregunta qué válvula movería la existencia.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html#04-diagrama-4))

### Con qué se hace hoy

Los flujos de las existencias de una empresa ya están registrados: en el **ERP** (*Enterprise Resource Planning*, el sistema de gestión) y el **WMS** (*Warehouse Management System*, el sistema de almacén) cada entrada y cada salida de cajas es un movimiento con fecha, y la existencia es la suma acumulada de esos movimientos; en el **CRM** (*Customer Relationship Management*, la gestión de la relación con los clientes), las altas y bajas de clientes; en el **HRIS** (*Human Resources Information System*, el sistema de información de recursos humanos), las contrataciones y las salidas. El **almacén de datos** (*data warehouse*) las junta y el tablero de **BI** (*Business Intelligence*, inteligencia de negocios) las muestra, casi siempre como flujos mes a mes, y rara vez como la existencia que resulta. Para simularlas hay software de dinámica de sistemas como Vensim, Stella, Insight Maker o la biblioteca de Python PySD, que se ve en el [capítulo 16](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html), pero para la primera existencia basta una hoja de cálculo, como la práctica de este capítulo. Todas las marcas son ejemplos, no recomendaciones.

## El inventario de Galletas de avena

Con las herramientas del capítulo, la pregunta de Federico tiene respuesta. El inventario baja 200 cajas por semana porque la línea entrega **5.800 cajas por semana** (80 horas a unas 72,5 cajas por hora) y la demanda lleva **6.000**. No hay un culpable: hay una diferencia de 200 cajas entre dos flujos, y la existencia la acumula con fidelidad. Es lo que le pasa a una bañera cuando la canilla da menos de lo que el desagüe se lleva.

La planta no lo había notado porque miraba el flujo. El informe de producción dice que la línea trabaja todos los días a plena marcha y eso es verdad. El inventario, que es la existencia, es el que muestra la brecha. Con los números de la tabla se puede decir qué pasa si nadie hace nada: el inventario sale de las 12.000 cajas objetivo, en 30 semanas queda en 6.000 (una semana de demanda) y en 60 semanas llega a cero: faltan galletas en las cadenas.

Mientras tanto, la planta ha tapado el hueco con una válvula que sí controla: **sábados de horas extra** de 4 horas, con unas **290 cajas** por sábado. Un sábado de horas extra cada semana cambia la cuenta: entran 5.800 + 290 = 6.090 y salen 6.000, y el inventario sube 90 cajas por semana. Es una solución que funciona y que tiene un costo (el pago de horas extra y el cansancio de quienes las hacen, una vieja conocida del capítulo 1 de [«Equipos de alto desempeño»](https://aaramirez.github.io/equipos-de-alto-desempeno/01-que-es-un-sistema.html)). Y es una solución a la que se acude sin haberse preguntado por qué la línea entrega 5.800 si los pedidos piden 6.000. Esa pregunta tiene respuesta y no está en este capítulo: la restricción de la línea está en el [capítulo 14](https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html).

*Diagrama: **El inventario de Galletas de avena.** A la izquierda, el diagrama de existencias y flujos: la producción de la línea (5.800 por semana, con un hilo adicional de unos sábados de horas extra de 290) entra a la caja del inventario de 12.000 cajas, y la demanda de 6.000 por semana sale hacia las cadenas. A la derecha, el gráfico de 26 semanas de la existencia: sin horas extra, baja en línea recta de 12.000 a 9.600 en la semana 12 y sigue hasta 6.800 en la 26; con un sábado de horas extra por semana, sube 90 por semana. Dos líneas punteadas marcan el objetivo de 12.000 cajas y el nivel de una semana de demanda, 6.000 cajas. Para leerla, compara las dos pendientes: la brecha entre dos flujos se acumula en la existencia.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html#04-diagrama-5))

### Práctica (en el navegador): Simular una existencia con sus flujos en una hoja de cálculo

Usa una hoja de cálculo. Si no tienes cuenta en ninguna, instala [LibreOffice Calc](https://www.libreoffice.org/), que es gratis y no pide registro; si ya tienes cuenta, sirven igual Excel en línea o Google Sheets. Vas a reproducir con fórmulas el inventario de Galletas de avena, semana a semana. En la fila 1 escribe los títulos: A «Semana», B «Existencia inicial», C «Producción», D «Demanda», E «Sábados de horas extra», F «Existencia final» y G «Objetivo».

Una advertencia sobre las fórmulas: el carácter que separa los argumentos de una función depende de la configuración regional del programa (el idioma y la región de tu sistema), no de cuál programa uses. Con la configuración de España o de Latinoamérica suele ser el punto y coma, como en `=MAX(0;B2+C2+E2-D2)`; con la de Estados Unidos, la coma, como en `=MAX(0,B2+C2+E2-D2)`. Si al escribir una fórmula sale un error, prueba con el otro separador.

1. En la fila 2 (semana 1) escribe 1 en A2, 12000 en B2, 5800 en C2, 6000 en D2, 0 en E2 y 12000 en G2 (el objetivo de 2 semanas de demanda).
2. En F2 escribe la cuenta de la bañera: existencia final = inicial + producción + horas extra − demanda, sin dejar que baje de cero. Es `=MAX(0;B2+C2+E2-D2)` (o con coma).
3. En la fila 3 escribe `=A2+1` en A3, `=F2` en B3 (la existencia final de una semana es la inicial de la siguiente), `=C2` en C3, `=D2` en D3, `=E2` en E3, la misma fórmula de F2 en F3 (con la fila 3) y `=G2` en G3. Selecciona la fila 3 y arrástrala hacia abajo hasta la fila 53 (semana 52). Así, para cambiar un flujo en todas las semanas, solo cambias su celda de la fila 2.
4. Selecciona las columnas F y G, con sus títulos, e inserta un gráfico de líneas. Ponle el título «Inventario de Galletas de avena»: la serie G es la línea horizontal del objetivo, en 12.000.
5. Cambia E2 a 290 (un sábado de horas extra cada semana) y mira cómo cambia la línea. Después vuelve E2 a 0, y en E3 escribe `=290-E2` y arrástrala hacia abajo en toda la columna E: los sábados quedan en semanas alternas.
6. Vuelve a poner la columna E como en el paso 3 (`=E2`), con E2 en 0. Sube la demanda a 6.500 desde la semana 20: escribe 6500 en D21 y, desde D22, `=D21` hacia abajo.

**Qué observar:** con los datos de partida, la semana 12 (fila 13) debe dar 9.600, la 30 (fila 31), 6.000 y la 52 (fila 53), 1.600. Con 290 de horas extra todas las semanas, la existencia sube 90 por semana y llega a 13.080 en la semana 12; con los sábados alternados, baja 55 por semana y llega a 11.340. ¿Qué pasó con el flujo de producción en cada caso, y qué pasó con la existencia? Fíjate en que cambiar una sola celda de flujo cambia toda la curva de la existencia, y que la curva nunca salta: se mueve con la pendiente que le dan los flujos.

> **Un caso real.** El clima ofrece el ejemplo más citado de este error. La concentración de dióxido de carbono en la atmósfera es una existencia; las emisiones son el flujo que la llena y la absorción natural (océanos y vegetación), el que la vacía. Mientras las emisiones superen a la absorción, la concentración sigue subiendo aunque las emisiones dejen de crecer. Sterman y Booth Sweeney (2002) pusieron a estudiantes de posgrado frente a un gráfico así y muchos dibujaron una concentración que se estabilizaba apenas se estabilizaban las emisiones: la misma heurística de correlación. La lección para una empresa es la del inventario de Galletas de avena: estabilizar el flujo no estabiliza la existencia si los dos flujos siguen siendo distintos.

> **En la práctica.** Cuando el comité de Alimentos Ejemplo recibe un indicador, Daniela pregunta tres cosas antes de discutirlo. **¿Es una existencia o un flujo?** (si es un número por mes o por semana, es un flujo). **¿Cuál es su pareja?** (el flujo que lo llena, el que lo vacía, o la existencia que cambia). **¿Cuánto tarda en moverse?** (la permanencia media: existencia dividida por el flujo de salida). Con esas tres preguntas, la mitad de las discusiones sobre «por qué no mejora» se resuelve antes de empezar.

La idea clave: **Las existencias cambian solo por sus flujos: para mover un nivel hay que mover lo que entra o lo que sale.**

### Pruébate

- **¿Qué es una existencia y qué es un flujo? Da un ejemplo de cada uno.**
  Respuesta: La existencia es lo que se acumula y se cuenta en un momento (cajas en el almacén, personas en la plantilla); el flujo es lo que la cambia y se mide por unidad de tiempo (cajas producidas por semana, contrataciones por mes).
- **¿Cuánto cambia por semana el inventario de Galletas de avena si la producción es de 5.800 cajas y la demanda de 6.000?**
  Respuesta: Baja 200 cajas por semana: en 12 semanas, de 12.000 a 9.600.
- **¿Qué es un equilibrio dinámico?**
  Respuesta: Un nivel que no cambia porque lo que entra es igual a lo que sale, aunque los elementos se renueven todo el tiempo (la plantilla de 1.000 con 17 entradas y 17 salidas por mes).
- **Las altas de clientes bajan de 4.700 a 4.000 por mes y las bajas son de 4.000 por mes. ¿La cartera baja?**
  Respuesta: No: mientras las altas superen a las bajas, la cartera sube. Lo que cae es el ritmo de crecimiento.
- **¿Por qué las existencias dan inercia?**
  Respuesta: Porque para cambiar su nivel hay que acumular o vaciar mucho: la existencia absorbe los cambios de los flujos y se mueve despacio.
- **Un inventario de 12.000 cajas con una demanda de 6.000 por semana, ¿para cuántas semanas alcanza?**
  Respuesta: Para dos semanas (12.000 ÷ 6.000): es la permanencia media de las cajas en el inventario.
- **¿Qué es la heurística de correlación?**
  Respuesta: La tendencia a dibujar una existencia con la misma forma que el flujo, como si el nivel subiera cuando el flujo sube y bajara cuando baja.
- **Con 5.800 de producción y 6.000 de demanda, ¿en qué semana queda el inventario en cero si empieza en 12.000?**
  Respuesta: En la semana 60 (12.000 ÷ 200).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se aplica la ley de Little a una fila de clientes en una caja, y por qué solo vale cuando el sistema es estable, es decir, cuando lo que entra es igual a lo que sale en promedio?
   Pista: busca «Little's law queue steady state assumptions».
2. ¿Qué es la rotación de inventario (*inventory turnover*) y cómo se relaciona con los días de inventario?
   Pista: busca «rotación de inventario días de inventario fórmula».
3. ¿Qué es el capital de trabajo y por qué un inventario grande lo consume?
   Pista: busca «capital de trabajo inventario cuentas por cobrar cuentas por pagar».
4. ¿Qué estrategias probaron Cronin, Gonzalez y Sterman (2009) para ayudar a razonar bien sobre acumulaciones, y cuáles mejoraron el desempeño?
   Pista: busca «Cronin Gonzalez Sterman 2009 why don't well-educated adults understand accumulation».
5. ¿Qué es la deuda pública y cómo se distingue entre el déficit (un flujo) y la deuda (una existencia)?
   Pista: busca «déficit fiscal deuda pública diferencia flujo existencia».

### Para saber más

- [Donella Meadows: Leverage Points: Places to Intervene in a System](https://donellameadows.org/wp-content/userfiles/Leverage_Points.pdf) · incluye el tamaño de las existencias amortiguadoras entre los lugares de intervención (en inglés)
- [Cronin, Gonzalez y Sterman (2009): Why don't well-educated adults understand accumulation?](https://doi.org/10.1016/j.obhdp.2008.11.001) · el estudio del error de las acumulaciones (en inglés)
- [Wikipedia: Stock and flow](https://en.wikipedia.org/wiki/Stock_and_flow) · el concepto en contabilidad y en dinámica de sistemas (en inglés)
- [Wikipedia: Little's law](https://en.wikipedia.org/wiki/Little%27s_law) · existencia, flujo y tiempo de permanencia (en inglés)
- [MIT OpenCourseWare: Introduction to System Dynamics](https://ocw.mit.edu/courses/15-871-introduction-to-system-dynamics-fall-2013/) · el curso introductorio del MIT, gratuito (en inglés)
- [Curso «Investigación de operaciones»](https://aaramirez.github.io/investigacion-de-operaciones/temario.html) · de la misma biblioteca: colas, inventarios óptimos y optimización
