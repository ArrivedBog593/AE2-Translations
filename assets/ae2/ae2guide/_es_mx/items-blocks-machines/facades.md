---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Fachadas
  icon: facade
  icon_components:
    "ae2:facade_item": "minecraft:stone"
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:facade
---

# Fachadas

Las fachadas sirven para que tu base se vea más limpia. Pueden cubrir ambos tamaños de cable, y se pueden hacer con
muchos tipos de bloques.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/facades_1.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Pueden cubrir todos los lados de un cable, pero dejan que las [subpartes](../ae2-mechanics/cable-subparts.md) y las
conexiones de los cables sobresalgan a través de ellas.

<GameScene zoom="6"  interactive={true}>
  <ImportStructure src="../assets/assemblies/facades_2.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Úsalas con ingenio para mejorar la estética de tu base o para hacer bloques con texturas diferentes en cada lado.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/facades_3.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Ocultar las fachadas

Las fachadas se ocultan mientras sostienes una <a href="network_tool.md">herramienta de red</a> en cualquiera de las
manos.

Puedes interactuar con los bloques que hay detrás de las fachadas ocultas sin tener que quitarlas primero.

## Receta

Pon el bloque cuya textura quieras en el centro de 4 <ItemLink id="cable_anchor" />.

![Receta de fachada](../assets/diagrams/facade_recipe.png)
