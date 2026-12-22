---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: E/S espacial
  icon: spatial_storage_cell_2
---

# E/S espacial

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/spatial_storage_1x1x1.snbt" />

  <BoxAnnotation color="#33dd33" min="1 1 1" max="2 2 2">
        El volumen que se va a mover
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />

</GameScene>

La E/S espacial es una forma de cortar y pegar volúmenes físicos de tu mundo. Se puede usar para mover
<ItemLink id="flawless_budding_quartz" />, para tener en tu base una sala cuyo interior puedas cambiar según lo que
necesites, ¡o incluso para mover el portal del End!

Funciona *intercambiando* el volumen definido por otro de idéntico tamaño de la dimensión de almacenamiento espacial:
envía a esa dimensión lo que haya en la estructura de pilones, y lo que hubiera en la dimensión, a la estructura de
pilones.

Esto significa que, si tienes una forma de viajar entre dimensiones (la E/S espacial *se puede* usar para hacer un
teletransportador, pero es muy complejo, un poco chapucero y queda fuera del alcance de esta guía), puedes usar esos
volúmenes como máquinas compactas o dimensiones de bolsillo de tamaño personalizado.

# El montaje multibloque

La E/S espacial requiere una disposición específica de sus componentes para funcionar y para definir el volumen que se
va a cortar y pegar.

Todos los componentes deben estar en la misma [red](me-network-connections.md) para funcionar, y solo puede haber un
montaje de E/S espacial por red. Por eso se recomienda usar una [subred](subnetworks.md).

## El puerto de E/S espacial

<BlockImage id="spatial_io_port" p:powered="true" scale="4" />

El <ItemLink id="spatial_io_port" /> controla la operación de E/S espacial. Muestra las estadísticas del montaje
multibloque y contiene las [celdas espaciales](../items-blocks-machines/spatial_cells.md)

Muestra:
- La [energía](energy.md) almacenada y máxima de la red
- La energía necesaria para realizar la operación. Puede ser bastante y se consume al instante, así que asegúrate de
  tener suficientes [celdas de energía](../items-blocks-machines/energy_cells.md) para almacenarla toda.
- La eficiencia de la estructura de pilones
- El tamaño del volumen definido

Para realizar una operación de E/S espacial, pon una celda de almacenamiento espacial en la ranura de entrada y dale al
puerto de E/S espacial un pulso de redstone. Entonces *intercambiará* el volumen que hay entre los pilones por el
volumen de la dimensión de almacenamiento espacial. Esto significa que, si envías unos bloques a la dimensión de
almacenamiento espacial, *luego pones otros bloques entre los pilones*, devuelves la celda a la ranura de entrada y
activas el puerto de E/S otra vez, el segundo grupo de bloques desaparecerá y reaparecerá el primero.

**CUIDADO: cualquier entidad que haya en el volumen definido, incluido tú, se irá con él, y, si no tienes forma de
salir, quedarás atrapado en la dimensión de almacenamiento espacial, en una caja oscura y vacía.** ¡Úsalo para gastarles
bromas a tus amigos!

## Pilones

<BlockImage id="spatial_pylon" p:powered_on="true" scale="4" />

Los <ItemLink id="spatial_pylon" /> son la parte principal de un montaje de E/S espacial, y definen el volumen afectado.

El volumen se define por la caja que delimita el exterior de los pilones, reducida 1 bloque en todas las direcciones.

Las reglas son:
- Tamaño mínimo de 3x3x3 (que define un volumen de 1x1x1)
- Todos los pilones espaciales deben estar en el exterior de la caja delimitadora
- Todos los pilones espaciales deben estar en la misma red
- Todos los pilones deben medir al menos 2 bloques de largo

Por ejemplo, supón que quieres definir un volumen de 3x3x3. Según la regla 2, todos los pilones deben estar dentro de
una capa exterior de 5x5x5 alrededor del volumen que quieres definir. Pueden estar casi en cualquier disposición,
siempre que queden dentro de esa capa de 5x5x5 y 1 bloque de grosor.

<GameScene zoom="4" interactive={true}>
<ImportStructure src="../assets/assemblies/spatial_storage_3x3x3_pylon_demonstration.snbt" />

<BoxAnnotation color="#33dd33" min="1 1 1" max="4 4 4">
        El volumen que se va a mover
  </BoxAnnotation>

<BoxAnnotation color="#3333ff" min="5 5 0" max="0 0 5">
  </BoxAnnotation>

<IsometricCamera yaw="195" pitch="30" />
</GameScene>

Un montaje más razonable es este:

<GameScene zoom="4" interactive={true}>
<ImportStructure src="../assets/assemblies/better_spatial_storage_3x3x3.snbt" />

<BoxAnnotation color="#33dd33" min="1 1 1" max="4 4 4">
        El volumen que se va a mover
  </BoxAnnotation>

<BoxAnnotation color="#3333ff" min="5 5 0" max="0 0 5">
  </BoxAnnotation>

<IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Eficiencia

La eficiencia de la estructura de pilones depende de cuánto llenes de la capa exterior. Los montajes mínimos alrededor
de volúmenes grandes serán muy ineficientes y pueden requerir *miles de millones* de AE.

## Dimensiones de las celdas

Una vez usada, una [celda espacial](../items-blocks-machines/spatial_cells.md) adquiere unas dimensiones XYZ definidas
de forma permanente (p. ej., 3x4x2) y queda vinculada a un volumen de la dimensión de almacenamiento espacial. **NO
PUEDES REINICIAR, REFORMATEAR NI CAMBIAR EL TAMAÑO DE UNA CELDA ESPACIAL DESPUÉS DE USARLA.** Haz una celda nueva si
quieres usar otras dimensiones.

No son las mismas dimensiones que aparecen en el nombre de la celda: una celda de 16^3 puede tener cualquier dimensión
*hasta* 16x16x16

Ten en cuenta que este volumen tiene dirección y no se puede girar. Un volumen de 2x2x3 no es lo mismo que uno de 3x2x2,
aunque tengan el mismo tamaño.

Si las dimensiones XYZ de una celda no coinciden con el volumen definido (que se ve en el puerto de E/S), el puerto de
E/S no funcionará.