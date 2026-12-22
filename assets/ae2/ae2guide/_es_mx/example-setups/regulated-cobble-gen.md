---
navigation:
  parent: example-setups/example-setups-index.md
  title: Generador de piedra labrada autorregulado
  icon: minecraft:cobblestone
---

# Generador de piedra labrada autorregulado

Automatizar un generador de piedra labrada es sencillo: basta con apuntar un <ItemLink id="annihilation_plane" /> a un
generador manual normal de vainilla. Sin embargo, eso acabará atascando tu red de piedra labrada, así que conviene
regularlo.

Por cómo funcionan los planos de aniquilación (actúan como los <ItemLink id="import_bus" />), no podemos simplemente
poner un <ItemLink id="level_emitter" /> frente a un <ItemLink id="export_bus" /> con una
<ItemLink id="redstone_card" /> (porque no se puede ir directamente de importación a exportación sin almacenamiento de
por medio). Hay que dar un pequeño rodeo.

Los <ItemLink id="toggle_bus" /> te permiten conectar y desconectar partes de tu red con señales de redstone, pero hacen
que la red se reinicie cada vez. Hay una solución sencilla: poner el bus de conmutación en una
[subred](../ae2-mechanics/subnetworks.md), de modo que solo se reinicie la subred.

Podemos tener una [subred](../ae2-mechanics/subnetworks.md) independiente, con un <ItemLink id="annihilation_plane" /> y
un <ItemLink id="storage_bus" />, que empuje a una <ItemLink id="interface" /> de la red principal. El bus de
conmutación conectará y desconectará la subred de una <ItemLink id="quartz_fiber" />, y así cortará la energía de los
planos.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/regulated_cobble_gen.snbt" />

<BoxAnnotation color="#dddddd" min="3 2 2" max="7 2.3 3">
        (1) Planos de aniquilación: no tienen interfaz gráfica que configurar, pero se pueden encantar con Eficiencia e
        Irrompibilidad para reducir el consumo de energía.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 2 2" max="2.3 3 3">
        (2) Bus de almacenamiento: con su configuración por defecto.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.3 2.3 2" max="2.7 2.7 2.3">
        (3) Bus de conmutación: es muy importante que esté en la subred, y no en la red principal.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.3 3 2.3" max="2.7 3.3 2.7">
        (4) Emisor de nivel: configurado con piedra labrada y la cantidad deseada, en "Emitir cuando los niveles estén
        por debajo del límite".
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 2 3" max="2 3 2">
        (5) Interfaz: con su configuración por defecto.
  </BoxAnnotation>

<DiamondAnnotation pos="0 2.5 1.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

<DiamondAnnotation pos="5 1.5 3.5" color="#00ff00">
        Las escaleras inundadas impiden que el agua fluya y convierta la lava en obsidiana.
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configuraciones

* Los <ItemLink id="annihilation_plane" /> (1) no tienen interfaz gráfica que configurar, pero se pueden encantar con
  Eficiencia e Irrompibilidad para reducir el consumo de energía.
* El <ItemLink id="storage_bus" /> (2) tiene su configuración por defecto.
* El <ItemLink id="toggle_bus" /> (3) debe estar en el lado de la fibra de cuarzo que da a la subred, y no en la red
  principal, o la red principal se reiniciará cada vez que cambie de estado.
* El <ItemLink id="level_emitter" /> (4) está configurado con el objeto y la cantidad deseados, en "Emitir cuando los
  niveles estén por debajo del límite".
* La <ItemLink id="interface" /> (5) tiene su configuración por defecto.

## Cómo funciona

1. El generador de piedra labrada hace algo de piedra labrada.
2. Los <ItemLink id="annihilation_plane" /> rompen la piedra labrada.
3. El <ItemLink id="storage_bus" /> guarda la piedra labrada en la <ItemLink id="interface" />, que la envía a la red
   principal.
4. Cuando la cantidad de piedra labrada de la red principal supera la establecida, el <ItemLink id="level_emitter" />
   deja de enviar la señal y apaga el <ItemLink id="toggle_bus" />.
5. Esto corta la energía de la subred, y los planos de aniquilación dejan de funcionar.
