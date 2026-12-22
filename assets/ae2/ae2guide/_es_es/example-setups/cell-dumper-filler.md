---
navigation:
  parent: example-setups/example-setups-index.md
  title: Vaciador o llenador de celdas
  icon: io_port
---

# Vaciador o llenador de celdas

Alguien podría preguntarse: "¿cómo vacío rápidamente una celda en un cofre, un conjunto de cajones o una mochila o, al
revés, cómo lleno una celda desde ellos?".

La respuesta es usar un <ItemLink id="io_port" /> y una subred para restringir dónde puede poner los objetos, o de dónde
puede sacarlos.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/cell_dumper_filler.snbt" />

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 2 1">
        (1) Puerto de E/S: se puede configurar en "Transferir datos a la red" o "Transferir datos a la celda de
        almacenamiento" con el botón de la flecha del centro de la interfaz gráfica. Tiene 3 tarjetas de aceleración.
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 0.7 0" max="1 1 1">
        (2) Bus de almacenamiento: con su configuración por defecto.
  </BoxAnnotation>

<BoxAnnotation color="#33dd33" min="0 1 0" max="1 2 1">
        Coloca aquí lo que quieras llenar o vaciar.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 0.35 0.35" max="2.3 0.65 0.65">
        Fibra de cuarzo: solo hace falta si la fuente de energía es otra red.
  </BoxAnnotation>

<DiamondAnnotation pos="3 0.5 0.5" color="#00ff00">
        A alguna fuente de energía, como otra red o un aceptador de energía.
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configuraciones

* El <ItemLink id="io_port" /> (1) se puede configurar en "Transferir datos a la red" o "Transferir datos a la celda de
  almacenamiento" con el botón de la flecha del centro de la interfaz gráfica. Tiene 3 tarjetas de aceleración para
  alcanzar la velocidad máxima.
* El <ItemLink id="storage_bus" /> (2) tiene su configuración por defecto.

## Cómo funciona

### En el modo "Transferir datos a la red"

1. El <ItemLink id="io_port" /> intenta volcar el contenido de la [celda de
   almacenamiento](../items-blocks-machines/storage_cells.md) insertada en el [almacenamiento de
   red](../ae2-mechanics/import-export-storage.md).
2. El único almacenamiento de la subred es el <ItemLink id="storage_bus" />, que guarda los objetos, fluidos, etc. en lo
   que le pongas delante.
* La <ItemLink id="energy_cell" /> ofrece una reserva de [energía](../ae2-mechanics/energy.md) lo bastante grande para
  que la red no se quede sin ella por el consumo de transferir tantos objetos por tick del juego.

### En el modo "Transferir datos a la celda de almacenamiento"

1. El <ItemLink id="io_port" /> intenta volcar el contenido del [almacenamiento de la
   red](../ae2-mechanics/import-export-storage.md) en la [celda de
   almacenamiento](../items-blocks-machines/storage_cells.md) insertada.
2. El único almacenamiento de la subred es el <ItemLink id="storage_bus" />, que saca los objetos, fluidos, etc. de lo
   que le pongas delante.
* La <ItemLink id="energy_cell" /> ofrece una reserva de [energía](../ae2-mechanics/energy.md) lo bastante grande para
  que la red no se quede sin ella por el consumo de transferir tantos objetos por tick del juego.