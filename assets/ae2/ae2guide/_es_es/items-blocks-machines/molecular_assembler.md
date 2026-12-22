---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Ensamblador molecular
  icon: molecular_assembler
  position: 310
categories:
- machines
item_ids:
- ae2:molecular_assembler
---

# El ensamblador molecular

<BlockImage id="molecular_assembler" scale="8" />

El ensamblador molecular toma los objetos que recibe y realiza la operación definida por un
<ItemLink id="pattern_provider" /> adyacente, o por el <ItemLink id="crafting_pattern" />,
<ItemLink id="smithing_table_pattern" /> o <ItemLink id="stonecutting_pattern" /> insertado, y luego empuja el resultado
a los inventarios adyacentes.

Este ensamblador tiene un patrón de fabricación con la receta 1 tronco de roble = 4 tablones de roble. Cuando llegan
troncos de roble a la tolva superior, el ensamblador fabrica tablones y los echa en la tolva inferior.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/standalone_assembler.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## El uso principal del ensamblador molecular

Sin embargo, su uso principal es junto a un <ItemLink id="pattern_provider" />. En ese caso los proveedores de patrones
se comportan de forma especial y envían la información del patrón correspondiente junto con los ingredientes a los
ensambladores adyacentes. Como los ensambladores expulsan automáticamente los resultados a los inventarios adyacentes (y
por tanto a las ranuras de retorno del proveedor de patrones), basta con un ensamblador en un proveedor de patrones para
automatizar los patrones de fabricación.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/assembler_tower.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Mejoras

El ensamblador molecular admite las siguientes [mejoras](upgrade_cards.md):

*   <ItemLink id="speed_card" />

## Receta

<RecipeFor id="molecular_assembler" />

## Nota

OptiFine estropea la función de "empujar a los inventarios adyacentes", así que la mayoría de los montajes de
fabricación con ensambladores no funcionarán.