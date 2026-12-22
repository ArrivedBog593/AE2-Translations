---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Cámara de vibración
  icon: vibration_chamber
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:vibration_chamber
---

# La cámara de vibración

<BlockImage id="vibration_chamber" p:active="true" scale="8" />

Aunque el método principal previsto para dar [energía](../ae2-mechanics/energy.md) a tu red es un
<ItemLink id="energy_acceptor" />, la cámara de vibración puede generar directamente cantidades de AE entre pequeñas y
medianas.

Por defecto (sin [mejoras](upgrade_cards.md) y con la configuración original), produce 40 AE/t.

Cuando el almacenamiento de [energía](../ae2-mechanics/energy.md) de la red está lleno, la cámara de vibración reduce su
ritmo para ahorrar combustible, pero no puede apagarse del todo.

## Ajustes

*   La cámara de vibración da acceso al ajuste global de ver la energía en AE o en E/FE.

## Mejoras

La cámara de vibración admite las siguientes [mejoras](upgrade_cards.md):

*   <ItemLink id="energy_card" />: aumenta la eficiencia de la cámara un +50%, hasta un máximo de +150%, es decir, el
    250% de la eficiencia base.
*   <ItemLink id="speed_card" />: aumenta la velocidad de combustión de la cámara un +50%, hasta un máximo de +150%, es
    decir, el 250% de la potencia base.

## Configuración

Las propiedades de la cámara de vibración se pueden editar en common.json, en la carpeta de AE2 que hay dentro de la
carpeta config de tu directorio `.minecraft\`.

*   `baseEnergyPerFuelTick` establece la eficiencia base, sin mejoras, de la cámara de vibración.
*   `minEnergyPerGameTick` establece la menor generación de energía posible (la cámara siempre gastará combustible
    despacio, aunque la red no necesite energía).
*   `maxEnergyPerGameTick` establece la potencia máxima (y la velocidad), sin mejoras, de la cámara de vibración.

## Receta

<RecipeFor id="vibration_chamber" />
