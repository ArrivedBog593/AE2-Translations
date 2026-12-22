---
navigation:
  parent: example-setups/example-setups-index.md
  title: Llenador de cubetas
  icon: minecraft:water_bucket
---

# Llenador de cubetas

Consulta también [Vaciador de cubetas](bucket-emptier.md).

Ten en cuenta que, como usa un <ItemLink id="pattern_provider" />, está pensado para integrarse en tu montaje de
[fabricación automática](../ae2-mechanics/autocrafting.md).

A veces la vida es incómoda y necesitas cubetas de un fluido en vez del propio fluido. A veces una máquina te lo
resuelve (como el Fluid Transposer de Thermal Expansion), pero puede que no siempre tengas un mod que lo haga
cómodamente. Por suerte, Minecraft vainilla tiene una forma algo menos cómoda: el <ItemLink id="minecraft:dispenser" />.

**Ten en cuenta que muchas veces no hace falta, porque las sustituciones de fluidos de una [terminal de codificación de
patrones](../items-blocks-machines/terminals.md#terminal-de-codificación-de-patrones) te permiten usar el propio fluido
en una receta de fabricación en vez de una cubeta.**

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/bucket_filler.snbt" />

<BoxAnnotation color="#dddddd" min="2 1 0" max="3 2 1">
        (1) Proveedor de patrones: configurado para bloquear la fabricación "Con señal de redstone", con los patrones de
        procesamiento correspondientes.

        <Row>
        ![Patrón de llenado](../assets/diagrams/water_fill_pattern_small.png)
        ![Patrón de llenado](../assets/diagrams/lava_fill_pattern_small.png)
        </Row>
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3 1.1 0.1" max="3.2 1.9 0.9">
        (2) Interfaz: con su configuración por defecto.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3.1 1.1 0.8" max="3.9 1.9 1">
        (3) Bus de almacenamiento n.º 1: con su configuración por defecto.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="4.05 1.05 0.8" max="4.95 1.95 1">
        (4) Plano de formación: con las cubetas en lista negra, mediante una tarjeta inversora.
        <Row><ItemImage id="minecraft:bucket" scale="2" /><ItemImage id="inverter_card" scale="2" /></Row>
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3.2 2 1.2" max="3.8 2.2 1.8">
        (5) Bus de importación: con las cubetas en lista negra, mediante una tarjeta inversora.
        <Row><ItemImage id="minecraft:bucket" scale="2" /><ItemImage id="inverter_card" scale="2" /></Row>
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2.1 2 0.1" max="2.9 2.2 0.9">
        (6) Bus de almacenamiento n.º 2: con su configuración por defecto.
  </BoxAnnotation>

<DiamondAnnotation pos="0 1.5 0.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="225" pitch="45" />
</GameScene>

## Configuraciones

* El <ItemLink id="pattern_provider" /> (1) está configurado para bloquear la fabricación "Con señal de redstone", con
  los <ItemLink id="processing_pattern" /> correspondientes.
  
    ![Patrón del cargador](../assets/diagrams/water_fill_pattern.png)
    ![Patrón del cargador](../assets/diagrams/lava_fill_pattern.png)

* La <ItemLink id="interface" /> (2) tiene su configuración por defecto.
* El primer <ItemLink id="storage_bus" /> (3) tiene su configuración por defecto.
* El <ItemLink id="formation_plane" /> (4) tiene las cubetas en lista negra, mediante una tarjeta inversora.
  <Row><ItemImage id="minecraft:bucket" scale="2" /><ItemImage id="inverter_card" scale="2" /></Row>
* El <ItemLink id="import_bus" /> (5) tiene las cubetas en lista negra, mediante una tarjeta inversora.
  <Row><ItemImage id="minecraft:bucket" scale="2" /><ItemImage id="inverter_card" scale="2" /></Row>
* El segundo <ItemLink id="storage_bus" /> (6) tiene su configuración por defecto.

## Cómo funciona

1. El <ItemLink id="pattern_provider" /> empuja los ingredientes a la <ItemLink id="interface" />. (En realidad, como
   optimización, los empuja directamente a través del bus de almacenamiento y del plano de formación, como si fueran
   extensiones de las caras del proveedor. Los objetos nunca llegan a entrar en la interfaz).
2. Mediante los mecanismos que se describen en las [subredes tubería](pipe-subnet.md#proveer-a-varios-sitios) y en
   <ItemLink id="formation_plane" />, la cubeta acaba en el <ItemLink id="minecraft:dispenser" /> y el plano de
   formación coloca el fluido.
3. El <ItemLink id="minecraft:comparator" /> detecta la cubeta en el dispensador, y a la vez activa el dispensador y
   bloquea el <ItemLink id="pattern_provider" />.
4. El dispensador recoge el fluido con la cubeta, y ahora contiene una cubeta llena.
5. El <ItemLink id="import_bus" /> saca la cubeta llena del dispensador y la guarda en el proveedor de patrones a través
   del <ItemLink id="storage_bus" />, con lo que vuelve a la red principal.
6. El comparador ve que el dispensador está vacío y desbloquea el proveedor.
