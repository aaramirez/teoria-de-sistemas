---
titulo: "La teoría de restricciones: el eslabón más débil manda"
curso: "Teoría de sistemas: pensar la empresa como un sistema"
posicion: "Capítulo 14 de 16"
url: https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La teoría de restricciones: el eslabón más débil manda

*El jueves 1 de julio de 2027, en la segunda hora de la sesión 11, Federico Lagos pide dinero para mejorar la línea de Galletas de avena, y Daniela e Inés le muestran la línea de cinco estaciones con sus capacidades. Una sola limita a todas. Este capítulo explica la teoría de restricciones de Goldratt: la meta y la restricción, los cinco pasos, el tambor-amortiguador-cuerda, el error de optimizar lo que no es la restricción, las restricciones que son reglas y el caso de la línea, con los sábados de horas extra del capítulo 4 como síntoma.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html.

Es la segunda hora del **jueves 1 de julio de 2027**, sesión 11 del taller, en la sala del comité de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano. Todos los datos de este curso son **sintéticos**. En la primera hora el comité aprobó tres experimentos para problemas complejos ([capítulo 13](https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html)). Esta hora trata de un problema de otra naturaleza: uno **complicado**, que sí se puede medir, analizar y resolver.

**Federico Lagos**, de operaciones, trae un pedido: «La línea de Galletas de avena no cubre la demanda y cada semana hay que ir un sábado a trabajar horas extra. Necesito presupuesto para mejorar la línea. Hay una laminadora más rápida en el mercado, y el área de mezcla quiere un sistema de dosificación nuevo». **Inés Benavides** ya tiene sobre la mesa la hoja que le pasó el jefe de planta: las capacidades de cada una de las cinco estaciones de la línea. **Daniela Ortiz** recuerda el [capítulo 4](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html): el inventario de Galletas de avena en el centro de distribución baja 200 cajas por semana aunque la línea trabaje todos los días, y se tapa con sábados de horas extra. En aquella sesión quedó una pregunta pendiente: **¿por qué?** Hoy tiene respuesta.

La decisión de la hora es concreta: **¿en qué estación se pone la próxima hora de esfuerzo y el próximo dólar de mejora de la línea?** La respuesta no está en pedir más dinero para todas las estaciones: está en saber cuál limita a las demás. De los capítulos anteriores se usan dos ideas: las existencias y los flujos del capítulo 4, y las reglas y los premios como fuente de comportamiento del [capítulo 9](https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html). Lo que sigue lo ordena el [capítulo 15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html), con el segundo horno en el plan de inversiones.

## La meta y la restricción: la cadena tan fuerte como su eslabón más débil

> **Imagínalo así.** Una cadena de cinco eslabones sostiene una carga. Cuatro eslabones aguantan 130, 110, 120 y 100 kilos, y uno, 85. ¿Cuánto aguanta la cadena? 85. Si se cambia el eslabón de 130 por uno de 300, la cadena sigue aguantando 85. Si se refuerza el de 85, aguanta más, pero solo hasta que el siguiente más débil (100) pase a ser el límite. La cadena entera se mide por **un** eslabón, y solo mejorar ese eslabón la mejora.

La imagen la popularizó **Eliyahu Goldratt**, un físico israelí que se volvió consultor de producción, con una novela de negocios: *La meta* (*The Goal*, 1984, escrita con Jeff Cox). Su personaje, el gerente de una planta que está por cerrar, descubre la idea con un recuerdo: una caminata de scouts en la que el grupo entero avanza al paso del niño más lento, Herbie. Por mucho que los más rápidos corran, la tropa llega al ritmo de Herbie, y solo cambiar la carga de Herbie, o ponerlo adelante, cambia cuándo llegan todos.

Detrás de la novela hay una teoría, la **teoría de restricciones** (*theory of constraints*, TOC), con tres ideas:

1. **Todo sistema tiene una meta.** Para una empresa, Goldratt la definía como **ganar dinero hoy y en el futuro**. Lo que no acerca a la meta, por bueno que parezca, es ruido.
2. **Todo sistema tiene al menos una restricción** (*constraint*), que en planta se llama también **cuello de botella** (*bottleneck*): lo que limita al conjunto a lograr más de su meta. Si no existiera, el sistema produciría sin límite. Existe siempre, aunque nadie la haya mirado.
3. **El resultado del sistema lo manda su restricción**, no el promedio de sus partes ni su parte más eficiente.

Para medir el avance hacia la meta, Goldratt propuso tres números sencillos. El **ingreso por ventas neto** (*throughput*): el dinero que entra por ventas, menos los costos totalmente variables, como la materia prima, por unidad de tiempo. Los **inventarios** (*inventory*): el dinero invertido en lo que el sistema compra para vender, incluido lo que está a medio hacer. Y el **gasto de operación** (*operating expense*): lo que cuesta convertir el inventario en ventas, como sueldos y energía. Mejorar es subir lo primero, y bajar lo segundo y lo tercero. Un detalle revelador: una estación que produce de más **no sube** el primer número, y sí sube el segundo.

En la línea de Galletas de avena, las cinco estaciones tienen estas capacidades a plena marcha, en **cajas por hora**:

| Estación | Mezcla | Laminado y corte | Horno | Enfriamiento | Envasado |
|---|---|---|---|---|---|
| Capacidad a plena marcha | 130 | 110 | **85** | 120 | 100 |

Y la demanda exige **75 cajas por hora**: 6.000 por semana en 80 horas (dos turnos, cinco días). A primera vista, el horno (85) cumple. Pero la línea no trabaja siempre a plena marcha. La **disponibilidad** (*availability*) de la línea es de **85,2 %** (la cifra que Tomás Quintero calculó con el registro de paradas y que explica el curso [Definir indicadores](https://aaramirez.github.io/definicion-de-indicadores/08-normas-como-modelo.html): el tiempo en producción sobre el tiempo planificado, que descuenta averías, falta de material y cambios de formato). Si la línea produce el 85,2 % del tiempo, cada estación rinde esa proporción de su capacidad:

| Estación | Mezcla | Laminado y corte | Horno | Enfriamiento | Envasado |
|---|---|---|---|---|---|
| Capacidad efectiva (× 0,852) | 110,8 | 93,7 | **72,4** | 102,2 | 85,2 |

El horno rinde unas **72,4 cajas por hora**, por debajo de las 75 que hacen falta. En 80 horas son unas **5.800 cajas por semana**, la cifra del capítulo 4. Faltan unas 200 cajas por semana, y los sábados de horas extra de unas 4 horas (72,4 × 4 ≈ 290 cajas) las tapan con unas 90 de sobra, que van recuperando el inventario poco a poco. **Ese es el eslabón.** Las demás estaciones, por mucho que se mejoren, no pueden mover el total.

*Diagrama: **La línea de cinco estaciones.** Barras con la capacidad efectiva de cada estación en cajas por hora (la capacidad a plena marcha por 0,852): mezcla 110,8; laminado y corte 93,7; horno 72,4; enfriamiento 102,2; envasado 85,2. Una línea punteada marca las 75 cajas por hora que se necesitan. Solo el horno queda por debajo: es la restricción, y su nivel es el de toda la línea.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html#14-diagrama-1))

Hay una consecuencia que sorprende al comité. En una línea con cinco estaciones, **cuatro tienen capacidad de sobra**, y eso es lo normal, no un defecto. Goldratt criticó la idea de la planta balanceada: igualar la capacidad de todas las estaciones es imposible en la práctica, porque cualquier variación hace que alguna sea restricción, y además no es deseable. Conviene **balancear el flujo, no la capacidad**: que el trabajo fluya al ritmo de la restricción.

## Los cinco pasos: identificar, explotar, subordinar, elevar y repetir

> **Imagínalo así.** Una caja de supermercado con una sola cajera rápida y cuatro cajas cerradas. La fila no se acorta porque se agrande el pasillo, se mejore el estacionamiento o se compre un carrito más moderno: se acorta cuando la cajera deja de perder tiempo (primero), cuando los demás la ayudan a embolsar (segundo), y solo después, si hace falta, cuando se abre otra caja (tercero). El orden importa: abrir otra caja antes de usar bien la que existe es gastar sin necesidad.

Goldratt reunió la forma de actuar en **cinco pasos de enfoque** (*five focusing steps*), que se aplican en orden y vuelven a empezar:

1. **Identificar** (*identify*) la restricción: dónde está el límite. Se busca con los datos de capacidad, y con una señal de planta: donde se acumula el trabajo en espera, delante de ella.
2. **Explotar** (*exploit*) la restricción: sacarle todo lo que da con lo que ya se tiene, sin invertir. Que no pare, que no espere material, que no trabaje en lo que no vale, que no se detenga en cambios de turno ni en la hora de comer.
3. **Subordinar** (*subordinate*) todo lo demás a la restricción: las demás estaciones trabajan al ritmo y al servicio de la restricción, no al suyo. Producir más que ella no sirve de nada: solo acumula inventario.
4. **Elevar** (*elevate*) la restricción: si aún no basta, se invierte en aumentar su capacidad (un segundo equipo, otro turno, una máquina más rápida).
5. **Repetir** (*repeat*): al elevar la restricción, el límite pasa a otro lugar. Vuelve al paso 1 y **no dejes que la inercia se convierta en la restricción**: las reglas y costumbres que servían para la restricción anterior ya no sirven.

El orden por costo es deliberado. Los pasos 2 y 3 casi no cuestan dinero. El paso 4 cuesta capital. Muchas organizaciones saltan directo al 4, porque pedir inversión es la respuesta habitual, y descubren que había capacidad escondida que no se aprovechaba.

*Diagrama: **Los cinco pasos de enfoque de Goldratt.** Cinco cajas en ciclo: 1 identificar, 2 explotar, 3 subordinar, 4 elevar y 5 repetir, con una flecha de regreso del 5 al 1. Debajo de cada caja, su costo típico: los pasos 2 y 3 casi no cuestan, el 4 cuesta capital. Una nota recuerda que, cuando se eleva la restricción, el límite se mueve y hay que volver a identificarlo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html#14-diagrama-2))

Federico escucha y propone: «Entonces, empecemos por el paso 4: compremos un segundo horno». Inés lo frena con una pregunta de orden: «¿Ya exprimimos el que tenemos?». En la sección final se hace esa cuenta con los números de la línea. Antes faltan dos herramientas: una para el paso 3 y una advertencia sobre qué pasa cuando se mejora lo que no es.

## Tambor, amortiguador y cuerda

> **Imagínalo así.** La tropa de Herbie otra vez. Los scouts caminan en fila por un sendero angosto. Para que nadie se pierda ni se estire la fila, atan una cuerda entre cada niño y el que va adelante. El ritmo lo marca el niño más lento, Herbie, que es el **tambor**. La **cuerda** conecta al primer niño con Herbie para que no se adelante más de unos pasos. Y se deja un pequeño **amortiguador**, un espacio por delante de Herbie, para que, si uno tropieza atrás, Herbie nunca se quede sin camino.

Esa es la lógica del **tambor-amortiguador-cuerda** (*drum-buffer-rope*, DBR), la forma en que la teoría de restricciones programa una planta:

- El **tambor** (*drum*) es el ritmo de la restricción: la estación que limita marca el compás de toda la línea. El programa de producción se arma alrededor de ella.
- El **amortiguador** (*buffer*) es una reserva de trabajo, medida en tiempo o en cantidad, **delante de la restricción**, para que **nunca se quede sin material** por un tropiezo de las estaciones anteriores. Una hora perdida en la restricción es una hora perdida para todo el sistema, y por eso se la protege. Los gestores del amortiguador lo dividen en tres zonas, verde, amarilla y roja: verde, todo bien; amarilla, atención; roja, hay que actuar ya.
- La **cuerda** (*rope*) es la señal que ata el ritmo con que se **libera** material al inicio de la línea al ritmo del tambor. La primera estación no produce todo lo que puede: produce lo que el horno consume más lo que hace falta para mantener el amortiguador.

Veamos lo que ocurre sin ella. Si la mezcla de masa produce a plena marcha, cada hora que pasa fabrica más masa de la que el horno puede hornear. El sobrante se acumula como **inventario en proceso** (*work in process*, WIP), masa que espera su turno, que se seca, que ocupa espacio y que alarga el tiempo entre que entra la materia prima y sale la caja. No sube la producción: la producción sigue siendo la del horno. Con una cuerda, la mezcla libera la masa **al ritmo del horno** y deja el amortiguador justo.

*Diagrama: **Tambor, amortiguador y cuerda en la línea de Galletas de avena.** Las cinco estaciones en fila. El horno lleva el tambor: marca 72 cajas por hora efectivas. Delante del horno hay un amortiguador de unas 150 cajas, dividido en tres zonas, verde, amarilla y roja. Desde el horno sale una cuerda que vuelve hasta la mezcla, y le indica cuánta masa liberar. Después del horno, enfriamiento y envasado tienen capacidad de sobra y avanzan sin acumular.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html#14-diagrama-3))

El laboratorio 2 lo simula hora por hora durante una semana de 80 horas. Se puede comparar «empujar» (la mezcla trabaja a plena marcha) con «la cuerda» (libera al ritmo del horno), cambiar el tamaño del amortiguador y activar paradas al azar en las estaciones anteriores.

> **Laboratorio interactivo: Tambor-amortiguador-cuerda: libera trabajo al ritmo de la restricción**
>
> Elige el modo de liberación (la mezcla a plena marcha o con la cuerda), el tamaño del amortiguador delante del horno y si las estaciones anteriores tienen paradas al azar. Mira cuántas cajas hornea el horno en 80 horas, cuántas horas se queda sin masa, cuánto inventario en proceso se acumula y cuánto tarda la masa en atravesar la línea. Prueba la cuerda sin amortiguador y después con 150 cajas.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html#14-lab-2

Dos hallazgos del laboratorio importan. Con la cuerda y un amortiguador razonable, el horno hornea casi lo mismo que cuando se empuja, pero con una fracción del inventario en proceso y mucho menos tiempo de paso (la masa de avena es perecible, y cada hora de espera es una hora de calidad que se pierde). Y con la cuerda sin amortiguador, el horno **pierde producción** cada vez que una estación anterior se detiene: el amortiguador no es un lujo, es el seguro de la hora más cara del sistema. El tamaño justo del amortiguador es un tema de la gestión de operaciones, y el de **colas** está en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html).

## Optimizar lo que no es la restricción: horas ganadas que no valen nada

> **Imagínalo así.** Una familia de cinco con un solo baño y una sola ducha caliente. Alguien decide mejorar la cocina con una cocina de lujo. Hermosa, pero el cuello de botella de las mañanas sigue siendo el baño: nadie sale antes de casa por la cocina nueva. La plata no se perdió (la cocina es buena), pero **no movió el resultado que se buscaba**.

Esta es la causa más común de inversiones que no rinden: mejorar una estación que **no** es la restricción. Se compra una máquina, se contrata gente, se afina un proceso, y el sistema produce lo mismo. En la línea de Galletas de avena hay un caso de la planta. En 2026 se compró una **envasadora más rápida**, de 80 a 100 cajas por hora. Mientras la envasadora de 80 cajas (68 efectivas) estaba por debajo del horno, las mejoras del envasado contaban: subir de 80 a 85 cajas por hora de capacidad llevó el límite hasta el horno. Pero **las otras 15 cajas por hora no valen nada**. La nueva envasadora envasa las 5.800 cajas que le llegan en unas 68 horas efectivas de las 80 de la semana: tiene unas 12 horas semanales de **horas ganadas** que nadie puede usar, porque no hay más galletas que envasar mientras el horno no entregue más.

El laboratorio 1 permite hacer esta prueba por cuenta propia. Se parte de la línea tal como está, con sus cinco capacidades y la disponibilidad de 85,2 %, y se puede subir cada estación. Las cuatro que no son el horno se pueden mejorar todo lo que se quiera, y la producción por semana no se mueve. Solo cuando se mejora el horno, o se aplica lo que enseña el último apartado, la producción sube. Cuando sube lo suficiente, la restricción **se mueve** a otra estación, y el laboratorio lo marca en rojo.

> **Laboratorio interactivo: La línea de cinco estaciones: mejora una estación a la vez**
>
> Parte de las capacidades de la línea de Galletas de avena (mezcla 130, laminado 110, horno 85, enfriamiento 120, envasado 100 cajas por hora, disponibilidad 85,2 %, necesidad de 75 cajas por hora). Sube la capacidad de cada estación de a 20 cajas por hora y mira la producción semanal. Después prueba «explotar el horno» y «segundo horno», y mira dónde se mueve la restricción y qué pasa con las horas extra de los sábados.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html#14-lab-1

Los resultados de local contra global se resumen en una frase: **optimizar cada parte por separado no optimiza el todo**, y puede empeorarlo. Esa es una idea del capítulo 1 de este curso, y la teoría de restricciones la hace operativa. Hay tres daños típicos:

- **Eficiencia local mal medida.** Si a cada estación se la mide por cuánto produce, cada una intenta producir al máximo. La mezcla produce 110 cajas por hora de masa, el horno solo puede usar 72, y el resto se acumula. El indicador de la mezcla (alto) sube; el del sistema, no.
- **Premios que empujan a producir de más.** Un premio de producción por cajas, como el que existe para la planta, hace que cada estación quiera trabajar a plena marcha. El [capítulo 15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html) lo revisa con Personas para 2028.
- **Inversión donde no se necesita.** La envasadora nueva es un ejemplo. Una estación con 12 horas de sobra no necesita ser más rápida; la que necesita capacidad es una sola.

Una advertencia: **a una estación que no es la restricción no se la abandona**. Debe cumplir con su parte: entregar a tiempo, con calidad y sin parar al horno. Lo que se evita es medirla y premiarla por producir más de lo que la restricción puede usar. Quien trabaja con **programación lineal** (*linear programming*, un método de optimización) reconoce aquí un hecho con nombre propio: el **precio sombra** (*shadow price*, lo que valdría una unidad más de capacidad) es cero en las restricciones que no limitan. El curso de [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html) lo explica en el capítulo de dualidad y sensibilidad.

*Diagrama: **Mejorar el envasado y no el horno.** Dos paneles con la capacidad efectiva de la línea, en cajas por hora. Antes de la compra de 2026: envasado de 80 (68,2 efectivas) por debajo del horno, de 72,4. Después: envasado de 100 (85,2 efectivas), por encima del horno. La producción de la línea pasa de 68,2 a 72,4 y se queda ahí: los 15 puntos extra del envasado quedan como horas ganadas sin uso, unas 12 por semana.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html#14-diagrama-4))

## Las restricciones de política: cuando el límite es una regla

> **Imagínalo así.** Una biblioteca con un solo mostrador de préstamos y una regla: «cada libro debe ser registrado por el bibliotecario jefe». La cola no se debe a falta de mostradores ni de bibliotecarios; se debe a la regla. Si el reglamento cambia, y cualquier empleado puede registrar, la cola desaparece sin comprar nada. Había una restricción, y era una **política**.

Goldratt observó que, con el tiempo, las restricciones de una empresa tienden a ser menos físicas y más de otro tipo. Se suelen distinguir tres clases:

- **Restricción física** (*physical*): una máquina, una estación, un camión, un espacio. Es la que se ve. El horno.
- **Restricción de mercado** (*market*): cuando la planta puede producir más de lo que se vende. Si la línea rindiera 85 cajas por hora y la demanda fuera de 75, la restricción sería la demanda.
- **Restricción de política** (*policy*): una regla, un procedimiento, una medida o un premio que limita lo que el sistema puede lograr, sin que ningún recurso físico lo explique.

Las políticas son las restricciones más difíciles de ver, porque nacieron con una buena razón. A veces la razón ya no existe; a veces sí, y hay que cuidarla. El método de Goldratt para tratarlas se llama **procesos de pensamiento** (*thinking processes*), una familia de diagramas lógicos que parten de los efectos que nos molestan y bajan hasta la regla que los causa; uno de ellos, la «nube» o conflicto, pone frente a frente las dos necesidades que parecen incompatibles. Alimentos Ejemplo ya tiene tres casos:

- **El premio de despacho por ocupación del camión** ([capítulo 1](https://aaramirez.github.io/teoria-de-sistemas/01-que-es-un-sistema.html)). Genera pallets de seis pisos para un cartón pensado para cuatro, y cajas aplastadas. El límite de la calidad de lo que llega al cliente no es un camión: es un premio.
- **El premio de producción por cajas** de la planta, que empuja a producir a plena marcha donde no hace falta.
- **La regla de lavar la línea completa en cada cambio de producto.** Es la que mira este capítulo.

La regla de lavar toda la línea tiene un propósito legítimo: la **inocuidad**, evitar que restos de un producto pasen al siguiente. Pero trata igual a las cinco estaciones, y el tiempo del horno no vale lo mismo que el de la mezcla. Según el registro de paradas del capítulo sobre indicadores, en un turno con 440 minutos planificados (el tiempo sobre el que esa fuente mide la disponibilidad, distinto de las 80 horas nominales de la semana con que se hizo la cuenta de arriba) la línea pierde 65 sin producir, y 15 de ellos son el cambio de formato: cerca de una cuarta parte del tiempo perdido, y un 3,4 % del tiempo planificado. Eso sí es tiempo de la restricción cuando el horno espera el lavado.

*Diagrama: **Tres clases de restricción y dónde está cada una en Alimentos Ejemplo.** Tres columnas. Física: el horno de la línea de Galletas de avena, 72,4 cajas por hora efectivas. De mercado: cuando el horno deje de limitar, el límite será la demanda, de 75 cajas por hora. De política: el premio de despacho por camión lleno, el premio de producción por cajas y la regla de lavar la línea completa en cada cambio de producto.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html#14-diagrama-5))

La cura no es abolir la regla. **Inés**, que como ingeniera de calidad es la dueña de la inocuidad, lo dice sin rodeos: «No se baja la inocuidad. Pero lo que sí podemos hacer es que quien conoce la línea y quien conoce el riesgo revisen juntos qué estaciones necesitan un lavado completo y cuáles no, y en qué momento, para que el horno pare lo menos posible». Esa revisión la conducen ella y el jefe de planta, con el compromiso de no tocar nada que afecte la inocuidad hasta tener su visto bueno.

## La restricción de la línea de Galletas de avena

Con las seis secciones a mano, Inés y Daniela pasan a la **cuenta de la línea**, los cinco pasos aplicados a los números del taller. Cada paso trae una decisión.

**1. Identificar.** La restricción es el horno: 72,4 cajas por hora efectivas, por debajo de las 75 que se necesitan. Se confirma con la señal de planta: el trabajo en espera se acumula delante del horno, no delante del envasado. Las demás estaciones trabajan entre el 65 % (mezcla) y el 85 % (envasado) de su capacidad efectiva.

**2. Explotar.** El horno puede producir más con lo que hoy se tiene, porque pierde tiempo que no le corresponde: se detiene en los cambios de turno y a la hora de comer. Si el horno **no para** en esos momentos (con relevos escalonados y alguien que cubre la comida), su rendimiento sube de 72,4 a unas **79 cajas por hora efectivas**. Es una cifra del taller. En 80 horas son **6.320 cajas por semana**, es decir, **320 por encima de las 6.000** de la demanda. Los sábados de horas extra se acaban, y el inventario del capítulo 4 se recupera: con 320 de excedente por semana, lo que falte para volver a las 12.000 del objetivo se repone a ese ritmo, a razón de unas **3 semanas por cada 1.000 cajas** que falten (el inventario de hoy no es el que el capítulo 4 proyectó sin sábados, porque estos meses los sábados lo han ido sosteniendo). No cuesta capital: cuesta organización, y un acuerdo con quienes trabajan en el horno.

**3. Subordinar.** La mezcla libera masa al ritmo del horno (la cuerda) y mantiene un amortiguador chico delante de él. No produce a su máximo. Se retira el indicador de eficiencia local de la mezcla y el de laminado, que hoy los empuja a producir de más, y se miden por **cumplir con lo que el horno necesita, cuando lo necesita**. La envasadora y el enfriamiento **siguen al horno** sin acumular.

**4. Elevar.** Si la demanda crece, el horno vuelve a quedar justo, aun explotado. El paso siguiente es un **segundo horno**, que Federico llevará al **plan de inversiones 2028**. Con dos hornos, el límite de la línea pasa al **envasado**, con 85,2 cajas efectivas por hora (6.816 por semana), y de ahí a la demanda. Antes del segundo horno hay que saber que alimentarlo exige más masa, más laminado y más enfriamiento, y que todo eso ya existe.

**5. Repetir.** Cuando el horno deje de limitar, el comité vuelve a mirar: ¿qué limita ahora? Quizás el envasado, quizás la demanda, quizás la regla de lavado. Daniela lo escribe en la pizarra como una norma del comité: **«el límite se mueve; la costumbre del límite anterior es la nueva restricción»**.

La respuesta al pedido de Federico queda así. **No** se compra la laminadora más rápida ni el sistema de dosificación: ninguna de las dos estaciones es la restricción, y mejorarlas no mueve las cajas por semana. **Sí** se prueba, desde el lunes 5 de julio, que el horno no pare en los relevos ni a la hora de comer, y se mide si sale de 72,4 a 79. Los resultados de esa prueba no se conocen todavía: lo que este capítulo muestra es la lógica y el orden de las decisiones, con los números del taller.

### Práctica (en el navegador): Encuentra la restricción de la línea en una hoja de cálculo

Abre una hoja de cálculo: [LibreOffice Calc](https://www.libreoffice.org/) es gratuita y se usa sin cuenta (Google Sheets y Excel en línea también sirven, pero piden iniciar sesión). En la fila 1 escribe las estaciones (Mezcla, Laminado, Horno, Enfriamiento, Envasado); en la fila 2, sus capacidades a plena marcha: 130, 110, 85, 120, 100; en la celda B4, la disponibilidad, 0,852 (si tu programa está en inglés, 0.852). En la fila 3 calcula la capacidad efectiva: en A3 escribe `=A2*$B$4` y arrástrala hasta E3. En la celda B5 calcula la capacidad de la línea con `=MIN(A3:E3)`, y en B6 la producción semanal con `=B5*80`. Después cambia la capacidad de cada estación una por una, de a 20 cajas por hora, y anota si B6 se mueve.

**Qué observar:** solo cambia B6 cuando tocas el horno. Después, cambia la capacidad del horno a 170 (un segundo horno) y mira qué estación pasa a ser la restricción. Agrega la fila 7 con la utilización de cada estación (en A7 escribe `=$B$5/A3` y arrástrala hasta E7): la de la restricción es 100 %.

### Con qué se hace hoy

Los datos de la restricción ya existen en la planta: las **paradas y los tiempos de ciclo** salen de los sensores de las líneas y de un sistema **MES** (*Manufacturing Execution System*, el que sigue la producción en planta turno a turno), y el indicador de disponibilidad con el que se calcula la capacidad efectiva sigue la lógica de **OEE** (*Overall Equipment Effectiveness*, eficacia global del equipo). Las órdenes y el plan de producción viven en el **ERP** (*Enterprise Resource Planning*, el sistema de gestión de la empresa), y los programadores de planta con «capacidad finita» hacen explícita la lógica del tambor, que la mayor parte de las veces se calcula en una hoja. La simulación del flujo de una línea se modela con **dinámica de sistemas** (*system dynamics*) o con **simulación de eventos discretos** (*discrete-event simulation*) en herramientas como Vensim, Stella o AnyLogic; el [capítulo 16](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html) las reúne.

> **Un caso real.** La novela *La meta* (1984) se hizo conocida en la enseñanza de la producción, y sus ideas siguen apareciendo en cursos de ingeniería y de administración. Su trama se parece a lo que le pasa a cualquier planta que mejora lo que no limita: una empresa invierte en acelerar una máquina, mejora su indicador local y descubre en el siguiente balance que las ventas, los plazos de entrega y el inventario no cambiaron, porque esa máquina no era la que limitaba. Es una historia de ficción y un patrón, no una estadística: la novela no mide cuántas plantas lo viven. Lo que enseña es de método y no de tecnología: mirar el flujo completo antes de mejorar una parte, y preguntarse si la restricción no se puede exprimir antes de comprar nada.

> **En la práctica.** Antes de aprobar una inversión de mejora en la planta, Inés hace tres preguntas. **¿Esta estación es la restricción?** Si no lo es, la mejora no sube la producción. **¿Se exprimió ya la restricción con lo que se tiene?** Si no, primero se explota. **¿Qué regla, medida o premio empuja a las demás estaciones a producir de más?** Esa es una restricción de política, y suele costar menos que una máquina. La respuesta a cada una cabe en un renglón de la solicitud de inversión.

La idea clave: **Una hora ganada en la restricción es una hora ganada en todo el sistema; en otro lugar es un espejismo.**

### Pruébate

- **¿Qué es una restricción en la teoría de Goldratt?**
  Respuesta: Lo que limita al sistema a lograr más de su meta. Todo sistema tiene al menos una, y su nivel es el del resultado del conjunto.
- **En una línea de cinco estaciones con 130, 110, 85, 120 y 100 cajas por hora, ¿cuál es la restricción y cuánto produce la línea?**
  Respuesta: El horno (85); la línea produce 85 cajas por hora a plena marcha, o unas 72,4 con una disponibilidad de 85,2 %.
- **¿Cuáles son los cinco pasos de enfoque?**
  Respuesta: Identificar la restricción, explotarla, subordinar todo lo demás a ella, elevarla y repetir.
- **¿Por qué se explota antes de elevar?**
  Respuesta: Porque explotar casi no cuesta (se trata de usar mejor lo que se tiene) y elevar cuesta capital; muchas veces la capacidad escondida alcanza.
- **¿Qué son el tambor, el amortiguador y la cuerda?**
  Respuesta: El tambor es el ritmo de la restricción; el amortiguador, una reserva de trabajo delante de ella para que no se quede sin material; la cuerda, la señal que ata la liberación de material al ritmo del tambor.
- **La envasadora de la línea pasó de 80 a 100 cajas por hora. ¿Cuánto subió la producción más allá de 85?**
  Respuesta: Nada: la línea queda limitada por el horno, y las horas ganadas del envasado quedan sin uso.
- **¿Qué tres clases de restricción se distinguen?**
  Respuesta: Física (una máquina, una estación), de mercado (la demanda) y de política (una regla, una medida o un premio).
- **Si el horno deja de parar en los relevos y rinde 79 cajas por hora, ¿cuánto produce en 80 horas y cuánto sobra sobre la demanda?**
  Respuesta: 6.320 cajas por semana, 320 más que las 6.000 de la demanda.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Con una restricción, ¿cómo decide la contabilidad de throughput (*throughput accounting*) qué producto conviene más?
   Pista: busca «throughput per constraint unit Goldratt».
2. ¿Qué es el método SMED y cómo acorta cambios de formato como el lavado de la línea?
   Pista: busca «SMED single minute exchange of die».
3. ¿Qué es el OEE y qué tres factores multiplica?
   Pista: busca «OEE disponibilidad rendimiento calidad».
4. ¿Qué es la cadena crítica (*critical chain*) y cómo aplica Goldratt la idea de restricción a los proyectos?
   Pista: busca «Critical Chain Project Management Goldratt».
5. ¿Qué es la ley de Little y cómo relaciona el inventario en proceso con el tiempo de paso?
   Pista: busca «Little's law work in process lead time».

### Para saber más

- [Wikipedia: Theory of constraints](https://en.wikipedia.org/wiki/Theory_of_constraints) · los cinco pasos, el tambor-amortiguador-cuerda y los procesos de pensamiento (en inglés)
- [Wikipedia: The Goal (novel)](https://en.wikipedia.org/wiki/The_Goal_%28novel%29) · la novela de Goldratt y Cox y su historia (en inglés)
- [Wikipedia: Eliyahu M. Goldratt](https://en.wikipedia.org/wiki/Eliyahu_M._Goldratt) · su vida y su obra (en inglés)
- [Wikipedia: Throughput accounting](https://en.wikipedia.org/wiki/Throughput_accounting) · los tres indicadores de la teoría (en inglés)
- [Wikipedia: Overall equipment effectiveness](https://en.wikipedia.org/wiki/Overall_equipment_effectiveness) · la medida de disponibilidad, rendimiento y calidad de un equipo (en inglés)
- [Curso «Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/08-normas-como-modelo.html) · de la misma biblioteca: la disponibilidad de 85,2 % y cómo se define
- [Curso «Investigación de operaciones»](https://aaramirez.github.io/investigacion-de-operaciones/temario.html) · de la misma biblioteca: optimización, colas e inventarios
- [Curso «Teoría de sistemas»](https://aaramirez.github.io/teoria-de-sistemas/temario.html) · de la misma biblioteca: la teoría completa, de Bertalanffy a la IA
