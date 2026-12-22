---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Brotador de cuarzo certus
  icon: flawless_budding_quartz
  position: 010
categories:
- misc ingredients blocks
item_ids:
- ae2:flawless_budding_quartz
- ae2:flawed_budding_quartz
- ae2:chipped_budding_quartz
- ae2:damaged_budding_quartz
- ae2:small_quartz_bud
- ae2:medium_quartz_bud
- ae2:large_quartz_bud
- ae2:quartz_cluster
---

# Brotador de cuarzo certus

(consulta también [Crecimiento de certus](../ae2-mechanics/certus-growth.md))

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/budding_blocks.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Los brotes de cuarzo certus salen de los bloques de brotador de certus, de forma parecida a la amatista. Estos se
encuentran en los [meteoritos](../ae2-mechanics/meteorites.md). Hay 4 niveles de bloques de brotador de certus:
impecable, defectuoso, astillado y dañado. La forma más fácil de identificarlos es con un mod como HWYLA, Jade, The One
Probe, etc. (o con la pantalla de F3)

En el brotador de certus defectuoso, astillado y dañado, cada vez que un brote crece una etapa más, el bloque de
brotador tiene una probabilidad de degradarse un nivel, hasta convertirse en un simple <ItemLink id="quartz_block" />.

El brotador de certus impecable no se degrada al crecer los brotes, y actúa como una fuente infinita.

Si se rompen con un pico normal, los bloques de brotador de certus se degradan 1 nivel. Si se rompen con un pico
encantado con Toque de seda, no se degradan, a menos que fueran impecables. **Esto significa que los bloques de brotador
de certus impecables no se pueden recoger y mover con un pico**. En su lugar, se puede usar el [almacenamiento
espacial](../ae2-mechanics/spatial-io.md) para cortarlos y pegarlos en otro sitio.

## Recetas

El brotador de certus defectuoso, astillado y dañado se fabrica arrojando al agua el nivel anterior de bloque de
brotador (o un <ItemLink id="quartz_block" />) con uno o más <ItemLink id="charged_certus_quartz_crystal" />.

El brotador de certus impecable no se puede fabricar, solo se encuentra en el mundo.

<Row>
  <RecipeFor id="damaged_budding_quartz" />

  <RecipeFor id="chipped_budding_quartz" />

  <RecipeFor id="flawed_budding_quartz" />
</Row>
