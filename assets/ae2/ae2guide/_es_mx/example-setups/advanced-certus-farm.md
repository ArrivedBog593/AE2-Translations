---
navigation:
  parent: example-setups/example-setups-index.md
  title: Granja de certus avanzada
  icon: certus_quartz_crystal
  position: 120
---

# Granja de certus avanzada

Básicamente es la [granja de certus semiautomática](semiauto-certus-farm.md), pero totalmente integrada en tu sistema
ME.

En vez de tener una gran reserva de bloques de brotador y renovarlos a mano de vez en cuando, este montaje usa la
[automatización del cargador](charger-automation.md) y la [automatización de arrojar al
agua](throw-in-water-automation.md) para hacerlo automáticamente.

Consulta [Crecimiento de certus](../ae2-mechanics/certus-growth.md) para ver las velocidades estimadas.

**ES UN MONTAJE COMPLEJO, CON COSAS ESCONDIDAS DETRÁS DE OTRAS: GÍRALO PARA VERLO DESDE TODOS LOS ÁNGULOS**

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/advanced_certus_farm.snbt" />

  <BoxAnnotation color="#ddaaaa" min="3.7 2 1" max="4 3 2">
        (1) Plano de aniquilación n.º 1: no tiene interfaz gráfica que configurar, pero se puede encantar con Fortuna.
  </BoxAnnotation>

  <BoxAnnotation color="#ddaaaa" min="2 2 1.7" max="3 3 2">
        (2) Bus de almacenamiento n.º 1: con filtro de cristal de cuarzo certus.
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

  <DiamondAnnotation pos="3 2.5 1.5" color="#ff0000">
    Subred que rompe racimos
  </DiamondAnnotation>

  <BoxAnnotation color="#aaddaa" min="3.7 1 1" max="4 2 2">
        (3) Plano de aniquilación n.º 2: no tiene interfaz gráfica que configurar, pero está encantado con Toque de
        seda.
  </BoxAnnotation>

  <BoxAnnotation color="#aaddaa" min="2 1 1.7" max="3 2 2">
        (4) Bus de almacenamiento n.º 2: con filtro de bloque de cuarzo certus.
        <BlockImage id="quartz_block" scale="2" />
  </BoxAnnotation>

  <DiamondAnnotation pos="3 1.5 1.5" color="#00ff00">
    Subred que rompe bloques de certus
  </DiamondAnnotation>

  <BoxAnnotation color="#ffddaa" min="4 0.7 1" max="5 1 2">
        (5) Plano de formación: con su configuración por defecto.
  </BoxAnnotation>

  <BoxAnnotation color="#ffddaa" min="2 0.7 2" max="3 1 3">
        (6) Bus de importación: con filtro de brotador de cuarzo certus defectuoso.
        <BlockImage id="flawed_budding_quartz" scale="2" />
  </BoxAnnotation>

  <DiamondAnnotation pos="3 0.5 1.5" color="#ddcc00">
    Subred que coloca bloques de brotador
  </DiamondAnnotation>

  <BoxAnnotation color="#aaaadd" min="1.7 2 2" max="2 3 3">
        (7) Bus de almacenamiento n.º 3: con filtro de cristal de cuarzo certus. Tiene mayor prioridad que tu
        almacenamiento principal.
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#aaaadd" min="2 1 2" max="3 2 3">
        (8) Interfaz: configurada para mantener 1 brotador de cuarzo certus defectuoso; tiene una tarjeta de
        fabricación.
        <Row><BlockImage id="flawed_budding_quartz" scale="2" /> <ItemImage id="crafting_card" scale="2" /></Row>
  </BoxAnnotation>

<DiamondAnnotation pos="1.5 0.5 0" color="#00ff00">
        A la red principal, la automatización del cargador y la automatización de arrojar al agua
        <Row>
        <GameScene zoom="3" background="transparent">
          <ImportStructure src="../assets/assemblies/charger_automation.snbt" />
          <IsometricCamera yaw="195" pitch="30" />
        </GameScene>
        <GameScene zoom="3" background="transparent">
          <ImportStructure src="../assets/assemblies/throw_in_water.snbt" />
          <IsometricCamera yaw="195" pitch="30" />
        </GameScene>
        </Row>
    </DiamondAnnotation>

  <IsometricCamera yaw="165" pitch="5" />
</GameScene>

## Configuraciones

### Parte que rompe racimos:

* El primer <ItemLink id="annihilation_plane" /> (1) no tiene interfaz gráfica y no se puede configurar, pero se puede
  encantar con Fortuna.
* El primer <ItemLink id="storage_bus" /> (2) tiene un filtro de <ItemLink id="certus_quartz_crystal" />.

### Parte que rompe bloques de certus:

* El segundo <ItemLink id="annihilation_plane" /> (3) no tiene interfaz gráfica y no se puede configurar, pero debe
  estar encantado con Toque de seda.
* El segundo <ItemLink id="storage_bus" /> (4) tiene un filtro de <ItemLink id="quartz_block" />.

### Parte que coloca bloques de brotador:

* El <ItemLink id="formation_plane" /> (5) tiene su configuración por defecto.
* El <ItemLink id="import_bus" /> (6) tiene un filtro de <ItemLink id="flawed_budding_quartz" />.

### En la red principal:

* El tercer <ItemLink id="storage_bus" /> (7) tiene un filtro de <ItemLink id="certus_quartz_crystal" />, y su
  [prioridad](../ae2-mechanics/import-export-storage.md#prioridad-de-almacenamiento) es mayor que la de tu
  almacenamiento principal.
* La <ItemLink id="interface" /> (8) está configurada para mantener 1 brotador de cuarzo certus defectuoso, y tiene una
  <ItemLink id="crafting_card" />.

## Cómo funciona

### Parte que rompe racimos:

La subred que rompe racimos funciona de forma muy parecida a la subred de la [granja de certus
simple](simple-certus-farm.md).

1. El <ItemLink id="annihilation_plane" /> intenta romper lo que tiene delante, pero solo puede romper
   <ItemLink id="quartz_cluster" />, porque el único almacenamiento de la subred es el <ItemLink id="storage_bus" />,
   con filtro de <ItemLink id="certus_quartz_crystal" />.
2. El <ItemLink id="storage_bus" /> guarda los cristales de cuarzo certus en el barril.

### La parte que rompe bloques de certus

La subred que rompe bloques de certus sirve para romper el bloque de brotador agotado cuando se convierte en un simple
<ItemLink id="quartz_block" />. Funciona de forma parecida a la que rompe racimos.

1. El <ItemLink id="annihilation_plane" /> intenta romper lo que tiene delante, pero solo puede romper
   <ItemLink id="quartz_block" />, porque el único almacenamiento de la subred es el <ItemLink id="storage_bus" />, con
   filtro de <ItemLink id="quartz_block" />. El plano necesita Toque de seda para que el bloque de brotador no se
   degrade al romperlo, y así el plano no lo rompa antes de tiempo.
2. El <ItemLink id="storage_bus" /> guarda el bloque de cuarzo certus en la <ItemLink id="interface" />, para que la
   [automatización de arrojar al agua](throw-in-water-automation.md) lo use para hacer un nuevo
   <ItemLink id="flawed_budding_quartz" />.

### La parte que coloca bloques de brotador

La subred que coloca bloques de brotador sirve para colocar un nuevo <ItemLink id="flawed_budding_quartz" /> cuando la
otra subred rompe el agotado.

1. El <ItemLink id="import_bus" /> importa un bloque de brotador de la <ItemLink id="interface" /> al [almacenamiento de
   red](../ae2-mechanics/import-export-storage.md)
2. El único almacenamiento de la subred es el <ItemLink id="formation_plane" />, que coloca el bloque de brotador.

### La red principal

* El <ItemLink id="storage_bus" /> da a la red principal (y también a la [automatización del
  cargador](charger-automation.md)) acceso a todos los cristales de cuarzo certus del barril. Tiene una
  [prioridad](../ae2-mechanics/import-export-storage.md#prioridad-de-almacenamiento) alta para que los cristales vuelvan
  preferentemente al barril en vez de a tu almacenamiento principal.
* La <ItemLink id="interface" /> da a la subred que coloca bloques de brotador acceso a un
  <ItemLink id="flawed_budding_quartz" />, y da a la subred que rompe bloques de certus una forma de devolver los
  bloques agotados a la red principal. La <ItemLink id="crafting_card" /> permite que la interfaz solicite nuevos
  bloques de brotador a la [fabricación automática](../ae2-mechanics/autocrafting.md) de la red principal.