---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Cargador
  icon: charger
  position: 310
categories:
- machines
item_ids:
- ae2:charger
---

# El cargador

<BlockImage id="charger" scale="8" />

El cargador permite cargar las herramientas compatibles y el <ItemLink id="certus_quartz_crystal" />.

La energía puede llegar por arriba o por abajo, con los [cables](cables.md) de AE2 o con cables eléctricos de otros
mods. Acepta tanto la energía de AE2 (AE) como Forge Energy (FE). Los objetos se pueden insertar o retirar por cualquier
lado. Solo se pueden retirar los resultados, así que no hacen falta filtros para no sacar cristales de certus en vez de
certus cargado. Se puede girar con una <ItemLink id="certus_quartz_wrench" /> para facilitar la automatización.

Se puede usar para crear <ItemLink id="charged_certus_quartz_crystal" /> a partir de
<ItemLink id="certus_quartz_crystal" />, y una <ItemLink id="meteorite_compass" /> a partir de una
<ItemLink id="minecraft:compass" />.

Para alimentarlo a mano, coloca una <ItemLink id="crank" /> arriba o abajo y haz clic derecho en ella hasta que el
objeto esté cargado.

También es el puesto de trabajo del [investigador de fluix](fluix_researcher.md).

## Automatización simple

Por ejemplo, como se puede girar, puedes semiautomatizar los cargadores así:

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/charger_hopper.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Receta

<RecipeFor id="charger" />
