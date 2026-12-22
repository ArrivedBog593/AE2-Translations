---
navigation:
  parent: example-setups/example-setups-index.md
  title: Granja de certus simple
  icon: certus_quartz_crystal
  position: 110
---

# Granja de certus simple

Como se menciona en [Crecimiento de certus](../ae2-mechanics/certus-growth.md), para automatizar la cosecha de
<ItemLink id="certus_quartz_crystal" /> se usan <ItemLink id="annihilation_plane" /> y <ItemLink id="storage_bus" />.
Los <ItemLink id="growth_accelerator" /> aceleran enormemente el crecimiento de los brotes de cuarzo certus, y luego los
planos rompen el <ItemLink id="quartz_cluster" /> completamente crecido. Para filtrarlos se aprovecha la sospechosamente
afortunada característica de que los brotes de certus sin madurar sueltan <ItemLink id="certus_quartz_dust" /> en vez de
no soltar nada.

Esta granja es totalmente automática con <ItemLink id="flawless_budding_quartz" />, pero con brotador de cuarzo certus
defectuoso, astillado o dañado tendrás que reemplazar el bloque de brotador a mano. O automáticamente, como se describe
en [Granja de certus semiautomática](semiauto-certus-farm.md) y [Granja de certus avanzada](advanced-certus-farm.md).

Consulta [Crecimiento de certus](../ae2-mechanics/certus-growth.md) para ver las velocidades estimadas.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/simple_certus_farm.snbt" />

  <BoxAnnotation color="#dddddd" min="3.7 1 1" max="4 2 2">
        (1) Plano de aniquilación: no tiene interfaz gráfica que configurar, pero se puede encantar con Fortuna.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3 1 1" max="3.3 2 2">
        (2) Bus de almacenamiento n.º 1: con filtro de cristal de cuarzo certus.
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3 1 .7" max="2 2 1">
        (3) Bus de almacenamiento n.º 2: con filtro de cristal de cuarzo certus. Tiene mayor prioridad que el
        almacenamiento principal.
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

<DiamondAnnotation pos="1 0.5 0.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configuraciones

* El primer <ItemLink id="annihilation_plane" /> (1) no tiene interfaz gráfica y no se puede configurar, pero se puede
  encantar con Fortuna.
* El primer <ItemLink id="storage_bus" /> (2) tiene un filtro de <ItemLink id="certus_quartz_crystal" />.
* El segundo <ItemLink id="storage_bus" /> (3) tiene un filtro de <ItemLink id="certus_quartz_crystal" />, y su
  [prioridad](../ae2-mechanics/import-export-storage.md#prioridad-de-almacenamiento) es mayor que la del almacenamiento
  principal.

## Cómo funciona

1. El <ItemLink id="annihilation_plane" /> intenta romper lo que tiene delante, pero solo puede romper
   <ItemLink id="quartz_cluster" />, porque el único almacenamiento de la subred es el <ItemLink id="storage_bus" />,
   con filtro de <ItemLink id="certus_quartz_crystal" />.
4. El primer <ItemLink id="storage_bus" /> guarda los cristales de cuarzo certus en el barril.
5. El segundo <ItemLink id="storage_bus" /> da a la red principal acceso a todos los cristales de cuarzo certus del
   barril. Tiene una [prioridad](../ae2-mechanics/import-export-storage.md#prioridad-de-almacenamiento) alta para que
   los cristales vuelvan preferentemente al barril en vez de a tu almacenamiento principal.
