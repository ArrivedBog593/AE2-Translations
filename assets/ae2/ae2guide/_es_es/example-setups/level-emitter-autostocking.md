---
navigation:
  parent: example-setups/example-setups-index.md
  title: Reserva automática con emisor de nivel
  icon: level_emitter
---

# Reserva automática con emisor de nivel

Alguien podría preguntarse: "¿cómo mantengo en reserva cierta cantidad de un objeto, fabricando más cuando haga falta?".

Una solución es usar un <ItemLink id="export_bus" />, un <ItemLink id="level_emitter" /> y una
<ItemLink id="crafting_card" /> para solicitar automáticamente nuevos objetos a la [fabricación
automática](../ae2-mechanics/autocrafting.md) de tu red. Este montaje sirve para mantener una gran cantidad de un solo
objeto.

Por supuesto, puedes hacer que tu red fabrique sin parar si omites el emisor de nivel y la tarjeta de redstone.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/level_emitter_autostocking.snbt" />

  <BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
        (1) Bus de exportación: con filtro del objeto deseado. Tiene una tarjeta de redstone y una tarjeta de
        fabricación. El modo de redstone está en "Activo con señal" y el comportamiento de fabricación en "No usar
        objetos almacenados".
        <Row><ItemImage id="redstone_card" scale="2" /> <ItemImage id="crafting_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0.7 1 0" max="1 2 1">
        (2) Emisor de nivel: configurado con el objeto y la cantidad deseados, en "Emitir cuando los niveles estén por
        debajo del límite".
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
        (3) Interfaz: con su configuración por defecto.
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configuraciones

* El <ItemLink id="export_bus" /> (1) tiene un filtro del objeto deseado. Tiene una <ItemLink id="redstone_card" /> y
  una <ItemLink id="crafting_card" />. El "Modo de redstone" está en "Activo con señal", y el "Comportamiento de
  fabricación", en "No usar objetos almacenados".
* El <ItemLink id="level_emitter" /> (2) está configurado con el objeto y la cantidad deseados, en "Emitir cuando los
  niveles estén por debajo del límite".
* La <ItemLink id="interface" /> (3) tiene su configuración por defecto.

## Cómo funciona

1. Si la cantidad del objeto deseado en el [almacenamiento de red](../ae2-mechanics/import-export-storage.md) está por
   debajo de la indicada en el <ItemLink id="level_emitter" />, este emitirá una señal de redstone.
2. Al recibir una señal de redstone (y gracias a la <ItemLink id="crafting_card" /> y a estar configurado para no usar
   objetos almacenados), el <ItemLink id="export_bus" /> solicitará a la [fabricación
   automática](../ae2-mechanics/autocrafting.md) de la red que fabrique más unidades del objeto deseado, y luego las
   exportará.
3. Cuando se le empuje un objeto (y como no está configurada para tener nada en su inventario interno), la
   <ItemLink id="interface" /> lo empujará al almacenamiento de red.