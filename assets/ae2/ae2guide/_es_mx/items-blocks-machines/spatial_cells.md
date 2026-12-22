---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Celdas espaciales
  icon: spatial_storage_cell_128
  position: 410
categories:
- tools
item_ids:
- ae2:spatial_storage_cell_2
- ae2:spatial_storage_cell_16
- ae2:spatial_storage_cell_128
- ae2:spatial_cell_component_2
- ae2:spatial_cell_component_16
- ae2:spatial_cell_component_128
---

# Celdas de almacenamiento espacial

  <Row>
    <ItemImage id="spatial_storage_cell_2" scale="4" />

    <ItemImage id="spatial_storage_cell_16" scale="4" />

    <ItemImage id="spatial_storage_cell_128" scale="4" />
  </Row>

Las celdas de almacenamiento espacial se usan para [almacenar volúmenes físicos de
espacio](../ae2-mechanics/spatial-io.md). Se usan en un <ItemLink id="spatial_io_port" />.

A diferencia de las [celdas de almacenamiento](../items-blocks-machines/storage_cells.md), las celdas espaciales no se
pueden reformatear.

De nuevo, **NO PUEDES REINICIAR, REFORMATEAR NI CAMBIAR EL TAMAÑO DE UNA CELDA ESPACIAL DESPUÉS DE USARLA.** Haz una
celda nueva si quieres usar otras dimensiones.


## Recetas

  <Row>
    <Recipe id="network/cells/spatial_storage_cell_2_cubed_storage" />

    <Recipe id="network/cells/spatial_storage_cell_16_cubed_storage" />

    <Recipe id="network/cells/spatial_storage_cell_128_cubed_storage" />
  </Row>

# Carcasas

Las celdas se pueden hacer con un componente espacial y una carcasa, o con la receta de la carcasa alrededor de un
componente espacial:

<Row>
  <Recipe id="network/cells/spatial_storage_cell_2_cubed" />

  <Recipe id="network/cells/spatial_storage_cell_2_cubed_storage" />
</Row>

Las carcasas solas se fabrican así:

  <RecipeFor id="item_cell_housing" />

# Componentes espaciales

Los componentes espaciales son el núcleo de las celdas de almacenamiento espacial. Cada nivel multiplica por 8 las
dimensiones del volumen que se puede almacenar.

  <Row>
    <RecipeFor id="spatial_cell_component_2" />

    <RecipeFor id="spatial_cell_component_16" />

    <RecipeFor id="spatial_cell_component_128" />
  </Row>