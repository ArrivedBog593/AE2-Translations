---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Celdas de energía
  icon: energy_cell
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:energy_cell
- ae2:dense_energy_cell
- ae2:creative_energy_cell
---

# Celdas de energía

<Row gap="20">
  <BlockImage id="energy_cell" scale="8" p:fullness="4" />

  <BlockImage id="dense_energy_cell" scale="8" p:fullness="4" />

  <BlockImage id="creative_energy_cell" scale="8" />
</Row>

Las celdas de energía dan a una red más almacenamiento de [energía](../ae2-mechanics/energy.md). Tener cierta reserva de
energía ayuda a suavizar los picos de consumo al insertar o extraer grandes cantidades de objetos, y un almacenamiento
mayor permite que la red funcione mientras no se genera energía (como de noche con paneles solares) o que soporte el
enorme consumo instantáneo del [almacenamiento espacial](../ae2-mechanics/spatial-io.md).

## Barras de llenado

<Row>
<BlockImage id="energy_cell" scale="4" p:fullness="0" />
<BlockImage id="energy_cell" scale="4" p:fullness="1" />
<BlockImage id="energy_cell" scale="4" p:fullness="2" />
<BlockImage id="energy_cell" scale="4" p:fullness="3" />
<BlockImage id="energy_cell" scale="4" p:fullness="4" />
</Row>

Las barras del lateral de una celda indican cuánta energía tiene.

*   0 con menos del 25% de carga
*   1 entre el 25% y el 50% de carga
*   2 entre el 50% y el 75% de carga
*   3 entre el 75% y el 99% de carga
*   4 con más del 99% de carga

## Tipos de celda

*   La <ItemLink id="energy_cell" /> puede almacenar 200k AE, y una sola debería bastar en la mayoría de los casos para
    soportar con holgura los picos del uso normal de la red.
*   La <ItemLink id="dense_energy_cell" /> puede almacenar 1.6M AE, y es para cuando quieres que una red funcione con
    energía almacenada, o para soportar el enorme consumo instantáneo de los montajes grandes de [almacenamiento
    espacial](../ae2-mechanics/spatial-io.md).
*   La <ItemLink id="creative_energy_cell" /> es un objeto del modo creativo para hacer pruebas, que da un PODEEEER
    ILIMITADO o algo así.

## Recetas

<Row>
  <RecipeFor id="energy_cell" />

  <RecipeFor id="dense_energy_cell" />
</Row>
