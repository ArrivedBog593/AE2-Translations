---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Tarjetas de mejora
  icon: speed_card
  position: 410
categories:
- tools
item_ids:
- ae2:basic_card
- ae2:advanced_card
- ae2:redstone_card
- ae2:capacity_card
- ae2:void_card
- ae2:fuzzy_card
- ae2:speed_card
- ae2:inverter_card
- ae2:crafting_card
- ae2:equal_distribution_card
- ae2:energy_card
---

# Tarjetas de mejora

<Row>
  <ItemImage id="redstone_card" scale="2" />

  <ItemImage id="capacity_card" scale="2" />

  <ItemImage id="void_card" scale="2" />

  <ItemImage id="fuzzy_card" scale="2" />

  <ItemImage id="speed_card" scale="2" />

  <ItemImage id="inverter_card" scale="2" />

  <ItemImage id="crafting_card" scale="2" />

  <ItemImage id="equal_distribution_card" scale="2" />

  <ItemImage id="energy_card" scale="2" />
</Row>

Las tarjetas de mejora cambian el comportamiento de los [dispositivos](../ae2-mechanics/devices.md) y máquinas de AE2:
aumentan su velocidad, amplían la capacidad de su filtro, permiten el control por redstone, etc.

## Componentes de las tarjetas

<Row>
  <ItemImage id="basic_card" scale="2" />

  <ItemImage id="advanced_card" scale="2" />
</Row>

Las tarjetas se fabrican a partir de una tarjeta básica o de una avanzada

<Row>
  <RecipeFor id="basic_card" />

  <RecipeFor id="advanced_card" />
</Row>

## Tarjeta de redstone

<ItemImage id="redstone_card" scale="2" />

Las tarjetas de redstone añaden control por redstone: un botón en la interfaz gráfica del dispositivo para cambiar entre
varias condiciones de redstone.

<RecipeFor id="redstone_card" />

## Tarjeta de capacidad

<ItemImage id="capacity_card" scale="2" />

Las tarjetas de capacidad aumentan el número de ranuras de filtro de los buses de importación, de exportación y de
almacenamiento, y de los planos de formación.

<RecipeFor id="capacity_card" />

## Tarjeta de destrucción de desbordamiento

<ItemImage id="void_card" scale="2" />

Las tarjetas de destrucción de desbordamiento se pueden poner en las [celdas de almacenamiento](storage_cells.md) en un
<ItemLink id="cell_workbench" />, y eliminan los objetos que llegan si la celda está llena. (¡Asegúrate de
[particionar](cell_workbench.md) tus celdas!) Combinadas con una tarjeta de distribución equitativa, los objetos se
destruyen si la sección de la celda de ese objeto concreto está llena, aunque las de otros objetos estén vacías.

<RecipeFor id="void_card" />

## Tarjeta difusa

<ItemImage id="fuzzy_card" scale="2" />

Las tarjetas difusas permiten que los dispositivos y herramientas con filtro filtren por nivel de daño y/o ignoren el
NBT de los objetos, de modo que puedas exportar todas las hachas de hierro sin importar su nivel de daño y sus
encantamientos, o exportar solo las espadas de diamante dañadas y no las que están intactas.

A continuación hay un ejemplo de cómo funcionan los modos de comparación por daño: la columna de la izquierda es la
configuración del bus, y la fila de arriba, el objeto comparado.

| 25% | Pico dañado un 10% | Pico dañado un 30% | Pico dañado un 80% | Pico intacto |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| Pico casi roto | ✅ | \*\*\*\* | \*\*\*\* | \*\*\*\* |
| Pico intacto | \*\*\*\* | ✅ | ✅ | ✅ |

| 50% | Pico dañado un 10% | Pico dañado un 30% | Pico dañado un 80% | Pico intacto |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| Pico casi roto | ✅ | ✅ | \*\*\*\* | \*\*\*\* |
| Pico intacto | \*\*\*\* | \*\*\*\* | ✅ | ✅ |

| 75% | Pico dañado un 10% | Pico dañado un 30% | Pico dañado un 80% | Pico intacto |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| Pico casi roto | ✅ | ✅ | \*\*\*\* | \*\*\*\* |
| Pico intacto | \*\*\*\* | | ✅ | ✅ |

| 99% | Pico dañado un 10% | Pico dañado un 30% | Pico dañado un 80% | Pico intacto |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| Pico casi roto | ✅ | ✅ | ✅ | \*\*\*\* |
| Pico intacto | \*\*\*\* | \*\*\*\* | \*\*\*\* | ✅ |

| Ignorar | Pico dañado un 10% | Pico dañado un 30% | Pico dañado un 80% | Pico intacto |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| Pico casi roto | ✅ | ✅ | ✅ | **✅** |
| Pico intacto | **✅** | **✅** | **✅** | ✅ |

<RecipeFor id="fuzzy_card" />

## Tarjeta de aceleración

<ItemImage id="speed_card" scale="2" />

Las tarjetas de aceleración hacen que las cosas vayan más rápido. Los buses de importación y exportación pueden mover
más objetos por operación, y los prensadores y ensambladores completan sus operaciones más rápido.

<RecipeFor id="speed_card" />

## Tarjeta inversora

<ItemImage id="inverter_card" scale="2" />

Las tarjetas inversoras cambian los filtros de los dispositivos y herramientas de lista blanca a lista negra.

<RecipeFor id="inverter_card" />

## Tarjeta de fabricación

<ItemImage id="crafting_card" scale="2" />

Las tarjetas de fabricación permiten que el dispositivo envíe solicitudes a tu sistema de [fabricación
automática](../ae2-mechanics/autocrafting.md) para conseguir los objetos que desea.

<RecipeFor id="crafting_card" />

## Tarjeta de distribución equitativa

<ItemImage id="equal_distribution_card" scale="2" />

Las tarjetas de distribución equitativa se pueden poner en las [celdas de almacenamiento](storage_cells.md) en un
<ItemLink id="cell_workbench" />. Dividen la celda en secciones del mismo tamaño según aquello para lo que esté
[particionada](cell_workbench.md). Esto evita que un solo tipo de objeto llene la celda por completo.

<RecipeFor id="equal_distribution_card" />

## Tarjeta de energía

<ItemImage id="energy_card" scale="2" />

Las tarjetas de energía añaden más almacenamiento de energía a ciertas herramientas, como las terminales portátiles, y
hacen más eficientes las <ItemLink id="vibration_chamber" />.

<RecipeFor id="energy_card" />
