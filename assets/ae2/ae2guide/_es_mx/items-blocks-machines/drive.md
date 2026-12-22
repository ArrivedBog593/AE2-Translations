---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Unidad ME
  icon: drive
  position: 210
categories:
- devices
item_ids:
- ae2:drive
---

# La unidad ME

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/drive.snbt" />
</GameScene>

La unidad es el [dispositivo](../ae2-mechanics/devices.md) en el que metes tus [celdas de
almacenamiento](storage_cells.md) para usarlas como [almacenamiento de red](../ae2-mechanics/import-export-storage.md).
Tiene 10 ranuras, y en cada una cabe una celda.

Si por algún motivo quieres hacerlo, puedes meter y sacar las celdas de su inventario con cualquier sistema de logística
de objetos, como tolvas o buses de AE2.

Se puede girar con una <ItemLink id="certus_quartz_wrench" />.

## Luces LED de estado de las celdas

Las celdas de la unidad tienen un LED que muestra su estado:

| Color | Estado |
| :----- | :------------------------------------------------------------------------------- |
| Verde | Vacía |
| Azul | Tiene algo de contenido |
| Naranja | [Tipos](../ae2-mechanics/bytes-and-types.md) llenos, no se pueden añadir más tipos |
| Rojo | [Bytes](../ae2-mechanics/bytes-and-types.md) llenos, no se pueden insertar más objetos |
| Negro | Sin energía, o la unidad no tiene [canal](../ae2-mechanics/channels.md) |

## Prioridad

Las prioridades se configuran haciendo clic en la llave inglesa de la parte superior derecha de la interfaz gráfica. Los
objetos que entran en la red van primero al almacenamiento de mayor prioridad. Si dos almacenamientos o celdas tienen la
misma prioridad y uno ya contiene el objeto, prefieren ese almacenamiento antes que cualquier otro. Las celdas
[particionadas](cell_workbench.md) se tratan como si ya contuvieran el objeto cuando están en el mismo grupo de
prioridad que otros almacenamientos. Los objetos que se retiran salen del almacenamiento con menor prioridad. Este
sistema hace que, a medida que se insertan y se retiran objetos del almacenamiento de red, los almacenamientos de mayor
prioridad se llenen y los de menor prioridad se vacíen.

## Receta

<RecipeFor id="drive" />
