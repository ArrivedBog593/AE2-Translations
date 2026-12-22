---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Celdas de almacenamiento
  icon: item_storage_cell_1k
  position: 410
categories:
- tools
item_ids:
- ae2:item_cell_housing
- ae2:fluid_cell_housing
- ae2:cell_component_1k
- ae2:cell_component_4k
- ae2:cell_component_16k
- ae2:cell_component_64k
- ae2:cell_component_256k
- ae2:item_storage_cell_1k
- ae2:item_storage_cell_4k
- ae2:item_storage_cell_16k
- ae2:item_storage_cell_64k
- ae2:item_storage_cell_256k
- ae2:fluid_storage_cell_1k
- ae2:fluid_storage_cell_4k
- ae2:fluid_storage_cell_16k
- ae2:fluid_storage_cell_64k
- ae2:fluid_storage_cell_256k
---

# Celdas de almacenamiento

<Column>
  <Row>
    <ItemImage id="item_storage_cell_1k" scale="4" />

    <ItemImage id="item_storage_cell_4k" scale="4" />

    <ItemImage id="item_storage_cell_16k" scale="4" />

    <ItemImage id="item_storage_cell_64k" scale="4" />

    <ItemImage id="item_storage_cell_256k" scale="4" />
  </Row>

  <Row>
    <ItemImage id="fluid_storage_cell_1k" scale="4" />

    <ItemImage id="fluid_storage_cell_4k" scale="4" />

    <ItemImage id="fluid_storage_cell_16k" scale="4" />

    <ItemImage id="fluid_storage_cell_64k" scale="4" />

    <ItemImage id="fluid_storage_cell_256k" scale="4" />
  </Row>
</Column>

Las celdas de almacenamiento son uno de los métodos principales de almacenamiento de Applied Energistics. Van en las
<ItemLink id="drive" /> o en los <ItemLink id="me_chest" />.

Consulta [Bytes y tipos](../ae2-mechanics/bytes-and-types.md) para ver una explicación de sus capacidades en bytes y
tipos.

Las celdas se pueden desmontar para recuperar el componente de almacenamiento y la carcasa: primero vacía la celda, y
luego haz Shift + clic derecho con ella en la mano.

<Row>
    <Recipe id="upgrade/item_storage_cell_1k_to_4k" />

    Puedes mejorar las celdas de almacenamiento a niveles superiores combinándolas con componentes de almacenamiento de
    mayor nivel en una cuadrícula de fabricación. Conservarán su contenido, y se te devolverá el componente de menor
    nivel.
</Row>

## Capacidad de almacenamiento según el número de tipos

El [coste inicial de los tipos](../ae2-mechanics/bytes-and-types.md) hace que una celda con 1 tipo pueda guardar 2 veces
más que una celda con los 63 tipos en uso.

| Celda | Capacidad total de la celda con 1 tipo en uso | Capacidad total de la celda con 63 tipos en uso |
| ---------------------------------------- | ----------------------------------------: | ------------------------------------------: |
| <ItemLink id="item_storage_cell_1k" /> | 8,128 | 4,160 |
| <ItemLink id="item_storage_cell_4k" /> | 32,512 | 16,640 |
| <ItemLink id="item_storage_cell_16k" /> | 130,048 | 66,560 |
| <ItemLink id="item_storage_cell_64k" /> | 520,192 | 266,240 |
| <ItemLink id="item_storage_cell_256k" /> | 2,080,768 | 1,064,960 |


## Particionado

Las celdas pueden tener un filtro para que solo acepten ciertos objetos, igual que los <ItemLink id="storage_bus" />.
Esto se hace en un <ItemLink id="cell_workbench" />.

Puedes arrastrar objetos a las ranuras desde JEI/REI aunque no tengas ninguno.

## Mejoras

Las celdas de almacenamiento admiten las siguientes [mejoras](upgrade_cards.md), que se insertan en un
<ItemLink id="cell_workbench" />:

*   <ItemLink id="fuzzy_card" /> (no disponible en las celdas de fluidos): permite particionar la celda por nivel de
    daño y/o ignorar el NBT de los objetos
*   <ItemLink id="inverter_card" />: cambia el filtro de lista blanca a lista negra
*   <ItemLink id="equal_distribution_card" />: asigna a cada tipo la misma cantidad de bytes de la celda, para que un
    solo tipo no pueda llenarla entera
*   <ItemLink id="void_card" />: destruye los objetos que se insertan si la celda está llena (o el espacio asignado a
    ese tipo concreto, si hay una tarjeta de distribución equitativa); es útil para evitar que las granjas se atasquen.
    ¡Asegúrate de particionarla!
*   Las celdas portátiles admiten <ItemLink id="energy_card" /> para aumentar la capacidad de su batería

## Coloreado

Las celdas portátiles de objetos y de fluidos se pueden colorear como la armadura de cuero, fabricándolas junto con
tintes.

# Carcasas

Las celdas se pueden hacer con un componente de almacenamiento y una carcasa, o con la receta de la carcasa alrededor de
un componente de almacenamiento:

<Row>
  <Recipe id="network/cells/item_storage_cell_1k" />

  <Recipe id="network/cells/item_storage_cell_1k_storage" />
</Row>

Las carcasas solas se fabrican así:

<Row>
  <RecipeFor id="item_cell_housing" />

  <RecipeFor id="fluid_cell_housing" />
</Row>

# Componentes de almacenamiento

Los componentes de almacenamiento son el núcleo de todas las celdas de AE2, y determinan su capacidad. Cada nivel
multiplica la capacidad por 4 y cuesta 3 del nivel anterior.

<Column>
  <Row>
    <RecipeFor id="cell_component_1k" />

    <RecipeFor id="cell_component_4k" />

    <RecipeFor id="cell_component_16k" />
  </Row>

  <Row>
    <RecipeFor id="cell_component_64k" />

    <RecipeFor id="cell_component_256k" />
  </Row>
</Column>

# Celdas de almacenamiento de objetos

Las celdas de almacenamiento de objetos pueden contener hasta 63 tipos distintos de objetos, y están disponibles en
todas las capacidades habituales.

<Column>
  <Row>
    <Recipe id="network/cells/item_storage_cell_1k_storage" />

    <Recipe id="network/cells/item_storage_cell_4k_storage" />

    <Recipe id="network/cells/item_storage_cell_16k_storage" />
  </Row>

  <Row>
    <Recipe id="network/cells/item_storage_cell_64k_storage" />

    <Recipe id="network/cells/item_storage_cell_256k_storage" />
  </Row>
</Column>

## Almacenamiento de objetos portátil

Actúan como un diminuto <ItemLink id="me_chest" /> en tu bolsillo, o como una especie de mochila. Se pueden cargar en
un <ItemLink id="charger" />

A diferencia de las celdas de almacenamiento normales, en estas la capacidad de tipos *disminuye* a medida que aumenta
la de bytes, y tienen la mitad de la capacidad total en bytes.

Además de las tarjetas de mejora que admiten todas las celdas, estas también admiten <ItemLink id="energy_card" /> para
mejorar su batería interna.

<Column>
  <Row>
    <RecipeFor id="portable_item_cell_1k" />

    <RecipeFor id="portable_item_cell_4k" />

    <RecipeFor id="portable_item_cell_16k" />
  </Row>

  <Row>
    <RecipeFor id="portable_item_cell_64k" />

    <RecipeFor id="portable_item_cell_256k" />
  </Row>
</Column>

# Celdas de almacenamiento de fluidos

Las celdas de almacenamiento de fluidos pueden contener hasta 5 tipos distintos de fluidos, y están disponibles en todas
las capacidades habituales.

<Column>
  <Row>
    <Recipe id="network/cells/fluid_storage_cell_1k_storage" />

    <Recipe id="network/cells/fluid_storage_cell_4k_storage" />

    <Recipe id="network/cells/fluid_storage_cell_16k_storage" />
  </Row>

  <Row>
    <Recipe id="network/cells/fluid_storage_cell_64k_storage" />

    <Recipe id="network/cells/fluid_storage_cell_256k_storage" />
  </Row>
</Column>

## Almacenamiento de fluidos portátil

Actúan como un diminuto <ItemLink id="me_chest" /> en tu bolsillo, o como una especie de mochila. Se pueden cargar en
un <ItemLink id="charger" />

A diferencia de las celdas de almacenamiento normales, en estas la capacidad de tipos *disminuye* a medida que aumenta
la de bytes, y tienen la mitad de la capacidad total en bytes.

Además de las tarjetas de mejora que admiten todas las celdas, estas también admiten <ItemLink id="energy_card" /> para
mejorar su batería interna.

<Column>
  <Row>
    <RecipeFor id="portable_fluid_cell_1k" />

    <RecipeFor id="portable_fluid_cell_4k" />

    <RecipeFor id="portable_fluid_cell_16k" />
  </Row>

  <Row>
    <RecipeFor id="portable_fluid_cell_64k" />

    <RecipeFor id="portable_fluid_cell_256k" />
  </Row>
</Column>

# Celda de almacenamiento creativa

<Row>
  <ItemImage id="creative_storage_cell" scale="2" />
</Row>

Las celdas creativas **no dan almacenamiento infinito**. En su lugar, actúan como fuentes y sumideros infinitos del
objeto o fluido para el que las [particiones](cell_workbench.md).
