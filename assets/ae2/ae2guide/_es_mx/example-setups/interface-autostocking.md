---
navigation:
  parent: example-setups/example-setups-index.md
  title: Reserva automática con interfaces
  icon: interface
---

# Reserva automática con interfaces

Alguien podría preguntarse: "¿cómo mantengo en reserva cierta cantidad de varios objetos, fabricando más cuando haga
falta?".

Una solución es usar una <ItemLink id="interface" /> y una <ItemLink id="crafting_card" /> para solicitar
automáticamente nuevos objetos a la [fabricación automática](../ae2-mechanics/autocrafting.md) de tu red. Este montaje
es más adecuado para mantener una cantidad pequeña de una gran variedad de objetos.

Este montaje de demostración está recortado para que no sea demasiado ancho; lo óptimo probablemente sea usar 4
<ItemLink id="interface" /> y 4 <ItemLink id="storage_bus" />, para usar los 8 [canales](../ae2-mechanics/channels.md)
de un [cable](../items-blocks-machines/cables.md) normal.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/interface_autostocking.snbt" />

<BoxAnnotation color="#dddddd" min="0 0 0" max="2 1 1">
        (1) Interfaces: configuradas para mantener los objetos deseados. Tienen tarjetas de fabricación.
        <ItemImage id="crafting_card" scale="2" />
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 1 0" max="2 1.3 1">
        (2) Buses de almacenamiento: con el "Modo de entrada/salida" en "Solo extraer".
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configuraciones

* Las <ItemLink id="interface" /> (1) están configuradas para mantener los objetos deseados: haz clic con el objeto en
  sus ranuras superiores, o arrástralo a ellas desde JEI, y luego haz clic en el icono de la llave inglesa que hay sobre
  las ranuras para establecer la cantidad. Tienen <ItemLink id="crafting_card" />.
* Los <ItemLink id="storage_bus" /> (2) tienen el "Modo de entrada/salida" en "Solo extraer".

## Cómo funciona

1. Si una <ItemLink id="interface" /> no puede obtener del [almacenamiento de
   red](../ae2-mechanics/import-export-storage.md) suficiente cantidad de un objeto configurado (y tiene una
   <ItemLink id="crafting_card" />), solicitará a la [fabricación automática](../ae2-mechanics/autocrafting.md) de la
   red que fabrique más.
2. Los <ItemLink id="storage_bus" /> permiten que la red acceda al contenido de las interfaces.