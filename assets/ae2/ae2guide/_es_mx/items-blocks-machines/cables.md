---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Cables
  icon: fluix_glass_cable
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:white_glass_cable
- ae2:orange_glass_cable
- ae2:magenta_glass_cable
- ae2:light_blue_glass_cable
- ae2:yellow_glass_cable
- ae2:lime_glass_cable
- ae2:pink_glass_cable
- ae2:gray_glass_cable
- ae2:light_gray_glass_cable
- ae2:cyan_glass_cable
- ae2:purple_glass_cable
- ae2:blue_glass_cable
- ae2:brown_glass_cable
- ae2:green_glass_cable
- ae2:red_glass_cable
- ae2:black_glass_cable
- ae2:fluix_glass_cable
- ae2:white_covered_cable
- ae2:orange_covered_cable
- ae2:magenta_covered_cable
- ae2:light_blue_covered_cable
- ae2:yellow_covered_cable
- ae2:lime_covered_cable
- ae2:pink_covered_cable
- ae2:gray_covered_cable
- ae2:light_gray_covered_cable
- ae2:cyan_covered_cable
- ae2:purple_covered_cable
- ae2:blue_covered_cable
- ae2:brown_covered_cable
- ae2:green_covered_cable
- ae2:red_covered_cable
- ae2:black_covered_cable
- ae2:fluix_covered_cable
- ae2:white_covered_dense_cable
- ae2:orange_covered_dense_cable
- ae2:magenta_covered_dense_cable
- ae2:light_blue_covered_dense_cable
- ae2:yellow_covered_dense_cable
- ae2:lime_covered_dense_cable
- ae2:pink_covered_dense_cable
- ae2:gray_covered_dense_cable
- ae2:light_gray_covered_dense_cable
- ae2:cyan_covered_dense_cable
- ae2:purple_covered_dense_cable
- ae2:blue_covered_dense_cable
- ae2:brown_covered_dense_cable
- ae2:green_covered_dense_cable
- ae2:red_covered_dense_cable
- ae2:black_covered_dense_cable
- ae2:fluix_covered_dense_cable
- ae2:white_smart_cable
- ae2:orange_smart_cable
- ae2:magenta_smart_cable
- ae2:light_blue_smart_cable
- ae2:yellow_smart_cable
- ae2:lime_smart_cable
- ae2:pink_smart_cable
- ae2:gray_smart_cable
- ae2:light_gray_smart_cable
- ae2:cyan_smart_cable
- ae2:purple_smart_cable
- ae2:blue_smart_cable
- ae2:brown_smart_cable
- ae2:green_smart_cable
- ae2:red_smart_cable
- ae2:black_smart_cable
- ae2:fluix_smart_cable
- ae2:white_smart_dense_cable
- ae2:orange_smart_dense_cable
- ae2:magenta_smart_dense_cable
- ae2:light_blue_smart_dense_cable
- ae2:yellow_smart_dense_cable
- ae2:lime_smart_dense_cable
- ae2:pink_smart_dense_cable
- ae2:gray_smart_dense_cable
- ae2:light_gray_smart_dense_cable
- ae2:cyan_smart_dense_cable
- ae2:purple_smart_dense_cable
- ae2:blue_smart_dense_cable
- ae2:brown_smart_dense_cable
- ae2:green_smart_dense_cable
- ae2:red_smart_dense_cable
- ae2:black_smart_dense_cable
- ae2:fluix_smart_dense_cable
---

# Cables

<GameScene zoom="3" background="transparent">
  <ImportStructure src="../assets/assemblies/cables.snbt" />
  <IsometricCamera yaw="180" pitch="30" />
</GameScene>

Aunque las redes ME también se forman entre máquinas adyacentes compatibles con ME, los cables son la forma principal de
extender una red ME por áreas más grandes.

Se pueden usar cables de distintos colores para que los cables adyacentes no se conecten entre sí, lo que permite
repartir los [canales](../ae2-mechanics/channels.md) de forma más eficiente. También influyen en el color de las
terminales conectadas a ellos, así que no todas tus terminales tienen que ser moradas. Los cables de fluix se conectan a
todos los demás colores.

Ten en cuenta que **LOS CANALES NO TIENEN NADA QUE VER CON EL COLOR DE LOS CABLES**. Lo único que hace el color es
impedir que los cables se conecten.

## Una nota importante

**Si no conoces AE2 ni los canales, usa cable inteligente y cable denso inteligente siempre que puedas. Te mostrarán
cómo se reparten los canales por tu red, y así se entiende mejor su comportamiento.**

## Otra nota

**No son tuberías de objetos, fluidos, energía, etc.** No tienen inventario interno, y los proveedores de patrones y las
máquinas no "empujan" a ellos; lo único que hacen es conectar entre sí los [dispositivos](../ae2-mechanics/devices.md)
de AE2 en una red.

## Cable de vidrio

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/fluix_glass_cable.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

El <ItemLink id="fluix_glass_cable" /> es el cable más sencillo de hacer, y transfiere energía y hasta 8
[canales](../ae2-mechanics/channels.md). Existe en 17 colores, con fluix como color por defecto, y se puede teñir de
cualquier color con cualquiera de los 16 tintes.

Para fabricar cables de colores, rodea un tinte cualquiera con 8 cables del mismo tipo (el color de los cables no
importa, pero deben ser del mismo tipo: de vidrio, inteligente, etc.). También puedes pintar los cables en el mundo con
cualquier brocha compatible con Forge.

Puedes fabricar cualquier cable de color con una cubeta de agua para quitarle el tinte.

Puedes cubrir el cable con lana para crear <ItemLink id="fluix_covered_cable" />, y fabricar
<ItemLink id="fluix_smart_cable" /> para hacerte una mejor idea de lo que ocurre con tus
[canales](../ae2-mechanics/channels.md).

<RecipeFor id="fluix_glass_cable" />

<RecipeFor id="blue_glass_cable" />

## Cable cubierto

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/fluix_covered_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

La variante cubierta no ofrece ninguna ventaja de juego sobre el <ItemLink id="fluix_glass_cable" />. Eso sí, se puede
usar como alternativa estética si prefieres su aspecto.

Se puede colorear igual que el <ItemLink id="fluix_glass_cable" />. Con cuatro <ItemLink id="fluix_covered_cable" />,
redstone y piedra luminosa se fabrica <ItemLink id="fluix_covered_dense_cable" />.

<Recipe id="network/cables/covered_fluix" />

<RecipeFor id="blue_covered_cable" />

## Cable denso

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/fluix_covered_dense_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Cable de mayor capacidad. Puede transportar 32 canales, a diferencia de los cables normales, que solo transportan 8. Sin
embargo, no admite buses, así que primero tienes que pasar del denso a un cable más pequeño (como el
<ItemLink id="fluix_glass_cable" /> o el <ItemLink id="fluix_smart_cable" />) antes de usar buses o paneles.

Los cables densos modifican ligeramente el comportamiento de "camino más corto" de los canales: los canales toman el
camino más corto hasta un cable denso, y luego el camino más corto por ese cable denso hasta un controlador.

<Recipe id="network/cables/dense_covered_fluix" />

<RecipeFor id="blue_covered_dense_cable" />

## Cable inteligente

<Row>
<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/fluix_smart_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>
<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/fluix_smart_dense_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>
</Row>

Aunque se parecen algo al <ItemLink id="fluix_covered_cable" />, sirven para diagnosticar, porque muestran el uso de
canales en los propios cables: los canales aparecen como líneas de color iluminadas que recorren la franja negra de los
cables, y así entiendes cómo se usan los canales en tu red. En los cables inteligentes normales, los cuatro primeros
canales se muestran como líneas del color del cable, y los cuatro siguientes, como líneas blancas. En el cable denso
inteligente, cada franja representa 4 canales.

En las redes con un <ItemLink id="controller" />, las líneas de los cables muestran el camino exacto que toman los
canales.

En las redes ad hoc, en cambio, los cables inteligentes muestran el número de canales en uso en toda la red, y no el
número de canales que pasan por ese cable en concreto.

También se pueden colorear igual que el <ItemLink id="fluix_glass_cable" />.

<Recipe id="network/cables/smart_fluix" />

<Recipe id="network/cables/dense_smart_fluix" />

<RecipeFor id="blue_smart_cable" />
