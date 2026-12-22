---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Puente cuántico
  icon: quantum_ring
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:quantum_link
- ae2:quantum_ring
---

# El puente de red cuántico

![Un puente de red cuántico formado](../assets/diagrams/quantum_bridge_demonstration.png)

Los puentes de red cuánticos pueden extender una [red](../ae2-mechanics/me-network-connections.md) a distancias
infinitas e incluso entre dimensiones. Pueden transportar 32 canales en total (sin importar cómo se conecten los cables
a cada cara) y, en esencia, actúan como un [cable denso](cables.md#cable-denso) inalámbrico.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/quantum_bridge_internal_structure_1.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/quantum_bridge_internal_structure_2.snbt" />

  <BoxAnnotation color="#33dd33" min="1 1 1" max="6 2 3">
        Un cable imaginario entre los dos extremos
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Ten en cuenta que **el juego debe tener cargados ambos lados**, así que debes usar un <ItemLink id="spatial_anchor" /> u
otro cargador de chunks si los 2 lados están muy alejados.

# Anillo cuántico

<BlockImage id="quantum_ring" scale="8" />

Con ocho de estos bloques colocados alrededor de una <ItemLink id="quantum_link" /> se crea un puente de red cuántico.
Solo los 4 bloques de <ItemLink id="quantum_ring" /> adyacentes a la <ItemLink id="quantum_link" /> aceptan conexiones
de red; los 4 de las esquinas no se conectan a los cables.

## Receta

<RecipeFor id="quantum_ring" />

# Cámara de enlace cuántico

<BlockImage id="quantum_link" scale="8" />

Con uno de estos bloques rodeado por un <ItemLink id="quantum_ring" /> se crea un puente de red cuántico. Este bloque no
se conecta a ningún cable, y solo cuenta como parte de la red cuando el puente está completo.

En el inventario de este bloque solo cabe una <ItemLink id="quantum_entangled_singularity" />, y la automatización puede
acceder a él.

## Receta

<RecipeFor id="quantum_link" />
