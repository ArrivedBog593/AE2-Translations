---
navigation:
  title: Primeros pasos (1.20+)
  position: 10
---

<div class="notification is-info">
  La siguiente información solo se aplica a Applied Energistics 2 en Minecraft 1.20 y versiones posteriores.
</div>

# Primeros pasos

## Conseguir los materiales iniciales

<GameScene zoom="4" background="transparent">
  <ImportStructure src="assets/assemblies/meteor_interior.snbt" />
</GameScene>

Para empezar con Applied Energistics 2, primero debes encontrar un [meteorito](ae2-mechanics/meteorites.md). Son
bastante comunes y suelen dejar agujeros enormes en el terreno, así que probablemente ya hayas encontrado uno en tus
viajes. Si no, puedes fabricar una <ItemLink id="meteorite_compass" />, que apuntará hacia el
<ItemLink id="mysterious_cube" /> más cercano.

Una vez que hayas encontrado un meteorito, mina hacia su centro. Encontrarás racimos de cuarzo certus, brotes de cuarzo
certus, [bloques de brotador de certus](items-blocks-machines/budding_certus.md) de varios tipos y un cubo misterioso en
el centro.

Mina los racimos de cuarzo certus y cualquier bloque de cuarzo certus que encuentres. También puedes recoger los bloques
de brotador de certus, pero sin toque de seda se degradarán 1 nivel.

No rompas ningún brotador de certus impecable, ya que incluso con toque de seda se degradará a brotador de certus
defectuoso, y es imposible repararlo para que vuelva a ser impecable.

Mina también el cubo misterioso del centro del meteorito para obtener las 4 prensas de inscripción.

## Cultivar cuarzo certus

<GameScene zoom="4" background="transparent">
<ImportStructure src="assets/assemblies/budding_certus_1.snbt" />
</GameScene>

Los brotes de cuarzo certus salen de los [bloques de brotador de certus](items-blocks-machines/budding_certus.md), de
forma parecida a la amatista. Si rompes un brote que no ha terminado de crecer, soltará un
<ItemLink id="certus_quartz_dust" />, sin que influya la fortuna. Si rompes un racimo completamente crecido, soltará
cuatro <ItemLink id="certus_quartz_crystal" />, y la fortuna aumentará esa cantidad.

Hay 4 niveles de bloques de brotador de certus: impecable, defectuoso, astillado y dañado.

<GameScene zoom="4" background="transparent">
<ImportStructure src="assets/assemblies/budding_blocks.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

Cada vez que un brote crece una etapa más, el bloque de brotador tiene una probabilidad de degradarse un nivel, hasta
convertirse en un simple bloque de cuarzo certus. Se pueden reparar (y crear nuevos bloques de brotador) arrojando el
bloque de brotador (o un bloque de cuarzo certus) al agua con uno o más <ItemLink id="charged_certus_quartz_crystal" />.

<RecipeFor id="damaged_budding_quartz" />

Los bloques de brotador de certus impecables no se degradan y generan certus de forma infinita. Sin embargo, no se
pueden fabricar ni mover con un pico, ni siquiera con toque de seda. (Aunque *sí* se pueden mover con [almacenamiento
espacial](ae2-mechanics/spatial-io.md)).

Por sí solos, los brotes de cuarzo certus crecen muy despacio. Por suerte, el <ItemLink id="growth_accelerator" />
acelera enormemente este proceso cuando se coloca junto al bloque de brotador. Fabricar unos cuantos debería ser tu
primera prioridad.

<GameScene zoom="4" background="transparent">
<ImportStructure src="assets/assemblies/budding_certus_2.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

Si no tienes suficiente cuarzo para hacer también un <ItemLink id="energy_acceptor" /> o una
<ItemLink id="vibration_chamber" />, puedes hacer una <ItemLink id="crank" /> y ponerla en el extremo del acelerador.

Cómo cosechar el certus automáticamente se [describe aquí](example-setups/simple-certus-farm.md).

## Un pequeño inciso sobre el fluix

Otro material que necesitarás es el fluix, con el que ya te habrás topado al hacer los aceleradores de crecimiento. Se
hace arrojando certus cargado, redstone y cuarzo del Nether al agua. Hacerlo automáticamente se "deja como ejercicio
para el lector".

El <ItemLink id="charger" /> es necesario para producir <ItemLink id="charged_certus_quartz_crystal" />, si aún no has
hecho uno.

## Inscribir algunos procesadores

Al saquear un meteorito habrás encontrado cuatro "prensas" rompiendo el cubo misterioso. Se usan en el
<ItemLink id="inscriber" /> para fabricar los tres tipos de procesador.

<ItemGrid>
  <ItemIcon id="silicon_press" />

  <ItemIcon id="logic_processor_press" />

  <ItemIcon id="calculation_processor_press" />

  <ItemIcon id="engineering_processor_press" />
</ItemGrid>

El prensador es una máquina con lados, muy parecida al horno de vainilla. Si insertas desde arriba o desde abajo, los
objetos van a la ranura superior o inferior; si insertas desde un lateral o desde atrás, van a la ranura central. Los
resultados se pueden extraer desde los laterales o desde atrás.

Para facilitar la automatización con tolvas (y quizá reducir el lío de tuberías), los prensadores se pueden girar con
una <ItemLink id="certus_quartz_wrench" />.

Produce unos cuantos procesadores de cada tipo como preparación para el siguiente paso: crear un sistema ME muy básico.
Automatizar la producción de procesadores se "[deja como ejercicio para el
lector](example-setups/processor-automation.md)".

## Tecnología de materia-energía: redes y almacenamiento ME

### ¿Qué es el almacenamiento ME?

Se pronuncia "eme-e" y significa materia-energía.

La materia-energía es el componente principal de Applied Energistics 2: es como un cofre multibloque hecho por un
científico loco, y puede revolucionar tu forma de almacenar. ME es muy diferente de otros sistemas de almacenamiento de
Minecraft, y acostumbrarse puede exigir pensar de otra manera. Pero, una vez que empieces, una enorme cantidad de
almacenamiento en un espacio diminuto y varias terminales de acceso son solo la punta del iceberg de lo que será
posible.

### ¿Qué necesito saber para empezar?

Primero, ME almacena objetos dentro de otros objetos, llamados [celdas de
almacenamiento](items-blocks-machines/storage_cells.md). Hay 5 niveles, cada uno con más almacenamiento que el anterior.
Para usar una celda de almacenamiento, debe estar dentro de un <ItemLink id="me_chest" /> o de una
<ItemLink id="drive" />.

El <ItemLink id="me_chest" /> te muestra el contenido de la celda en cuanto la colocas dentro, y puedes añadir y quitar
objetos como si fuera un <ItemLink id="minecraft:chest" />, con la diferencia de que los objetos se guardan en realidad
en las celdas de almacenamiento, y no en el propio <ItemLink id="me_chest" />.

El <ItemLink id="me_chest" /> es bastante situacional y tiene una utilidad limitada. Para aprovechar AE2 de verdad,
necesitas montar una [red ME](ae2-mechanics/me-network-connections.md).

## Tu primer sistema ME

Ahora que tienes todos los materiales y máquinas básicos de Applied Energistics 2, puedes hacer tu primer sistema ME
(materia-energía). Será muy básico: sin fabricación automática ni logística, solo un almacenamiento sencillo, agradable
y con búsqueda.

<GameScene zoom="6" interactive={true}>
<ImportStructure src="assets/assemblies/tiny_me_system.snbt" />

</GameScene>

*   Tu lista de ingredientes:
    * 1x <ItemLink id="drive" />
    * 1x <ItemLink id="terminal" /> o <ItemLink id="crafting_terminal" />
    * 1x <ItemLink id="energy_acceptor" />
    * Unos cuantos [cables](items-blocks-machines/cables.md), de cristal, cubiertos o inteligentes, pero no densos
    * Unas cuantas [celdas de almacenamiento](items-blocks-machines/storage_cells.md), preferiblemente de 4k por su buen
      equilibrio entre capacidad y tipos (sería más eficiente [particionar](items-blocks-machines/cell_workbench.md) una
      mezcla de 4k y 1k, pero es una complicación en la que no entraremos ahora)
---
1.  Coloca la unidad en el suelo.
2.  El aceptador de energía (y varios otros [dispositivos](ae2-mechanics/devices.md) de AE2) tiene 2 formas, cubo y
    plana. Se puede cambiar de una a otra en una cuadrícula de fabricación. Si tu aceptador de energía es un cubo,
    colócalo junto a la unidad. Si es un cuadrado plano, coloca un cable en la unidad y pon el aceptador sobre él.
3.  Lleva energía al aceptador de energía con un cable, tubería o conducto de tu mod de generación de energía favorito.
4.  Coloca un cable encima de la unidad (o donde quede a la altura de los ojos) y pon en él tu terminal o terminal de
    fabricación.
5.  Mete tus celdas de almacenamiento en la unidad
6.  Obtén beneficios
7.  Juguetea con la configuración de la terminal
8.  Regodéate en tu poder y habilidad supremos
9.  Date cuenta de que esta red es, en el gran esquema de las cosas, bastante pequeña

### Ampliar tu red

Ya tienes algo de almacenamiento básico y acceso a él. Es un buen comienzo, pero seguramente querrás automatizar algún
procesamiento.

Un buen ejemplo es colocar un <ItemLink id="export_bus" /> encima de un horno para meterle menas, y un
<ItemLink id="import_bus" /> debajo del horno para sacar el resultado fundido.

El <ItemLink id="export_bus" /> te permite exportar objetos de la red al inventario al que está conectado, mientras que
el <ItemLink id="import_bus" /> importa a la red los objetos del inventario al que está conectado.

### Superar los límites

A estas alturas probablemente te estés acercando a los 8 [dispositivos](ae2-mechanics/devices.md). Cuando llegues a 9,
tendrás que empezar a gestionar los [canales](ae2-mechanics/channels.md). Muchos dispositivos, aunque no todos,
necesitan un canal para funcionar.

Por defecto, una red admite 8 canales. Cuando superes ese límite, tendrás que añadir un <ItemLink id="controller" /> a
tu red, lo que te permitirá ampliarla muchísimo. Los [cables inteligentes](items-blocks-machines/cables.md) te dejan ver
cómo se reparten los canales por tu red. Úsalos mucho al principio para aprender cómo se comportan los canales, o si
tienes redstone y piedra luminosa de sobra.
