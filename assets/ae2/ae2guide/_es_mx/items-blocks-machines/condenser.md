---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Condensador de materia
  icon: condenser
  position: 310
categories:
- machines
item_ids:
- ae2:condenser
---

# El condensador de materia

<BlockImage id="condenser" scale="8" />

El condensador de materia se puede usar como cubo de basura o para crear <ItemLink id="matter_ball" /> y
[singularidades](singularities.md). Acepta cualquier objeto, fluido, etc. que se pueda guardar en una celda de
almacenamiento.

## Ajustes/recetas

*   En el modo de cubo de basura, el condensador de materia simplemente destruye todo lo que entra
*   En el modo de bolas de materia, el condensador hace <ItemLink id="matter_ball" /> con lo que le metas. Este modo
    requiere poner un componente de almacenamiento en la ranura superior del condensador. Cada bola de materia necesita
    256 objetos o cubetas, así que un <ItemLink id="cell_component_1k" /> (que da 8192 bits de capacidad) es más que
    suficiente.
*   En el modo de singularidades, el condensador hace [singularidades](singularities.md) con lo que le metas. Este modo
    requiere poner un componente de almacenamiento en la ranura superior del condensador. Cada singularidad necesita
    256,000 objetos o cubetas, así que un <ItemLink id="cell_component_64k" /> (que da 524,288 bits de capacidad) es más
    que suficiente.

Ten en cuenta que, en los dos últimos modos, que producen algún recurso, el condensador de materia *sí puede* atascarse,
y no aceptará nada más si tanto la reserva de energía como la de objetos de salida están completamente llenas.

## Receta

<RecipeFor id="condenser" />
