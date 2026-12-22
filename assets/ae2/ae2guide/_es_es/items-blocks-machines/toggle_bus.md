---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Bus de conmutación
  icon: toggle_bus
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:toggle_bus
- ae2:inverted_toggle_bus
---

# El bus de conmutación

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/assemblies/toggle_bus.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

Un bus que funciona de forma parecida al <ItemLink id="fluix_glass_cable" /> u otros cables, pero cuya conexión se puede
activar y desactivar con redstone. Esto te permite aislar una sección de una [red
ME](../ae2-mechanics/me-network-connections.md).

Cuando recibe una señal de redstone, esta parte activa la conexión; el <ItemLink id="inverted_toggle_bus" /> hace lo
contrario y la desactiva.

Ten en cuenta que activarlos o desactivarlos puede hacer que la red se reinicie y recalcule los dispositivos conectados.

Son [subpartes de cable](../ae2-mechanics/cable-subparts.md).

## Recetas

<RecipeFor id="toggle_bus" />

<RecipeFor id="inverted_toggle_bus" />
