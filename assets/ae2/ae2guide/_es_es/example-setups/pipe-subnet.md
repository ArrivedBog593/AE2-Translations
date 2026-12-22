---
navigation:
  parent: example-setups/example-setups-index.md
  title: Subred "tubería" de objetos/fluidos
  icon: storage_bus
---

# Subred "tubería" de objetos/fluidos

Un método sencillo de imitar una tubería de objetos o fluidos con [dispositivos](../ae2-mechanics/devices.md) de AE2,
útil para cualquier cosa para la que usarías una tubería de objetos o fluidos. Eso incluye devolver el resultado de una
fabricación a un <ItemLink id="pattern_provider" />.

En general hay dos métodos para conseguirlo:

## Bus de importación -> bus de almacenamiento

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/import_storage_pipe.snbt" />

<BoxAnnotation color="#dddddd" min="3.7 0 0" max="4 1 1">
        (1) Bus de importación: puede tener filtro.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 1">
        (2) Bus de almacenamiento: puede tener filtro. Este (y los demás buses de almacenamiento que quieras que sean un
        destino) debe ser el único almacenamiento de la red.
  </BoxAnnotation>

<DiamondAnnotation pos="4.5 0.5 0.5" color="#00ff00">
        Origen
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 0.5" color="#00ff00">
        Destino
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

El <ItemLink id="import_bus" /> (1) del inventario de origen importa los objetos o el fluido e intenta guardarlos en el
[almacenamiento de red](../ae2-mechanics/import-export-storage.md). Como el único almacenamiento de la red es el
<ItemLink id="storage_bus" /> (2) (por eso es una subred y no está en tu red principal), los objetos o el fluido se
ponen en el inventario de destino, y así se transfieren. La energía llega por una <ItemLink id="quartz_fiber" />. Tanto
el bus de importación como el de almacenamiento pueden tener filtro, pero, si no se pone ninguno, el montaje transferirá
todo aquello a lo que pueda acceder. Este montaje también funciona con varios buses de importación y varios buses de
almacenamiento.

## Bus de almacenamiento -> bus de exportación

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/storage_export_pipe.snbt" />

<BoxAnnotation color="#dddddd" min="3.7 0 0" max="4 1 1">
        (1) Bus de almacenamiento: puede tener filtro. Este (y los demás buses de almacenamiento que quieras que sean un
        origen) debe ser el único almacenamiento de la red.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 1">
        (2) Bus de exportación: debe tener filtro.
  </BoxAnnotation>

<DiamondAnnotation pos="4.5 0.5 0.5" color="#00ff00">
        Origen
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 0.5" color="#00ff00">
        Destino
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

El <ItemLink id="export_bus" /> del inventario de destino intenta sacar del [almacenamiento de
red](../ae2-mechanics/import-export-storage.md) los objetos de su filtro. Como el único almacenamiento de la red es el
<ItemLink id="storage_bus" /> (por eso es una subred y no está en tu red principal), los objetos o el fluido se sacan
del inventario de origen, y así se transfieren. La energía llega por una <ItemLink id="quartz_fiber" />. Como los buses
de exportación necesitan un filtro para funcionar, este montaje solo opera si se lo pones. También funciona con varios
buses de almacenamiento y varios buses de exportación.

## Un montaje que no funciona (bus de importación -> bus de exportación)

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/import_export_pipe.snbt" />

<BoxAnnotation color="#dd3333" min="3.7 0 0" max="4 1 1">
        Bus de importación: como la red no tiene almacenamiento, no hay ningún sitio al que importar.
  </BoxAnnotation>

<BoxAnnotation color="#dd3333" min="1 0 0" max="1.3 1 1">
        (2) Bus de exportación: como la red no tiene almacenamiento, no hay nada que exportar.
  </BoxAnnotation>

<DiamondAnnotation pos="4.5 0.5 0.5" color="#ff0000">
        Origen
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 0.5" color="#ff0000">
        Destino
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Un montaje con solo un bus de importación y uno de exportación no funciona. El bus de importación intentará sacar del
inventario de origen y guardar los objetos o el fluido en el almacenamiento de red. El bus de exportación intentará
sacar del almacenamiento de red y poner los objetos o el fluido en el inventario de destino. Sin embargo, como esta red
**no tiene almacenamiento**, el bus de importación no puede importar y el de exportación no puede exportar, así que no
pasa nada.

## Entrada y salida por 1 sola cara

Supón que tienes una máquina que puede recibir y entregar por 1 sola cara (como un <ItemLink id="charger" />). Puedes
meter los ingredientes y sacar el resultado combinando los 2 métodos de subred tubería:

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/import_storage_export_pipe.snbt" />

<BoxAnnotation color="#dddddd" min="4 1 1" max="5 1.3 2">
        (1) Bus de importación: puede tener filtro.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 1 1" max="3 1.3 2">
        (2) Bus de almacenamiento: puede tener filtro. Este (y los demás buses de almacenamiento con los que quieras
        meter y sacar objetos) debe ser el único almacenamiento de la red.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 0 1" max="3 1 2">
        (3) Aquello en lo que quieres meter y de lo que quieres sacar: en este caso, un cargador.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 1 1" max="1 1.3 2">
        (4) Bus de exportación: debe tener filtro.
  </BoxAnnotation>

<DiamondAnnotation pos="4.5 0.5 1.5" color="#00ff00">
        Origen
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 1.5" color="#00ff00">
        Destino
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Interfaces

¡Resulta que hay otros [dispositivos](../ae2-mechanics/devices.md), además de los buses de importación y de exportación,
que empujan objetos al [almacenamiento de red](../ae2-mechanics/import-export-storage.md) y los sacan de él! El que nos
interesa aquí es la <ItemLink id="interface" />. Si se inserta un objeto que la interfaz no está configurada para
almacenar, lo empujará al almacenamiento de red, y podemos aprovecharlo de forma parecida a la tubería bus de
importación -> bus de almacenamiento. Si configuras una interfaz para almacenar un objeto, lo sacará del almacenamiento
de red, de forma parecida a la tubería bus de almacenamiento -> bus de exportación. Las interfaces se pueden configurar
para almacenar unas cosas y otras no, lo que te permite empujar y extraer a distancia a través de buses de
almacenamiento, si por algún motivo quieres hacerlo.

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/interface_pipes.snbt" />

<BoxAnnotation color="#dddddd" min="3.7 0 0" max="4 1 1">
        Interfaz
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 1">
        Bus de almacenamiento
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3.7 0 2" max="4 1 3">
        Bus de almacenamiento
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 1 2" max="1 1.3 3">
        Interfaz
  </BoxAnnotation>

<IsometricCamera yaw="195" pitch="30" />
</GameScene>

## De uno a muchos y de muchos a uno (y de muchos a muchos)

Por supuesto, no tienes por qué usar solo un <ItemLink id="import_bus" />, un <ItemLink id="export_bus" /> o
un <ItemLink id="storage_bus" />

<GameScene zoom="3" background="transparent">
<ImportStructure src="../assets/assemblies/many_to_many_pipe.snbt" />

<IsometricCamera yaw="185" pitch="30" />
</GameScene>

## Proveer a varios sitios

A partir de todo esto podemos deducir un método para enviar ingredientes desde una cara de un
<ItemLink id="pattern_provider" /> a muchos sitios distintos, como un conjunto de máquinas o varias caras de una misma
máquina.

No nos sirve una tubería importación -> almacenamiento ni una almacenamiento -> exportación, porque el
<ItemLink id="pattern_provider" /> nunca contiene en realidad los ingredientes. En su lugar, los proveedores *empujan*
los ingredientes a los inventarios adyacentes, así que necesitamos un inventario adyacente que también pueda importar
objetos.

Eso suena a... ¡una <ItemLink id="interface" />! Asegúrate de que el proveedor sea direccional o una subparte plana, o
de que la interfaz sea una subparte plana, para que no formen una conexión de red entre ellos.

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/provider_interface_storage.snbt" />

<BoxAnnotation color="#dddddd" min="2.7 0 1" max="3 1 2">
        Interfaz (debe ser plana, no de bloque completo)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 4">
        Buses de almacenamiento
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 0 0" max="1 1 4">
        Sitios a los que quieres proveer patrones (varias máquinas, o varias caras de 1 máquina)
  </BoxAnnotation>

<IsometricCamera yaw="185" pitch="30" />
</GameScene>