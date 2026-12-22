---
navigation:
  parent: example-setups/example-setups-index.md
  title: Automatización del cargador
  icon: charger
---

# Automatización del cargador

Ten en cuenta que, como usa un <ItemLink id="pattern_provider" />, está pensado para integrarse en tu montaje de
[fabricación automática](../ae2-mechanics/autocrafting.md). Si solo quieres automatizar un <ItemLink id="charger" />
independiente, usa tolvas, cofres y demás.

Automatizar un <ItemLink id="charger" /> es bastante sencillo. Un <ItemLink id="pattern_provider" /> empuja el
ingrediente al cargador, y luego una [subred tubería](pipe-subnet.md) u otra tubería de objetos empuja el resultado de
vuelta al proveedor.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/charger_automation.snbt" />

<BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
        (1) Proveedor de patrones: con su configuración por defecto y los patrones de procesamiento correspondientes.
        También da energía al cargador.

        ![Patrón del cargador](../assets/diagrams/charger_pattern_small.png)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 1 0" max="1 1.3 1">
        (2) Bus de importación: con su configuración por defecto.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
        (3) Bus de almacenamiento: con su configuración por defecto.
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configuraciones

* El <ItemLink id="pattern_provider" /> (1) tiene su configuración por defecto, con los
  <ItemLink id="processing_pattern" /> correspondientes. También da [energía](../ae2-mechanics/energy.md) al
  <ItemLink id="charger" />, porque actúa como un [cable](../items-blocks-machines/cables.md).
  
    ![Patrón del cargador](../assets/diagrams/charger_pattern.png)

* El <ItemLink id="import_bus" /> (2) tiene su configuración por defecto.
* El <ItemLink id="storage_bus" /> (3) tiene su configuración por defecto.

## Cómo funciona

1. El <ItemLink id="pattern_provider" /> empuja los ingredientes al <ItemLink id="charger" />.
2. El cargador hace lo suyo: cargar.
3. El <ItemLink id="import_bus" /> de la subred verde saca el resultado del cargador e intenta guardarlo en el
   [almacenamiento de red](../ae2-mechanics/import-export-storage.md).
4. El único almacenamiento de la subred verde es el <ItemLink id="storage_bus" />, que guarda los objetos resultantes en
   el proveedor de patrones, con lo que vuelven a la red principal.
