---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Cofre ME
  icon: me_chest
  position: 210
categories:
- devices
item_ids:
- ae2:me_chest
---

# El cofre ME

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/blocks/chest.snbt" />
</GameScene>

El cofre ME actúa como una red en miniatura con una <ItemLink id="terminal" />, una <ItemLink id="drive" /> y un
<ItemLink id="energy_acceptor" />. Aunque se puede usar como una red de almacenamiento diminuta, solo tiene sitio para
una única [celda de almacenamiento](../items-blocks-machines/storage_cells.md), así que su utilidad como tal es
limitada.

En cambio, es útil para interactuar en concreto con la celda de almacenamiento que contiene. Su terminal integrada solo
puede ver los objetos de esa celda y acceder a ellos, mientras que los [dispositivos](../ae2-mechanics/devices.md) de la
red general pueden acceder a los objetos de cualquier [almacenamiento de
red](../ae2-mechanics/import-export-storage.md), incluidos los cofres ME.

Tiene 2 interfaces gráficas diferentes, y el transporte de objetos depende del lado. Si interactúas con la terminal de
arriba, se abre la terminal integrada. Por esa cara se pueden insertar objetos en la celda de almacenamiento, pero no
extraerlos. Si interactúas con cualquier otra cara, se abre la interfaz gráfica con la ranura de la celda de
almacenamiento y los ajustes de prioridad. La logística de objetos solo puede insertar y retirar la celda por la cara
que tiene la ranura de la celda.

Se puede girar con una <ItemLink id="certus_quartz_wrench" />.

Tiene una pequeña reserva de energía AE, así que, si no está en una red con una [celda de
energía](../items-blocks-machines/energy_cells.md), insertar o extraer demasiados objetos a la vez puede provocarle una
caída de tensión.

La terminal se puede colorear con un <ItemLink id="color_applicator" />.

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/chest_color.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Ajustes

El cofre ME tiene los mismos ajustes que una <ItemLink id="terminal" /> o una <ItemLink id="crafting_terminal" />. Sin
embargo, no admite <ItemLink id="view_cell" />.

## Luces LED de estado de las celdas

Las celdas del cofre tienen un LED que muestra su estado:

| Color | Estado |
| :----- | :------------------------------------------------------------------------------- |
| Verde | Vacía |
| Azul | Tiene algo de contenido |
| Naranja | [Tipos](../ae2-mechanics/bytes-and-types.md) llenos, no se pueden añadir más tipos |
| Rojo | [Bytes](../ae2-mechanics/bytes-and-types.md) llenos, no se pueden insertar más objetos |
| Negro | Sin energía, o la unidad no tiene [canal](../ae2-mechanics/channels.md) |

## Prioridad

Las prioridades se configuran haciendo clic en la llave inglesa de la parte superior derecha de la interfaz gráfica de
la ranura de la celda. Los objetos que entran en la red van primero al almacenamiento de mayor prioridad. Si dos
almacenamientos o celdas tienen la misma prioridad y uno ya contiene ese tipo de objeto, el objeto prefiere ese
almacenamiento antes que cualquier otro. Las celdas [particionadas](cell_workbench.md) se tratan como si ya contuvieran
el objeto cuando están en el mismo grupo de prioridad que otros almacenamientos. Los objetos que se retiran salen del
almacenamiento con menor prioridad. Este sistema hace que, a medida que se insertan y se retiran objetos del
almacenamiento de red, los almacenamientos de mayor prioridad se llenen y los de menor prioridad se vacíen.

## Receta

<RecipeFor id="me_chest" />
