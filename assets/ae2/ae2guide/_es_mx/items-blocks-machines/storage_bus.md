---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Bus de almacenamiento ME
  icon: storage_bus
  position: 220
categories:
- devices
item_ids:
- ae2:storage_bus
---

# El bus de almacenamiento

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/blocks/storage_bus.snbt" />
</GameScene>

¿Alguna vez has querido *conservar* tu monstruo de cofres en vez de sustituirlo por algo sensato? ¡Te presentamos el bus
de almacenamiento!

El bus de almacenamiento convierte el inventario que toca en [almacenamiento de
red](../ae2-mechanics/import-export-storage.md). Para ello permite que la red vea el contenido de ese inventario, y mete
y saca cosas de él para satisfacer las necesidades de los [dispositivos](../ae2-mechanics/devices.md) que empujan al
almacenamiento de red y extraen de él.

Por la filosofía de AE2 de mecánicas emergentes a partir de la interacción entre las funciones de los
[dispositivos](../ae2-mechanics/devices.md), no es *obligatorio* usar un bus de almacenamiento para *almacenar*. Si usas
[subredes](../ae2-mechanics/subnetworks.md) para que un bus de almacenamiento (o unos cuantos) sea el *único*
almacenamiento de una red, puedes usarlo como origen o destino para transferir objetos. Para ver ejemplos, consulta
[subred "tubería"](../example-setups/pipe-subnet.md).

NOTA IMPORTANTE: los inventarios grandes y optimizados, como los cajones, van bien, pero los inventarios grandes y *no
optimizados* con muchas ranuras, como los cofres colosales, son terribles para el rendimiento cuando se usan con buses
de almacenamiento.

Son [subpartes de cable](../ae2-mechanics/cable-subparts.md).

## Filtrado

Por defecto, el bus almacena todo. Los objetos que insertes en sus ranuras de filtro actúan como lista blanca, y solo
permiten almacenar esos objetos específicos.

Puedes arrastrar objetos y fluidos a las ranuras desde JEI/REI, aunque no tengas ninguno.

Haz clic derecho con un contenedor de fluido (como una cubeta o un tanque) para poner como filtro ese fluido en vez del
objeto cubeta o tanque.

## Prioridad

Las prioridades se configuran haciendo clic en la llave inglesa de la parte superior derecha de la interfaz gráfica. Los
objetos que entran en la red van primero al almacenamiento de mayor prioridad. Si dos almacenamientos tienen la misma
prioridad y uno ya contiene el objeto, prefieren ese almacenamiento antes que cualquier otro. Los almacenamientos con
filtro se tratan como si ya contuvieran el objeto cuando están en el mismo grupo de prioridad que otros almacenamientos.
Los objetos que se retiran salen del almacenamiento con menor prioridad. Este sistema hace que, a medida que se insertan
y se retiran objetos del almacenamiento de red, los almacenamientos de mayor prioridad se llenen y los de menor
prioridad se vacíen.

## Ajustes

*   El bus se puede particionar (poner un filtro) para lo que haya en ese momento en el inventario adyacente
*   Se puede permitir o no que la red vea los objetos del inventario adyacente que el bus no puede extraer. Por ejemplo,
    un bus de almacenamiento no puede extraer objetos de la ranura de entrada central de un <ItemLink id="inscriber" />.
*   El bus puede filtrar tanto en la inserción como en la extracción, o solo en la inserción
*   El bus puede ser bidireccional, de solo inserción o de solo extracción

## Mejoras

El bus de almacenamiento admite las siguientes [mejoras](upgrade_cards.md):

*   <ItemLink id="capacity_card" />: aumenta el número de ranuras de filtro
*   <ItemLink id="fuzzy_card" />: permite que la interfaz filtre por nivel de daño y/o ignore el NBT de los objetos
*   <ItemLink id="inverter_card" />: cambia el filtro de lista blanca a lista negra
*   <ItemLink id="void_card" />: destruye los objetos que se insertan si el inventario conectado está lleno. Es útil
    para evitar que las granjas se atasquen. ¡Asegúrate de particionar el bus de almacenamiento!

## Receta

<RecipeFor id="storage_bus" />
