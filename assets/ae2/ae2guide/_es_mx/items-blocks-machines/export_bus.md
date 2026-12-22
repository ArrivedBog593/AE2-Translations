---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Bus de exportación ME
  icon: export_bus
  position: 220
categories:
- devices
item_ids:
- ae2:export_bus
---

# El bus de exportación

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/blocks/export_bus.snbt" />
</GameScene>

El bus de exportación saca objetos y fluidos (y lo que sea, si hay complementos) del [almacenamiento de
red](../ae2-mechanics/import-export-storage.md) y los empuja al inventario que toca.

Para reducir el lag, si el bus de exportación lleva un rato sin exportar nada, entra en una especie de "modo de reposo"
en el que funciona despacio, y se despierta y acelera hasta su velocidad máxima (4 operaciones por segundo) cuando
consigue exportar algo.

Son [subpartes de cable](../ae2-mechanics/cable-subparts.md).

## Filtrado

Por defecto, el bus no exporta nada. Los objetos que insertes en sus ranuras de filtro actúan como lista blanca, y
permiten exportar esos objetos específicos.

Puedes arrastrar objetos y fluidos a las ranuras desde JEI/REI aunque no tengas ninguno.

Haz clic derecho con un contenedor de fluido (como una cubeta o un tanque) para poner como filtro ese fluido en vez del
objeto cubeta o tanque.

## Mejoras

El bus de importación admite las siguientes [mejoras](upgrade_cards.md):

*   <ItemLink id="capacity_card" />: aumenta el número de ranuras de filtro, y muestra un ajuste para elegir en qué
    orden se exporta lo que hay en el filtro.
*   <ItemLink id="speed_card" />: aumenta la cantidad de cosas que se mueven por operación
*   <ItemLink id="fuzzy_card" />: permite que la interfaz filtre por nivel de daño y/o ignore el NBT de los objetos
*   <ItemLink id="crafting_card" />: permite que el bus envíe solicitudes a tu sistema de [fabricación
    automática](../ae2-mechanics/autocrafting.md) para conseguir los objetos que desea. Se puede configurar para que
    saque los objetos del almacenamiento si es posible, o para que siempre solicite fabricar uno nuevo.
*   <ItemLink id="redstone_card" />: añade control por redstone, para que funcione con señal alta, con señal baja o una
    vez por pulso

## Velocidades

| Tarjetas de aceleración | Objetos movidos por operación |
|:-------------------|:--------------------------|
| 0 | 1 |
| 1 | 8 |
| 2 | 32 |
| 3 | 64 |
| 4 | 96 |

## Receta

<RecipeFor id="import_bus" />
