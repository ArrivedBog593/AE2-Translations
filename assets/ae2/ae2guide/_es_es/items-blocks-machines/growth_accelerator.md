---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Acelerador de crecimiento
  icon: growth_accelerator
  position: 310
categories:
- machines
item_ids:
- ae2:growth_accelerator
---

# El acelerador de crecimiento

<BlockImage id="growth_accelerator" p:powered="true" scale="8"/>

El acelerador de crecimiento acelera enormemente [el crecimiento](../ae2-mechanics/certus-growth.md) del certus o la
amatista cuando se coloca junto al bloque de brotador.

Curiosamente, *también* puede acelerar el crecimiento de varias plantas.

Lo hace aplicando "ticks aleatorios" a los bloques adyacentes, además de los que ocurren de forma natural. En teoría,
esto significa que 1 acelerador debería hacer que las cosas crezcan unas 90 veces más rápido de lo normal, y el efecto
se acumula sumándose.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/growth_accelerator.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

La energía puede llegar por arriba o por abajo, con los [cables](cables.md) de AE2 o con cables eléctricos de otros
mods. Acepta tanto la energía de AE2 (AE) como Forge Energy (FE).

Para alimentarlo a mano, coloca una <ItemLink id="crank" /> arriba o abajo y haz clic derecho en ella.

La parte de arriba y la de abajo se reconocen por sus adornos rosas de fluix.

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/accelerator_connections.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Receta

<RecipeFor id="growth_accelerator" />
