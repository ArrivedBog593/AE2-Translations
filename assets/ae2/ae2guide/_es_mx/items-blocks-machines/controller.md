---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Controlador
  icon: controller
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:controller
---

# El controlador

<BlockImage id="controller" p:state="online" scale="8" />

El controlador es el centro de distribución de una [red ME](../ae2-mechanics/me-network-connections.md). Sin él, una red
es "ad hoc" y solo puede tener un máximo de 8 [dispositivos](../ae2-mechanics/devices.md) que usen canales en total.

No es posible tener 2 controladores en una misma [red ME](../ae2-mechanics/me-network-connections.md).

El controlador ofrece 32 [canales](../ae2-mechanics/channels.md) por cara.

El controlador necesita 6 AE/t por cada bloque de controlador para funcionar. Cada bloque de controlador puede almacenar
8000 AE, así que las redes grandes pueden necesitar más almacenamiento de energía. Consulta
[Energía](../ae2-mechanics/energy.md) para más detalles.

Los controladores multibloque se pueden construir con bastante libertad de forma.

<GameScene zoom="2" background="transparent">
  <ImportStructure src="../assets/assemblies/controllers.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Sin embargo, hay que cumplir algunas reglas:

1.  Todos los bloques de controlador de una [red ME](../ae2-mechanics/me-network-connections.md) deben estar conectados;
    si no, los bloques se pondrán rojos.
2.  El tamaño del controlador no debe pasar de 7x7x7; si no, se pondrá rojo.
3.  Un controlador puede tener 2 bloques adyacentes en como máximo 1 eje; si un bloque incumple esta regla, se
    desactivará y se pondrá rojo.

<GameScene zoom="2" background="transparent">
  <ImportStructure src="../assets/assemblies/controller_rules.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Si se cumplen todas las reglas y tiene energía, el controlador debería brillar e ir cambiando de color.

Puedes hacer clic derecho en un controlador para abrir la misma interfaz gráfica que la de
una <ItemLink id="network_tool" />

## Receta

<RecipeFor id="controller" />
