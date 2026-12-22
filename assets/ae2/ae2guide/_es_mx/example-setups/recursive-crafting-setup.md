---
navigation:
  parent: example-setups/example-setups-index.md
  title: Fabricación recursiva
  icon: minecraft:netherite_upgrade_smithing_template
---

# Un montaje de fabricación recursiva

Como se explica en [Fabricación automática](../ae2-mechanics/autocrafting.md), el algoritmo que planifica la fabricación
automática no puede manejar recetas en las que el resultado principal es uno de los ingredientes. Por ejemplo, no puede
encargarse de clonar <ItemLink id="minecraft:netherite_upgrade_smithing_template" />.

Una solución es aprovechar que un <ItemLink id="level_emitter" /> puede hacerse pasar por un
[patrón](../items-blocks-machines/patterns.md).

Con él se activa un pequeño montaje que realiza la fabricación constantemente. En este caso veremos un montaje para
clonar <ItemLink id="minecraft:netherite_upgrade_smithing_template" />.

<RecipeFor id="minecraft:netherite_upgrade_smithing_template" />

***

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/recursive_recipe_setup.snbt" />

  <BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
        (1) Interfaz: configurada para almacenar los ingredientes adicionales necesarios: diamante y netherrack.
        <Row><ItemImage id="minecraft:diamond" scale="2" /> <ItemImage id="minecraft:netherrack" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.3 1 0.3" max="2.7 1.3 0.7">
        (2) Emisor de nivel: configurado con "plantilla de herrería de netherita", en "Emitir redstone para fabricar el
        objeto".
        <Row><ItemImage id="minecraft:netherite_upgrade_smithing_template" scale="2" /> <ItemImage id="crafting_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 0 0" max="2.3 1 1">
        (3) Bus de importación n.º 1: con filtro de los objetos que almacena la interfaz. Tiene una tarjeta de redstone.
        El modo de redstone está en "Activo con señal".
        <Row>
        <ItemImage id="minecraft:diamond" scale="2" />
        <ItemImage id="minecraft:netherrack" scale="2" />
        <ItemImage id="redstone_card" scale="2" />
        </Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3 1 1" max="4 1.3 2">
        (4) Bus de almacenamiento n.º 1: con mayor prioridad que el otro bus de almacenamiento. MUY IMPORTANTE.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3 0 1" max="4 1 2">
        (5) Ensamblador molecular: contiene el patrón para duplicar una plantilla de herrería.

        ![Patrón](../assets/diagrams/smithing_template_pattern_small.png)

        También tiene ya una plantilla de herrería que insertas a mano al construirlo por primera vez.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 0 1" max="3 1 2">
        (6) Bus de importación n.º 2: con su configuración por defecto.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 0 1" max="2 1 1.3">
        (7) Bus de almacenamiento n.º 2: con filtro de "plantilla de herrería de netherita". Tiene menor prioridad que
        el otro bus de almacenamiento.
        <ItemImage id="minecraft:netherite_upgrade_smithing_template" scale="2" />
  </BoxAnnotation>

<DiamondAnnotation pos="0 0.5 0.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="15" pitch="30" />
</GameScene>

## Configuraciones

* La <ItemLink id="interface" /> (1) está configurada para almacenar los ingredientes adicionales necesarios: diamante y
  netherrack.
* El <ItemLink id="level_emitter" /> (2) está configurado con "plantilla de herrería de netherita", en "Emitir redstone
  para fabricar el objeto".
* El primer <ItemLink id="import_bus" /> (3) tiene un filtro de los objetos que almacena la interfaz. Tiene una tarjeta
  de redstone. El modo de redstone está en "Activo con señal".
* El primer <ItemLink id="storage_bus" /> (4) tiene *mayor*
  [prioridad](../ae2-mechanics/import-export-storage.md#prioridad-de-almacenamiento) que el segundo bus de
  almacenamiento.
* El <ItemLink id="molecular_assembler" /> (5) tiene el patrón para duplicar la plantilla de herrería, y una plantilla
  de herrería que ya se insertó a mano.

  ![Patrón](../assets/diagrams/smithing_template_pattern.png)

* El segundo <ItemLink id="import_bus" /> (6) tiene su configuración por defecto.
* El segundo <ItemLink id="storage_bus" /> (7) tiene un filtro de "plantilla de herrería de netherita". Tiene *menor*
  [prioridad](../ae2-mechanics/import-export-storage.md#prioridad-de-almacenamiento) que el primer bus de
  almacenamiento.

## Cómo funciona

1. El <ItemLink id="level_emitter" /> se hace pasar por un [patrón](../items-blocks-machines/patterns.md) gracias a la
   <ItemLink id="crafting_card" /> insertada y a estar en "Emitir redstone para fabricar el objeto". Así, "plantilla de
   herrería de netherita" aparece en las [terminales](../items-blocks-machines/terminals.md) como algo que se puede
   [fabricar automáticamente](../ae2-mechanics/autocrafting.md).
2. Al recibir una solicitud para fabricar ese objeto, ya sea de un jugador o del propio sistema, el emisor de nivel se
   enciende.
3. El emisor de nivel activa el primer <ItemLink id="import_bus" />, que saca los ingredientes almacenados en la
   <ItemLink id="interface" />.
4. El único <ItemLink id="storage_bus" /> de la red que puede guardar esos ingredientes es el del ensamblador.
5. El <ItemLink id="molecular_assembler" /> recibe los ingredientes (ya tenía dentro 1 plantilla de herrería) y realiza
   la fabricación, que produce 2 plantillas de herrería.
6. El segundo <ItemLink id="import_bus" /> extrae 1 plantilla de herrería.
7. El primer bus de almacenamiento tiene mayor prioridad, así que esa plantilla vuelve al ensamblador.
8. El segundo <ItemLink id="import_bus" /> extrae 1 plantilla de herrería.
9. El ensamblador no puede recibir otra plantilla de herrería, así que la segunda va al bus de almacenamiento de menor
   prioridad, que la inserta en la interfaz.
10. La <ItemLink id="interface" />, como no está configurada para almacenar plantillas de herrería, la inserta en la
    red.