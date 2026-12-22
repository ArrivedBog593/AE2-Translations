---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Cañón de materia
  icon: matter_cannon
  position: 410
categories:
- tools
item_ids:
- ae2:matter_cannon
---

# El cañón de materia

<ItemImage id="matter_cannon" scale="4" />

El cañón de materia es un cañón de riel portátil que puede disparar objetos pequeños como proyectiles, por ejemplo
<ItemLink id="matter_ball" /> y pepitas de metal. El daño depende del objeto que se dispara: los objetos "pesados", como
las pepitas de oro (10 de daño), hacen más daño que los ligeros, como las bolas de materia (2 de daño). Consume una
energía base de 1600 AE por disparo.

Cuando la opción de configuración "matterCannonBlockDamage" es true, el cañón rompe bloques según su dureza y el daño de
la munición.

Su energía se puede recargar en un <ItemLink id="charger" />.

Los cañones de materia actúan como [celdas de almacenamiento](storage_cells.md), y la forma más fácil de llenar su
cargador de munición es meter el cañón en la ranura de la celda de almacenamiento de un <ItemLink id="me_chest" />

## Mejoras

Los cañones de materia admiten las siguientes [mejoras](upgrade_cards.md), que se insertan en un
<ItemLink id="cell_workbench" />:

*   <ItemLink id="fuzzy_card" />: permite particionar la celda por nivel de daño y/o ignorar el NBT de los objetos
*   <ItemLink id="inverter_card" />: cambia el filtro de lista blanca a lista negra
*   <ItemLink id="speed_card" />: aumenta la energía que se usa en cada disparo, y así dispara con más potencia.
*   <ItemLink id="void_card" />: destruye los objetos que se insertan si la celda está llena. ¡Asegúrate de
    particionarla!
*   <ItemLink id="energy_card" />: aumenta la capacidad de la batería

## Receta

<RecipeFor id="matter_cannon" />
