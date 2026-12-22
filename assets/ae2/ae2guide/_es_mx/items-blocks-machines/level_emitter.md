---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Emisor de nivel
  icon: level_emitter
  position: 220
categories:
- devices
item_ids:
- ae2:level_emitter
- ae2:energy_level_emitter
---

# El emisor de nivel

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/level_emitter.snbt" />
</GameScene>

El emisor de nivel emite una señal de redstone según la cantidad de un objeto que haya en el [almacenamiento de
red](../ae2-mechanics/import-export-storage.md).

También hay una versión que emite una señal de redstone según la [energía](../ae2-mechanics/energy.md) almacenada en tu
red.

Puedes arrastrar objetos y fluidos a la ranura desde JEI/REI aunque no tengas ninguno.

Haz clic derecho con un contenedor de fluido (como una cubeta o un tanque) para poner como filtro ese fluido en vez del
objeto cubeta o tanque.

Son [subpartes de cable](../ae2-mechanics/cable-subparts.md).

A diferencia de otros [dispositivos](../ae2-mechanics/devices.md), los emisores de nivel *no necesitan* un
[canal](../ae2-mechanics/channels.md).

## Ajustes

*   El emisor de nivel se puede configurar en el modo "mayor o igual que" o en el modo "menor que"
*   Cuando se inserta una <ItemLink id="crafting_card" />, se puede configurar en "emitir redstone mientras el objeto se
    está fabricando" o en "emitir redstone para fabricar el objeto"

## Mejoras

El emisor de nivel admite las siguientes [mejoras](upgrade_cards.md):

*   <ItemLink id="fuzzy_card" />: permite que el emisor filtre por nivel de daño y/o ignore el NBT de los objetos
*   <ItemLink id="crafting_card" />: activa las funciones de fabricación

## Funciones de fabricación

Si se inserta una <ItemLink id="crafting_card" />, el emisor pasa al modo de fabricación.

Esto activa dos opciones:

La primera opción, "emitir redstone mientras el objeto se está fabricando", hace que el emisor emita una señal de
redstone mientras tu [fabricación automática](../ae2-mechanics/autocrafting.md) fabrica un objeto concreto mediante
<ItemLink id="pattern_provider" />. Es útil para encender ciertos montajes de automatización que gastan mucha energía
solo mientras se están usando.

La segunda opción, "emitir redstone para fabricar el objeto", es muy útil en casos concretos, como las granjas infinitas
y los montajes de automatización que solo tienen una probabilidad de producir algo, en vez de una producción
garantizada. Este ajuste crea un [patrón](patterns.md) virtual que usa la [fabricación
automática](../ae2-mechanics/autocrafting.md) para el objeto que haya en la ranura de filtro del emisor. (Para que
funcione bien, **no debe existir** un patrón real del mismo objeto en tus <ItemLink id="pattern_provider" />)

Este "patrón" no define los ingredientes, ni le importan. Lo único que dice es: "si emites redstone desde este emisor de
nivel, el sistema ME recibirá este objeto en algún momento del futuro cercano o lejano". Se suele usar para activar y
desactivar granjas infinitas que no necesitan ingredientes, o para activar [un sistema que maneja recetas
recursivas](../example-setups/recursive-crafting-setup.md) (que la fabricación automática normal no entiende) como, por
ejemplo, "1 de piedra labrada = 2 de piedra labrada", si tienes una máquina que la duplique.

## Receta

<RecipeFor id="level_emitter" />

<RecipeFor id="energy_level_emitter" />
