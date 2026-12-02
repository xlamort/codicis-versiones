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

## Cómo se instala la extensión de Chrome

En [la última versión](https://github.com/xlamort/codicis-versiones/releases/latest), descarga el archivo `codiCIS-extension-….zip`.

1. **Descomprime el zip en una carpeta fija**, por ejemplo `Documentos\codiCIS`. No la borres ni la muevas después, porque Chrome carga la extensión desde ahí.
2. En Chrome, escribe `chrome://extensions` en la barra de direcciones y pulsa Intro.
3. Activa **Modo Desarrollador**, arriba a la derecha.

   ![Interruptor «Modo Desarrollador» en chrome://extensions](guia/1-modo-desarrollador.png)

4. Pulsa **Cargar descomprimida** y elige la carpeta del paso 1, la que contiene `manifest.json`.

   ![Botón «Cargar descomprimida»](guia/2-cargar-descomprimida.png)

5. Ya aparece codiCIS en la lista, con el interruptor activado.

   ![codiCIS instalada en la lista de extensiones](guia/3-instalada.png)

6. Fija el icono para tenerlo a mano: pulsa la pieza de puzle 🧩, junto a la barra de direcciones, y luego la chincheta 📌 que hay al lado de codiCIS.

## Abrir y cerrar codiCIS

- **Icono:** pulsa el icono de codiCIS, junto a la barra de direcciones, para abrir el panel lateral al lado de la encuesta. Púlsalo otra vez para cerrarlo.
- **Teclado:** **Ctrl + Mayús + Y** abre y cierra el panel.
- **La ×** de la parte de arriba del panel también lo cierra.

![Ventana de Chrome con codiCIS abierto en el panel lateral: el icono de codiCIS junto a la barra de direcciones abre y cierra el panel, el atajo Ctrl + Mayús + Y hace lo mismo y la × del panel lo cierra](guia/4-abrir-y-cerrar.png)

<sub>Imagen de ejemplo: la ventana de Chrome y el cuestionario están simplificados; el panel de la derecha es codiCIS tal cual.</sub>

> codiCIS no puede leer ni tocar la página de la encuesta: solo usa el panel lateral.

## Cómo se usa

1. Elige la pregunta en las pestañas de arriba: Estudios, Situación, Ocupación, Problemas o ICC.
2. Escribe lo que te dice la persona, con sus palabras.
3. Haz lo que diga el recuadro de resultado:
   - **Marca…**: el código que corresponde.
   - **Repregunta**: falta un dato para decidir. Debajo se explica cuál.
   - **Anota el literal**: no hay un código claro. Anota la respuesta tal como la dice; el botón **Copiar** la copia por ti.

Lo que cambia en cada pregunta:

- **Problemas**: elige arriba *España* o *Personales* y escribe los problemas en el orden en que los dice, separados por comas: `el paro, la vivienda, los políticos`.
- **ICC**: elige arriba la pregunta (*Ahora mejor*, *Ahora peor*, *6 meses mejor*, *6 meses peor*). Si da varios motivos, sepáralos con comas.
- **Estudios**: si sabes la edad, escríbela. Ayuda con los planes de estudio antiguos (EGB, BUP, bachiller elemental…).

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

## Sin instalar nada

Si no quieres instalar la extensión, descarga `codiCIS-….html` de [la última versión](https://github.com/xlamort/codicis-versiones/releases/latest) y ábrelo con doble clic. Funciona igual, en una pestaña del navegador y sin conexión.
