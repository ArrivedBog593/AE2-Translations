---
navigation:
  parent: example-setups/example-setups-index.md
  title: Automatización de procesadores
  icon: logic_processor
---

# Automatización de la producción de procesadores

Hay muchas formas de automatizar los [procesadores](../items-blocks-machines/processors.md), y esta es una de ellas.

Esta disposición general se puede hacer con cualquier tipo de tubería o conducto de logística de objetos, o como lo
llame el mod, siempre que se le pueda poner un filtro.

![Diagrama de flujo del proceso](../assets/diagrams/processor_flow_diagram.png)

Aquí se detalla cómo hacerlo solo con AE2, usando [subredes "tubería"](pipe-subnet.md).

Ten en cuenta que, como usa un <ItemLink id="pattern_provider" />, está pensado para integrarse en tu montaje de
[fabricación automática](../ae2-mechanics/autocrafting.md). Si solo quieres automatizar un procesador de forma
independiente, sustituye el proveedor de patrones por otro barril y pon los ingredientes directamente en el barril
superior.

Resulta que este montaje es compatible con versiones anteriores de AE2, porque, aunque los <ItemLink id="inscriber" />
tengan lados, las subredes tubería siguen insertando y extrayendo por las caras correctas.

## Una lección sobre codificar patrones

A menudo, el [patrón](../items-blocks-machines/patterns.md) que necesitas codificar **NO COINCIDIRÁ CON LO QUE VES EN
JEI**, ni con lo que pone JEI al hacer clic en el botón +. En este caso, JEI generará 2 patrones separados, uno para los
circuitos impresos y otro para el ensamblaje final, y el de los circuitos impresos incluirá una
[prensa](../items-blocks-machines/presses.md). No es lo que queremos, porque no es lo que hará el montaje. Queremos 1
patrón que reciba las materias primas y entregue el procesador terminado y, como la prensa ya está en el prensador, no
debemos ponerla en el patrón.

---

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/processor_automation.snbt" />

  <BoxAnnotation color="#dddddd" min="5 1 0" max="6 2 1" thickness=".05">
        (1) Proveedor de patrones: con su configuración por defecto y los patrones de procesamiento correspondientes.

        <Row>
            ![Patrón de lógica](../assets/diagrams/logic_pattern_small.png)
            ![Patrón de cálculo](../assets/diagrams/calculation_pattern_small.png)
            ![Patrón de ingeniería](../assets/diagrams/engineering_pattern_small.png)
        </Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4.7 2 0" max="5 3 1" thickness=".05">
        (2) Bus de almacenamiento n.º 1: con su configuración por defecto.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 1 0" max="4.3 2 1" thickness=".05">
        (3) Bus de exportación n.º 1: con filtro de silicio. Tiene 2 tarjetas de aceleración
        <Row><ItemImage id="silicon" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 4 0" max="4.3 3 1" thickness=".05">
        (4) Bus de exportación n.º 2: con filtro de lingote de oro. Tiene 2 tarjetas de aceleración
        <Row><ItemImage id="minecraft:gold_ingot" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 5 0" max="4.3 4 1" thickness=".05">
        (5) Bus de exportación n.º 3: con filtro de cristal de cuarzo certus. Tiene 2 tarjetas de aceleración
        <Row><ItemImage id="certus_quartz_crystal" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 6 0" max="4.3 5 1" thickness=".05">
        (6) Bus de exportación n.º 4: con filtro de diamante. Tiene 2 tarjetas de aceleración
        <Row><ItemImage id="minecraft:diamond" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.3 3 0" max="2 2 1" thickness=".05">
        (7) Bus de exportación n.º 5: con filtro de polvo de redstone. Tiene 2 tarjetas de aceleración
        <Row><ItemImage id="minecraft:redstone" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 1 0" max="3 2 1" thickness=".05">
        (8) Prensador n.º 1: con su configuración por defecto. Tiene una prensa de silicio y 4 tarjetas de aceleración
        <Row><ItemImage id="silicon_press" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 3 0" max="3 4 1" thickness=".05">
        (9) Prensador n.º 2: con su configuración por defecto. Tiene una prensa lógica y 4 tarjetas de aceleración
        <Row><ItemImage id="logic_processor_press" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 4 0" max="3 5 1" thickness=".05">
        (10) Prensador n.º 3: con su configuración por defecto. Tiene una prensa de cálculo y 4 tarjetas de aceleración
        <Row><ItemImage id="calculation_processor_press" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 5 0" max="3 6 1" thickness=".05">
        (11) Prensador n.º 4: con su configuración por defecto. Tiene una prensa de ingeniería y 4 tarjetas de
        aceleración
        <Row><ItemImage id="engineering_processor_press" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 2 0" max="1 3 1" thickness=".05">
        (12) Prensador n.º 5: con su configuración por defecto. Tiene 4 tarjetas de aceleración
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 2 0" max="3 1 1" thickness=".05">
        (13) Bus de importación n.º 1: con su configuración por defecto. Tiene 2 tarjetas de aceleración
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 4 0" max="3 3 1" thickness=".05">
        (14) Bus de importación n.º 2: con su configuración por defecto. Tiene 2 tarjetas de aceleración
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 5 0" max="3 4 1" thickness=".05">
        (15) Bus de importación n.º 3: con su configuración por defecto. Tiene 2 tarjetas de aceleración
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 6 0" max="3 5 1" thickness=".05">
        (16) Bus de importación n.º 4: con su configuración por defecto. Tiene 2 tarjetas de aceleración
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 3 0" max="1 3.3 1" thickness=".05">
        (17) Bus de almacenamiento n.º 2: con su configuración por defecto.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 1.7 0" max="1 2 1" thickness=".05">
        (18) Bus de almacenamiento n.º 3: con su configuración por defecto.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 2 0" max="0.7 3 1" thickness=".05">
        (19) Bus de importación n.º 5: con su configuración por defecto. Tiene 2 tarjetas de aceleración
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="5 0.7 0" max="6 1 1" thickness=".05">
        (20) Bus de almacenamiento n.º 4: con su configuración por defecto.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3.3 2.7 0.3" max="3.7 3 0.7" thickness=".05">
        La fibra de cuarzo alimenta los 3 prensadores, porque los prensadores actúan como cables y por tanto transmiten
        energía
  </BoxAnnotation>

<DiamondAnnotation pos="7 1.5 0.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="185" pitch="5" />
</GameScene>

## Configuraciones

* El <ItemLink id="pattern_provider" /> (1) tiene su configuración por defecto, con los
  <ItemLink id="processing_pattern" /> correspondientes. Ten en cuenta que los patrones van directamente de las materias
  primas al procesador terminado, y **NO** incluyen la [prensa](../items-blocks-machines/presses.md).

  ![Patrón de lógica](../assets/diagrams/logic_pattern.png)
  ![Patrón de cálculo](../assets/diagrams/calculation_pattern.png)
  ![Patrón de ingeniería](../assets/diagrams/engineering_pattern.png)

* Los <ItemLink id="storage_bus" /> (2, 17, 18, 20) tienen su configuración por defecto.
* Los <ItemLink id="export_bus" /> (3–7) tienen un filtro del ingrediente correspondiente. Tienen 2
  <ItemLink id="speed_card" />.
    <Row>
      <ItemImage id="silicon" scale="2" />
      <ItemImage id="minecraft:gold_ingot" scale="2" />
      <ItemImage id="certus_quartz_crystal" scale="2" />
      <ItemImage id="minecraft:diamond" scale="2" />
      <ItemImage id="minecraft:redstone" scale="2" />
    </Row>
* Los <ItemLink id="import_bus" /> (13–16, 19) tienen su configuración por defecto. Tienen 2
  <ItemLink id="speed_card" />.
* Los <ItemLink id="inscriber" /> tienen su configuración por defecto. Tienen la
  [prensa](../items-blocks-machines/presses.md) correspondiente y 4 <ItemLink id="speed_card" />.
   <Row>
     <ItemImage id="silicon_press" scale="2" />
     <ItemImage id="logic_processor_press" scale="2" />
     <ItemImage id="calculation_processor_press" scale="2" />
     <ItemImage id="engineering_processor_press" scale="2" />
   </Row>

## Cómo funciona

1. El <ItemLink id="pattern_provider" /> empuja los ingredientes al barril.
2. La primera [subred tubería](pipe-subnet.md) (naranja) saca del barril el silicio, el polvo de redstone y el
   ingrediente del procesador correspondiente (lingote de oro, cristal de cuarzo certus o diamante) y los pone en el
   <ItemLink id="inscriber" /> adecuado.
3. Los cuatro primeros <ItemLink id="inscriber" /> hacen el <ItemLink id="printed_silicon" /> y el
   <ItemLink id="printed_logic_processor" />, el <ItemLink id="printed_calculation_processor" /> o el
   <ItemLink id="printed_engineering_processor" />.
4. La segunda y la tercera [subred tubería](pipe-subnet.md) (verdes) sacan los circuitos impresos de los cuatro primeros
   <ItemLink id="inscriber" /> y los ponen en el quinto <ItemLink id="inscriber" />, el del ensamblaje final.
5. El quinto <ItemLink id="inscriber" /> ensambla el [procesador](../items-blocks-machines/processors.md).
6. La cuarta [subred tubería](pipe-subnet.md) (morada) pone el procesador en el proveedor de patrones, con lo que vuelve
   a la red principal.