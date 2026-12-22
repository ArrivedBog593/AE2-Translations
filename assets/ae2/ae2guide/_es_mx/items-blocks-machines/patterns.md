---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Patrones
  icon: crafting_pattern
  position: 410
categories:
- tools
item_ids:
- ae2:blank_pattern
- ae2:crafting_pattern
- ae2:processing_pattern
- ae2:smithing_table_pattern
- ae2:stonecutting_pattern
---

# Patrones

<ItemImage id="crafting_pattern" scale="4" />

Los patrones se crean en una <ItemLink id="pattern_encoding_terminal" /> a partir de patrones en blanco, y se insertan
en <ItemLink id="pattern_provider" /> o <ItemLink id="molecular_assembler" />.

Hay varios tipos de patrón para distintas cosas:

*   Los <ItemLink id="crafting_pattern" /> codifican recetas de la mesa de trabajo. Se pueden poner directamente en un
    <ItemLink id="molecular_assembler" /> para que fabrique el resultado cada vez que reciba los ingredientes, pero su
    uso principal es en un <ItemLink id="pattern_provider" /> junto a un ensamblador molecular. En ese caso los
    proveedores de patrones se comportan de forma especial y envían el patrón correspondiente junto con los ingredientes
    a los ensambladores adyacentes. Como los ensambladores expulsan automáticamente los resultados a los inventarios
    adyacentes, basta con un ensamblador en un proveedor de patrones para automatizar los patrones de fabricación.

***

*   Los <ItemLink id="smithing_table_pattern" /> se parecen mucho a los patrones de fabricación, pero codifican recetas
    de la mesa de herrería. También se automatizan con un proveedor de patrones y un ensamblador molecular, y funcionan
    exactamente igual. De hecho, los patrones de fabricación, de herrería y de cortapiedras se pueden usar en el mismo
    montaje.

***

*   Los <ItemLink id="stonecutting_pattern" /> se parecen mucho a los patrones de fabricación, pero codifican recetas
    del cortapiedras. También se automatizan con un proveedor de patrones y un ensamblador molecular, y funcionan
    exactamente igual. De hecho, los patrones de fabricación, de herrería y de cortapiedras se pueden usar en el mismo
    montaje.

***

*   Los <ItemLink id="processing_pattern" /> son los que dan mucha de su flexibilidad a la fabricación automática. Son
    el tipo más general, y simplemente dicen: "si un proveedor de patrones empuja estos ingredientes a los inventarios
    adyacentes, el sistema ME recibirá estos objetos en algún momento del futuro cercano o lejano". Con ellos fabricarás
    automáticamente con casi cualquier máquina de mods, con hornos y similares. Como son tan generales y les da igual lo
    que ocurra entre empujar los ingredientes y recibir el resultado, puedes hacer cosas muy extravagantes, como meter
    los ingredientes en toda una cadena de producción compleja que clasifique cosas, tome otros ingredientes de granjas
    de producción infinita, imprima el guion completo de Bee Movie... Al sistema ME le da igual, siempre que reciba el
    resultado que indica el patrón. De hecho, ni siquiera le importa si los ingredientes tienen algo que ver con el
    resultado. Podrías codificar un patrón como "1 tablones de cerezo ⇒ 1 estrella del Nether", hacer que tu granja de
    Withers mate a un Wither al recibir unos tablones de cerezo, y la automatización funcionaría.

Se pueden usar varios <ItemLink id="pattern_provider" /> con patrones idénticos, y trabajan en paralelo. Además, puedes
configurar un patrón como, por ejemplo, 8 de piedra labrada ⇒ 8 de piedra en vez de 1 de piedra labrada ⇒ 1 de piedra, y
el proveedor de patrones meterá 8 bloques de piedra labrada en tu montaje de fundición en cada operación, en vez de uno
por uno.

## Receta

<RecipeFor id="blank_pattern" />
