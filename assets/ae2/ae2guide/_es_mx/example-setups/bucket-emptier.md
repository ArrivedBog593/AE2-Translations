---
navigation:
  parent: example-setups/example-setups-index.md
  title: Vaciador de cubetas
  icon: minecraft:bucket
---

# Vaciador de cubetas

Consulta también [Llenador de cubetas](bucket-filler.md).

Ten en cuenta que, como usa un <ItemLink id="pattern_provider" />, está pensado para integrarse en tu montaje de
[fabricación automática](../ae2-mechanics/autocrafting.md).

A veces la vida es incómoda y necesitas el propio fluido, pero solo puedes hacerlo en cubeta. A veces una máquina te lo
resuelve (como el Fluid Transposer de Thermal Expansion), pero puede que no siempre tengas un mod que lo haga
cómodamente. Por suerte, Minecraft vainilla tiene una forma algo menos cómoda: el <ItemLink id="minecraft:dispenser" />.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/bucket_emptier.snbt" />

<BoxAnnotation color="#dddddd" min="2 1 0" max="3 2 1">
        (1) Proveedor de patrones: configurado para bloquear la fabricación "Con señal de redstone" y con el modo de
        bloqueo activado, con los patrones de procesamiento correspondientes.

        <Row>
        ![Patrón de llenado](../assets/diagrams/water_empty_pattern_small.png)
        ![Patrón de llenado](../assets/diagrams/lava_empty_pattern_small.png)
        </Row>
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2.1 2 0.1" max="2.9 2.2 0.9">
        (2) Interfaz: con su configuración por defecto.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3.1 2 1.1" max="3.9 2.2 1.9">
        (3) Bus de almacenamiento n.º 1: con su configuración por defecto.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="4.05 1.05 0.8" max="4.95 1.95 1">
        (4) Plano de aniquilación: no tiene interfaz gráfica que configurar.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3.2 1.2 0.8" max="3.8 1.8 1">
        (5) Bus de importación: con filtro de cubetas.
        <ItemImage id="minecraft:bucket" scale="2" />
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3 1.1 0.1" max="3.2 1.9 0.9">
        (6) Bus de almacenamiento n.º 2: con su configuración por defecto.
  </BoxAnnotation>

<DiamondAnnotation pos="0 1.5 0.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="225" pitch="45" />
</GameScene>

## Configuraciones

* El <ItemLink id="pattern_provider" /> (1) está configurado para bloquear la fabricación "Con señal de redstone" y con
  el modo de bloqueo activado, con los <ItemLink id="processing_pattern" /> correspondientes.
  
    ![Patrón del cargador](../assets/diagrams/water_empty_pattern.png)
    ![Patrón del cargador](../assets/diagrams/lava_empty_pattern.png)

* La <ItemLink id="interface" /> (2) tiene su configuración por defecto.
* El primer <ItemLink id="storage_bus" /> (3) tiene su configuración por defecto.
* El <ItemLink id="annihilation_plane" /> (4) no tiene interfaz gráfica y no se puede configurar.
* El <ItemLink id="import_bus" /> (5) tiene un filtro de cubetas.
  <ItemImage id="minecraft:bucket" scale="2" />
* El segundo <ItemLink id="storage_bus" /> (6) tiene su configuración por defecto.

## Cómo funciona

1. El <ItemLink id="pattern_provider" /> empuja los ingredientes a la <ItemLink id="interface" />. (En realidad, como
   optimización, los empuja directamente a través del bus de almacenamiento, como si fuera una extensión de las caras
   del proveedor. Los objetos nunca llegan a entrar en la interfaz).
2. Mediante los mecanismos que se describen en las [subredes tubería](pipe-subnet.md#proveer-a-varios-sitios), la cubeta
   acaba en el <ItemLink id="minecraft:dispenser" />.
3. El <ItemLink id="minecraft:comparator" /> detecta la cubeta en el dispensador, y a la vez activa el dispensador y
   bloquea el <ItemLink id="pattern_provider" />.
4. El dispensador vacía el fluido de la cubeta, y ahora contiene una cubeta vacía.
5. El <ItemLink id="import_bus" /> saca la cubeta vacía del dispensador y la guarda en el proveedor de patrones a través
   del <ItemLink id="storage_bus" />, con lo que vuelve a la red principal.
6. El comparador ve que el dispensador está vacío y desbloquea el proveedor.