---
navigation:
  parent: example-setups/example-setups-index.md
  title: Automatización de arrojar al agua
  icon: fluix_crystal
---

# Automatización de las recetas de arrojar al agua

Ten en cuenta que, como usa un <ItemLink id="pattern_provider" />, está pensado para integrarse en tu montaje de
[fabricación automática](../ae2-mechanics/autocrafting.md).

Algunas recetas requieren arrojar objetos al agua (aunque se puede usar un montaje parecido para arrojar objetos a otros
sitios). Se puede automatizar con un <ItemLink id="formation_plane" />, un <ItemLink id="annihilation_plane" /> y algo
de infraestructura de apoyo (en esencia, son 2 [subredes tubería](pipe-subnet.md) modificadas).

Este montaje está pensado para usarse junto con la [automatización del cargador](charger-automation.md), que proporciona
los <ItemLink id="charged_certus_quartz_crystal" />.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/throw_in_water.snbt" />

<BoxAnnotation color="#dddddd" min="2 0 1" max="3 1 2">
        (1) Proveedor de patrones: con su configuración por defecto y los patrones de procesamiento correspondientes.

        ![Patrón de fluix](../assets/diagrams/fluix_pattern_small.png)
        ![Patrón de brotador defectuoso](../assets/diagrams/flawed_budding_pattern_small.png)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1.7 0 1" max="2 1 2">
        (2) Interfaz: con su configuración por defecto.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 .7 1" max="2 1 2">
        (3) Plano de formación: configurado para soltar lo que recibe como objetos.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 2 1" max="2 2.3 2">
        (4) Plano de aniquilación: no tiene interfaz gráfica que configurar.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 1 1" max="3 1.3 2">
        (5) Bus de almacenamiento: con filtro de los resultados de los patrones
        <Row><ItemImage id="fluix_crystal" scale="2" /><BlockImage id="flawless_budding_quartz" scale="2" /></Row>
  </BoxAnnotation>

<DiamondAnnotation pos="3.9 0.5 1.5" color="#00ff00">
        A la red principal y la automatización del cargador
        <GameScene zoom="3" background="transparent">
          <ImportStructure src="../assets/assemblies/charger_automation.snbt" />
          <IsometricCamera yaw="195" pitch="30" />
        </GameScene>
    </DiamondAnnotation>

  <IsometricCamera yaw="180" pitch="0" />
</GameScene>

## Configuraciones y patrones

* El <ItemLink id="pattern_provider" /> (1) tiene su configuración por defecto, con los
  <ItemLink id="processing_pattern" /> correspondientes
  * Para el <ItemLink id="fluix_crystal" />, la receta por defecto de JEI/REI funciona bien:

    ![Patrón de fluix](../assets/diagrams/fluix_pattern.png)

  * Para el <ItemLink id="flawed_budding_quartz" />, probablemente lo mejor sea hacerlo directamente a partir de
    <ItemLink id="quartz_block" />, lo que evita que el ingrediente de una receta sea el resultado de otra y el bus de
    almacenamiento no pueda filtrar:

    ![Patrón de brotador defectuoso](../assets/diagrams/flawed_budding_pattern.png)

* La <ItemLink id="interface" /> (2) tiene su configuración por defecto.
* El <ItemLink id="formation_plane" /> (3) está configurado para soltar lo que recibe como objetos.
* El <ItemLink id="annihilation_plane" /> (4) no tiene interfaz gráfica y no se puede configurar.
* El <ItemLink id="storage_bus" /> (5) tiene un filtro de los resultados de los patrones.

## Cómo funciona

1.  El <ItemLink id="pattern_provider" /> empuja los ingredientes a la <ItemLink id="interface" /> de su lado, en la
    subred verde
2.  La interfaz (que por defecto está configurada para no almacenar nada) intenta empujar su contenido al
    [almacenamiento de red](../ae2-mechanics/import-export-storage.md)
3.  El único almacenamiento de la subred verde es el <ItemLink id="formation_plane" />, que suelta en el agua los
    objetos que recibe
4.  El <ItemLink id="annihilation_plane" /> de la subred naranja intenta recoger los objetos que se acaban de soltar,
    pero no puede, porque el <ItemLink id="storage_bus" /> que hay encima del proveedor de patrones (el único
    almacenamiento de la subred naranja) tiene un filtro que solo acepta los resultados de las fabricaciones posibles
5.  Los objetos se transforman en el mundo.
6.  Ahora el plano de aniquilación puede recoger los objetos que tiene delante, porque el bus de almacenamiento sí puede
    guardarlos.
7.  El bus de almacenamiento guarda los objetos resultantes en el proveedor de patrones, con lo que vuelven a la red.
