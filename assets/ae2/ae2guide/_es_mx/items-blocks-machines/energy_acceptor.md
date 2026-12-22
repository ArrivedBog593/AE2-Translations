---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Aceptador de energía
  icon: energy_acceptor
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:energy_acceptor
---

# El aceptador de energía

<Row gap="20">
<BlockImage id="energy_acceptor" scale="8" /> 

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/cable_energy_acceptor.snbt" />
</GameScene>
</Row>

El aceptador de energía convierte formas comunes de energía de otros mods tecnológicos en la forma interna de
[energía](../ae2-mechanics/energy.md) de AE2, AE. Aunque el <ItemLink id="controller" /> también puede hacerlo, las
caras del controlador son valiosas, así que a menudo es mejor usar un aceptador de energía.

Las proporciones de conversión de Forge Energy y TechReborn Energy son:

*   2 FE = 1 AE (Forge)
*   1 E = 2 AE (Fabric)

La velocidad de conversión depende por completo de cuánta AE puede almacenar tu red, por motivos que se explican en
[esta página](../ae2-mechanics/energy.md).

## Variantes

Los aceptadores de energía tienen 2 variantes: normal y plana/[subparte](../ae2-mechanics/cable-subparts.md). Esto te
permite hacer algunos montajes más compactos.

Los aceptadores de energía se pueden cambiar entre normal y plano en una cuadrícula de fabricación.

## Receta

<RecipeFor id="energy_acceptor" />

<RecipeFor id="cable_energy_acceptor" />