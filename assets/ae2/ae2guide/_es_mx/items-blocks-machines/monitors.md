---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Monitores
  icon: storage_monitor
  position: 210
categories:
- devices
item_ids:
- ae2:storage_monitor
- ae2:conversion_monitor
---

# Monitores

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/assemblies/monitors.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

Los monitores permiten ver un solo objeto o tipo de fluido e interactuar con él sin abrir una interfaz gráfica.

Los monitores toman el color del [cable](cables.md) en el que están montados.

Si el monitor está en el suelo o en el techo, puedes girarlo con una <ItemLink id="certus_quartz_wrench" />.

Son [subpartes de cable](../ae2-mechanics/cable-subparts.md).

# Monitor de almacenamiento

Muestra un objeto o fluido y su cantidad. Ponlos junto a tus granjas o algo así...

*No* necesita un [canal](../ae2-mechanics/channels.md).

Controles:

*   Haz clic derecho con un objeto, o doble clic derecho con un contenedor de fluido, para que el monitor muestre ese
    objeto o fluido.
*   Haz clic derecho con la mano vacía para borrar el monitor.
*   Haz Shift + clic derecho con la mano vacía para bloquear el monitor.

## Receta

<RecipeFor id="storage_monitor" />

# Monitor de conversión

El monitor de conversión es parecido a un monitor de almacenamiento, pero te permite insertar o extraer el objeto que
tiene configurado.

Si el objeto configurado se puede [fabricar automáticamente](../ae2-mechanics/autocrafting.md) y no hay ninguno
almacenado, al intentar tomar uno se abrirá una pantalla para indicar la cantidad que se va a fabricar.

*Sí* necesita un [canal](../ae2-mechanics/channels.md).

Controles adicionales:

*   Haz clic izquierdo para extraer un stack del objeto configurado (o, si no hay ninguno almacenado, para solicitar su
    fabricación).
*   Haz clic derecho con cualquier objeto para insertarlo.
*   Haz clic derecho con la mano vacía para insertar todas las unidades del objeto configurado que haya en tu
    inventario.

## Receta

<RecipeFor id="conversion_monitor" />
