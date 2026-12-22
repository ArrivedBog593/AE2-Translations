---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Terminales
  icon: crafting_terminal
  position: 210
categories:
- devices
item_ids:
- ae2:terminal
- ae2:crafting_terminal
- ae2:pattern_encoding_terminal
- ae2:pattern_access_terminal
---

# Terminales

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/terminals.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Mientras que los <ItemLink id="pattern_provider" />, los <ItemLink id="import_bus" />, los
<ItemLink id="storage_bus" />, etc. son el medio principal por el que una red de AE2 interactúa con el mundo, las
terminales son el medio principal por el que una red de AE2 interactúa *contigo*. Hay varias variantes con distintas
funciones.

Las terminales toman el color del [cable](cables.md) en el que están montadas.

Son [subpartes de cable](../ae2-mechanics/cable-subparts.md).

## Colocación de la terminal

Como una terminal suele ser la primera [subparte](../ae2-mechanics/cable-subparts.md) que alguien coloca, es habitual
equivocarse y ponerla al revés. Aquí tienes un ejemplo de lo que hay que hacer y lo que no:

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/terminal_placement.snbt" />
  <IsometricCamera yaw="195" pitch="30" />

  <LineAnnotation color="#ff3333" from="2.5 .5 .5" to="4.5 2.5 .5" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#ff3333" from="2.5 2.5 .5" to="4.5 .5 .5" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#33ff33" from="-.5 2.5 .5" to="1 .5 .5" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="1 .5 .5" to="1.5 1 .5" alwaysOnTop={true} thickness="0.05"/>
</GameScene>

Sigues teniendo una terminal y un aceptador de energía, solo que ahora la terminal está del derecho y conectada de
verdad a la red, y además todo cabe en menos espacio.

<a name="terminal-ui"></a>

# Búsqueda en la terminal

El cuadro de búsqueda de la terminal acepta expresiones regulares (*regex*). Por ejemplo, puedes escribir "gtceu:.*ore"
para obtener todas las menas de GregTech. Aprender la sintaxis de las expresiones regulares se deja como ejercicio para
el lector.

# Terminal

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/blocks/terminal.snbt" />
  <IsometricCamera yaw="180" />
</GameScene>

Tu terminal básica, con la que puedes ver el contenido del [almacenamiento de tu
red](../ae2-mechanics/import-export-storage.md), acceder a él y solicitar cosas a tu montaje de [fabricación
automática](../ae2-mechanics/autocrafting.md).

## La pantalla

La pantalla de una terminal básica tiene varias secciones

La sección central da acceso al almacenamiento de tu red. Puedes meter y sacar cosas. Hay varios atajos de ratón y
teclado:

*   El clic izquierdo toma un stack. El clic derecho toma medio stack.
*   Si un objeto, fluido, etc. se puede [fabricar automáticamente](../ae2-mechanics/autocrafting.md), la tecla que
    tengas asignada a "copiar bloque" (normalmente el clic central) abre una pantalla para indicar la cantidad que se va
    a fabricar. También puedes escribir fórmulas como `3*64/2`, o `=32` para fabricar solo los objetos que falten para
    llegar a 32 en tu almacenamiento.
*   Si mantienes pulsado Shift, los objetos mostrados se quedan fijos en su sitio y no se reorganizan al cambiar las
    cantidades o al entrar nuevos objetos en el sistema.
*   Al hacer clic derecho con una cubeta u otro contenedor de fluido, se deposita el fluido.
*   Al hacer clic izquierdo en un fluido con la mano vacía, se saca una cubeta del fluido, si la red tiene una cubeta
    vacía almacenada. Al hacer clic izquierdo en un fluido con un contenedor de fluido, el fluido pasa al contenedor.

La sección izquierda tiene botones de configuración para:

*   Ordenar por distintos atributos, como el nombre, el mod y la cantidad
*   Filtrar la vista para mostrar lo almacenado, lo fabricable o ambos
*   Filtrar la vista para mostrar objetos, fluidos o ambos
*   Cambiar el orden de clasificación
*   Abrir la ventana de configuración detallada de la terminal
*   Cambiar la altura de la pantalla de la terminal

A la derecha hay ranuras para <ItemLink id="view_cell" />.

El botón del martillo, en la parte superior derecha de la sección central, abre la pantalla de estado de la [fabricación
automática](../ae2-mechanics/autocrafting.md), donde puedes ver el progreso de tus fabricaciones y qué está haciendo
cada [CPU de fabricación](crafting_cpu_multiblock.md).

## Receta

<RecipeFor id="terminal" />

<a name="crafting-terminal-ui"></a>

# Terminal de fabricación

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/blocks/crafting_terminal.snbt" />
  <IsometricCamera yaw="180" />
</GameScene>

La terminal de fabricación es parecida a una terminal normal, con los mismos ajustes y secciones, pero con una
cuadrícula de fabricación añadida que se rellena automáticamente desde el [almacenamiento de
red](../ae2-mechanics/import-export-storage.md). ¡Ten cuidado al hacer Shift + clic en el resultado!

Deberías mejorar tu terminal a una terminal de fabricación lo antes posible.

## La pantalla

La terminal de fabricación tiene la misma pantalla que la terminal normal, pero con una cuadrícula de fabricación
añadida en el centro.

Hay 2 botones adicionales para vaciar la cuadrícula de fabricación en el almacenamiento de red o en tu inventario.

## Receta

<RecipeFor id="crafting_terminal" />

<a name="pattern-encoding-terminal-ui"></a>

# Terminal de codificación de patrones

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/blocks/pattern_encoding_terminal.snbt" />
  <IsometricCamera yaw="180" />
</GameScene>

La terminal de codificación de patrones es parecida a una terminal normal, con los mismos ajustes y secciones, pero con
una sección añadida para codificar [patrones](patterns.md). Se parece a la pantalla de una terminal de fabricación, pero
esta cuadrícula no fabrica nada en realidad.

Deberías tener una de estas además de una terminal de fabricación.

## La pantalla

La terminal de codificación de patrones tiene la misma pantalla que la terminal normal, pero con una sección añadida
para codificar [patrones](patterns.md).

La sección de codificación de patrones tiene varias partes:

Una ranura para insertar <ItemLink id="blank_pattern" />.

Una flecha grande para codificar el patrón.

Una ranura para los patrones codificados. Para editar un patrón que ya existe, ponlo en esta ranura. Puedes hacer clic
en la flecha de codificar para sobrescribirlo con nuevos datos.

4 pestañas a la derecha para elegir el tipo de patrón:

*   Fabricación
*   Procesamiento
*   Herrería
*   Cortapiedras

La parte central de la pantalla cambia según el tipo de patrón que se va a codificar:

*   En el modo de fabricación:
    *   Haz clic izquierdo con los ingredientes, o arrástralos desde JEI/REI, para formar la receta. Haz clic derecho
        para quitar un ingrediente.
    *   Activar las sustituciones permite cosas como fabricar palos con cualquier tipo de tablones. Solo se debe usar
        cuando sea absolutamente necesario.
    *   Las sustituciones de fluidos permiten usar los fluidos almacenados en lugar de cubetas de fluidos.
    *   También puedes codificar un patrón directamente desde la pantalla de recetas de JEI/REI.

*   En el modo de procesamiento:
    * Haz clic izquierdo o derecho con los ingredientes, o arrástralos desde JEI/REI, para indicar las entradas y
      salidas de la receta.
    * Haz clic derecho con un contenedor de fluido (como una cubeta o un tanque) para poner como ingrediente ese fluido
      en vez del objeto cubeta o tanque.
    * Con un stack en el cursor, el clic izquierdo coloca el stack entero y el clic derecho coloca un objeto. Haz clic
      izquierdo en un stack de ingredientes ya puesto para quitarlo entero, y clic derecho para reducirlo en 1. La tecla
      o botón que tengas asignado a "copiar bloque" (normalmente el clic central) te permite indicar una cantidad exacta
      del objeto o fluido.
    * Las ranuras de salida tienen una salida primaria y espacio para las salidas secundarias que quieras que conozca el
      algoritmo de fabricación automática.
    * Tanto las ranuras de entrada como las de salida se pueden desplazar, así que puedes tener 81 ingredientes
      diferentes y 26 salidas secundarias.
    * También puedes codificar un patrón directamente desde la pantalla de recetas de JEI/REI.

*   Las pantallas de los modos de herrería y de cortapiedras funcionan de forma parecida a una mesa de herrería y a un
    cortapiedras, respectivamente.

## Receta

<RecipeFor id="pattern_encoding_terminal" />

<a name="pattern-access-terminal-ui"></a>

# Terminal de acceso a patrones

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/blocks/pattern_access_terminal.snbt" />
  <IsometricCamera yaw="180" />
</GameScene>

La terminal de acceso a patrones da acceso a todos los proveedores de patrones de la red. Sirve para resolver un
problema concreto: en una torre densa de <ItemLink id="pattern_provider" /> y <ItemLink id="molecular_assembler" /> no
puedes acceder físicamente a los proveedores para insertar nuevos patrones. Además, quizá te dé pereza cruzar tu base
para insertar o actualizar un [patrón](patterns.md).

## La pantalla

Esta terminal tiene una pantalla diferente de la de todas las demás.

Tiene ajustes para la altura de la terminal y para elegir qué proveedores de patrones se muestran.

Cada fila de la terminal corresponde a un proveedor de patrones concreto.

Los proveedores de patrones de la terminal se ordenan y se agrupan según los bloques a los que están conectados, o según
el nombre que les hayas puesto (con una <ItemLink id="name_press" /> o un yunque).

## Receta

<RecipeFor id="pattern_access_terminal" />
