---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: Importación, exportación y almacenamiento
---

# Importación, exportación y almacenamiento

**tu sistema ME y el mundo**

Un concepto importante en AE2 es el de almacenamiento de red. Es el lugar donde se guarda el contenido de una red,
normalmente en [celdas de almacenamiento](../items-blocks-machines/storage_cells.md) o en el inventario al que esté
conectado un <ItemLink id="storage_bus" />. La mayoría de los [dispositivos](../ae2-mechanics/devices.md) de AE2
interactúan con él de una forma u otra.

Por ejemplo:

*   Los <ItemLink id="import_bus" /> empujan cosas al almacenamiento de red
*   Los <ItemLink id="export_bus" /> extraen cosas del almacenamiento de red
*   Las <ItemLink id="interface" /> extraen del almacenamiento de red y también empujan a él
*   Las [terminales](../items-blocks-machines/terminals.md) empujan al almacenamiento de red y extraen de él cuando
    insertas o tomas objetos, o para rellenar las ranuras de fabricación
*   Los <ItemLink id="storage_bus" /> en realidad no empujan al almacenamiento ni extraen de él: empujan al inventario
    conectado, o extraen de él, para usarlo como almacenamiento de red (así que en realidad son otros dispositivos los
    que empujan o extraen de *ellos*)

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/import_export_storage.snbt" />

  <BoxAnnotation color="#dddddd" min="8 1 1" max="9 1.3 2">
        Los buses de importación importan al almacenamiento de red las cosas del inventario al que apuntan
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="8 2 1" max="9 3 1.3">
        Insertar en una terminal algo de tu inventario cuenta como que la red lo importa
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="7 0 1" max="8 1 2">
        Las interfaces importan desde su inventario interno si esa ranura no está configurada para almacenar nada, o si
        hay más objetos en ella de los que está configurada para almacenar, así que puedes empujar cosas a ellas para
        insertarlas en la red
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="6 0 1" max="7 1 2">
        Los proveedores de patrones importan desde sus ranuras de retorno internas, así que puedes empujar cosas a ellos
        para insertarlas en la red
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 1 1" max="5 2 2">
        Las unidades ofrecen las celdas insertadas como almacenamiento de red
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3 1 1" max="4 1.3 2">
        Los buses de almacenamiento usan el inventario al que apuntan como almacenamiento de red
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 1 1" max="2 1.3 2">
        Los buses de exportación exportan cosas del almacenamiento de red al inventario al que apuntan
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 2 1" max="2 3 1.3">
        Sacar algo de una terminal cuenta como que la red lo exporta
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 1 1" max="1 2 2">
        Las interfaces exportan a su inventario interno si esa ranura está configurada para almacenar algo, así que
        puedes extraer cosas de ellas para sacarlas de la red
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Es importante tener presentes las acciones o eventos de empujar al almacenamiento de red y extraer de él al diseñar
montajes de automatización y logística.

## Prioridad de almacenamiento

Las prioridades se configuran haciendo clic en la llave inglesa de la parte superior derecha de algunas interfaces
gráficas. Los objetos que entran en la red van primero al almacenamiento de mayor prioridad; si dos almacenamientos
tienen la misma prioridad y uno ya contiene el objeto, prefieren ese antes que cualquier otro. Las celdas con lista
blanca se tratan como si ya contuvieran el objeto cuando están en el mismo grupo de prioridad que otros almacenamientos.
Los objetos que se retiran salen del almacenamiento con menor prioridad. Este sistema hace que, a medida que se insertan
y se retiran objetos del almacenamiento de red, los almacenamientos de mayor prioridad se llenen y los de menor
prioridad se vacíen.
