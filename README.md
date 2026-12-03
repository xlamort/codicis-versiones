<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="guia/logo-oscuro.png">
    <img src="guia/logo-claro.png" alt="codiCIS" width="380">
  </picture>
</p>

<p align="center"><strong>Herramienta de ayuda a la codificación de encuestas del CIS</strong></p>

<p align="center"><a href="https://github.com/xlamort/codicis-versiones/releases/latest"><strong>⬇ Descargar la última versión</strong></a></p>

codiCIS te ayuda a codificar las respuestas de las encuestas del CIS mientras haces la entrevista. Escribes lo que te dice la persona y te indica qué marcar en **Ocupación, Situación laboral, Estudios, Problemas e ICC**. Te muestra también qué dice la norma y con qué códigos se suele confundir.

- Funciona sin conexión y nunca envía lo que escribes.
- Puedes usarlo como **extensión de Chrome**, en el panel lateral junto a la encuesta, o como **página** que se abre con doble clic.
- Es una herramienta personal, sin ánimo de lucro y no avalada por el CIS ni por el INE. Ante cualquier duda, consulta con tu JE.

<p align="center"><img src="guia/codicis-pestanas.gif" width="400" alt="Animación del panel de codiCIS: recorre las pestañas Estudios, Situación laboral, Ocupación, Problemas e ICC; en cada una se escribe una respuesta de ejemplo y aparece el código que indica"></p>

<sub>El panel lateral de codiCIS tal cual: en cada pestaña se escribe una respuesta y aparece lo que hay que marcar.</sub>

## ¿Extensión o página? Cuál elegir

codiCIS viene en dos formatos. Las respuestas son las mismas en los dos: solo cambia dónde se abre.

| | Extensión de Chrome | Página (archivo HTML) |
|---|---|---|
| **Dónde se ve** | En el panel lateral de Chrome, al lado de la encuesta | En una pestaña o ventana aparte del navegador |
| **Instalación** | Unos minutos, una sola vez (ver más abajo) | Ninguna: se abre con doble clic |
| **Permisos** | Hay que activar el *Modo Desarrollador* de Chrome | No hace falta nada |
| **Actualizar** | Botón **Buscar actualización** en el propio panel | Descargar el archivo nuevo a mano |
| **Abrir y cerrar** | Icono o **Ctrl + Mayús + Y** | Doble clic en el archivo |

**Elige la extensión** siempre que puedas instalarla: es lo más cómodo, porque tienes codiCIS en el panel lateral de Chrome, siempre al lado del cuestionario.

**Elige la página** si:

- el ordenador es de la empresa y no te deja activar el *Modo Desarrollador* o cargar extensiones;
- usas un ordenador que no es tuyo y no quieres instalar nada en él;
- solo quieres probarlo antes de instalar la extensión, o pasárselo a un compañero.

Puedes tener las dos a la vez sin problema.

## Cómo se descargan los archivos

1. Entra en [la última versión](https://github.com/xlamort/codicis-versiones/releases/latest). No hace falta tener cuenta de GitHub.
2. Baja hasta el apartado **Assets**, al final de la versión. Si está plegado, púlsalo para desplegarlo.
3. Pulsa el archivo que quieras para descargarlo:

   | Archivo | Qué es |
   |---|---|
   | `codiCIS-extension-….zip` | La **extensión de Chrome**. Sigue después los pasos de instalación. |
   | `codiCIS-….html` | La **página**. Se abre con doble clic, sin instalar nada. |
   | *Source code (zip)* y *Source code (tar.gz)* | **No los descargues**: GitHub los añade solo y no sirven para usar codiCIS. |

   Los puntos suspensivos son el número de versión, por ejemplo `codiCIS-extension-0.1.43.zip`.

4. El archivo se guarda en la carpeta **Descargas**. En Chrome puedes ver lo descargado con **Ctrl + J**.

## Cómo se instala la extensión de Chrome

Primero descarga `codiCIS-extension-….zip` como se explica en [Cómo se descargan los archivos](#cómo-se-descargan-los-archivos).

1. **Descomprime el zip en una carpeta fija**, por ejemplo `Documentos\codiCIS`. En Windows: clic derecho sobre el zip → **Extraer todo…** → elige la carpeta → **Extraer**. No la borres ni la muevas después, porque Chrome carga la extensión desde ahí. No cargues el zip sin descomprimir: Chrome no lo acepta.
2. En Chrome, escribe `chrome://extensions` en la barra de direcciones y pulsa Intro.
3. Activa **Modo Desarrollador**, arriba a la derecha.

   ![Interruptor «Modo Desarrollador» en chrome://extensions](guia/1-modo-desarrollador.png)

   > **¿Es seguro activar el Modo Desarrollador?** Sí. Este interruptor solo añade a Chrome la opción de cargar extensiones desde una carpeta del ordenador, en vez de desde la Chrome Web Store. No desactiva ninguna protección de Chrome ni da permisos nuevos a las páginas que visitas, y las extensiones que ya tienes siguen igual. Lo único que conviene es lo de siempre: cargar solo extensiones que sepas de dónde vienen, como codiCIS desde esta página.
   >
   > codiCIS, además, solo pide el permiso del panel lateral: no puede leer ni tocar la encuesta ni ninguna otra página, no ve tu historial y nunca envía lo que escribes. Solo se conecta a internet cuando pulsas **Buscar actualización**, para consultar el número de la última versión.

4. Pulsa **Cargar descomprimida** y elige la carpeta del paso 1, la que contiene `manifest.json`.

   ![Botón «Cargar descomprimida»](guia/2-cargar-descomprimida.png)

   Se abre una ventana para elegir la carpeta. Ve a donde descomprimiste el zip, haz un clic en la carpeta de codiCIS para marcarla y pulsa **Seleccionar carpeta**:

   ![Ventana «Seleccionar carpeta» de Windows: en Documentos está marcada la carpeta codiCIS y se pulsa el botón «Seleccionar carpeta»](guia/2b-seleccionar-carpeta.png)

   <sub>Imagen de ejemplo: la ventana de Windows está simplificada y puede verse algo distinta en tu ordenador.</sub>

5. Ya aparece codiCIS en la lista, con el interruptor activado.

   ![codiCIS instalada en la lista de extensiones](guia/3-instalada.png)

6. Fija el icono para tenerlo a mano: pulsa la pieza de puzle 🧩, junto a la barra de direcciones, y luego la chincheta 📌 que hay al lado de codiCIS.

## Abrir y cerrar codiCIS

<p align="center"><img src="guia/abrir-y-cerrar.gif" width="760" alt="Animación: al pulsar el icono de codiCIS se abre el panel lateral junto a la encuesta y al pulsarlo otra vez se cierra; con Ctrl + Mayús + Y pasa lo mismo; y la × de arriba del panel también lo cierra"></p>

<p align="center"><sub>Animación de ejemplo: la ventana de Chrome y el cuestionario están simplificados; el panel es codiCIS tal cual.</sub></p>

- **Icono:** pulsa el icono de codiCIS, junto a la barra de direcciones, para abrir el panel lateral al lado de la encuesta. Púlsalo otra vez para cerrarlo.
- **Teclado:** **Ctrl + Mayús + Y** abre y cierra el panel.
- **La ×** de la parte de arriba del panel también lo cierra.

![Ventana de Chrome con codiCIS abierto en el panel lateral: el icono de codiCIS junto a la barra de direcciones abre y cierra el panel, el atajo Ctrl + Mayús + Y hace lo mismo y la × del panel lo cierra](guia/4-abrir-y-cerrar.png)

<sub>Imagen de ejemplo: la ventana de Chrome y el cuestionario están simplificados; el panel de la derecha es codiCIS tal cual.</sub>

> codiCIS no puede leer ni tocar la página de la encuesta: solo usa el panel lateral.

## Qué puedes hacer con codiCIS

codiCIS sirve para dos cosas.

### 1. Consultar códigos en el día a día, sin buscar en los PDF

En vez de abrir las instrucciones y buscar con Ctrl+F, escribe la respuesta tal como te la dicen y tienes al momento el código y lo que dice la norma sobre él. Escribir deprisa no es problema: entiende erratas, palabras sin acentos y abreviaturas de chat (*q*, *xq*, *gob*…), y debajo del resultado pone «Entendido como: …» para que veas cómo lo ha leído.

Cada pestaña tiene además su tabla de consulta, para tenerla siempre a mano:

| Pestaña | Qué puedes consultar |
|---|---|
| **Estudios** | *Cursos y código de cada titulación*: los planes actuales, la Ley de 1970 y los anteriores, con los cursos de cada uno y su código. Si escribes la edad, resalta en azul lo más probable para su generación. |
| **Situación laboral** | *Consulta rápida*: los casos que más dudas dan (ERTE, baja médica, PER, empleada de hogar, incapacidad, IMV, becarios…) con su código. |
| **Ocupación** | *Los 10 grandes grupos*, con los oficios de cada uno. Resalta las palabras que coinciden con lo que has escrito. |
| **Problemas** | *Libro de códigos del CIS*, con los códigos del cuestionario del mes marcados («en el cuestionario»). Un interruptor muestra también los que no están en el cuestionario, que van a Otros con el literal. |
| **ICC** | *Códigos de esta pregunta*, y con cuáles se confunde cada uno, para las cuatro preguntas: ahora mejor, ahora peor, en seis meses mejor y en seis meses peor. |

### 2. Ayuda a codificar cuando hay dudas

codiCIS no solo busca palabras: lleva programadas las reglas de las instrucciones de codificación y las decisiones de Codificación, y las aplica a lo que escribes. Por eso puede resolver casos que con una búsqueda se codificarían mal:

- **Prioridades de la norma.** «Jubilado, pero sigo trabajando» → 1: si trabaja, prima el trabajo. «Mi marido es el que trabaja» no cuenta como que trabaje quien responde.
- **Casos que la norma separa.** Ayudante de albañil (9) frente a albañil (7); camarero de bar (5) frente a camarero de hotel (9); la luz cara (42) frente a la vida cara (8).
- **Lo que ya terminó.** En Estudios, «estoy en 2.º de Bachillerato» se codifica por lo último que terminó, y avisa si un curso no existe en ese plan de estudios.
- **Varias respuestas a la vez.** En Problemas, escribe los tres separados por comas y te da el código de cada uno, en orden. Detecta el código repetido y el «ninguno» que deja vacíos los siguientes. Un comentario tras la coma («el Gobierno, que lo hace fatal») no cuenta como otro problema.
- **Saber cuándo no decidir.** Si la respuesta es vaga o le falta un dato, no se inventa un código: te dice qué preguntar o que anotes el literal.

El recuadro de resultado te dice qué hacer:

- **Marca…**: el código que corresponde, con *Qué dice la norma* debajo para que puedas comprobarlo.
- **Repregunta**: falta un dato para decidir. Te dice qué preguntar, sin sugerir la respuesta, y en *Otras opciones* qué marcar según lo que conteste.
- **Anota el literal**: según la norma no hay un código claro. Puede orientarte con el código más probable, pero solo como orientación. El botón **Copiar** copia el literal ya limpio para pegarlo.

En cualquier pestaña, *Indicaciones* resume las pautas generales de esa pregunta.

> codiCIS orienta, pero quien codifica eres tú. Ante cualquier duda, consulta con tu JE.

### Cómo se escribe en cada pestaña

- **Problemas**: elige arriba *España* o *Personales* y escribe los problemas en el orden en que los dice, separados por comas: `el paro, la vivienda, los políticos`.
- **ICC**: elige arriba la pregunta (*Ahora mejor*, *Ahora peor*, *6 meses mejor*, *6 meses peor*). Si da varios motivos, sepáralos con comas.
- **Estudios**: si sabes la edad, escríbela. Ayuda con los planes de estudio antiguos (EGB, BUP, Bachiller Elemental…).

Atajos de teclado:

| Atajo | Qué hace |
|---|---|
| Ctrl+Mayús+Y | Abre y cierra codiCIS en el panel lateral |
| Alt+1 … Alt+5 | Cambia de pestaña |
| Alt+6 … Alt+9 | En la ICC, cambia de pregunta |
| Esc | Borra lo escrito |

## Cómo se actualiza

Al pie del panel, pulsa **Buscar actualización**. Si hay una versión nueva:

1. Pulsa **Descargar**.
2. Descomprime el zip **en la misma carpeta** de la instalación y acepta sustituir los archivos.
3. Pulsa **Recargar**.

Es la única vez que codiCIS se conecta a internet, y solo para consultar el número de la última versión.

## La página: sin instalar nada

Si no puedes o no quieres instalar la extensión, usa la página:

1. Descarga `codiCIS-….html` como se explica en [Cómo se descargan los archivos](#cómo-se-descargan-los-archivos).
2. Muévela, si quieres, a una carpeta donde la encuentres fácil, como el Escritorio o `Documentos`.
3. Ábrela con **doble clic**. Se abre en tu navegador y funciona igual que la extensión, sin conexión.

Para tenerla al lado de la encuesta, abre la página en una ventana aparte y pon las dos ventanas una junto a otra (en Windows: **tecla Windows + flecha izquierda** en una y **+ flecha derecha** en la otra).

La página no avisa de las versiones nuevas: de vez en cuando, mira [la última versión](https://github.com/xlamort/codicis-versiones/releases/latest) y, si el número es mayor que el que aparece arriba en codiCIS, descarga el archivo nuevo y borra el antiguo.

Para pasársela a un compañero, basta con enviarle el archivo `.html`, o pulsar **Descargar codiCIS** al pie de la página.
