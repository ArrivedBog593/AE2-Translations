---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Plano de formación
  icon: formation_plane
  position: 210
categories:
- devices
item_ids:
- ae2:formation_plane
---

# El plano de formación

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/formation_plane.snbt" />
</GameScene>

El plano de formación coloca bloques y suelta objetos. Funciona de forma parecida a un <ItemLink id="storage_bus" /> de
solo inserción: coloca o suelta cosas cuando los [dispositivos](../ae2-mechanics/devices.md) que insertan en el
[almacenamiento de red](../ae2-mechanics/import-export-storage.md), como los <ItemLink id="import_bus" /> y las
<ItemLink id="interface" />, las "guardan" en él.

<GameScene zoom="8" interactive={true}>
  <ImportStructure src="../assets/assemblies/formation_plane_demonstration.snbt" />
  <IsometricCamera yaw="255" pitch="30" />
</GameScene>

Fíjate en que se parecen a las tuberías bus de importación -> bus de almacenamiento e interfaz -> bus de almacenamiento
de las [subredes tubería](../example-setups/pipe-subnet.md).

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/import_storage_pipe.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/interface_storage_pipe.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Este [dispositivo](../ae2-mechanics/devices.md) aprovecha las mecánicas que usan los buses de almacenamiento en cosas
como las [subredes tubería](../example-setups/pipe-subnet.md), y puede sustituirlos en esos montajes si quieres soltar
objetos o colocar bloques en vez de transportar objetos.

Son [subpartes de cable](../ae2-mechanics/cable-subparts.md).

**RECUERDA ACTIVAR LOS JUGADORES FALSOS (FAKE PLAYERS) EN TU RECLAMACIÓN DE CHUNKS**

## Filtrado

Por defecto, el plano coloca o suelta cualquier cosa. Los objetos que insertes en sus ranuras de filtro actúan como
lista blanca, y solo permiten colocar esos objetos específicos.

Puedes arrastrar objetos y fluidos a las ranuras desde JEI/REI aunque no tengas ninguno.

Haz clic derecho con un contenedor de fluido (como una cubeta o un tanque) para poner como filtro ese fluido en vez del
objeto cubeta o tanque.

## Prioridad

Las prioridades se configuran haciendo clic en la llave inglesa de la parte superior derecha de la interfaz gráfica. Los
objetos que entran en la red van primero al almacenamiento de mayor prioridad.

## Ajustes

*   El plano se puede configurar para que coloque bloques en el mundo o suelte objetos

## Mejoras

El plano de formación admite las siguientes [mejoras](upgrade_cards.md):

*   <ItemLink id="capacity_card" />: aumenta el número de ranuras de filtro
*   <ItemLink id="fuzzy_card" />: permite que el plano filtre por nivel de daño y/o ignore el NBT de los objetos
*   <ItemLink id="inverter_card" />: cambia el filtro de lista blanca a lista negra

## Receta

<RecipeFor id="formation_plane" />
