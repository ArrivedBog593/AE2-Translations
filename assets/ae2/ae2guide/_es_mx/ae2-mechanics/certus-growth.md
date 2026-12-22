---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: Crecimiento de certus
  icon: quartz_cluster
---

# Crecimiento de certus

## Básicamente copiado y pegado de la página de primeros pasos

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/budding_certus_1.snbt" />
</GameScene>

Los brotes de cuarzo certus salen de los [bloques de brotador de certus](../items-blocks-machines/budding_certus.md), de
forma parecida a la amatista. Si rompes un brote que no ha terminado de crecer, soltará un
<ItemLink id="certus_quartz_dust" />, sin que influya la fortuna. Si rompes un racimo completamente crecido, soltará
cuatro <ItemLink id="certus_quartz_crystal" />, y la fortuna aumentará esa cantidad.

Hay 4 niveles de bloques de brotador de certus: impecable, defectuoso, astillado y dañado, y al principio los encuentras
en los [meteoritos](../ae2-mechanics/meteorites.md).

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/budding_blocks.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Cada vez que un brote crece una etapa más, el bloque de brotador tiene una probabilidad de degradarse un nivel, hasta
convertirse en un simple bloque de cuarzo certus. Se pueden reparar (y crear nuevos bloques de brotador) arrojando el
bloque de brotador (o un bloque de cuarzo certus) al agua con uno o más <ItemLink id="charged_certus_quartz_crystal" />.

<RecipeFor id="damaged_budding_quartz" />

Los bloques de brotador de certus impecables no se degradan y generan certus de forma infinita. Sin embargo, no se
pueden fabricar ni mover con un pico, ni siquiera con toque de seda. (Aunque *sí* se pueden mover con [almacenamiento
espacial](../ae2-mechanics/spatial-io.md)).

Por sí solos, los brotes de cuarzo certus crecen muy despacio. Por suerte, el <ItemLink id="growth_accelerator" />
acelera enormemente este proceso cuando se coloca junto al bloque de brotador. Fabricar unos cuantos debería ser tu
primera prioridad.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/budding_certus_2.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Por interacciones complejas, cada lado del bloque de brotador que está cubierto reduce la velocidad de crecimiento total
del bloque, y eso acaba pesando más que el efecto de añadir aceleradores. Las pruebas empíricas muestran lo siguiente:

![Objetos/min por proporción](../assets/diagrams/certus_farm_speed_chart_1.png)

![montajes habituales](../assets/diagrams/certus_farm_speed_chart_2.png)

Si no tienes suficiente cuarzo para hacer también un <ItemLink id="energy_acceptor" /> o una
<ItemLink id="vibration_chamber" />, puedes hacer una <ItemLink id="crank" /> y ponerla en el extremo del acelerador.

Cómo cosechar el certus automáticamente se [describe aquí](../example-setups/simple-certus-farm.md).