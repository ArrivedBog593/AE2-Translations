---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Interfaz
  icon: interface
  position: 210
categories:
- devices
item_ids:
- ae2:interface
- ae2:cable_interface
---

# La interfaz

<Row gap="20">
<BlockImage id="interface" scale="8" />
<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/cable_interface.snbt" />
</GameScene>
</Row>

Las interfaces actúan como un pequeño cofre y tanque de fluidos que se llena desde el [almacenamiento de
red](../ae2-mechanics/import-export-storage.md) y se vacía en él según lo que configures que mantenga en sus ranuras.
Intenta hacerlo en un solo tick del juego, así que puede llenarse o vaciarse hasta 9 stacks por tick, lo que la
convierte en un método rápido de importar o exportar si tienes tuberías de objetos rápidas.

Otra característica útil es que, mientras que la mayoría de los tanques solo pueden almacenar 1 tipo de fluido, las
interfaces pueden almacenar hasta 9, además de objetos. En esencia son cofres/tanques multifluido con algunas funciones
adicionales, y puedes evitar esas funciones si no las conectas a ninguna red. Por eso son útiles en algunos casos muy
concretos en los que quieres almacenar un poco de muchas cosas diferentes.

## Cómo funciona una interfaz por dentro

Como ya se ha dicho, una interfaz es en esencia un cofre/tanque con unos <ItemLink id="import_bus" /> y
<ItemLink id="export_bus" /> superpotentes y un montón de <ItemLink id="level_emitter" />.

<GameScene zoom="3" interactive={true}>
  <ImportStructure src="../assets/assemblies/interface_internals.snbt" />

  <BoxAnnotation color="#dddddd" min="1.3 0.3 1.3" max="9.7 1 1.7">
        Un montón de emisores de nivel para controlar la cantidad que se quiere almacenar
        <GameScene zoom="4" background="transparent">
        <ImportStructure src="../assets/blocks/level_emitter.snbt" />
        </GameScene>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.3 4 1.3" max="9.7 4.7 1.7">
        Un montón de emisores de nivel para controlar la cantidad que se quiere almacenar
        <GameScene zoom="4" background="transparent">
        <ImportStructure src="../assets/blocks/level_emitter.snbt" />
        </GameScene>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.3 1.3 1.3" max="9.7 2 1.7">
        Un montón de buses de importación superpotentes que pueden transferir 1 stack por tick del juego
        <GameScene zoom="4" background="transparent">
        <ImportStructure src="../assets/blocks/import_bus.snbt" />
        </GameScene>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.3 3 1.3" max="9.7 3.7 1.7">
        Un montón de buses de exportación superpotentes que pueden transferir 1 stack por tick del juego
        <GameScene zoom="4" background="transparent">
        <ImportStructure src="../assets/blocks/export_bus.snbt" />
        </GameScene>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 2 1" max="10 3 2">
        9 ranuras internas separadas
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="15" />
</GameScene>

## Interacciones especiales

Las interfaces también tienen algunas funciones especiales con otros [dispositivos](../ae2-mechanics/devices.md) de AE2:

Un <ItemLink id="storage_bus" /> sobre una interfaz sin configurar presentará todo el [almacenamiento de
red](../ae2-mechanics/import-export-storage.md) de la red de la interfaz a la red del bus de almacenamiento, como si la
red de la interfaz fuera un gran cofre sobre el que está el bus. Si configuras la interfaz para que almacene un objeto
en sus ranuras de filtro, esto se desactiva.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/interface_storage.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Los proveedores de patrones tienen una interacción especial con las interfaces de las
[subredes](../ae2-mechanics/subnetworks.md): si la interfaz no está configurada, el proveedor se salta la interfaz por
completo y empuja directamente al [almacenamiento](../ae2-mechanics/import-export-storage.md) de esa subred, sin llenar
la interfaz de lotes de la receta y, lo que es más importante, sin insertar el siguiente lote hasta que haya espacio en
el almacenamiento.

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

## Variantes

Las interfaces tienen 2 variantes: normal y plana/[subparte](../ae2-mechanics/cable-subparts.md). De ello depende por
qué lados se puede acceder a su inventario y por cuáles ofrecen conexión de red.

*   Las interfaces normales permiten meter cosas, sacarlas y acceder a su inventario por todos los lados y, como la
    mayoría de las máquinas de AE2, actúan como un cable que ofrece conexión de red por todos los lados.

*   Las interfaces planas son [subpartes de cable](../ae2-mechanics/cable-subparts.md), así que se pueden colocar varias
    en el mismo cable, lo que permite montajes compactos. Permiten meter cosas, sacarlas y acceder a su inventario por
    su cara, pero no ofrecen conexión de red en ella.

Las interfaces se pueden cambiar entre normal y plana en una cuadrícula de fabricación.

## Ajustes

Las ranuras superiores de la interfaz determinan lo que está configurada para almacenar. Cuando pones algo en ellas o lo
arrastras desde JEI/REI, aparece una llave inglesa que te permite establecer la cantidad.

Haz clic derecho con un contenedor de fluido (como una cubeta o un tanque) para poner como filtro ese fluido en vez del
objeto cubeta o tanque.

Cuando configuras una ranura para que almacene algo, también impides que las máquinas externas inserten otra cosa en
ella.

## Mejoras

La interfaz admite las siguientes [mejoras](upgrade_cards.md):

*   <ItemLink id="fuzzy_card" />: permite que la interfaz filtre por nivel de daño y/o ignore el NBT de los objetos
*   <ItemLink id="crafting_card" />: permite que la interfaz envíe solicitudes a tu sistema de [fabricación
    automática](../ae2-mechanics/autocrafting.md) para conseguir los objetos que desea. Si es posible, saca los objetos
    del almacenamiento antes de solicitar que se fabrique uno nuevo.

## Prioridad

Las prioridades se configuran haciendo clic en la llave inglesa de la parte superior derecha de la interfaz gráfica. Las
interfaces con mayor prioridad reciben sus objetos antes que las de menor prioridad.

## Recetas

<Recipe id="network/blocks/interfaces_interface" />

<RecipeFor id="cable_interface" />
