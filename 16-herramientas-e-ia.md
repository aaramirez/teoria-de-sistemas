---
titulo: "Las herramientas de hoy: software de modelado, gemelos digitales y la IA en el pensamiento sistémico"
curso: "Teoría de sistemas: pensar la empresa como un sistema"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Las herramientas de hoy: software de modelado, gemelos digitales y la IA en el pensamiento sistémico

*El jueves 29 de julio de 2027, última sesión del taller, Inés Benavides le pide a una IA el diagrama causal de la rotación de la planta y lo compara con el que el comité dibujó en abril: la IA acierta en casi todo y se equivoca en cinco cosas que suenan bien. Este capítulo recorre las herramientas con que se dibujan y se simulan los sistemas, qué es un gemelo digital, cómo se ve un agente de IA (el asistente de cotizaciones de compras) como un sistema con meta, ciclos, demoras y límites, y qué hace bien y qué inventa la IA al mapear. Cierra con el taller de punta a punta. Harás dos laboratorios y una práctica en Python con un modelo de dinámica de sistemas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html.

Es el **jueves 29 de julio de 2027**, sesión 13 y última del taller, en la sala del comité de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano, con 1.000 empleados y 20 áreas. Todos los datos del curso son **sintéticos**. Desde el 1 de julio corre en compras el piloto del **asistente de cotizaciones**, un agente de IA que compara cotizaciones y propone, y Ricardo Benavides, el director general, vio hace unas semanas once pilotos de IA en un informe. Le preocupa una pregunta: si las máquinas ya dibujan, calculan y proponen, ¿para qué sirve lo que se hizo en trece sesiones?

**Inés Benavides**, ingeniera de calidad, responde con un experimento. Dos días antes le pidió a una IA: «Dibuja el diagrama de ciclos causales de la rotación de la planta de una empresa de alimentos, con signos y ciclos con nombre». El resultado salió en segundos, con buena presentación y tono de seguridad. Lo trae impreso y lo pone al lado del diagrama del [capítulo 7](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html), el que el comité dibujó con paciencia. Este capítulo cuenta qué encontró, y antes recorre lo que hoy existe para trabajar con sistemas. Es el capítulo **dueño de las herramientas**: los demás las nombran y apuntan aquí.

## Para dibujar: Kumu, Loopy y las pizarras en línea

> **Imagínalo así.** Antes de construir una casa se dibuja en una servilleta. La servilleta no sirve para calcular cuánto cemento hace falta, pero sirve para ponerse de acuerdo en dónde van las habitaciones. Dibujar un sistema es la servilleta: el objetivo es que las personas del comité vean lo mismo y puedan señalar «aquí» con el dedo.

Las herramientas para **dibujar** (*diagramming*) responden a una pregunta cualitativa: ¿cómo se relacionan las cosas? Lo que producen es un **diagrama de ciclos causales** (*causal loop diagram*, CLD, [capítulo 7](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html)) o un mapa de actores y relaciones. No calculan nada, y eso es una ventaja: obligan a la conversación y no al número.

- **Loopy**, de Nicky Case: gratuito, en el navegador y sin registro. Se dibujan círculos y flechas con signo, y se anima el ciclo haciendo clic en una variable. Es la mejor puerta de entrada para un comité.
- **Kumu**: plataforma en línea para mapear relaciones entre muchas entidades (actores, proyectos, variables), con filtros y vistas. Sirve para mapas grandes y para trabajar en equipo; tiene planes gratuitos y pagos.
- **Pizarras en línea** (Miro, FigJam, Excalidraw y similares) y editores de diagramas generales (diagrams.net, que antes se llamaba draw.io): cualquier cosa con formas y flechas sirve para la sesión de trabajo. Les falta el significado del signo y del ciclo; hay que ponerlo uno mismo.

La regla que vale para todas: **se dibuja en grupo y en voz alta**, no solo. El valor de un diagrama causal no está en el dibujo final sino en la discusión de cada flecha (¿de dónde sale esta? ¿sube o baja? ¿cuánto tarda?). Un diagrama dibujado a solas en una hora tiene menos valor que uno dibujado entre cuatro personas en tres.

*Diagrama: **Mapa de las herramientas de hoy.** Tres columnas, de izquierda a derecha: dibujar (Loopy, Kumu, pizarras en línea, diagrams.net), que responde cómo se relacionan las cosas; simular (Vensim, Stella, AnyLogic, Insight Maker, PySD), que responde qué pasa si se cambia algo; y conectar con datos (ERP, el sistema de gestión de la empresa, *Enterprise Resource Planning*; WMS y TMS, de bodegas y de transporte, que se explican más abajo; EDI, *Electronic Data Interchange*, el intercambio electrónico de documentos entre empresas; almacén de datos, sensores de planta y gemelo digital), que responde qué está pasando ahora. Una flecha va de lo cualitativo a lo cuantitativo y a lo conectado. Para leerla, ubica en qué columna está la pregunta que tienes hoy.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html#16-diagrama-1))

## Para simular: Vensim, Stella, AnyLogic, Insight Maker y PySD

> **Imagínalo así.** Un simulador de vuelo. No es un avión, no lleva a nadie a ninguna parte, pero un piloto puede equivocarse mil veces sin riesgo, cambiar el viento, apagar un motor y mirar qué pasa. Un modelo de una empresa es un simulador de vuelo: se puede probar una política antes de aplicarla.

Las herramientas para **simular** responden a otra pregunta: ¿qué pasa si cambio esto? Toman un diagrama de existencias y flujos ([capítulo 8](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html)), le ponen ecuaciones y números y calculan el comportamiento en el tiempo. Las más usadas, como ejemplos del mercado y no como recomendaciones:

- **Vensim**, de Ventana Systems: una de las herramientas clásicas de la **dinámica de sistemas** (*system dynamics*), con una edición de aprendizaje gratuita para uso educativo y personal.
- **Stella** (y Stella Architect), de isee systems: muy usada en educación y en empresas, con una interfaz visual muy clara.
- **AnyLogic**: combina dinámica de sistemas con simulación de eventos discretos y de agentes; es habitual en logística y manufactura, y tiene una edición gratuita de aprendizaje.
- **Insight Maker**: gratuita, en el navegador, con dinámica de sistemas y modelos basados en agentes.
- **PySD**: una biblioteca de Python que lee modelos escritos en Vensim o en el formato **XMILE** (*XML Interchange Language for System Dynamics*, un estándar abierto para intercambiar modelos) y los ejecuta, para integrarlos con datos, análisis y automatización.

Hay una diferencia práctica entre las de pantalla y las de código. Las de pantalla (Vensim, Stella, Insight Maker) se aprenden en una tarde y se discuten en una sala. Las de código (PySD, o un simulador escrito a mano) permiten correr el modelo mil veces con valores distintos, conectarlo a un almacén de datos y dejarlo reproducible. En la práctica de este capítulo se usan las dos maneras con el mismo modelo.

Una advertencia que vale para todas, y que pronunció el estadístico George Box: todos los modelos están equivocados, pero algunos son útiles. Un modelo sirve para entender qué estructura produce qué comportamiento, no para predecir el futuro ([capítulo 8](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html)). Si el modelo de la tienda en línea dice 28.500 clientes en junio de 2028, lo que dice es «si nada cambia en la estructura», no una promesa. Quien quiera ir más a fondo en la matemática de los modelos tiene los cursos [«Ecuaciones diferenciales»](https://aaramirez.github.io/mate-ecuaciones-diferenciales/), [«Sistemas dinámicos»](https://aaramirez.github.io/mate-sistemas-dinamicos/temario.html) y [«Modelado matemático»](https://aaramirez.github.io/modelado-matematico/); las colas y la optimización están en [«Investigación de operaciones»](https://aaramirez.github.io/investigacion-de-operaciones/).

### Práctica (en la terminal): Corre un modelo de dinámica de sistemas con un simulador propio y con PySD

Vas a correr el modelo de Bass de la tienda en línea de Alimentos Ejemplo ([capítulo 8](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html)): clientes con compra en los últimos 90 días, desde 2.400 en junio de 2025, con un mercado potencial de 35.000 hogares. El script hace la cuenta de dos maneras y las compara: un simulador propio de pocas líneas y PySD, que lee el mismo modelo escrito en el formato de Vensim. Los datos son sintéticos. Primero se prepara una carpeta con su entorno virtual y se instala PySD (la instalación descarga varias bibliotecas y puede tardar uno o dos minutos):

```
# Windows
mkdir sistemas
cd sistemas
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install pysd

# macOS y Linux
mkdir sistemas
cd sistemas
python3 -m venv .venv
source .venv/bin/activate
pip install pysd
```

En Windows, si PowerShell bloquea `Activate.ps1` con el aviso de que la ejecución de scripts está deshabilitada, permite scripts solo en esa ventana y vuelve a activar el entorno:

```
# Windows
Set-ExecutionPolicy -Scope Process RemoteSigned
.venv\Scripts\Activate.ps1
```

Guarda este programa como `simular_tienda.py` dentro de esa carpeta. No abre nada ni se conecta a ningún sistema: solo escribe el archivo `modelo_tienda.mdl` y, al leerlo, PySD crea al lado `modelo_tienda.py`, que es el modelo traducido a Python:

```
"""Modelo de Bass de la tienda en línea de Alimentos Ejemplo (datos sintéticos).

Calcula los clientes mes a mes de dos maneras y las compara:
  1. Un simulador propio de pocas líneas (método de Euler, paso de 1 mes).
  2. PySD, que lee un modelo escrito en el formato de Vensim, si está instalado.
Uso: python simular_tienda.py [--p 0.005] [--q 0.095] [--m 35000] [--tope 6000]
--tope es el contrato de reparto, en pedidos por mes (0,4 pedidos por cliente). Con la regla
del capítulo 8: cuando los pedidos alcanzan el contrato, q se reduce a la mitad.
"""
import argparse
import pathlib

PASO = 1.0          # meses
MESES = 36          # de junio de 2025 a junio de 2028
PEDIDOS = 0.4       # pedidos por cliente y por mes
FECHAS = {0: "jun 2025", 12: "jun 2026", 18: "dic 2026", 20: "feb 2027", 24: "jun 2027", 36: "jun 2028"}

MDL = """{{UTF-8}}
Clientes= INTEG ( Altas , 2400 )
\t~\tclientes
\t~\tClientes con compra en los últimos 90 días.
\t|

Altas= (p + q efectiva * Clientes / m) * (m - Clientes)
\t~\tclientes/Month
\t~\tNuevos clientes por mes: publicidad (p) y boca a boca (q).
\t|

q efectiva= IF THEN ELSE ( 0.4 * Clientes >= tope , q / 2 , q )
\t~\t1/Month
\t~\tSi los pedidos alcanzan el contrato, el boca a boca se reduce a la mitad.
\t|

tope= {tope}
\t~\tclientes/Month
\t~\tContrato de reparto, en pedidos por mes (un número enorme si no hay tope).
\t|

m= {m}
\t~\tclientes
\t~\tMercado potencial.
\t|

p= {p}
\t~\t1/Month
\t~\tCoeficiente de innovación (publicidad).
\t|

q= {q}
\t~\t1/Month
\t~\tCoeficiente de imitación (boca a boca).
\t|

FINAL TIME  = {meses}
\t~\tMonth
\t~\tFin de la simulación.
\t|

INITIAL TIME  = 0
\t~\tMonth
\t~\tInicio de la simulación.
\t|

SAVEPER  =
        TIME STEP
\t~\tMonth [0,?]
\t~\tCada cuánto se guarda un resultado.
\t|

TIME STEP  = 1
\t~\tMonth [0,?]
\t~\tPaso de la simulación.
\t|

\\\\\\---/// Sketch information - do not modify anything except names
V300  Do not put anything below this section - it will be ignored
*View 1
$192-192-192,0,Times New Roman|12||0-0-0|0-0-0|0-0-255|-1--1--1|-1--1--1|96,96,100,0
///---\\\\\\
"""

def simulador_propio(p, q, m, tope):
    clientes = 2400.0
    serie = [clientes]
    for _ in range(MESES):
        q_ef = q / 2 if tope is not None and PEDIDOS * clientes >= tope else q   # regla del capítulo 8
        altas = (p + q_ef * clientes / m) * (m - clientes)                      # nuevos clientes en el mes
        clientes += altas * PASO
        serie.append(clientes)
    return serie

def con_pysd(p, q, m, tope):
    import pysd
    archivo = pathlib.Path("modelo_tienda.mdl")
    archivo.write_text(MDL.format(p=p, q=q, m=m, tope=tope if tope is not None else 1e12, meses=MESES), encoding="utf-8")
    modelo = pysd.read_vensim(str(archivo))      # traduce el modelo y lo carga
    return list(modelo.run()["Clientes"])

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--p", type=float, default=0.005)
    ap.add_argument("--q", type=float, default=0.095)
    ap.add_argument("--m", type=float, default=35000)
    ap.add_argument("--tope", type=float, default=None)
    a = ap.parse_args()
    propio = simulador_propio(a.p, a.q, a.m, a.tope)
    pysd_serie = None
    try:
        pysd_serie = con_pysd(a.p, a.q, a.m, a.tope)
    except ImportError:
        print("PySD no está instalado: solo se muestra el simulador propio.\n")
    print(f"p={a.p}  q={a.q}  m={a.m:,.0f}  tope={a.tope}")
    print(f"{'mes':>4} {'fecha':>9} {'propio':>10} {'PySD':>10}")
    for mes, fecha in FECHAS.items():
        otro = f"{pysd_serie[mes]:10,.0f}" if pysd_serie else f"{'-':>10}"
        print(f"{mes:>4} {fecha:>9} {propio[mes]:10,.0f} {otro}")
```

Ejecútalo con los valores por defecto, que reproducen el modelo del capítulo 8 sin tope. En Windows, usa `python`; en macOS y Linux, `python3`:

```
# Windows
python simular_tienda.py

# macOS y Linux
python3 simular_tienda.py
```

La salida debe ser esta, con el mismo resultado en las dos columnas:

```
p=0.005  q=0.095  m=35,000  tope=None
 mes     fecha     propio       PySD
   0  jun 2025      2,400      2,400
  12  jun 2026      8,999      8,999
  18  dic 2026     13,988     13,988
  20  feb 2027     15,804     15,804
  24  jun 2027     19,472     19,472
  36  jun 2028     28,509     28,509
```

Ahora cambia los parámetros, uno por vez, y compara con la tabla anterior:

```
# Windows
python simular_tienda.py --p 0.0075 --q 0.08
python simular_tienda.py --m 25000
python simular_tienda.py --tope 6000

# macOS y Linux
python3 simular_tienda.py --p 0.0075 --q 0.08
python3 simular_tienda.py --m 25000
python3 simular_tienda.py --tope 6000
```

La última línea debe dar esto, con las dos columnas otra vez iguales:

```
p=0.005  q=0.095  m=35,000  tope=6000.0
 mes     fecha     propio       PySD
   0  jun 2025      2,400      2,400
  12  jun 2026      8,999      8,999
  18  dic 2026     13,988     13,988
  20  feb 2027     15,804     15,804
  24  jun 2027     17,828     17,828
  36  jun 2028     23,495     23,495
```

**Qué observar:** que las dos columnas coinciden: PySD no hace magia, hace la misma cuenta que el simulador propio, mes a mes (el nivel nuevo es el de hoy más el flujo del mes por el paso de un mes). Que al subir la publicidad (`p`) y bajar el boca a boca (`q`) el primer año sube un poco y el tercero baja: el boca a boca manda a largo plazo. Que con `--m 25000` el mercado es más chico y todo el crecimiento se frena antes. Y que con `--tope 6000` (el contrato de reparto, con la regla del capítulo 8: cuando los pedidos, a 0,4 por cliente, alcanzan los 6.000 por mes, el boca a boca se reduce a la mitad) la curva no se aplana: sigue creciendo, pero más lento, y da 17.828 clientes en junio de 2027 y 23.495 en junio de 2028, los mismos números del capítulo 8. Un límite no convierte el ciclo de refuerzo en una meseta: le agrega un freno, y la curva se dobla. Con `--tope 9000` se llega a 26.173 en junio de 2028. Para ir más lejos, escribe en el simulador propio una segunda existencia, la capacidad del reparto, y haz que el tope suba cuando los pedidos lo pidan.

## Gemelos digitales: el modelo conectado a los datos

> **Imagínalo así.** Una maqueta de la ciudad y el mapa del teléfono con el tráfico en vivo. La maqueta es un modelo: bonita, fija, y cada vez más distinta de la ciudad real. El mapa con tráfico recibe datos cada minuto, se actualiza solo y te dice qué pasa si tomas otra ruta. La diferencia no es el dibujo: es la **conexión** con lo que ocurre ahora.

Un **gemelo digital** (*digital twin*) es un modelo de un objeto, un proceso o una organización que se **alimenta con datos reales** y se mantiene actualizado, de modo que se puede observarlo, probar cambios en él antes de hacerlos en la realidad y comparar lo previsto con lo ocurrido. La idea la propuso Michael Grieves hacia 2002, en la Universidad de Michigan, para la gestión del ciclo de vida de los productos; el nombre «gemelo digital» se popularizó con una hoja de ruta tecnológica de la NASA de 2010. Hoy existe una familia de normas ISO para manufactura, la serie ISO 23247.

La definición tiene tres condiciones, y conviene exigirlas todas:

1. **Un modelo** de la cosa real (de dinámica de sistemas, de eventos discretos, de agentes o físico).
2. **Datos que llegan solos** desde la cosa real, sin que alguien los digite.
3. **Un ciclo de vuelta**: la decisión que sale del modelo cambia la cosa real, y los datos nuevos vuelven a medirla.

Sin la segunda y la tercera, lo que se tiene es un modelo, que ya es mucho. Con ellas, el modelo deja de ser una foto y se vuelve un instrumento: es, además, **un sistema con su propio ciclo de realimentación**. Las fuentes de datos de una empresa como Alimentos Ejemplo ya existen: los pedidos y el inventario en el **ERP**; los movimientos del centro de distribución en el **WMS** (*Warehouse Management System*); las rutas y las entregas en el **TMS** (*Transportation Management System*); las ventas en caja de las cadenas por **EDI**; todo ordenado en el almacén de datos; y, en la planta, los **sensores** de la línea y el **historiador de planta** (*process historian*). Los sistemas de información de la empresa son tema del curso [«Sistemas de información»](https://aaramirez.github.io/sistemas-de-informacion/temario.html).

*Diagrama: **Un gemelo digital como un ciclo.** De izquierda a derecha: la realidad (planta, línea, centro de distribución), las fuentes de datos (ERP, WMS, TMS, EDI y sensores), el almacén de datos, el modelo (el gemelo, con sus reglas y existencias) y la decisión. Una flecha verde de retorno lleva la decisión de vuelta a la realidad, que los sensores vuelven a medir. Para leerla, sigue la flecha de retorno: sin ella es un modelo, con ella puede actualizarse, comparar lo previsto con lo real y avisar.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html#16-diagrama-3))

Para Alimentos Ejemplo, un gemelo útil sería el de la **línea de Galletas de avena** ([capítulo 14](https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html)): las cinco estaciones, con sus capacidades, alimentado por los sensores del horno y del envasado, que muestre el inventario en proceso y diga cuánto rinde el horno hoy. Antes de eso hay trabajo menos vistoso y más urgente: que las ventas en caja lleguen por EDI a planeación ([capítulo 15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html)). Un gemelo caro sobre datos que llegan tarde y a mano es una maqueta cara.

## Un agente de IA como sistema: metas, ciclos, demoras y límites

> **Imagínalo así.** Un practicante muy rápido que lee mil páginas por hora, no se cansa y no conoce la empresa. Le encargas que compare tres cotizaciones; las compara y te dice cuál elegiría. Lo que ocurre después importa más que lo que hizo: ¿alguien revisa lo que entregó?, ¿le dice cuándo se equivocó?, ¿cuánto tarda en enterarse?, ¿qué tiene permitido hacer sin preguntar? Un practicante sin revisión ni límites no es un ahorro: es un riesgo con buena letra.

Un **agente de IA** (*AI agent*) es un programa con un modelo de lenguaje que, dentro de límites fijados, elige pasos y usa herramientas para cumplir una tarea. Visto desde la teoría de sistemas, un agente **no es una caja**: está dentro de un sistema con cuatro elementos que ya conocemos.

- **Una meta** ([capítulo 1](https://aaramirez.github.io/teoria-de-sistemas/01-que-es-un-sistema.html), propósito). El asistente de cotizaciones del piloto tiene una meta: comparar cotizaciones y proponer un proveedor, para que el tiempo por solicitud baje de 1,5 horas a 0,7 y el costo del material baje con la meta del contrato. Cambiar la meta cambia el comportamiento: un agente al que se le pide ir rápido y uno al que se le pide ser exacto no se portan igual.
- **Ciclos de realimentación** ([capítulo 5](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html)). El comprador revisa lo que el asistente propone y lo corrige; las correcciones vuelven al catálogo (de unidades, de proveedores) y al agente. Es un **ciclo de equilibrio** (*balancing loop*) que acerca el error a su límite. Hay un segundo ciclo, más sutil: cuando el asistente casi no se equivoca, el comprador **confía más y revisa menos**, y entonces se detectan menos errores y las correcciones llegan menos. Esto se conoce como **sesgo de automatización** (*automation bias*) y complacencia, y se trata en el capítulo sobre [personas y agentes de «Equipos de alto desempeño»](https://aaramirez.github.io/equipos-de-alto-desempeno/18-personas-y-agentes.html).
- **Demoras** ([capítulo 6](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html)). Entre que el agente se equivoca y la corrección vuelve a él pasan semanas: el comprador detecta, avisa, alguien actualiza el catálogo. Mientras tanto el agente repite el error. Una demora larga en este ciclo deja que el error crezca antes de bajar.
- **Límites** ([capítulo 1](https://aaramirez.github.io/teoria-de-sistemas/01-que-es-un-sistema.html), límite del sistema). El asistente **nunca aprueba una orden**. Cada acción tiene su nivel de autonomía, y la aprobación humana sigue los umbrales de siempre: el comprador hasta US$5.000, Sebastián Prieto hasta US$50.000, Valeria Saavedra hasta US$250.000 y, por encima, Ricardo Benavides. Los límites se escriben antes y se pueden bajar de nivel si se vulneran.

*Diagrama: **El asistente de cotizaciones como sistema.** Cinco variables unidas por flechas con signo: errores del asistente, errores detectados, correcciones al catálogo (con una demora), confianza del comprador y revisión del comprador. En el ciclo B de corrección, más errores llevan a más errores detectados, a más correcciones y, con signo menos, a menos errores. En el segundo ciclo, más errores bajan la confianza, y menos confianza sube la revisión. Debajo, la meta (comparar y proponer, de 1,5 a 0,7 horas por solicitud) y los límites (nunca aprueba; umbrales de US$5.000, 50.000 y 250.000). Para leerla, sigue la flecha con las dos rayas: es la demora de la corrección.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html#16-diagrama-2))

Los **niveles de autonomía** (de observar a operar bajo supervisión), la autoridad por acción y monto, y el piloto de noventa días son de «Gestión por resultados con IA»: se explican en los capítulos [4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html), [6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html) y [14](https://aaramirez.github.io/gestion-por-resultados/14-agentes-y-autonomia.html) de ese curso y no se repiten aquí. Cómo se construyen los agentes por dentro se ve en [«Frameworks de agentes»](https://aaramirez.github.io/frameworks-de-agentes/temario.html) y en [«Plataforma agéntica empresarial»](https://aaramirez.github.io/plataforma-agentica-empresarial/temario.html). Y lo que aún no se sabe, los resultados del piloto, llegará en agosto y septiembre: este capítulo no los adelanta.

> **Laboratorio interactivo: El agente como sistema**
>
> Cambia la **meta** del asistente (rapidez, precio o exactitud), la **realimentación** (cuánto revisa el comprador, cuántas semanas tarda la corrección y si vuelve al catálogo) y los **límites** (recomendar, preparar o enviar pedidos de cotización), y mira el error del asistente durante 16 semanas, cuántas comparaciones con error llegan a una orden y cuántas horas se liberan.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html#16-lab-1

Lo que muestra el laboratorio es lo que cualquier sistema de realimentación enseña. Sin revisión, el agente no aprende. Con revisión pero con demora larga, aprende tarde. Con la meta equivocada, el ciclo parte de un error más alto. Y con mucha confianza y poca revisión, el sistema se queda sin el ciclo que lo mantenía sano. **Poner un agente es agregar un elemento al sistema**, y el trabajo del comité es diseñar los ciclos y los límites que lo rodean. Es un buen ejemplo de los niveles de palanca ([capítulo 15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html)): la meta, los flujos de información y las reglas pesan más que la cantidad de comprobaciones.

## La IA para mapear sistemas: lo que hace bien y lo que inventa

> **Imagínalo así.** Un traductor muy veloz que habla diez idiomas con acento perfecto y, cuando no conoce una palabra, inventa una que suena bien. Para un borrador es una maravilla; para un contrato, sin revisión, es un peligro. Lo peligroso no es que se equivoque, sino que **se equivoca con la misma seguridad con que acierta**.

Un **modelo de lenguaje** (*large language model*, LLM) puede hoy leer un texto o una transcripción y proponer un diagrama causal o un modelo. Qué hace bien y qué inventa está en el diagrama siguiente.

*Diagrama: **Lo que la IA hace bien y lo que inventa al mapear.** A la izquierda, lo que hace bien: propone variables candidatas desde un texto, ordena entrevistas y notas, pasa un diagrama a otro formato, pregunta lo que falta y escribe el código del modelo, y resume y compara versiones. A la derecha, lo que inventa: flechas sin evidencia, signos al revés, demoras que no aparecen, variables que son acciones o eventos, etiquetas de ciclo equivocadas. Abajo, el proceso: la IA propone, tú verificas cada flecha, el grupo la valida, y entra al modelo. Para leerla, nota que la verificación es el paso que no se puede delegar.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html#16-diagrama-4))

Lo que pasó con el experimento de Inés es instructivo. La IA propuso un diagrama de doce elementos que, a primera vista, se parecía mucho al del comité. Al ponerlos lado a lado, Inés fue marcando cada flecha con una pregunta: **¿de dónde sale?, ¿sube o baja?, ¿cuánto tarda?** Encontró cinco errores, de cuatro clases:

- **Un signo al revés.** La flecha de las salidas a la plantilla traía «+» (más salidas, más plantilla); en el diagrama del capítulo 7 es «−». Con el «+», el ciclo del agotamiento, que es el único que pasa por esa flecha, tendría un solo «−» y cambiaría de refuerzo (R) a equilibrio (B), y el diagrama predeciría que la rotación se corrige sola. La reposición no pasa por esa flecha y no cambia.
- **Una demora que falta.** La flecha de las vacantes a las contrataciones no tenía las dos rayas. Sin ellas, el diagrama no explica por qué la reposición llega tarde, que es lo que alimenta el agotamiento.
- **Vínculos inventados o mal formados.** «Las salidas bajan las ventas» no tenía ninguna evidencia y quedaba fuera del límite que el comité había acordado; «supervisor nuevo» era un evento y no una variable que sube y baja.
- **Una etiqueta de ciclo equivocada.** Llamó «B» (equilibrio) al ciclo del agotamiento, que en el capítulo 7 tiene dos signos «−» (plantilla → turnos dobles y salidas → plantilla), un número par, y por eso es de refuerzo (R). Es un error ligado al del signo: con su «+», a la IA le salía un solo «−» y la etiqueta le parecía coherente. La regla de contar los signos «−» ([capítulo 5](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html)) sobre el diagrama del capítulo 7 lo habría detectado en diez segundos.

> **Laboratorio interactivo: Del texto al diagrama**
>
> Ahí está el diagrama que propuso la IA, con sus flechas y sus etiquetas de ciclo. Marca cuáles están bien y cuáles tienen un error, y pulsa «Revisar mis marcas» para ver qué acertaste y por qué. Es el mismo ejercicio que hizo Inés, con el diagrama de la rotación del capítulo 7 como referencia.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html#16-lab-2

De ahí salen unas reglas de uso, que sirven igual con cualquier herramienta:

1. **Dibuja tú primero y pídele a la IA que critique**, o pídele que proponga y verifica tú. Nunca aceptes el primer diagrama como bueno.
2. **Pídele la fuente de cada flecha**: el texto, la entrevista o el dato en que se apoya. Una flecha sin fuente es una hipótesis.
3. **Verifica los signos y cuenta los ciclos tú mismo.** Es mecánico y es donde más fallan.
4. **Pregunta por las demoras.** Casi nunca las pone.
5. **Valida con el grupo**: el diagrama sirve cuando las personas que conocen el sistema lo reconocen como suyo.
6. **Cuando la IA escribe el modelo, ejecútalo y mira las unidades.** Un modelo que corre no es un modelo correcto.

La IA es un buen ayudante para tareas de nivel bajo y medio: ordenar, resumir, traducir de un formato a otro, escribir código. Para el paso central, ver la estructura y decidir dónde intervenir, es una fuente de hipótesis, no un árbitro.

## El taller de Alimentos Ejemplo, de punta a punta

Es la última sesión y Daniela Ortiz la abre con una sola pregunta: «¿Qué nos llevamos?». Para responderla se recorre el curso capítulo por capítulo, con una línea cada uno y el caso en que se usó:

| Cap. | Idea | En el taller |
|---|---|---|
| [1](https://aaramirez.github.io/teoria-de-sistemas/01-que-es-un-sistema.html) | Un sistema es más que sus piezas: lo definen sus relaciones y su propósito | Las cajas aplastadas aparecen cuando cambian las rutas |
| [2](https://aaramirez.github.io/teoria-de-sistemas/02-de-bertalanffy-a-hoy.html) | La teoría de sistemas es una familia de enfoques para estudiar relaciones | El mapa de las corrientes que armó Daniela |
| [3](https://aaramirez.github.io/teoria-de-sistemas/03-propiedades-de-los-sistemas.html) | Lo importante emerge de las relaciones | La empresa en tres niveles: línea, planta y empresa |
| [4](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html) | Las existencias solo cambian por sus flujos | El inventario de Galletas de avena baja 200 cajas por semana |
| [5](https://aaramirez.github.io/teoria-de-sistemas/05-realimentacion.html) | Todo comportamiento sale de ciclos que refuerzan y equilibran | La tienda en línea crece hasta el límite del reparto |
| [6](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html) | Una demora convierte la corrección en oscilación | El quiebre de Pasta corta que se volvió exceso |
| [7](https://aaramirez.github.io/teoria-de-sistemas/07-diagramas-causales.html) | Pocas variables, signos claros y ciclos con nombre | El diagrama de la rotación |
| [8](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html) | Un modelo sirve para entender, no para predecir | El modelo de Bass de la tienda en línea |
| [9](https://aaramirez.github.io/teoria-de-sistemas/09-arquetipos.html) | Reconocer el arquetipo es saber dónde falla la solución obvia | Ocho arquetipos en el comité |
| [10](https://aaramirez.github.io/teoria-de-sistemas/10-cibernetica.html) | Solo la variedad absorbe la variedad | El control del rechazo de materia prima |
| [11](https://aaramirez.github.io/teoria-de-sistemas/11-sistema-viable.html) | Viable es equilibrar la autonomía de las partes con la cohesión del todo | Coordinación e inteligencia débiles: planificación de ventas y operaciones (S&OP) mensual |
| [12](https://aaramirez.github.io/teoria-de-sistemas/12-sistemas-blandos.html) | Si no coinciden en el problema, se modela primero el sistema de puntos de vista | Ventas contra logística por las rutas del sur |
| [13](https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html) | En lo complejo se prueba, se observa y se amplifica lo que funciona | Tres experimentos seguros para fallar |
| [14](https://aaramirez.github.io/teoria-de-sistemas/14-restricciones.html) | Una hora ganada en la restricción es una hora de todo el sistema | El horno de la línea de Galletas de avena |
| [15](https://aaramirez.github.io/teoria-de-sistemas/15-puntos-de-palanca.html) | Cambiar un número rinde poco; cambiar reglas, metas o información cambia el sistema | El plan de Ricardo, ordenado por palanca |
| [16](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html) | Las herramientas dibujan y simulan; ver la estructura sigue siendo trabajo humano | El diagrama de la IA y sus cinco errores |

*Diagrama: **El curso en cinco partes.** Cinco bandas, una por parte: qué es un sistema (capítulos 1 a 3), la dinámica (4 a 9), cibernética y control (10 y 11), sistemas humanos y complejos (12 y 13) e intervenir (14 a 16), con una frase de lo que cada una aportó al taller. Para leerla, recórrela de arriba abajo y mira cómo cada parte agrega una herramienta al mismo problema: ver la estructura y no buscar al culpable.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-sistemas/16-herramientas-e-ia.html#16-diagrama-5))

Después de los trece jueves, el comité acuerda una sola regla, la más pequeña y la que más se puede sostener: **cada tema recurrente que llegue al comité traerá su diagrama causal de una página**, con sus variables, sus signos, sus ciclos con nombre y sus demoras. Daniela la llama **la pregunta de estructura**: antes de decidir, ¿qué estructura produce esto y dónde está la palanca? Ricardo decide: empieza en la próxima reunión del comité y el diagrama se revisa en la revisión trimestral de octubre.

Queda lo que el taller no resuelve. Los cambios del plan de Ricardo se verán en los indicadores de los trimestres siguientes y no se dan por logrados. El rediseño del sistema de personas queda con Julieta Olmedo para el último trimestre ([«Equipos de alto desempeño»](https://aaramirez.github.io/equipos-de-alto-desempeno/)), y los escenarios y el plan a cinco años siguen en «[Planificación estratégica en América Latina](https://aaramirez.github.io/planificacion-estrategica/)». Las cajas reforzadas para el sur, la causa raíz de los reclamos, son del curso «[La voz del cliente y del usuario](https://aaramirez.github.io/voz-del-cliente/)», y el **OTIF** (*On Time In Full*, pedidos completos a tiempo) y su ficha, de «[Definir indicadores](https://aaramirez.github.io/definicion-de-indicadores/)».

Antes de cerrar, Inés dice la frase que se queda en el acta: «La IA dibujó rápido. Lo que tardamos trece jueves en aprender fue a mirar el dibujo».

> **Un caso real.** En los años sesenta, el Massachusetts Institute of Technology (MIT) creó el juego de la cerveza para enseñar dinámica de sistemas: cuatro eslabones de una cadena de suministro, cada uno con demoras de pedido y despacho, y un solo cambio de demanda. Casi todos los grupos, sean estudiantes o gerentes con décadas de experiencia, producen el mismo patrón de pedidos que se amplifica hacia atrás. Hoy el juego se juega también en línea. El resultado se mantiene: el comportamiento lo produce la estructura, no la inteligencia de quien juega ni la herramienta que usa. Lo que cambia con las herramientas modernas es la velocidad con que se puede dibujar y simular, no la necesidad de entender la estructura.

### Con qué se hace hoy

Este capítulo es el de las herramientas, así que el resumen es corto. Para **dibujar**: Loopy, Kumu, pizarras en línea. Para **simular**: Vensim, Stella, AnyLogic, Insight Maker y PySD. Para **conectar con datos**: el ERP, el WMS, el TMS y el EDI, el almacén de datos y los sensores de planta, que alimentan un gemelo digital. Para **acompañar con IA**: un modelo de lenguaje que propone y un humano que verifica. Todas las marcas son ejemplos públicos del mercado, no recomendaciones.

> **En la práctica.** La «pregunta de estructura» de Alimentos Ejemplo cabe en media página. Cada tema recurrente trae: (1) el problema en una frase y su gráfico de tres años, no de un mes; (2) las existencias y los flujos principales; (3) los ciclos, con su nombre, su signo y su demora; (4) el arquetipo que parece ser; (5) tres puntos de palanca candidatos y el nivel de cada uno; y (6) el indicador adelantado que avisará si funciona. Si la propuso una IA, la hoja dice quién verificó cada flecha.

La idea clave: **Las herramientas dibujan y simulan; ver la estructura y decidir dónde intervenir sigue siendo trabajo humano.**

### Pruébate

- **¿Para qué sirven las herramientas de dibujar, como Loopy o Kumu, y qué no hacen?**
  Respuesta: Sirven para ponerse de acuerdo sobre cómo se relacionan las cosas, con flechas y signos; no calculan el comportamiento en el tiempo.
- **¿Qué diferencia hay entre un programa de simulación de pantalla, como Vensim o Stella, y uno de código, como PySD?**
  Respuesta: Los de pantalla se aprenden rápido y se discuten en una sala; los de código se pueden correr muchas veces, conectar con datos y reproducir.
- **¿Cuándo un modelo es un gemelo digital?**
  Respuesta: Cuando tiene un modelo, datos que llegan solos desde la realidad y un ciclo de vuelta: la decisión que sale del modelo cambia la realidad y los datos nuevos la vuelven a medir.
- **¿Qué cuatro elementos de un sistema se ven en el asistente de cotizaciones?**
  Respuesta: Una meta (comparar y proponer), ciclos de realimentación (el comprador revisa y corrige), demoras (hasta que la corrección llega) y límites (nunca aprueba; umbrales por monto).
- **¿Qué pasa con la realimentación si el comprador confía demasiado y revisa poco?**
  Respuesta: Se detectan menos errores, las correcciones llegan menos y el error del agente no baja: se debilita el ciclo que lo mantenía sano.
- **Nombra tres cosas que la IA hace bien y tres que inventa al mapear un sistema.**
  Respuesta: Bien: proponer variables, ordenar notas, pasar de formato, escribir código. Inventa: flechas sin evidencia, signos al revés, demoras que faltan, variables que son acciones, etiquetas de ciclo equivocadas.
- **Un ciclo de tres flechas sin signos «−» aparece como «B». ¿Está bien?**
  Respuesta: No: sin signos negativos es de refuerzo (R). Un ciclo de equilibrio tiene un número impar de signos «−».
- **¿Qué es «la pregunta de estructura»?**
  Respuesta: La regla del comité: cada tema recurrente trae un diagrama causal de una página con variables, signos, ciclos con nombre y demoras, antes de decidir.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es XMILE y por qué sirve para pasar un modelo de dinámica de sistemas de una herramienta a otra?
   Pista: busca «XMILE OASIS system dynamics standard».
2. ¿Qué es la simulación basada en agentes y en qué se diferencia de la dinámica de sistemas?
   Pista: busca «agent-based modeling versus system dynamics AnyLogic».
3. ¿Qué es la «alucinación» en un modelo de lenguaje y por qué ocurre?
   Pista: busca «LLM hallucination causes».
4. ¿Qué es un gemelo digital de una organización (*digital twin of an organization*) y en qué se diferencia del de una máquina?
   Pista: busca «digital twin of an organization DTO».
5. ¿Qué es un historiador de planta (*process historian*) y qué datos guarda?
   Pista: busca «process historian OSIsoft PI plant data».

### Para saber más

- [Loopy, de Nicky Case](https://ncase.me/loopy/) · dibujar y animar ciclos causales en el navegador
- [Kumu](https://kumu.io/) · mapas de sistemas y relaciones en línea
- [Vensim](https://vensim.com/vensim-personal-learning-edition/) · la edición de aprendizaje de Vensim
- [Stella, de isee systems](https://www.iseesystems.com/) · simulación de dinámica de sistemas
- [Wikipedia: AnyLogic](https://en.wikipedia.org/wiki/AnyLogic) · la herramienta que combina dinámica de sistemas, eventos y agentes (en inglés)
- [Insight Maker](https://insightmaker.com/) · modelado y simulación en el navegador
- [PySD](https://pysd.readthedocs.io/) · documentación de la biblioteca de Python (en inglés)
- [Wikipedia: Digital twin](https://en.wikipedia.org/wiki/Digital_twin) · historia y definiciones del gemelo digital (en inglés)
- [MIT OpenCourseWare: Introduction to System Dynamics](https://ocw.mit.edu/courses/15-871-introduction-to-system-dynamics-fall-2013/) · el curso introductorio del MIT, gratuito (en inglés)
- [Curso «Teoría de sistemas»](https://aaramirez.github.io/teoria-de-sistemas/temario.html) · de la misma biblioteca: la tabla de contenido completa
