---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: Conexiones de red
  icon: fluix_glass_cable
---

# Conexiones de red

## ¿Qué significa "red"?

Una "red" es un grupo de [dispositivos](../ae2-mechanics/devices.md) enlazados por bloques que pueden dejar pasar
[canales](../ae2-mechanics/channels.md), como los [cables](../items-blocks-machines/cables.md) o las máquinas y
[dispositivos](../ae2-mechanics/devices.md) de bloque completo (<ItemLink id="charger" />, <ItemLink id="interface" />,
<ItemLink id="drive" />, etc.). Técnicamente, en realidad un solo cable ya es una red.

## Un inciso sobre la posición de los dispositivos

En los [dispositivos](../ae2-mechanics/devices.md) que cumplen alguna función específica de la red (como una
<ItemLink id="interface" /> que empuja al [almacenamiento de red](../ae2-mechanics/import-export-storage.md) y extrae de
él, un <ItemLink id="level_emitter" /> que lee el contenido del almacenamiento de red, una <ItemLink id="drive" /> que
es almacenamiento de red, etc.), la posición física del dispositivo no importa.

De nuevo, **la posición física del dispositivo no importa**. Lo único que importa es que el dispositivo esté conectado a
la red (y, claro está, a qué red está conectado).

## Conexiones de red

Una forma sencilla de saber qué está conectado a una red es usar una <ItemLink id="network_tool" />. Te muestra todos
los componentes de la red, así que, si ves cosas que no deberías o no ves cosas que deberías, hay un problema.

Por ejemplo, estas son 2 redes separadas.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/2_networks_1.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="1 2 2">
        Red 1
  </BoxAnnotation>

<BoxAnnotation color="#5CA7CD" min="2 0 0" max="3 2 2">
        Red 2
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Estas también son 2 redes separadas, porque la <ItemLink id="quartz_fiber" /> comparte la
[energía](../ae2-mechanics/energy.md) sin ofrecer conexión de red.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/2_networks_2.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="1 2 2">
        Red 1
  </BoxAnnotation>

  <BoxAnnotation color="#5CA7CD" min="1.3 0 0" max="3 2 2">
        Red 2
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Esto, en cambio, es solo 1 red, y no 2 separadas. El [puente cuántico](../items-blocks-machines/quantum_bridge.md) actúa
como un [cable denso](../items-blocks-machines/cables.md#cable-denso) inalámbrico, así que ambos extremos están en la
misma red.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/actually_1_network.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="7 3 3">
        Todo es 1 red
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Esto también es solo 1 red, porque el color de los [cables](../items-blocks-machines/cables.md) no tiene nada que ver
con las conexiones de red, salvo que los cables de distinto color no se conectan entre sí. Todos los colores se conectan
a los cables de fluix (o "sin color").

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/actually_1_network_2.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="4 2 2">
        Todo es 1 red
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Las conexiones en las subredes

Las [subredes](../ae2-mechanics/subnetworks.md) aprovechan las conexiones de red (y en concreto el **NO** estar
conectadas) para restringir a qué dispositivos tienen acceso otros [dispositivos](../ae2-mechanics/devices.md).

En realidad, una subred no es más que una red separada.

Por ejemplo, fíjate en el [aplicador automático de fortuna a menas](../example-setups/ore-fortuner.md). Aquí hay 3 redes
separadas, y cada una cumple una función específica en el montaje.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/ore_fortuner.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 2" max="3 1 3">
        Red 1: actúa como una subred tubería. Limita aquello a lo que tiene acceso el bus de importación para que
        "almacene" los bloques de mena a través de los planos de formación.
  </BoxAnnotation>

  <BoxAnnotation color="#5CA7CD" min="0 0 0" max="3 1 1">
        Red 2: actúa como otra subred tubería. Limita aquello a lo que tienen acceso los planos de aniquilación, para
        que guarden la mena minada en el barril y no en tu red principal. También hace que no usen canales de la red
        principal.
  </BoxAnnotation>

  <BoxAnnotation color="#82CD5C" min="2 0 1" max="4 1 2">
        Red 3: la red principal, con todo tu almacenamiento y tu fabricación. En realidad solo está aquí para dar
        energía, y en concreto *no* está conectada a las 2 subredes.
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Las conexiones en los túneles punto a punto

Una variante del [túnel punto a punto](../items-blocks-machines/p2p_tunnels.md) mueve [canales](channels.md) en vez de
objetos, fluidos o señales de redstone, y por algún motivo eso confunde a la gente. La red en la que está montado el
túnel no tiene nada que ver con la red que transporta el túnel. *Pueden* ser la misma red, pero no tienen por qué serlo,
y normalmente no lo son.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_channels_network_connection.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="1.98 2 1">
        Red 1: la red transportada (normalmente tu red principal)
  </BoxAnnotation>

  <BoxAnnotation color="#5CA7CD" min="2.02 0 0" max="3.98 1 1">
        Red 2: la red que hace funcionar los túneles punto a punto ME (normalmente *no* es tu red principal)
  </BoxAnnotation>

  <BoxAnnotation color="#915dcd" min="4.02 0 0" max="6 1 1">
        Red 1: la red transportada (normalmente tu red principal)
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Conexiones menos intuitivas

En este caso hay solo 1 red, porque el <ItemLink id="pattern_provider" />, al ser un dispositivo de bloque completo,
actúa como un cable, y el <ItemLink id="inscriber" /> hace lo mismo. Así, la conexión de red pasa a través del proveedor
y del prensador.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/pattern_provider_network_connection_1.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="4 2 2">
        Todo es 1 red
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Para evitarlo (algo útil en muchos montajes de fabricación automática con [subredes](../ae2-mechanics/subnetworks.md)),
puedes hacer clic derecho en el proveedor con una <ItemLink id="certus_quartz_wrench" /> para volverlo direccional; en
ese caso no dejará pasar canales por uno de sus lados.

<Row gap="40">
<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/pattern_provider_network_connection_2.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="1.98 2 2">
        Red 1
  </BoxAnnotation>

  <BoxAnnotation color="#5CA7CD" min="2.02 0 0" max="4 2 2">
        Red 2
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/pattern_provider_directional_connection.snbt" />

  <BoxAnnotation color="#ee3333" min="1 .3 .3" max="1.3 .7 .7">
        Observa que el cable no se conecta
  </BoxAnnotation>

  <IsometricCamera yaw="255" pitch="30" />
</GameScene>
</Row>

Otras partes que no ofrecen conexión de red en su dirección son la mayoría de los
[dispositivos](../ae2-mechanics/devices.md) que son [subpartes](../ae2-mechanics/cable-subparts.md), como los
<ItemLink id="import_bus" />, los <ItemLink id="storage_bus" /> y las <ItemLink id="cable_interface" />.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/subpart_no_connection.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>