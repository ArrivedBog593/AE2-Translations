---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Anclaje espacial
  icon: spatial_anchor
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:spatial_anchor
---

# El anclaje espacial

<BlockImage id="spatial_anchor" p:powered="true" scale="8"/>

Los chunks de una red de AE2 tienen que estar cargados para que sus [dispositivos](../ae2-mechanics/devices.md) puedan
funcionar y, si solo está cargada una parte de la red, puede que no funcione bien. El anclaje espacial resuelve este
problema: fuerza la carga de los chunks que ocupa su red. Basta con que un solo cable cruce el borde de un chunk para
que se cargue ese nuevo chunk.

Propaga su "carga" a través de los [puentes cuánticos](quantum_bridge.md), pero no entre dimensiones, así que, si tienes
un puente cuántico al Nether, necesitas un anclaje espacial en la red de tu base y otro en la red del Nether.

Por defecto, también activa los ticks aleatorios en los chunks que carga, pero se puede desactivar en la configuración
de AE2.

Se puede girar con una <ItemLink id="certus_quartz_wrench" />, si por algún motivo quieres hacerlo.

## Ajustes

*   El anclaje espacial da acceso al ajuste global de ver la energía en AE o en E/FE.
*   Se puede mostrar en el mundo un holograma con los chunks que se están cargando.

## Energía

El anclaje espacial usa [energía](../ae2-mechanics/energy.md) según esta ecuación:

e = 80 + (x\*(x+1))/2

donde x es el número de chunks que se están cargando

## Receta

<RecipeFor id="spatial_anchor" />
