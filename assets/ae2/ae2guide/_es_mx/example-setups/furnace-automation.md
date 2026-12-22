---
navigation:
  parent: example-setups/example-setups-index.md
  title: Automatización del horno
  icon: minecraft:furnace
---

# Automatización del horno

Ten en cuenta que, como usa un <ItemLink id="pattern_provider" />, está pensado para integrarse en tu montaje de
[fabricación automática](../ae2-mechanics/autocrafting.md). Si solo quieres automatizar un horno independiente, usa
tolvas, cofres y demás.

Automatizar un <ItemLink id="minecraft:furnace" /> es algo más complejo que automatizar máquinas más sencillas como un
[cargador](../example-setups/charger-automation.md). Un horno necesita recibir por dos lados distintos y que se extraiga
por un tercero. El objeto que se va a fundir debe entrar por la cara superior, el combustible por una cara lateral, y el
resultado debe salir por abajo.

Se podría hacer con un <ItemLink id="pattern_provider" /> encima, un <ItemLink id="export_bus" /> a un lado que empuje
combustible constantemente, y un <ItemLink id="import_bus" /> debajo que importe los resultados a la red. Sin embargo,
esto usa 3 [canales](../ae2-mechanics/channels.md).

Así es como puedes hacerlo con solo 1 canal:

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/furnace_automation.snbt" />

<BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
        (1) Proveedor de patrones: la variante direccional, que se obtiene con una llave inglesa de cuarzo certus, con
        los patrones de procesamiento correspondientes.

        ![Patrón de hierro](../assets/diagrams/furnace_pattern_small.png)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
        (2) Interfaz: con su configuración por defecto.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="1.3 2 1">
        (3) Bus de almacenamiento n.º 1: con filtro de carbón.
        <ItemImage id="minecraft:coal" scale="2" />
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 2 0" max="1 2.3 1">
        (4) Bus de almacenamiento n.º 2: con el carbón en lista negra, mediante una tarjeta inversora.
        <Row><ItemImage id="minecraft:coal" scale="2" /><ItemImage id="inverter_card" scale="2" /></Row>
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configuraciones

* El <ItemLink id="pattern_provider" /> (1) tiene su configuración por defecto, con los
  <ItemLink id="processing_pattern" /> correspondientes. Se vuelve direccional usando en él una
  <ItemLink id="certus_quartz_wrench" />.

  ![Patrón de hierro](../assets/diagrams/furnace_pattern.png)

* La <ItemLink id="interface" /> (2) tiene su configuración por defecto.
* El primer <ItemLink id="storage_bus" /> (3) tiene un filtro de carbón, o del combustible que quieras usar.
* El segundo <ItemLink id="storage_bus" /> (4) tiene en lista negra el combustible que uses, mediante una
  <ItemLink id="inverter_card" />.

## Cómo funciona

1. El <ItemLink id="pattern_provider" /> empuja los ingredientes a la <ItemLink id="interface" />. (En realidad, como
   optimización, los empuja directamente a través de los buses de almacenamiento, como si fueran extensiones de las
   caras del proveedor. Los objetos nunca llegan a entrar en la interfaz).
2. La interfaz está configurada para no almacenar nada, así que intenta empujar los ingredientes al [almacenamiento de
   red](../ae2-mechanics/import-export-storage.md).
3. El único almacenamiento de la subred verde son los <ItemLink id="storage_bus" />. El bus con filtro de carbón pone el
   carbón en la ranura de combustible del horno, por la cara lateral. El bus con filtro de todo lo que NO sea carbón
   pone los objetos que se van a fundir en la ranura superior, por la cara superior.
4. El horno hace sus cosas de horno
5. La tolva saca los resultados por la cara inferior del horno y los pone en las ranuras de retorno del proveedor, con
   lo que vuelven a la red principal.
