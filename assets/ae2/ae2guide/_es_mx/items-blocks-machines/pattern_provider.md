---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Proveedor de patrones
  icon: pattern_provider
  position: 210
categories:
- devices
item_ids:
- ae2:pattern_provider
- ae2:cable_pattern_provider
---

# El proveedor de patrones

<Row gap="20">
<BlockImage id="pattern_provider" scale="8" />
<BlockImage id="pattern_provider" p:push_direction="up" scale="8" />
<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/cable_pattern_provider.snbt" />
</GameScene>
</Row>

Los proveedores de patrones son la forma principal en la que tu sistema de [fabricación
automática](../ae2-mechanics/autocrafting.md) interactúa con el mundo. Empujan los ingredientes de sus
[patrones](patterns.md) a los inventarios adyacentes, y se les pueden insertar objetos para meterlos en la red. A menudo
se puede ahorrar un canal llevando la salida de una máquina por una tubería de vuelta a un proveedor de patrones cercano
(muchas veces, el mismo que empujó los ingredientes) en vez de usar un <ItemLink id="import_bus" /> para llevarla a la
red.

Ten en cuenta que, como empujan los ingredientes directamente desde el [almacenamiento de
fabricación](crafting_cpu_multiblock.md#almacenamiento-de-fabricación) de una CPU, nunca los contienen en su inventario,
así que no puedes extraerlos de ellos con una tubería. Tienes que hacer que el proveedor los empuje a otro inventario
(como un barril) y extraerlos de ahí.

Ten en cuenta también que el proveedor tiene que empujar TODOS los ingredientes a la vez: no puede empujar medios lotes.
Es algo que conviene aprovechar.

Los proveedores de patrones tienen una interacción especial con las interfaces de las
[subredes](../ae2-mechanics/subnetworks.md): si la interfaz no está modificada (no hay nada en las ranuras de
solicitud), el proveedor se salta la interfaz por completo y empuja directamente al
[almacenamiento](../ae2-mechanics/import-export-storage.md) de esa subred, sin llenar la interfaz de lotes de la receta
y, lo que es más importante, sin insertar el siguiente lote hasta que haya espacio en la máquina. Esto funciona bien con
el modo de bloqueo: el proveedor vigila si hay ingredientes en las ranuras de la máquina, en vez de en las de la
interfaz.

Por ejemplo, este montaje empujará tanto lo que se va a fundir como el combustible directamente a las ranuras
correspondientes del horno. Puedes usarlo para proveer a varios lados de una máquina, o a varias máquinas.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/furnace_automation.snbt" />

<BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
        (1) Proveedor de patrones: la variante direccional, que se obtiene con una llave inglesa de cuarzo certus, con
        los patrones de procesamiento correspondientes.

        ![Patrón de hierro](../assets/diagrams/furnace_pattern_small.png)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
        (2) Interfaz: con su configuración por defecto.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="1.3 2 1">
        (3) Bus de almacenamiento n.º 1: con filtro de carbón.
        <ItemImage id="minecraft:coal" scale="2" />
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 2 0" max="1 2.3 1">
        (4) Bus de almacenamiento n.º 2: con el carbón en lista negra, mediante una tarjeta inversora.
        <Row><ItemImage id="minecraft:coal" scale="2" /><ItemImage id="inverter_card" scale="2" /></Row>
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Esta es una ilustración general de cómo proveer a varias máquinas

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/provider_interface_storage.snbt" />

<BoxAnnotation color="#dddddd" min="2.7 0 1" max="3 1 2">
        Interfaz (debe ser plana, no de bloque completo)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 4">
        Buses de almacenamiento
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 0 0" max="1 1 4">
        Sitios a los que quieres proveer patrones
  </BoxAnnotation>

<IsometricCamera yaw="185" pitch="30" />
</GameScene>

Se pueden usar varios proveedores de patrones con patrones idénticos, y trabajan en paralelo.

Los proveedores de patrones intentan repartir sus lotes por turnos entre todas sus caras, y así usan en paralelo todas
las máquinas conectadas.

## Variantes

Los proveedores de patrones tienen 3 variantes: normal, direccional y
plana/[subparte](../ae2-mechanics/cable-subparts.md). De ello depende por qué lados empujan ingredientes, reciben
objetos y ofrecen conexión de red.

* Los proveedores de patrones normales empujan ingredientes por todos los lados, reciben por todos los lados y, como la
  mayoría de las máquinas de AE2, actúan como un cable que ofrece [conexión de
  red](../ae2-mechanics/me-network-connections.md) por todos los lados.

* Los proveedores de patrones direccionales se obtienen usando una <ItemLink id="certus_quartz_wrench" /> en un
  proveedor de patrones normal para cambiar su dirección. Solo empujan ingredientes hacia el lado seleccionado, reciben
  por todos los lados y, en concreto, no ofrecen [conexión de red](../ae2-mechanics/me-network-connections.md) en el
  lado seleccionado. Así pueden empujar a máquinas de AE2 sin conectar las redes, si quieres hacer una subred.

* Los proveedores de patrones planos son [subpartes de cable](../ae2-mechanics/cable-subparts.md), así que se pueden
  colocar varios en el mismo cable, lo que permite montajes compactos. Actúan de forma parecida al lado seleccionado de
  un proveedor de patrones direccional: proveen patrones, reciben objetos y **no** ofrecen [conexión de
  red](../ae2-mechanics/me-network-connections.md) en su cara.

Los proveedores de patrones se pueden cambiar entre normal y plano en una cuadrícula de fabricación.

## Ajustes

Los proveedores de patrones tienen varios modos:

*   **Modo de bloqueo** impide que el proveedor empuje un nuevo lote de ingredientes si ya hay ingredientes en la
    máquina.
*   **Bloquear fabricación** puede bloquear el proveedor según varias condiciones de redstone, o hasta que se inserte el
    resultado de la fabricación anterior en ese mismo proveedor de patrones.
*   El proveedor se puede mostrar u ocultar en las <ItemLink id="pattern_access_terminal" />.

## Prioridad

Las prioridades se configuran haciendo clic en la llave inglesa de la parte superior derecha de la interfaz gráfica. Si
hay varios [patrones](patterns.md) para el mismo objeto, se usan los de los proveedores con mayor prioridad antes que
los de los proveedores con menor prioridad, a menos que la red no tenga los ingredientes del patrón de mayor prioridad.

## Un error común

Por algún motivo la gente sigue haciendo esto. No entiendo por qué, pero lo pongo aquí con la esperanza de ayudar.
(Quizá la gente crea por error que un <ItemLink id="export_bus" /> es la única forma de que las cosas salgan de la red,
sin saber que los proveedores de patrones también exportan cosas)

Esto no hará lo que quieres. Como se menciona en [Cables](cables.md), los cables no son tuberías de objetos: no tienen
inventario interno, y los proveedores no empujan a ellos.

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/assemblies/provider_misconception_1.snbt" />

  <BoxAnnotation color="#dddddd" min="1 0 3" max="2 1 4">
        Cualquier cosa menos un alto horno
  </BoxAnnotation>

  <IsometricCamera yaw="95" pitch="5" />
</GameScene>

Como el proveedor no tiene nada a lo que empujar, no podrá funcionar. Lo único que hace aquí es actuar como un cable que
conecta el <ItemLink id="export_bus" /> a la red.

El proveedor tampoco le dirá de alguna forma al <ItemLink id="export_bus" /> qué exportar; el bus de exportación
simplemente exportará todo lo que pongas en su filtro.

Lo que hemos hecho aquí es, en esencia, esto:

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/assemblies/provider_misconception_2.snbt" />

  <BoxAnnotation color="#dddddd" min="1 0 3" max="2 1 4">
        Cualquier cosa menos un alto horno
  </BoxAnnotation>

  <IsometricCamera yaw="95" pitch="5" />
</GameScene>

Lo que probablemente querrías hacer es esto, donde el proveedor de patrones puede exportar el contenido de sus patrones
a la máquina adyacente:

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/assemblies/provider_misconception_3.snbt" />

  <BoxAnnotation color="#dddddd" min="1 0 3" max="2 1 4">
        Cualquier cosa menos un alto horno
  </BoxAnnotation>

  <IsometricCamera yaw="95" pitch="5" />
</GameScene>

## Uso con ensambladores moleculares

Los <ItemLink id="molecular_assembler" /> son básicamente como cualquier otra máquina. Tienen un inventario en el que se
puede insertar, realizan una acción con lo que hay en ese inventario y luego, como muchas máquinas, empujan el resultado
a un inventario adyacente. Por eso se deben usar con proveedores como cualquier otra máquina, con un añadido:

Los ensambladores pueden tomar el patrón deseado de un <ItemLink id="crafting_pattern" />,
<ItemLink id="smithing_table_pattern" /> o <ItemLink id="stonecutting_pattern" /> insertado directamente en ellos. Esto
es útil en una cadena de montaje, pero tener que dedicar un ensamblador a cada receta sería un fastidio.

Por eso los proveedores de patrones tienen una función especial con los ensambladores: pueden enviar los datos del
patrón junto con los ingredientes. Así, basta con colocar un ensamblador junto a un proveedor de patrones, y el
proveedor podrá usarlo para todos sus patrones de fabricación, de herrería y de cortapiedras.

Es así de sencillo, solo pon los patrones en los proveedores:

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/assembler_tower.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

*Fíjate en que hay exactamente 8 proveedores, el número máximo de canales que pueden pasar por un solo ensamblador,
proveedor o cable no denso.*

## Recetas

<RecipeFor id="pattern_provider" />

<RecipeFor id="cable_pattern_provider" />
