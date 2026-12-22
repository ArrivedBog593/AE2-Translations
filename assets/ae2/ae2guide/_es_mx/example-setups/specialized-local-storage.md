---
navigation:
  parent: example-setups/example-setups-index.md
  title: Almacenamiento local especializado
  icon: drive
---

# Almacenamiento local especializado

Aprovechando uno de los [comportamientos especiales de la
interfaz](../items-blocks-machines/interface.md#interacciones-especiales), una [subred](../ae2-mechanics/subnetworks.md)
puede presentar el contenido de su almacenamiento a la red principal sin poder ver el almacenamiento de esta, y ocupando
solo 1 [canal](../ae2-mechanics/channels.md).

Esto es útil para el almacenamiento local de una granja, para que los objetos no se desborden a tu almacenamiento
principal.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/local_storage.snbt" />

<BoxAnnotation color="#dddddd" min="4 0 0" max="5 2 1">
        (1) Algún método para importar objetos (en este caso, una interfaz)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3 0 0" max="4 1 1">
        (2) Unidad: contiene algunas celdas. Las celdas deberían tener un filtro de lo que produzca la granja. Pueden
        llevar tarjetas de distribución equitativa y tarjetas de destrucción de desbordamiento.
        <Row><ItemImage id="item_storage_cell_4k" scale="2" /> <ItemImage id="equal_distribution_card" scale="2" /> <ItemImage id="void_card" scale="2" /></Row>
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3 1 0" max="4 2 0.3">
        (3) Terminal de fabricación: puede ver el contenido de la unidad de la subred, pero no el del almacenamiento de
        tu red principal.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 0 0" max="2.3 1 1">
        (4) Interfaz n.º 2: con su configuración por defecto.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1.7 0 0" max="2 1 1">
        (5) Bus de almacenamiento: tiene mayor prioridad que el almacenamiento principal, y puede tener un filtro de lo
        que produzca la granja.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 2 0.3">
        Terminal de fabricación: puede ver tanto el contenido del almacenamiento de la red principal *como* el de la
        subred.
  </BoxAnnotation>

<DiamondAnnotation pos="0 0.5 0.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configuraciones

* La primera <ItemLink id="interface" /> (1) simplemente acepta los objetos de la granja que tengas y los empuja a la
  subred.
* La <ItemLink id="drive" /> (2) contiene algunas [celdas](../items-blocks-machines/storage_cells.md). Las celdas
  deberían estar [particionadas](../items-blocks-machines/cell_workbench.md) para lo que produzca la granja. Pueden
  llevar <ItemLink id="equal_distribution_card" /> y <ItemLink id="void_card" />.
* La segunda <ItemLink id="interface" /> (4) tiene su configuración por defecto.
* El <ItemLink id="storage_bus" /> tiene mayor
  [prioridad](../ae2-mechanics/import-export-storage.md#prioridad-de-almacenamiento) que el almacenamiento principal.
  Puede tener un filtro de lo que produzca la granja.

## Cómo funciona

* La <ItemLink id="interface" /> de la subred le muestra al <ItemLink id="storage_bus" /> de la red principal el
  contenido de la <ItemLink id="drive" />. Esto significa que el bus de almacenamiento puede sacar objetos directamente
  de las celdas de la unidad y meterlos en ellas.
* El bus de almacenamiento tiene una [prioridad](../ae2-mechanics/import-export-storage.md#prioridad-de-almacenamiento)
  alta para que los objetos vuelvan preferentemente a la subred en vez de a tu almacenamiento principal.
* Algo importante: si las celdas de la subred se llenan, los objetos no se desbordarán a la red principal. Si la granja
  es de las que se estropean cuando se atascan, puedes usar <ItemLink id="void_card" /> para eliminar los objetos
  sobrantes.
* Si la granja produce varios objetos, las <ItemLink id="equal_distribution_card" /> pueden evitar que un solo objeto
  llene todas las celdas y no deje guardar los demás.