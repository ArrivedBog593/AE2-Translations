---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Túneles punto a punto
  icon: me_p2p_tunnel
  position: 210
categories:
- devices
item_ids:
- ae2:me_p2p_tunnel
- ae2:redstone_p2p_tunnel
- ae2:item_p2p_tunnel
- ae2:fluid_p2p_tunnel
- ae2:fe_p2p_tunnel
- ae2:light_p2p_tunnel
---

# Túneles punto a punto

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_tunnels.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Los túneles punto a punto (P2P) son una forma de mover cosas como objetos, fluidos, señales de redstone, energía, luz y
[canales](../ae2-mechanics/channels.md) por una red sin que interactúen directamente con ella. Hay muchas variantes de
túnel punto a punto, pero cada una solo transporta su tipo específico de cosa. En esencia actúan como portales que
conectan directamente dos caras de bloque a distancia. No son bidireccionales: tienen entradas y salidas definidas.

![Portal](../assets/assemblies/p2p_portal.png)

Por ejemplo, la tolva que apunta al túnel punto a punto de objetos actuará como si estuviera conectada directamente al
barril, y los objetos fluirán.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_hopper_barrel.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Sin embargo, dos barriles contiguos no se transfieren objetos entre sí.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_barrel_barrel.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

También hay otras variantes, como el túnel punto a punto de redstone.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_redstone.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Y el túnel punto a punto ME, que mueve canales.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_channels.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Tipos de túnel punto a punto y sintonización

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_tunnels.snbt" />
  <IsometricCamera yaw="180" pitch="90" />
</GameScene>

Hay muchos tipos de túnel punto a punto. Solo el túnel punto a punto ME se puede fabricar directamente; los demás se
obtienen haciendo clic derecho en otros túneles punto a punto con ciertos objetos:
- Los túneles punto a punto ME se eligen haciendo clic derecho con cualquier
  [cable](../items-blocks-machines/cables.md).
- Los túneles punto a punto de redstone se eligen haciendo clic derecho con varios componentes de redstone.
- Los túneles punto a punto de objetos se eligen haciendo clic derecho con un cofre o una tolva.
- Los túneles punto a punto de fluidos se eligen haciendo clic derecho con una cubeta o una botella.
- Los túneles punto a punto de energía se eligen haciendo clic derecho con casi cualquier objeto que contenga energía.
- Los túneles punto a punto de luz se eligen haciendo clic derecho con una antorcha o piedra luminosa

Algunos tipos de túnel tienen peculiaridades. Por ejemplo, los canales de los túneles punto a punto ME no pueden pasar
por otros túneles punto a punto ME, y los túneles punto a punto de energía cobran indirectamente un impuesto del 2.5%
sobre la FE que pasa por ellos, al aumentar su consumo de [energía](../ae2-mechanics/energy.md).

## El uso más habitual del punto a punto

El uso más común de los túneles punto a punto es compactar el transporte de [canales](../ae2-mechanics/channels.md) con
un túnel punto a punto ME. En vez de un haz de cables densos, un solo cable denso puede llevar muchos canales de un
sitio a otro.

En este ejemplo, 8 entradas de túnel punto a punto ME toman 256 canales (8*32) del <ItemLink id="controller" /> de la
red principal, y 8 salidas los sacan en otro sitio. Observa que cada entrada o salida de túnel punto a punto usa 1
canal. Así podemos llevar muchos canales por un cable delgado. Y, como nuestros túneles están en una
[subred](../ae2-mechanics/subnetworks.md) dedicada, ¡ni siquiera gastamos canales de la red principal para hacerlo!
Observa también que, aunque los túneles se pueden colocar directamente contra un controlador, se puede poner un [cable
denso inteligente](../items-blocks-machines/cables.md#cable-inteligente) en medio para ver mejor los canales.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/p2p_compact_channels.snbt" />

  <BoxAnnotation color="#dddddd" min="1.3 1.3 6.3" max="2 2.7 6.7">
        La fibra de cuarzo comparte la energía entre la red principal y la subred punto a punto.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4.1 0 5.7" max="5 2.3 6.4">
        Puedes poner la entrada del túnel directamente en un controlador, o llevar un cable hasta ella.
  </BoxAnnotation>

  <IsometricCamera yaw="225" pitch="30" />
</GameScene>

Como otro ejemplo (que incluye su uso con [puentes cuánticos](quantum_bridge.md)), mira este diagrama de MS Paint que no
me apetece retocar:

![Túneles punto a punto y puentes cuánticos](../assets/diagrams/p2p_quantum_network.png)

## Anidamiento

Sin embargo, no puedes usar esto para enviar infinitos canales por un solo cable. El canal de un túnel punto a punto ME
no pasa por otro túnel punto a punto ME, así que no puedes anidarlos de forma recursiva. Observa que la capa exterior de
túneles punto a punto ME, en los cables rojos, está desconectada. Ten en cuenta que esto solo se aplica a los túneles
punto a punto ME: los demás tipos sí pueden pasar por un túnel punto a punto ME, como se ve en los de redstone, que
funcionan bien.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_nesting.snbt" />
  <IsometricCamera yaw="225" pitch="30" />
</GameScene>

## Vinculación

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_linking_frequency.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Los extremos de una conexión de túnel punto a punto se vinculan con una <ItemLink id="memory_card" />. La frecuencia se
muestra como una matriz de colores de 2x2 en la parte trasera del túnel.
- Shift + clic derecho para generar una nueva frecuencia de vinculación punto a punto.
- Clic derecho para pegar la configuración, las tarjetas de mejora o la frecuencia de vinculación.

El túnel en el que hagas Shift + clic derecho será la entrada, y el túnel en el que hagas clic derecho, la salida.
Puedes tener varias salidas, pero, en los túneles punto a punto ME, los canales que entran se reparten entre las
salidas, así que no puedes duplicar canales.

## Receta

<RecipeFor id="me_p2p_tunnel" />