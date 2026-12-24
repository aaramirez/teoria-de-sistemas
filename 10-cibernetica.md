---
titulo: "Cibernética: control, información y la ley de la variedad requerida"
curso: "Teoría de sistemas: pensar la empresa como un sistema"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/teoria-de-sistemas/10-cibernetica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cibernética: control, información y la ley de la variedad requerida

*El jueves 3 de junio de 2027, en la primera hora de la novena sesión, Inés Benavides presenta una cifra que tranquiliza: el rechazo de materia prima en la recepción está en 1,2 %, por debajo del límite de 1,5 %. Después muestra otra que no: de los 24 tipos de desviación que puede traer un camión, el procedimiento vigente tiene respuesta escrita para 15, y los 9 restantes esperan a que ella conteste. Este capítulo explica el ciclo de control (sensor, comparador, actuador y meta), la caja negra y la ley de la variedad requerida de Ashby, y con ellas por qué un control que funciona puede estar lejos de ser suficiente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-sistemas/10-cibernetica.html.

Es el **jueves 3 de junio de 2027**, a las 8:00, y comienza la novena sesión del taller en la sala del comité de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano, con 1.000 empleados y 20 áreas. Esta sesión tiene dos horas: la primera trata del control y la segunda, del modelo de sistema viable (capítulo 11). Todos los datos del curso son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar.

**Inés Benavides**, ingeniera de calidad, abre con la recepción de materias primas. Los números son buenos: el **rechazo en recepción** (los lotes de materia prima que se rechazan, se devuelven o se ponen en cuarentena) está en **1,2 %**, con un límite de 1,5 %. **Ricardo Benavides**, el director general, pregunta lo lógico: «Entonces el control funciona, ¿qué hay que cambiar?». Inés pone sobre la mesa una hoja con 24 casillas y le responde con una pregunta: «¿Funciona para todos los casos, o solo para los que ya sabíamos manejar?».

## El ciclo de control: sensor, comparador, actuador y meta

> **Imagínalo así.** Un termostato en una sala. Tú fijas **22 °C**. El termómetro mide cuántos grados hay, un circuito compara esa medida con los 22 y calcula la diferencia, y según la diferencia el aire acondicionado enfría, calienta o descansa. Si alguien abre la ventana en pleno invierno, la sala se enfría, el termómetro lo nota, la diferencia crece y el aparato calienta más. Nadie decide «ahora toca calentar»: el ciclo entero lo hace solo. Lo único que se decidió desde afuera fue la cifra de 22.

La analogía trae la definición. Un **ciclo de control** (*control loop*) es un ciclo de equilibrio con cuatro piezas, que el capítulo 5 ([realimentación](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html)) ya presentó en general y que la **cibernética** (*cybernetics*) estudia con detalle:

- La **meta** (*goal* o *set point*): el valor que se quiere mantener. Siempre la fija alguien desde fuera del ciclo.
- El **sensor** (*sensor*): mide la variable que se quiere controlar.
- El **comparador** (*comparator*): contrasta lo medido con la meta y calcula el **error**, la diferencia entre las dos.
- El **actuador** (*actuator*): hace algo sobre el proceso para cerrar el error.

La palabra cibernética viene del griego *kybernetes*, el timonel que gobierna un barco corrigiendo el rumbo con la información de cada momento. La retomó y popularizó el matemático **Norbert Wiener** en su libro *Cybernetics* (1948), que reunía ideas sobre control y comunicación en máquinas y seres vivos. Esas ideas se discutieron en las **conferencias Macy**, una serie de encuentros interdisciplinarios entre 1946 y 1953 que juntaron a matemáticos, ingenieros, biólogos y antropólogos. La palabra inglesa *governor* (el regulador de una máquina de vapor) viene del latín *gubernare*, que a su vez tomó la palabra griega *kybernetes*, y no es casualidad: uno de los primeros análisis matemáticos rigurosos de un regulador de realimentación lo publicó James Clerk Maxwell en 1868, en su artículo «On Governors», después de un estudio previo del astrónomo George Airy, de 1840.

*Diagrama: **El ciclo de control.** Cuatro piezas en anillo: el sensor mide la variable, el comparador la contrasta con la meta y calcula el error, el actuador actúa sobre el proceso y el proceso produce la variable que el sensor vuelve a medir. El conjunto es un ciclo de equilibrio B. La meta entra al comparador desde afuera; las perturbaciones, que son lo que empuja al proceso lejos de la meta, entran por el proceso.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/10-cibernetica.html#10-diagrama-1))

Hay dos aspectos del control que el laboratorio siguiente muestra mejor que cualquier explicación.

**La ganancia.** Qué tan fuerte actúa el actuador según el tamaño del error es la **ganancia** del controlador (*gain*). Con ganancia baja, el control es tímido: ante una perturbación que persiste, corrige un poco y se conforma con quedarse a cierta distancia de la meta. Esa distancia se llama **error permanente** (*steady-state error*) y es típica del control que solo responde en proporción al error. Con ganancia alta, el control es enérgico y se acerca más a la meta.

**La demora.** Si la corrección tarda en llegar, como se vio en el capítulo 6 ([demoras y oscilación](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html)), el controlador sigue corrigiendo con información vieja. Una ganancia que con medición inmediata llegaba limpia a la meta, con demora oscila, y con una demora mayor o una ganancia mayor, se vuelve inestable. La regla práctica es que **cuanto más tarde en llegar la medida o el efecto, más prudente debe ser el controlador**.

> **Laboratorio interactivo: El ciclo de control**
>
> Una sala de recepción tiene aire acondicionado con una meta de 20 °C. A los 15 pasos (de 5 minutos cada uno) llega una ola de calor y la temperatura de fondo sube. Mueve la ganancia del controlador y la demora entre medir y actuar, y mira si el sistema llega a la meta, se queda corto con un error permanente, oscila o se vuelve inestable. Prueba también con ganancia 0, que equivale a tener un sensor y no hacer nada con lo que mide.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/10-cibernetica.html#10-lab-1

### Práctica (en el navegador): Un termostato en una hoja de cálculo

Abre una hoja de cálculo gratuita ([LibreOffice Calc](https://www.libreoffice.org/download/download-libreoffice/), Excel en línea o Google Sheets) y arma el ciclo de control con tus propias manos. Cada fila es un paso de 5 minutos.

1. En la columna B va la temperatura de la sala; en la C, la temperatura de fuera. Escribe 20 en B2. En C2 a C16 escribe 20, y en C17 a C42 escribe 28 (la ola de calor llega en el paso 15).
2. En F1 escribe la ganancia del controlador, 0,5. En B3 escribe `=B2+0,1*(C2-B2)-0,5*$F$1*(B2-20)` (con punto decimal si tu hoja lo pide) y cópiala hasta la fila 42. El primer término es el calor que entra desde fuera, y el segundo, lo que enfría el aparato según el error contra la meta de 20 °C.
3. Inserta un gráfico de líneas con la columna B. Cambia F1 a 1, a 2 y a 4, y mira el gráfico y el último valor de la columna.
4. Agrega una demora de dos pasos: escribe 20 en B3 y B4, y en B5 escribe `=B4+0,1*(C4-B4)-0,5*$F$1*(B2-20)` (el aparato actúa con la medición de dos filas antes) y cópiala hasta la fila 42. Prueba otra vez con F1 en 1 y en 2.

**Qué observar:** sin demora, la sala termina en 22,3 °C con ganancia 0,5, en 21,3 con 1 y en 20,7 con 2: es el error permanente, que baja al subir la ganancia pero no desaparece. Con ganancia 4 la temperatura salta arriba y abajo de la meta cada vez más, porque el controlador exagera la corrección y se vuelve inestable. Con la demora de dos pasos, la ganancia 1 oscila antes de asentarse, y la 2, que sin demora era la mejor, se dispara. Es la regla del capítulo: cuanto más tarda en llegar la medida o el efecto, más prudente debe ser el controlador.

### Con qué se hace hoy

En una planta, el control en ciclo cerrado lo hacen los **controladores programables** (**PLC**, *Programmable Logic Controller*) y los sistemas de supervisión (**SCADA**, *Supervisory Control and Data Acquisition*, supervisión, control y adquisición de datos) con sensores de temperatura, humedad, peso y caudal: es el mismo ciclo, a escala de segundos. En una recepción de materias primas, el sensor suele ser una balanza, un medidor de humedad o un analizador de infrarrojo cercano, y el resultado se registra en el módulo de calidad del **ERP** (*Enterprise Resource Planning*, sistema de planificación de recursos de la empresa) o en un sistema de gestión de laboratorio (**LIMS**, *Laboratory Information Management System*). Con esos datos se construyen las **cartas de control** (*control charts*) del **control estadístico de procesos** (*statistical process control*), que son ciclos de control con un comparador estadístico. La parte difícil casi nunca es el sensor: es el actuador, o sea, qué se hace cuando la medida sale de lo esperado.

## La caja negra: conocer un sistema por sus entradas y salidas

Un ciclo de control no necesita saber cómo funciona el proceso por dentro. Le basta con medir lo que sale y actuar sobre lo que entra. Esa idea tiene nombre.

Una **caja negra** (*black box*) es un sistema cuyo interior no se ve o no importa, y que se conoce solo por la relación entre lo que se le da (**entradas**) y lo que devuelve (**salidas**). W. Ross Ashby, un psiquiatra inglés que fue uno de los grandes de la cibernética, le dedicó un capítulo de su *An Introduction to Cybernetics* (1956) y propuso una manera de verlo: casi todo en la vida real es una caja negra. Nadie ve por dentro a un cliente, a un proveedor, a un mercado, al motor de un auto o a un modelo de inteligencia artificial.

*Diagrama: **La caja negra.** A la izquierda, entradas que el observador puede cambiar: un pedido normal, un pedido grande y una especificación más estricta. En el centro, una caja que no se abre. A la derecha, las salidas que se observan: los lotes que llegan, los plazos y la humedad de la avena. Abajo, la tabla de pruebas: pedido normal, el lote llega en plazo; pedido grande, llega tarde; semana de lluvias, humedad alta; especificación más estricta, menos lotes con humedad.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/10-cibernetica.html#10-diagrama-2))

Se aprende de una caja negra **probando**. Se cambia una entrada, se anota la salida, se repite, y de a poco se arma una tabla de «si hago esto, pasa aquello». Con esa tabla se puede predecir y actuar sin saber qué hay adentro. La recepción de materias primas lo hace con cada proveedor de avena (Granos del Valle, Cereales Andinos, AgroSur): no ve sus plantas, ve sus lotes. Si los pedidos grandes llegan tarde y las semanas de lluvia traen humedad alta, ya hay conocimiento útil, aunque nadie haya visitado el molino.

Tres precauciones:

- **La caja puede cambiar.** Un proveedor que cambia de molino o de método cambia su respuesta, y la tabla de ayer deja de valer. Hay que seguir probando.
- **Observar también cambia.** Quien prueba tiene que contar cómo probó, porque la respuesta de la caja puede depender de que la estén mirando. Es un adelanto del tema de la última sección.
- **Controlar exige un modelo.** En 1970, Roger Conant y el propio Ashby demostraron un resultado que se resume así: todo buen regulador de un sistema tiene que ser un modelo de ese sistema. Para controlar bien hay que tener, de alguna forma, una representación de lo controlado. Es la razón de ser de los modelos del capítulo 8 ([simular sistemas](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html)) y del modelo de sistema viable del capítulo 11 ([el sistema viable](https://aaramirez.github.io/teoria-de-sistemas/11-sistema-viable.html)).

Hoy una de las cajas negras más discutidas es un modelo de lenguaje. No se ve su interior, se prueba con entradas, se anotan sus salidas y se decide cuánto confiar. Es la misma lógica, y por eso se verá en el capítulo 16 ([herramientas e IA](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html)) cómo se diseña el ciclo de control alrededor de un agente.

## La ley de la variedad requerida de Ashby

> **Imagínalo así.** Un arquero de penales puede lanzarse a la izquierda, a la derecha o quedarse al centro: tres respuestas. El pateador, en cambio, puede tirar a cualquiera de las dos esquinas, altas o bajas, fuerte o suave, al centro, con engaño o sin él: decenas de jugadas distintas. Aunque el arquero sea muy bueno, con tres respuestas frente a decenas de jugadas la mayoría de los penales entran. No le falta habilidad: le falta **variedad**.

La analogía trae la idea. La **variedad** (*variety*) es el número de estados distintos que un sistema puede tomar, o que un problema puede presentar. Una cerradura de tres dígitos tiene 1.000 estados; una recepción con 24 tipos de desviación posible tiene 24. La **ley de la variedad requerida** (*law of requisite variety*) es el resultado central de Ashby, y se enuncia así: **para controlar un sistema, el regulador necesita al menos tanta variedad de respuestas como variedad de perturbaciones enfrenta**. Su frase más citada, en versión libre: solo la variedad absorbe la variedad. Si quien regula tiene menos respuestas que problemas distintos, lo que sobra queda sin controlar.

Hay que entender bien lo que la ley *no* dice. No dice que haya que tener una respuesta distinta para cada caso individual, sino para cada **tipo** de caso que haga falta tratar distinto. Y no dice que más variedad sea mejor: dice que debe ser *suficiente*. Una respuesta que nunca se usa cuesta formación y reglas, y no protege de nada.

La recepción de Alimentos Ejemplo es un caso de manual:

- Hay **24 tipos de desviación** posibles en lo que trae un camión: humedad, granulometría, plagas, olor, temperatura de llegada, documentos y otros.
- El **procedimiento de recepción vigente**, de 2019, trae respuesta escrita para **15**. El jefe de recepción de materias primas sabe qué hacer: aceptar, devolver, poner en cuarentena o reclamar al proveedor.
- Los **9 restantes** se escalan a Inés y esperan. Mientras tanto, el camión espera en el patio, el lote queda retenido o la decisión se improvisa.

La cifra de 1,2 % es real, pero describe los casos para los que hay respuesta. Los 9 tipos sin respuesta no aparecen como «rechazo»: aparecen como espera, como decisión improvisada o como lote que pasó porque nadie sabía qué hacer. Por eso el comité no debe mirar solo el indicador de resultado, sino la **relación entre variedad de problemas y variedad de respuestas**. Si el control es excelente para 15 tipos y ciego para 9, la cifra no lo dice.

*Diagrama: **La ley de la variedad requerida con la recepción.** Veinticuatro cuadros son los 24 tipos de desviación posibles. Quince están cubiertos por una respuesta escrita en el procedimiento de 2019 y nueve no tienen respuesta: se escalan a Inés y esperan. A la derecha, la regla de Ashby: la variedad de las respuestas debe ser al menos la de las perturbaciones; 24 tipos menos 15 respuestas dejan 9 que nadie controla.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/10-cibernetica.html#10-diagrama-3))

Matemáticamente, Ashby mide la variedad como el logaritmo (en base 2) del número de estados, y por eso la variedad se cuenta en *bits*: 24 tipos equivalen a unos 4,6 bits, y 15 respuestas, a unos 3,9. El detalle no es necesario para la gestión; lo que importa es la comparación entre las dos columnas.

## Atenuar y amplificar la variedad: reglas, filtros, autonomía y delegación

Si la variedad del regulador es menor que la del problema, hay dos caminos: **reducir la variedad del problema** o **aumentar la variedad del regulador**. Stafford Beer, que llevó la cibernética de Ashby a la gestión de empresas en *Brain of the Firm* (1972), los llamó **atenuar** y **amplificar**, y los usó como las dos palancas de cualquier diseño organizacional.

**Atenuar la variedad** (*attenuation*) es hacer que le lleguen menos tipos de problemas distintos a quien regula, sin ignorar los que importan:

- **Estandarizar** lo que llega: una especificación acordada con los proveedores hace que desaparezcan tipos enteros de desviación.
- **Agrupar** casos parecidos en categorías que se tratan igual.
- **Filtrar** lo que no necesita atención de nivel superior, con reglas que resuelven lo rutinario antes de que suba.
- **Reducir** la variedad de lo que se ofrece (menos productos, menos formatos).

**Amplificar la variedad** (*amplification*) es darle a quien regula más respuestas posibles:

- **Autonomía con reglas**: dejarle decidir al que está en el punto de contacto, dentro de límites claros.
- **Delegación**: repartir la decisión entre más personas, cada una con su parte de la variedad.
- **Formación y listas de verificación**: más respuestas disponibles en la cabeza y en el papel.
- **Automatización y software**: reglas, alertas y, hoy, agentes que atienden los casos rutinarios.

Los dos caminos tienen peligro. Atenuar demasiado **ignora variedad real**: una regla rígida que trata igual casos que no lo son, o un proveedor al que se le impone una especificación que no puede cumplir. Amplificar demasiado **cuesta** y puede producir inconsistencia: veinte reglas nuevas que nadie recuerda no amplifican nada. Por eso lo habitual es combinar los dos. La delegación y la autonomía se tratan en «Equipos de alto desempeño» ([autogestión y decisiones](https://aaramirez.github.io/equipos-de-alto-desempeno/07-autogestion-y-decisiones.html)); aquí interesa su papel de amplificador.

*Diagrama: **Atenuar y amplificar la variedad en la recepción.** Arriba, el lado del problema: los 24 tipos de desviación pasan por un atenuador, la especificación acordada con los tres proveedores de avena, que elimina 3 tipos, y quedan 21. Abajo, el lado de quien regula: las 15 respuestas escritas pasan por un amplificador, la autonomía con reglas del jefe de recepción para 6 casos más, y llegan a 21. En el centro, el signo igual: 21 tipos contra 21 respuestas. Es la propuesta que Inés lleva al comité.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/10-cibernetica.html#10-diagrama-4))

El laboratorio deja jugar con los dos mandos y ver cuántos casos quedan sin respuesta.

> **Laboratorio interactivo: Variedad requerida**
>
> Las 24 casillas son los tipos de desviación de la recepción: 15 tienen respuesta escrita y 9 esperan a Inés. Mueve los dos deslizadores, cuántas respuestas nuevas con autonomía le das al jefe de recepción (amplificar) y cuántos tipos de desviación elimina una especificación acordada con los proveedores (atenuar), y mira cuántos casos quedan sin respuesta. Hay botones con las configuraciones del caso. El supuesto es que las respuestas nuevas y la especificación se dirigen primero a los casos que hoy esperan.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/10-cibernetica.html#10-lab-2

## Cibernética de segundo orden: el observador dentro del sistema

Hasta aquí todo supone que quien controla está **fuera** del sistema: el termostato no forma parte de la sala, y Inés mira la recepción como si no estuviera allí. La **cibernética de segundo orden** (*second-order cybernetics*), que desarrolló Heinz von Foerster a partir de los años setenta, señala que el observador siempre está dentro del sistema que observa, y que observar lo cambia. A la cibernética de los sistemas observados (**primer orden**, *first-order cybernetics*) le sumó la cibernética de los sistemas que observan. Von Foerster la llamó, de modo más sintético, la cibernética de la cibernética.

La consecuencia práctica es que hay dos preguntas distintas:

- **De primer orden**: dada la meta, ¿cómo se logra? Es el ciclo de control de la primera sección.
- **De segundo orden**: ¿quién fijó esa meta, con qué propósito, y cómo cambia el sistema por el hecho de medirlo?

En la recepción se ve así. Cuando un proveedor sabe que se mide la humedad de cada lote, la cuida más: la medición no es un espejo neutral, sino parte del sistema. Y el límite de 1,5 % no es una ley de la naturaleza: alguien lo fijó, con una idea de qué calidad se quería. Preguntarse quién lo fijó, y por qué esa cifra y no otra, es una pregunta de segundo orden. También el taller lo es: Inés y Daniela no son observadoras neutrales del comité; forman parte de lo que cambia al observar. Esta pregunta por la meta y el punto de vista vuelve en el capítulo 12 ([sistemas blandos](https://aaramirez.github.io/teoria-de-sistemas/12-sistemas-blandos.html)), y en el 15 ([puntos de palanca](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html)) aparece como uno de los puntos de palanca más fuertes: las metas.

> **Un caso real.** Cuando Maxwell publicó «On Governors» en 1868, los reguladores centrífugos de las máquinas de vapor, como el que James Watt había popularizado a fines del siglo XVIII, ya se usaban en la industria, pero a veces oscilaban o se desbocaban y nadie sabía por qué. Maxwell analizó con ecuaciones cuándo un regulador es estable y cuándo no, y mostró que depende de los parámetros del ciclo. Un siglo después, la misma lógica sirve para entender por qué un comité que corrige con datos de hace tres meses puede empeorar lo que quería arreglar. El análisis de un ciclo de control nació como una respuesta a un problema muy práctico.

## El control del rechazo de materia prima

De vuelta en la sala del comité. Inés ha mostrado la hoja de 24 casillas y la ley de Ashby, y Ricardo pide que le diga qué propone. El ciclo es el de la figura: la **inspección en recepción** es el sensor; la **comparación con la especificación** es el comparador; la decisión de **aceptar, devolver, poner en cuarentena o reclamar al proveedor** es el actuador; y la **meta** es el límite de rechazo de 1,5 %.

*Diagrama: **El control del rechazo de materia prima.** Un ciclo de equilibrio B: el sensor es la inspección en recepción; el comparador, la comparación con la especificación; el actuador, el jefe de recepción que acepta, devuelve, pone en cuarentena o reclama al proveedor; el proceso, el lote y el proveedor. La meta es el límite de 1,5 % (hoy 1,2 %). Las perturbaciones son 24 tipos de desviación: 15 tienen respuesta escrita en el procedimiento de 2019 y 9 se escalan a Inés y esperan.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/10-cibernetica.html#10-diagrama-5))

El ciclo funciona, pero tiene un cuello de botella: **el actuador tiene 15 respuestas y el problema tiene 24 tipos**. Los 9 casos sin respuesta se escalan a Inés, que es una sola persona con otras tareas, y esperan. Inés plantea dos movimientos, uno por cada camino de Ashby:

- **Amplificar la variedad del jefe de recepción**: darle **autonomía con reglas para 6 casos más** de los 9 que hoy esperan. Con reglas claras, ya no escalan: los resuelve él mismo, en el momento y con criterio escrito. Quedarían 3 casos que seguirían subiendo a Inés, los de mayor riesgo, salvo que la especificación los elimine.
- **Atenuar la variedad de las perturbaciones**: acordar una **especificación con los tres proveedores de avena** (Granos del Valle, Cereales Andinos y AgroSur), para que ciertos tipos de desviación dejen de aparecer, porque el proveedor sabe qué se exige y cómo se mide. La propuesta cuenta con que eliminen 3 tipos.

La cuenta es limpia: 24 − 3 = 21 tipos de desviación, y 15 + 6 = 21 respuestas. La variedad de quien regula iguala a la del problema. **Sebastián Prieto**, de compras, que conoce a los tres proveedores, dice que acordar la especificación es posible porque los tres comparten clientes y quieren mantenerlos. **Federico Lagos** pide que las seis reglas nuevas se escriban con el jefe de recepción y no para él, de modo que sean reglas que él sepa aplicar.

Ricardo decide aprobar la propuesta. Inés va a escribir las seis reglas con el jefe de recepción, y Sebastián va a negociar la especificación con los tres proveedores. El control de recepción ampliado se retoma en el capítulo 15, entre los remedios ordenados por palanca. La primera hora termina con una frase de Ricardo: «Pensé que teníamos un control. Teníamos un control de lo que sabíamos». En la segunda hora, el comité mira la empresa entera con el mismo lente: el modelo de sistema viable del capítulo 11.

> **En la práctica.** Para revisar cualquier control con la ley de Ashby, Inés usa un cuadro de tres pasos. **Contar los tipos**: hacer una lista de los tipos distintos de perturbación que llegan, agrupando los que se tratan igual, hasta que ninguno se pueda fusionar más. **Contar las respuestas**: cuántos de esos tipos tienen una respuesta escrita o una persona con autoridad para resolverlos sin escalar. **Cerrar la brecha**: para cada tipo sin respuesta, preguntar si se puede *atenuar* (evitar que llegue) o *amplificar* (dar una respuesta), y qué cuesta cada camino. La brecha que queda, aunque sea pequeña, es el riesgo que se está aceptando, y conviene que alguien lo acepte a propósito.

La idea clave: **Solo la variedad absorbe la variedad: quien regula necesita tantas respuestas como problemas distintos enfrenta.**

### Pruébate

- **¿Cuáles son las cuatro piezas de un ciclo de control?**
  Respuesta: La meta (que se fija desde afuera), el sensor (mide la variable), el comparador (calcula el error contra la meta) y el actuador (actúa sobre el proceso para cerrar el error).
- **¿Qué es el error permanente y cuándo aparece?**
  Respuesta: La distancia que queda entre la variable y la meta cuando el control solo responde en proporción al error y la perturbación persiste. Aparece sobre todo con ganancia baja y se reduce al subir la ganancia.
- **¿Por qué una demora puede volver inestable un ciclo de control?**
  Respuesta: Porque el controlador corrige con información vieja: cuando el efecto llega, ya se acumuló una corrección excesiva y el sistema se pasa de la meta hacia el otro lado, cada vez más.
- **¿Qué es una caja negra y cómo se aprende de ella?**
  Respuesta: Un sistema que se conoce solo por la relación entre sus entradas y sus salidas. Se aprende probando: se cambia una entrada, se anota la salida y se arma una tabla de «si hago esto, pasa aquello».
- **¿Qué dice la ley de la variedad requerida de Ashby?**
  Respuesta: Que para controlar un sistema, el regulador necesita al menos tanta variedad de respuestas como variedad de perturbaciones enfrenta; solo la variedad absorbe la variedad.
- **En la recepción hay 24 tipos de desviación y 15 respuestas escritas. ¿Cuántos casos no tienen respuesta y qué les pasa?**
  Respuesta: Nueve. Se escalan a Inés y esperan, se improvisan o pasan sin control; el indicador de rechazo de 1,2 % no los muestra.
- **¿Qué es atenuar y qué es amplificar la variedad? Da un ejemplo de cada uno.**
  Respuesta: Atenuar es reducir la variedad de los problemas que llegan (por ejemplo, una especificación acordada con los proveedores); amplificar es dar más respuestas a quien regula (por ejemplo, autonomía con reglas para más casos).
- **Con la propuesta de Inés, ¿por qué las variedades quedan igualadas?**
  Respuesta: Porque la especificación elimina 3 de los 24 tipos (quedan 21) y la autonomía agrega 6 respuestas a las 15 existentes (son 21).
- **¿Qué diferencia hay entre una pregunta de primer orden y una de segundo orden?**
  Respuesta: La de primer orden pregunta cómo lograr una meta dada; la de segundo orden pregunta quién fijó esa meta, con qué propósito y cómo cambia el sistema por el hecho de observarlo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué era el «homeostato» que construyó Ashby en 1948 y qué demostraba?
   Pista: busca «Ashby homeostat 1948».
2. ¿Qué es el control PID y cómo agrega, a la ganancia proporcional, un término integral y uno derivativo?
   Pista: busca «PID controller proportional integral derivative».
3. ¿Qué es la entropía de Shannon y cómo se relaciona con la variedad de Ashby?
   Pista: busca «Shannon entropy bits variety Ashby».
4. ¿Qué limitaciones y qué críticas tiene el teorema del buen regulador de Conant y Ashby, por ejemplo cuando el sistema cambia o no se puede modelar entero?
   Pista: busca «good regulator theorem limitations criticism».
5. ¿Qué es el constructivismo radical de Ernst von Glasersfeld y qué relación tiene con el observador de la cibernética de segundo orden?
   Pista: busca «von Glasersfeld radical constructivism second-order cybernetics».

### Para saber más

- [W. Ross Ashby: An Introduction to Cybernetics](http://pespmc1.vub.ac.be/ASHBBOOK.html) · el libro de 1956 completo, gratuito (en inglés)
- [Wikipedia: Cybernetics](https://en.wikipedia.org/wiki/Cybernetics) · historia y ramas de la cibernética (en inglés)
- [Wikipedia: Law of requisite variety](https://en.wikipedia.org/wiki/Law_of_requisite_variety) · la ley de Ashby y la variedad (en inglés)
- [Wikipedia: Good regulator](https://en.wikipedia.org/wiki/Good_regulator) · el teorema de Conant y Ashby (en inglés)
- [Wikipedia: Second-order cybernetics](https://en.wikipedia.org/wiki/Second-order_cybernetics) · el observador dentro del sistema (en inglés)
- [Wikipedia: Macy conferences](https://en.wikipedia.org/wiki/Macy_conferences) · las reuniones donde nació la cibernética (en inglés)
- [Wikipedia: Stafford Beer](https://en.wikipedia.org/wiki/Stafford_Beer) · quien llevó la cibernética a la empresa (en inglés)
