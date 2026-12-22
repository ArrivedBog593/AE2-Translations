---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Puerto de E/S ME
  icon: io_port
  position: 210
categories:
- devices
item_ids:
- ae2:io_port
---

# El puerto de E/S ME

<BlockImage id="io_port" p:powered="true" scale="8" />

El puerto de E/S te permite llenar rápidamente las [celdas de almacenamiento](../items-blocks-machines/storage_cells.md)
desde el [almacenamiento de red](../ae2-mechanics/import-export-storage.md), o vaciarlas en él.

Se puede girar con una <ItemLink id="certus_quartz_wrench" />.

## Ajustes

*   El puerto de E/S se puede configurar para que mueva la celda a las ranuras de salida cuando esté vacía, cuando esté
    llena o cuando el trabajo esté hecho.
*   Si se inserta una <ItemLink id="redstone_card" />, habrá opciones para varias condiciones de redstone
*   En el centro de la interfaz gráfica hay una flecha para elegir en qué dirección se transfieren los objetos: de la
    celda al [almacenamiento de red](../ae2-mechanics/import-export-storage.md), o del almacenamiento a la celda.

## Mejoras

El puerto de E/S admite las siguientes [mejoras](upgrade_cards.md):

*   <ItemLink id="speed_card" />: aumenta la cantidad de cosas que se mueven por operación
*   <ItemLink id="redstone_card" />: añade control por redstone, para que funcione con señal alta, con señal baja o una
    vez por pulso

## Receta

<RecipeFor id="io_port" />
