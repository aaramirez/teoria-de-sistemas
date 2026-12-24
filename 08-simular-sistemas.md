---
titulo: "Simular: de los diagramas a los modelos de dinámica de sistemas"
curso: "Teoría de sistemas: pensar la empresa como un sistema"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Simular: de los diagramas a los modelos de dinámica de sistemas

*El jueves 6 de mayo de 2027, en la séptima sesión del taller, Daniela Ortiz le pone números al diagrama de la tienda en línea de Alimentos Ejemplo y lo corre en el tiempo: cuándo llegan los clientes al tope del reparto, qué pasa después y qué tan seguro puede estar el comité de lo que ve en la pantalla. Este capítulo explica cómo un diagrama de existencias y flujos se vuelve un modelo, con las ecuaciones contadas con palabras y el método de Euler en una hoja de cálculo; recorre tres modelos clásicos, la calibración y las pruebas de un modelo, para qué sirve un modelo que siempre está equivocado en algo y las herramientas del mercado; y termina con una práctica en Python con el modelo de Bass.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html.

Es el jueves 6 de mayo de 2027, séptima sesión del taller, en la sala del comité de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados con 1.000 empleados y 20 áreas. Todo en este curso es **sintético**: la empresa, las personas y las cifras son inventadas para enseñar. En la sesión anterior el comité aprendió a [dibujar diagramas causales](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html) con el caso de la rotación. Hoy **Daniela Ortiz**, jefa de planificación estratégica, trae otra cosa: la tienda en línea, `alimentos-ejemplo.test`, que se relanzó en julio de 2025 y que el comité conoce por el [capítulo 5](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html), donde creció hasta chocar con el límite de su reparto.

Los datos que trae son estos. Los clientes con compra en los últimos 90 días eran 2.400 en junio de 2025 y 14.000 en diciembre de 2026. Cada cliente hace 0,4 pedidos por mes, es decir 5.600 pedidos en diciembre. El reparto lo hace un operador tercerizado con un contrato de 6.000 pedidos por mes, y el tope se alcanzó en febrero de 2027, con unos 15.800 clientes y 6.300 pedidos. Con el tope llegaron las entregas tardías: 4 % cuando el reparto ocupa menos del 80 % de su capacidad y 15 % cuando está al 100 %.

**Marcela Bustos**, de comercial, hace la pregunta que todo comité hace: «¿Y para cuándo llegamos a los 28.000 clientes? Quiero decirle a mi equipo qué meta ponerse». Daniela responde con otra pregunta: «¿Quieres un número o quieres entender qué lo produce? Un modelo da lo segundo, y el número sale de regalo, con un margen de error». Este capítulo explica cómo se construye y cómo se lee ese modelo.

## Del diagrama al modelo: ecuaciones de existencias y flujos

> **Imagínalo así.** El extracto de una cuenta de ahorro. El saldo de hoy es el saldo de ayer más lo que se depositó menos lo que se retiró. Para saber el saldo dentro de un año no hace falta adivinar nada: se parte del saldo de hoy y se repite la cuenta día tras día, con la regla de cuánto se deposita y cuánto se retira. Un modelo de dinámica de sistemas es un extracto bancario con reglas: cada existencia es un saldo, cada flujo es un depósito o un retiro, y la simulación consiste en repetir la cuenta, un período tras otro.

En el [capítulo anterior](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html) se vio que un diagrama de existencias y flujos tiene tres tipos de piezas: **existencias** (*stocks*, lo que se acumula), **flujos** (*flows*, lo que cambia a las existencias) y **variables auxiliares** (*auxiliaries*, lo que se calcula con otras). Para simularlo hay que darle a cada pieza su ecuación, y son pocas y de tres clases:

1. **La ecuación de cada existencia**, siempre la misma: *la existencia de ahora es la de antes más lo que entró menos lo que salió durante el paso de tiempo.* Es la regla del extracto bancario. Los libros la escriben como una integral, que es lo mismo expresado para pasos infinitamente pequeños, y quien quiera la versión matemática la encuentra en [«Ecuaciones diferenciales»](https://aaramirez.github.io/mate-ecuaciones-diferenciales/). Aquí se usa la versión con pasos.
2. **La ecuación de cada flujo**, que es la **regla de decisión** o de comportamiento: cuánto entra o sale, dependiendo del estado del sistema. Es donde está la estructura de realimentación. Los clientes nuevos de la tienda dependen de cuántos clientes ya hay; las contrataciones de la planta dependen de cuántas vacantes hay.
3. **Los valores iniciales y los parámetros**: con cuánto empieza cada existencia (2.400 clientes en junio de 2025) y los números fijos de las reglas (el mercado potencial, la tasa de imitación). Un parámetro es un número que el modelador fija y que el modelo no calcula.

Para la tienda en línea, con una sola existencia, el modelo queda en dos ecuaciones, que se leen así:

- **Clientes de este mes = clientes del mes pasado + clientes nuevos × paso de tiempo.** La existencia cambia solo por su flujo.
- **Clientes nuevos = (p + q × clientes / m) × (m − clientes).** Se lee de derecha a izquierda: `m − clientes` son los hogares que todavía no son clientes. A cada uno le toca una probabilidad de volverse cliente en el mes, que es la suma de dos fuerzas: `p`, la de quienes compran **por su cuenta**, y `q × clientes / m`, la de quienes compran **porque se enteraron por un cliente**, que crece cuanto mayor es la fracción de hogares que ya compra.

Los tres números, `m`, `p` y `q`, se explican en la sección de modelos clásicos. Lo importante aquí es la forma: una existencia, un flujo y una regla que hace que el flujo dependa de la existencia. Eso es un ciclo de realimentación, escrito con una fórmula.

*Diagrama: **Del diagrama al modelo.** Arriba, el diagrama de la tienda en línea: una nube, el flujo de clientes nuevos por mes con su válvula, la caja de Clientes (existencia, empieza en 2.400) y tres números en círculos punteados, `m`, `p` y `q`, que abren la válvula; una flecha desde la caja hasta la válvula marca el ciclo R de boca a boca. Abajo, las dos ecuaciones con palabras: la existencia de este mes es la del mes pasado más los clientes nuevos por el paso de tiempo, y los clientes nuevos son los que compran por su cuenta más los que se enteran por un cliente, aplicados a los hogares que faltan. Para leerla, sigue el agua: la caja cambia solo por su tubo y la válvula depende de la caja.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html#08-diagrama-1))

## Simular paso a paso: el método de Euler explicado con una hoja de cálculo

Con las ecuaciones listas queda una pregunta práctica: ¿cómo se obtiene la curva? La respuesta, para todos los programas de dinámica de sistemas, es **simular**: avanzar el tiempo en pasos pequeños y, en cada paso, calcular los flujos con el estado actual y actualizar las existencias. El método más simple se llama **método de Euler** (*Euler's method*), por el matemático Leonhard Euler, y se puede hacer en una hoja de cálculo.

Se arma una tabla con una fila por mes y cuatro columnas. En la tienda, con `m` = 35.000, `p` = 0,005, `q` = 0,095 y 2.400 clientes en junio de 2025:

| Mes | Clientes al empezar | Clientes nuevos | Clientes al terminar |
|---|---|---|---|
| 1 | 2.400 | 375 | 2.775 |
| 2 | 2.775 | 404 | 3.179 |
| 3 | 3.179 | 434 | 3.613 |
| 4 | 3.613 | 465 | 4.078 |

El primer flujo sale de la regla: `(0,005 + 0,095 × 2.400 / 35.000) × (35.000 − 2.400)` es `0,0115 × 32.600`, unos 375 clientes nuevos. Se suman a los 2.400 y quedan 2.775, que son los clientes al empezar el segundo mes. Cada fila usa solo lo que dejó la anterior. En una hoja de cálculo, si los clientes están en la columna B y los nuevos en la C, la celda de los clientes de la fila siguiente es `=B2+C2` y la celda de los nuevos es `=(0,005+0,095*B2/35000)*(35000-B2)`, que se copia hacia abajo hasta cubrir los 48 meses. Si tu hoja está en inglés, el decimal se escribe con punto y los argumentos de las funciones se separan con coma: `0.005` y `0.095` en lugar de `0,005` y `0,095`. El resto es repetir la fila.

Lo que hace Euler es lo siguiente: en cada paso toma la **velocidad de cambio que hay al comienzo** y la mantiene durante todo el paso. Es como manejar de noche mirando solo lo que ilumina el faro: se avanza en línea recta lo que alcanza la luz y se corrige el rumbo al llegar. Si la curva real se tuerce mientras tanto, el paso queda por debajo o por encima de la curva verdadera, y ese es el **error del método**. Euler tiene una regla útil: el error es **proporcional al paso**. Con la mitad del paso, el error es más o menos la mitad; con un paso diez veces menor, un décimo.

*Diagrama: **Euler paso a paso.** A la izquierda, una curva exacta que crece cada vez más rápido y dos simulaciones que avanzan por tramos rectos: con un paso grande (rojo) el tramo sigue la pendiente del comienzo y queda bien por debajo de la curva; con un paso chico (azul) queda mucho más cerca. Una línea punteada marca el error al final. A la derecha, la tabla de los cuatro primeros meses de la tienda en línea con sus clientes al empezar, los nuevos y los que quedan. Para leerla, nota que cada fila usa solo lo que dejó la anterior.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html#08-diagrama-2))

¿Qué paso conviene? La regla práctica es que el paso sea **mucho menor que el tiempo más corto en que algo cambia de verdad en el modelo**, de una décima a una cuarta parte de él. Si un inventario se corrige hacia su meta en unas cuatro semanas, un paso semanal es razonable y un paso de seis semanas no lo es: la simulación se pasa de la meta y oscila aunque el sistema real no oscile. Esa oscilación no es del sistema, es del método.

> **Laboratorio interactivo: El paso de simulación**
>
> Dos modelos, un deslizador. En el inventario de Pasta corta, que baja de 26.000 cajas hacia la meta de 9.600 corrigiendo una cuarta parte de la diferencia por semana, y en la tienda en línea, cambia el intervalo de tiempo y mira cuándo la simulación (rojo) se aleja de la solución exacta (negro). Con pasos de varias semanas, el inventario se pasa de la meta y oscila.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html#08-lab-1

Los programas del mercado ofrecen otros métodos, como Runge-Kutta, que toman varias muestras de la pendiente dentro de cada paso y aciertan más con el mismo paso. Para un modelo de empresa suele bastar Euler con un paso adecuado. Los números de este capítulo usan el paso mensual; con un paso mucho más chico, la solución exacta da unos 19.900 clientes en junio de 2027 y la simulación mensual da 19.470: una diferencia de 2 %, que es poco frente a la incertidumbre de los parámetros que se verá más adelante.

## Modelos clásicos: crecimiento limitado, difusión de Bass y la epidemia

Los modeladores no inventan cada estructura desde cero. Hay unos pocos modelos pequeños que aparecen una y otra vez, y reconocerlos ahorra mucho trabajo. Tres son los más usados.

**Crecimiento limitado.** Una existencia crece en proporción a lo que ya hay (un ciclo R) hasta que se acerca a una capacidad, que la frena (un ciclo B). Se llama también crecimiento **logístico** y dibuja la curva en forma de S que se vio en el [capítulo 5](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html). En palabras: el crecimiento es la tasa por lo que hay por la fracción libre de la capacidad. Sirve para una planta que llena sus turnos o una línea de reparto que se satura.

**Difusión de Bass.** En 1969, Frank Bass publicó en *Management Science* un modelo de cómo se adopta un producto nuevo, que es el que usa la tienda en línea. Tiene tres números. El **mercado potencial** `m` es el total de quienes podrían adoptar (en la tienda, 35.000 hogares en las zonas con reparto). El **coeficiente de innovación** `p` (*coefficient of innovation*) es la tendencia de quienes adoptan por su cuenta, por publicidad o por curiosidad. El **coeficiente de imitación** `q` (*coefficient of imitation*) es la tendencia de quienes adoptan porque ya lo hizo otro. Como `p` actúa siempre y `q` actúa más cuanto más gente ya adoptó, el modelo produce una curva en S: lenta al principio, muy rápida cuando hay muchos adoptantes que contagian a muchos posibles, y lenta otra vez cuando el mercado se agota. Los clientes **nuevos por mes** dibujan una campana, con un máximo hacia abril de 2027 (unos 920 al mes). Los valores de `p` y `q` dependen de la unidad de tiempo: los de aquí son mensuales.

**La epidemia.** El modelo de Kermack y McKendrick, de 1927, divide a la población en tres existencias en cadena: **susceptibles**, **infectados** y **recuperados** (modelo SIR, *susceptible-infected-recovered*). Los contagios son proporcionales a los encuentros entre susceptibles e infectados; los infectados se recuperan a cierto ritmo. El contagio se frena solo cuando quedan pocos susceptibles. Es la estructura de todo lo que se contagia: un rumor, una plaga en un cultivo, una falla en cadena, o una idea de gestión que se esparce por la empresa. De hecho el modelo de Bass es primo del de la epidemia: ahí los «infectados» son los adoptantes.

*Diagrama: **Tres modelos clásicos.** Tres paneles. A la izquierda, el crecimiento limitado: una curva en S que se frena contra una capacidad punteada, con un ciclo de refuerzo y uno de equilibrio. En el centro, la difusión de Bass: los clientes acumulados en S y, debajo, los clientes nuevos por mes, una campana con máximo hacia abril de 2027. A la derecha, la epidemia: los susceptibles bajan, los infectados suben hasta un pico y bajan, y los recuperados suben. Cada panel trae su ecuación en palabras y ejemplos. Para leerla, busca qué curva se parece a la de un problema de tu empresa.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html#08-diagrama-3))

> **Laboratorio interactivo: Difusión de un producto**
>
> Mueve la innovación (`p`), la imitación (`q`) y el mercado potencial (`m`) del modelo de Bass de la tienda en línea y mira la curva de adopción de junio de 2025 a junio de 2029, con los tres datos reales marcados. Activa el tope del reparto para ver cómo las entregas tardías frenan el boca a boca cuando los pedidos llegan al contrato.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html#08-lab-2

## Calibrar y probar un modelo: condiciones extremas, sensibilidad y datos

Un modelo con números inventados es una opinión con ecuaciones. Para volverlo útil hay que **calibrarlo**: ajustar los parámetros hasta que el modelo reproduzca los datos que se conocen. En la tienda, con `m` = 35.000 por una razón externa al modelo (son los hogares de las zonas con reparto), se buscan `p` y `q` para que la curva pase por los 2.400 clientes de junio de 2025 y los 14.000 de diciembre de 2026. Los valores `p` = 0,005 y `q` = 0,095 lo logran: el modelo da 13.988 clientes en el mes 18.

Calibrar tiene una trampa, y es la que más se descuida: **varios juegos de parámetros encajan con los mismos datos**. Con solo dos puntos, `p` = 0,002 con `q` = 0,114, `p` = 0,005 con `q` = 0,095, `p` = 0,010 con `q` = 0,067 y `p` = 0,015 con `q` = 0,041 pasan, los cuatro, por los 14.000 de diciembre de 2026. En junio de 2028 dan 29.803, 28.509, 26.489 y 24.433 clientes. El pasado no decide el futuro: con pocos datos, la calibración no distingue entre historias distintas. Cuantos más puntos haya, y de más momentos, más se acotan.

El segundo recurso es la **sensibilidad** (*sensitivity analysis*): se mueve cada parámetro un poco y se mira cuánto se mueve el resultado. Si se sube `q` un 15 % (de 0,095 a 0,110) los clientes de junio de 2028 pasan de 28.509 a 30.776; si se baja a 0,080, a 25.535. Un cambio de 15 % en un número mueve el resultado cerca de 10 %. El parámetro al que el modelo es más sensible es el que conviene medir mejor, y el que menos importa puede quedar como estimación.

*Diagrama: **Sensibilidad y calibración.** A la izquierda, tres curvas de la tienda en línea con la imitación `q` en 0,080, 0,095 y 0,110: en junio de 2028 dan 25.535, 28.509 y 30.776 clientes. A la derecha, cuatro pares de `p` y `q` que pasan por los mismos 14.000 clientes de diciembre de 2026 y llegan a entre 24.433 y 29.803 en junio de 2028. Los puntos con borde grueso son los dos datos reales: 2.400 y 14.000. Para leerla, nota cómo las curvas coinciden donde hay datos y se separan donde no los hay.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html#08-diagrama-4))

El tercer grupo son las **pruebas de un modelo**, que se hacen antes de creerle. Las más usadas, en el espíritu de las que propone Sterman en *Business Dynamics*:

- **Condiciones extremas.** Se llevan los parámetros a valores absurdos y se mira si el modelo se comporta con sentido. Con 2.400 clientes y un mercado de 2.400 hogares, el flujo de nuevos debe ser cero. Con cero clientes y `p` igual a cero, el modelo de Bass no arranca nunca, y eso avisa algo: el modelo supone que alguien siempre prueba por su cuenta.
- **Unidades.** Cada ecuación debe tener unidades coherentes: clientes por mes de un lado y de otro. Es una prueba mecánica y atrapa más errores de los que parece.
- **El paso de simulación.** Se repite la corrida con un paso la mitad de grande: si el resultado cambia mucho, el paso era demasiado grande.
- **Reproducir el comportamiento.** El modelo debe reproducir la historia que se conoce, en forma y no solo en un punto.
- **Estructura contra el mundo.** Alguien que conoce la operación, como el jefe de logística, revisa si cada regla del modelo corresponde a algo que pasa de verdad.

## «Todos los modelos están equivocados»: para qué sirve un modelo

El estadístico George Box dijo, en una frase que se repite mucho, que todos los modelos son erróneos pero que algunos son útiles. El modelo de la tienda lo confirma. Supone que todos los hogares son iguales, que no hay competencia, que el mercado es fijo en 35.000, que el boca a boca actúa igual en el barrio de la entrega rápida que en uno donde llega tarde. Ninguna de esas cosas es cierta, y el modelo sirve igual.

La pregunta no es si el modelo es verdadero sino **para qué se hizo**. Un modelo de dinámica de sistemas casi nunca sirve para **predecir** el valor exacto de dentro de un año. Sirve para tres cosas:

1. **Entender qué estructura produce qué comportamiento.** Ver que una curva en S con tope viene de un ciclo R y uno B, y que lo que decide el techo es el mercado o el reparto.
2. **Comparar políticas y escenarios** en un laboratorio donde equivocarse no cuesta nada: ¿qué pasa si se amplía el contrato del reparto? ¿Y si se baja el boca a boca por un mal servicio?
3. **Ordenar la conversación.** Un modelo obliga a escribir los supuestos, y los supuestos escritos se pueden discutir. Ese suele ser su mayor aporte.

Por eso el modelo no responde a Marcela con «28.000 clientes en tal mes». Responde con un rango y con las condiciones que lo hacen cierto: «Si el boca a boca sigue como hasta ahora y el reparto aguanta, los 28.500 clientes llegan hacia junio de 2028. Si el reparto no crece, el modelo dice que se queda más cerca de 23.500». La meta de Marcela se discute con ese rango y con los supuestos delante.

## Las herramientas: Vensim, Stella, AnyLogic, Insight Maker y Python

El modelo de la tienda cabe en una hoja de cálculo, y el de la planta con sus cinco estaciones ya no. Los modelos de dinámica de sistemas se hacen con herramientas que traen la caja, el tubo y la válvula como piezas de dibujo, escriben las ecuaciones por uno y corren la simulación con el método elegido. Entre las del mercado:

- **Vensim**, de Ventana Systems: muy usada en la academia y en consultoría, con una edición gratuita para aprender.
- **Stella**, de isee systems: pensada para enseñar y para dibujar el modelo como una historia.
- **AnyLogic**: combina dinámica de sistemas con modelos basados en agentes y en eventos, para fábricas y logística.
- **Insight Maker**: gratuita, en el navegador, sin instalar nada.
- **Python**, con una biblioteca como **PySD**, que lee modelos hechos en Vensim o Stella y los corre dentro de un programa, o con simples bucles de Python, como en la práctica de este capítulo.

Cuando el modelo está listo, los datos entran de las fuentes de siempre: el **ERP** (*Enterprise Resource Planning*, el sistema de gestión de la empresa), el **almacén de datos** (*data warehouse*, donde se juntan los datos de todos los sistemas) o los sensores de la planta, y los resultados salen hacia un tablero. Algunos equipos mantienen modelos vivos, alimentados con datos reales y corridos cada mes, una idea que a veces se llama **gemelo digital** (*digital twin*) de una operación. Las herramientas se comparan en el [capítulo 16](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html). Todas las marcas son ejemplos, no recomendaciones. Para aprender no hace falta nada de esto: una hoja de cálculo y paciencia alcanzan, y los programas ahorran trabajo cuando el modelo crece.

## El modelo de la tienda en línea

Daniela proyecta el modelo en la sala. Es lo que se vio: una existencia (los clientes), un flujo (los nuevos) y los tres números (`m` = 35.000, `p` = 0,005, `q` = 0,095). Con esos valores, la curva pasa por los datos reales y dice, en clientes con compra en los últimos 90 días: unos **9.000 en junio de 2026**, **14.000 en diciembre de 2026**, unos **15.800 en febrero de 2027** (cuando los pedidos, a 0,4 por cliente, llegan a 6.300 y superan el contrato de 6.000), **19.500 en junio de 2027** y **28.500 en junio de 2028**, **si el reparto aguantara cualquier cantidad de pedidos**.

El reparto no aguanta. Daniela le agrega al modelo el ciclo que ya conoce el comité: más clientes, más pedidos, más ocupación del reparto, más entregas tardías y menos boca a boca. En el modelo es una regla simple: **cuando los pedidos alcanzan el contrato, las entregas tardías (15 %) frenan el boca a boca y `q` se reduce a la mitad**. Es un supuesto ilustrativo, no un dato medido, y Daniela lo dice así. Con él, los tres escenarios de la sala dan:

| Escenario | dic 2026 | jun 2027 | jun 2028 |
|---|---|---|---|
| Sin tope de reparto | 13.988 | 19.472 | 28.509 |
| Contrato de 6.000 pedidos | 13.988 | 17.828 | 23.495 |
| Contrato de 9.000 pedidos | 13.988 | 19.472 | 26.173 |

*Diagrama: **El modelo de la tienda en línea.** El diagrama de existencias y flujos de la tienda: la nube del mercado, el flujo de clientes nuevos y la caja de Clientes, con tres ciclos. R «boca a boca»: más clientes, más voz que corre. B «saturación»: más clientes, menos hogares sin cliente. B «reparto»: más clientes, más pedidos (0,4 por cliente), más ocupación del reparto, más entregas tardías (de 4 % a 15 %) y menos boca a boca. Abajo, la tabla de tres escenarios con los clientes en diciembre de 2026, junio de 2027 y junio de 2028. Para leerla, recorre cada ciclo y compara qué cambia entre los escenarios.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html#08-diagrama-5))

Marcela mira la tabla y dice lo que el modelo hace visible: la diferencia entre que el reparto aguante y que no aguante es de unos 5.000 clientes en junio de 2028. **Federico Lagos**, de operaciones, aclara que ampliar el contrato no es solo un número: el operador pide aviso y cambia de flota. **Camila Rojas**, de control de gestión, nota que hoy nadie mira las entregas tardías semana a semana. La decisión de la sesión es práctica y modesta: Camila agrega las entregas tardías semanales de la tienda al tablero del comité y Federico le pide al operador una cotización de ampliar el contrato, para decidir con datos y no con el modelo solo. El modelo no decide nada: ordena la discusión. Qué pasa cuando el comité postergue esa decisión es la historia que cuenta el [capítulo 9](https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html).

### Práctica (en la terminal): Simular en Python el modelo de difusión de Bass y comparar dos escenarios

Vas a simular la tienda en línea con el modelo de Bass, mes a mes, y comparar el escenario sin tope de reparto con el del contrato de 6.000 pedidos (y, como tercero, el de 9.000). Necesitas Python 3 instalado. Primero crea una carpeta de trabajo y un entorno virtual:

```
# Windows (PowerShell)
mkdir bass
cd bass
python -m venv .venv
.venv\Scripts\python.exe -m pip install matplotlib

# macOS y Linux
mkdir bass
cd bass
python3 -m venv .venv
.venv/bin/python -m pip install matplotlib
```

1. Guarda este programa como `bass_tienda.py` dentro de la carpeta `bass`:

```
"""Modelo de Bass de la tienda en línea de Alimentos Ejemplo (datos sintéticos).

Compara tres escenarios: sin tope de reparto, con el contrato de 6.000 pedidos
por mes y con un contrato de 9.000.
"""
import sys

import matplotlib

matplotlib.use("Agg")
sys.stdout.reconfigure(encoding="utf-8")
import matplotlib.pyplot as plt

M = 35000                 # hogares con reparto (mercado potencial)
P = 0.005                 # innovación: compran por su cuenta
Q = 0.095                 # imitación: compran porque otro les contó
CLIENTES_0 = 2400         # junio de 2025
PEDIDOS_POR_CLIENTE = 0.4
MESES = 48
NOMBRES = ["ene", "feb", "mar", "abr", "may", "jun", "jul", "ago", "sep", "oct", "nov", "dic"]

def etiqueta(t):
    """Mes t desde junio de 2025 (t = 0)."""
    n = 5 + t
    return f"{NOMBRES[n % 12]} {2025 + n // 12}"

def simular(contrato=None, p=P, q=Q, m=M):
    """Euler con paso de un mes: nuevos = (p + q * clientes / m) * (m - clientes).

    Si hay contrato y los pedidos (0,4 por cliente) lo alcanzan, las entregas
    tardías frenan el boca a boca: q se reduce a la mitad. Es un supuesto
    ilustrativo, no un dato de la empresa.
    """
    clientes = [CLIENTES_0]
    for _ in range(MESES):
        c = clientes[-1]
        q_ef = q / 2 if contrato and PEDIDOS_POR_CLIENTE * c >= contrato else q
        nuevos = (p + q_ef * c / m) * (m - c)
        clientes.append(min(m, c + nuevos))
    return clientes

escenarios = {
    "Sin tope de reparto": simular(),
    "Contrato de 6.000 pedidos": simular(contrato=6000),
    "Contrato de 9.000 pedidos": simular(contrato=9000),
}

print(f"{'Escenario':<28}" + "".join(f"{etiqueta(t):>11}" for t in (18, 24, 36, 48)))
for nombre, c in escenarios.items():
    print(f"{nombre:<28}" + "".join(f"{c[t]:>11,.0f}" for t in (18, 24, 36, 48)).replace(",", "."))

for nombre, contrato in (("Contrato de 6.000 pedidos", 6000), ("Contrato de 9.000 pedidos", 9000)):
    c = escenarios[nombre]
    mes = next((t for t, v in enumerate(c) if PEDIDOS_POR_CLIENTE * v >= contrato), None)
    print(f"{nombre}: los pedidos alcanzan el contrato en {etiqueta(mes) if mes is not None else 'ningún mes'}")

plt.figure(figsize=(8, 4.5))
for nombre, c in escenarios.items():
    plt.plot(range(MESES + 1), c, label=nombre)
plt.xticks(range(0, MESES + 1, 12), [etiqueta(t) for t in range(0, MESES + 1, 12)])
plt.ylabel("Clientes con compra en los últimos 90 días")
plt.title("Tienda en línea: modelo de Bass")
plt.legend()
plt.grid(alpha=0.3)
plt.tight_layout()
plt.savefig("bass_tienda.png", dpi=120)
print("Gráfica guardada en bass_tienda.png")
```

2. Ejecútalo con el Python del entorno:

```
# Windows (PowerShell)
.venv\Scripts\python.exe bass_tienda.py

# macOS y Linux
.venv/bin/python bass_tienda.py
```

3. Debe imprimir una tabla como esta y guardar `bass_tienda.png` en la carpeta:

```
Escenario                      dic 2026   jun 2027   jun 2028   jun 2029
Sin tope de reparto              13.988     19.472     28.509     32.872
Contrato de 6.000 pedidos        13.988     17.828     23.495     27.934
Contrato de 9.000 pedidos        13.988     19.472     26.173     29.786
Contrato de 6.000 pedidos: los pedidos alcanzan el contrato en feb 2027
Contrato de 9.000 pedidos: los pedidos alcanzan el contrato en oct 2027
Gráfica guardada en bass_tienda.png
```

4. Cambia `Q` a 0.080 y luego a 0.110, vuelve a ejecutar y anota los clientes de junio de 2028 de la primera fila. Después prueba `P = 0.01` con `Q = 0.067`.

**Qué observar:** el escenario sin tope y el de 6.000 pedidos coinciden hasta febrero de 2027 y después se separan: la curva con tope se aplana porque el boca a boca se frena. La diferencia en junio de 2028 es de unos 5.000 clientes. Con `Q` = 0,080 y `Q` = 0,110 el resultado cambia cerca de 10 %, y con `P` = 0,01 y `Q` = 0,067 la curva pasa casi por los mismos 14.000 clientes (14.025) de diciembre de 2026 y llega a otro valor en 2028 (26.489): dos calibraciones distintas, un mismo dato histórico. Si ejecutas con el Python del sistema y no con el del entorno, `matplotlib` puede faltar: por eso se usa el del entorno.

> **Un caso real.** En 1972, el libro *Los límites del crecimiento* presentó los resultados de un modelo de computador, World3, construido con dinámica de sistemas por un equipo del MIT liderado por Donella y Dennis Meadows. El modelo conecta existencias como población, capital industrial, alimentos, recursos y contaminación con sus flujos y sus ciclos. Sus autores no lo ofrecieron como una predicción de fechas y cifras exactas: corrieron varios escenarios y mostraron qué estructura (crecimiento exponencial contra límites, con demoras) producía qué comportamiento. Medio siglo después se sigue discutiendo si sus escenarios se parecen a lo ocurrido, y esa discusión muestra lo que un modelo es: una forma de poner los supuestos sobre la mesa. El de la tienda en línea hace lo mismo con una escala mucho menor.

> **En la práctica.** Antes de modelar, escribe en una hoja la **pregunta** que el modelo debe contestar (por ejemplo: «¿cuándo llegamos al tope del reparto y qué pasa después?»), la **existencia** principal, los **flujos** que la cambian y los **tres o cuatro números** que no conoces bien. Corre un primer modelo de hoja de cálculo con valores razonables, mueve cada número un 15 % y anota cuáles cambian el resultado. Esos son los que hay que medir. Un modelo se presenta siempre con su rango, sus supuestos escritos y la pregunta que pretende responder, nunca con un solo número.

La idea clave: **Un modelo no predice el futuro: sirve para entender qué estructura produce qué comportamiento.**

### Pruébate

- **¿Cuál es la ecuación de cualquier existencia, dicha con palabras?**
  Respuesta: La existencia de ahora es la de antes más lo que entró menos lo que salió durante el paso de tiempo.
- **¿Qué hace el método de Euler en cada paso?**
  Respuesta: Calcula los flujos con el estado actual, los mantiene durante todo el paso y actualiza las existencias; el error es proporcional al tamaño del paso.
- **Si se reduce a la mitad el paso de Euler, ¿qué pasa con el error?**
  Respuesta: Se reduce, más o menos, a la mitad.
- **¿Qué representan `p` y `q` en el modelo de Bass?**
  Respuesta: `p` es la tendencia a adoptar por cuenta propia (innovación) y `q` la de adoptar porque otro ya lo hizo (imitación).
- **¿Por qué dos conjuntos distintos de parámetros pueden encajar con los mismos datos?**
  Respuesta: Porque con pocos datos la calibración no distingue entre historias distintas: pasan por los mismos puntos y se separan después.
- **¿Qué muestra un análisis de sensibilidad?**
  Respuesta: Cuánto cambia el resultado al mover cada parámetro; señala los números que hay que medir mejor.
- **¿Qué quiere decir «todos los modelos están equivocados, pero algunos son útiles»?**
  Respuesta: Que un modelo simplifica y nunca es exacto; vale por lo que ayuda a entender y decidir, no por acertar una cifra.
- **¿Para qué sirve un modelo si no predice?**
  Respuesta: Para entender qué estructura produce qué comportamiento, comparar escenarios y ordenar la discusión con supuestos escritos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una ecuación diferencial ordinaria y cómo se relaciona con la ecuación de una existencia?
   Pista: busca «ecuación diferencial ordinaria integral derivada».
2. ¿Qué es un método de paso variable (adaptativo) y por qué los programas profesionales lo prefieren a un paso fijo?
   Pista: busca «adaptive step size ODE solver».
3. ¿Qué es el error cuadrático medio (RMSE) y cómo se usa para calibrar un modelo contra los datos?
   Pista: busca «RMSE calibración modelo mínimos cuadrados».
4. ¿Qué es el número básico de reproducción R0 de una epidemia?
   Pista: busca «número básico de reproducción R0 modelo SIR».
5. ¿Qué es el método de Monte Carlo y cómo se usa para ver la incertidumbre de un modelo?
   Pista: busca «simulación Monte Carlo incertidumbre parámetros».

### Para saber más

- [Wikipedia: Bass diffusion model](https://en.wikipedia.org/wiki/Bass_diffusion_model) · el modelo de difusión de Bass, sus parámetros y su historia (en inglés)
- [Wikipedia: Euler method](https://en.wikipedia.org/wiki/Euler_method) · el método de Euler y su error (en inglés)
- [Wikipedia: Compartmental models in epidemiology](https://en.wikipedia.org/wiki/Compartmental_models_in_epidemiology) · el modelo SIR y sus variantes (en inglés)
- [PySD](https://pysd.readthedocs.io/) · biblioteca de Python para correr modelos de dinámica de sistemas (en inglés)
- [Insight Maker](https://insightmaker.com/) · simulación de dinámica de sistemas gratis en el navegador (en inglés)
- [MIT OpenCourseWare: Introduction to System Dynamics](https://ocw.mit.edu/courses/15-871-introduction-to-system-dynamics-fall-2013/) · el curso introductorio del MIT, gratuito (en inglés)
- [Curso «Ecuaciones diferenciales»](https://aaramirez.github.io/mate-ecuaciones-diferenciales/) · de la misma biblioteca: la matemática detrás de las ecuaciones de existencias y flujos
