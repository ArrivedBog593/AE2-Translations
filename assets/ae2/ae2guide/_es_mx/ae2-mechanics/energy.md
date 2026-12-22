---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: Energía
  icon: energy_cell
---

# Energía

Tu red necesita energía para funcionar. Las redes tienen una reserva de energía de la que los
[dispositivos](../ae2-mechanics/devices.md) toman directamente, y que las <ItemLink id="vibration_chamber" /> y los
<ItemLink id="energy_acceptor" /> (y los <ItemLink id="controller" />) van llenando. Puedes ver las estadísticas de
energía de una red haciendo clic derecho en cualquier parte de ella con una <ItemLink id="network_tool" />, o haciendo
clic derecho en su controlador, si lo tiene. Como la energía se almacena y se distribuye en toda la red, no hay límites
de transferencia: los dispositivos pueden tomar cantidades de energía tan altas como quieran, y los aceptadores de
energía pueden recibirla a una velocidad prácticamente ilimitada, solo limitada por tu almacenamiento de energía.

## Recibir energía

<Row>
  <BlockImage id="energy_acceptor" scale="4" />

  <GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/blocks/cable_energy_acceptor.snbt" />
  </GameScene>

  <BlockImage id="controller" p:state="online" scale="4" />

  <BlockImage id="vibration_chamber" p:active="true" scale="4" />
  
  <BlockImage id="crystal_resonance_generator" scale="4" />
</Row>

AE2 no usa internamente Forge Energy (en Forge) ni TechReborn Energy (en Fabric). En su lugar las convierte a su propia
unidad, AE. Esta conversión es en un solo sentido. La energía la pueden convertir los <ItemLink id="energy_acceptor" />
y los <ItemLink id="controller" />, aunque las caras del controlador se aprovechan mejor para tener más
[canales](../ae2-mechanics/channels.md). También la pueden generar las <ItemLink id="vibration_chamber" />, o de forma
pasiva un <ItemLink id="crystal_resonance_generator" />, pero AE2 está pensado para usarse con otros mods tecnológicos
que generan energía mejor.

Todo esto significa que, al planear la distribución de energía de tu base, lo mejor es considerar una red de AE2 como
una sola máquina multibloque grande.

Las proporciones de conversión de Forge Energy y TechReborn Energy son:

*   2 FE = 1 AE (Forge)
*   1 E = 2 AE (Fabric)

## Almacenamiento de energía

<Row>
  <BlockImage id="energy_cell" scale="4" p:fullness="4" />

  <BlockImage id="dense_energy_cell" scale="4" p:fullness="4" />

  <BlockImage id="creative_energy_cell" scale="4" />
</Row>

Por razones bastante obvias, una red no puede recibir ni consumir en un tick del juego más energía de la que puede
almacenar. Si una red solo puede almacenar 800 AE, cuando sus [dispositivos](../ae2-mechanics/devices.md) pidan energía
solo podrán usar hasta 800 AE (suponiendo que el almacenamiento esté lleno), y un aceptador de energía solo podrá
insertar hasta 800 AE en la red (suponiendo que esté vacío).

Esta es una causa habitual de comportamientos extraños: alguien hace una red pequeña con solo un aceptador de energía,
una unidad, una terminal y algunos dispositivos, e intenta volcar muchos objetos de su inventario en la red. Insertar
muchos objetos a la vez requiere más energía de la que la red tiene almacenada en ese tick del juego, así que algunos no
se insertan, y la red se queda sin energía y se reinicia.

**Esto se soluciona añadiendo celdas de energía.**

Las redes tienen una reserva de energía incorporada de 25 AE por cada cable, máquina o parte.

Los <ItemLink id="controller" /> tienen un pequeño almacenamiento interno de energía, de 8k AE por bloque.

La <ItemLink id="energy_cell" /> puede almacenar 200k AE (tanto como 25 bloques de controlador), y una sola debería
bastar en la mayoría de los casos para soportar con holgura los picos del uso normal de la red.

La <ItemLink id="dense_energy_cell" /> puede almacenar 1.6M AE (tanto como 8 celdas de energía), y es ideal cuando
quieres que una red funcione con energía almacenada, o para soportar el enorme consumo instantáneo de los montajes
grandes de [almacenamiento espacial](spatial-io.md).

La <ItemLink id="creative_energy_cell" /> es un objeto del modo creativo para hacer pruebas, que da un PODEEEER
ILIMITADO o algo así.
