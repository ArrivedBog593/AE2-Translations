---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Plano de aniquilación
  icon: annihilation_plane
  position: 210
categories:
- devices
item_ids:
- ae2:annihilation_plane
---

# El plano de aniquilación

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/blocks/annihilation_plane.snbt" />
</GameScene>

El plano de aniquilación rompe bloques y recoge objetos. Funciona de forma parecida a un <ItemLink id="import_bus" />:
empuja cosas al [almacenamiento de red](../ae2-mechanics/import-export-storage.md). Para recoger los objetos, estos
deben chocar con la cara del plano; no los recoge en un área.

Los planos de aniquilación se pueden encantar con cualquier encantamiento de pico, así que sí, puedes poner niveles
descabellados de fortuna en unos cuantos y [automatizar el procesamiento de menas](../example-setups/ore-fortuner.md) si
tu modpack lo permite. Además, Toque de seda hace lo que cabría esperar, Eficiencia reduce el coste de energía de romper
un bloque, e Irrompibilidad da una probabilidad de no usar energía.

Son [subpartes de cable](../ae2-mechanics/cable-subparts.md).

**RECUERDA ACTIVAR LOS JUGADORES FALSOS (FAKE PLAYERS) EN TU RECLAMACIÓN DE CHUNKS**

## Filtrado

El plano de aniquilación solo rompe un bloque o recoge un objeto si puede guardar en su red lo que suelta o recoge. Esto
significa que, para ponerle un filtro, *debes restringir lo que se puede guardar en su red*, lo más habitual poniéndolo
en una [subred](../ae2-mechanics/subnetworks.md). Para ello puedes [particionar](cell_workbench.md) un
<ItemLink id="storage_bus" /> o una [celda](../items-blocks-machines/storage_cells.md).

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/annihilation_filtering.snbt" />

  <DiamondAnnotation pos="1 0.5 0.5" color="#00ff00">
        Con filtro de lo que suelte aquello que quieres romper.
  </DiamondAnnotation>

  <DiamondAnnotation pos=".5 0.5 2.5" color="#00ff00">
        Particionada para lo que suelte aquello que quieres romper.
  </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

De nuevo, filtra *por los objetos que se sueltan*, así que, por ejemplo, si quieres filtrar la rotura de
<ItemLink id="minecraft:amethyst_cluster" />, necesitas un plano encantado con Toque de seda; si no, ninguna de las
etapas de crecimiento anteriores suelta nada, y el plano las romperá en cualquier caso, porque la red siempre puede
almacenar "nada".

## Receta

<RecipeFor id="annihilation_plane" />
