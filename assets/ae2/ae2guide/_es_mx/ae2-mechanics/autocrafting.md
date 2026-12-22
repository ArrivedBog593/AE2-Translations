---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: Fabricación automática
  icon: pattern_provider
---

# Fabricación automática

### La más importante

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/autocraft_setup_greebles.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

La fabricación automática es una de las funciones principales de AE2. En vez de tener que fabricar a mano la cantidad
correcta de cada subingrediente y trabajar como un *plebeyo* cualquiera, puedes pedirle a tu sistema ME que lo haga por
ti. O fabricar objetos automáticamente y exportarlos a algún sitio. O mantener en reserva ciertas cantidades de objetos
gracias a un ingenioso comportamiento emergente. También funciona con fluidos y, si tienes ciertos complementos para
otros tipos de material de mods, como los gases de Mekanism, también con esos materiales. Es estupenda.

Es un tema bastante complejo, así que agárrate y vamos allá.

Un montaje de fabricación automática consta de 3 cosas:
- Lo que envía la solicitud de fabricación
- La CPU de fabricación
- El <ItemLink id="pattern_provider" />.

Esto es lo que ocurre:

1.  Algo crea una solicitud de fabricación. Puedes ser tú, haciendo clic en la terminal en algo que se pueda fabricar
    automáticamente, o un bus de exportación o una interfaz con una tarjeta de fabricación que solicita uno de los
    objetos que tiene configurado exportar o almacenar.

*   (**IMPORTANTE:** usa la tecla que tengas asignada a "copiar bloque" (normalmente el clic central) para solicitar la
    fabricación de algo que ya tienes almacenado; puede entrar en conflicto con los mods que ordenan el inventario).

2.  El sistema ME calcula los ingredientes necesarios y los pasos de fabricación previos para cumplir la solicitud, y
    los guarda en la CPU de fabricación seleccionada

3.  El <ItemLink id="pattern_provider" /> con el [patrón](../items-blocks-machines/patterns.md) correspondiente empuja
    los ingredientes indicados en el patrón a cualquier inventario adyacente. En el caso de una receta de mesa de
    trabajo (un "patrón de fabricación"), será un <ItemLink id="molecular_assembler" />. En el caso de cualquier otra
    receta (un "patrón de procesamiento"), será otro bloque, una máquina o algún montaje elaborado controlado por
    redstone.

4.  El resultado de la fabricación vuelve al sistema de alguna forma, ya sea por un bus de importación, por una interfaz
    o empujándolo de vuelta a un proveedor de patrones. **Ten en cuenta que tiene que producirse un evento de "entrada
    de un objeto en el sistema": no basta con llevar el resultado por una tubería a un cofre con un
    <ItemLink id="storage_bus" />.**

5.  Si esa fabricación es un requisito de otra de la misma solicitud, los objetos se guardan en esa CPU de fabricación y
    luego se usan en la siguiente.

## Recetas recursivas

<ItemImage id="minecraft:netherite_upgrade_smithing_template" scale="4" />

Una cosa que el algoritmo de fabricación automática *no puede* manejar son las recetas recursivas. Por ejemplo, las
recetas de duplicación como "1 polvo de redstone = 2 polvos de redstone", al arrojar redstone a una piscina de maná de
Botania. Otro ejemplo son los moldes de herrería de Minecraft vainilla. Sin embargo, hay [una forma de manejar estas
recetas](../example-setups/recursive-crafting-setup.md).

# Patrones

<ItemImage id="crafting_pattern" scale="4" />

Los patrones se crean en una <ItemLink id="pattern_encoding_terminal" /> a partir de patrones en blanco.

Hay varios tipos de patrón para distintas cosas:

*   Los <ItemLink id="crafting_pattern" /> codifican recetas de la mesa de trabajo. Se pueden poner directamente en un
    <ItemLink id="molecular_assembler" /> para que fabrique el resultado cada vez que reciba los ingredientes, pero su
    uso principal es en un <ItemLink id="pattern_provider" /> junto a un ensamblador molecular. En ese caso los
    proveedores de patrones se comportan de forma especial y envían el patrón correspondiente junto con los ingredientes
    a los ensambladores adyacentes. Como los ensambladores expulsan automáticamente los resultados a los inventarios
    adyacentes, basta con un ensamblador en un proveedor de patrones para automatizar los patrones de fabricación.

***

*   Los <ItemLink id="smithing_table_pattern" /> se parecen mucho a los patrones de fabricación, pero codifican recetas
    de la mesa de herrería. También se automatizan con un proveedor de patrones y un ensamblador molecular, y funcionan
    exactamente igual. De hecho, los patrones de fabricación, de herrería y de cortapiedras se pueden usar en el mismo
    montaje.

***

*   Los <ItemLink id="stonecutting_pattern" /> se parecen mucho a los patrones de fabricación, pero codifican recetas
    del cortapiedras. También se automatizan con un proveedor de patrones y un ensamblador molecular, y funcionan
    exactamente igual. De hecho, los patrones de fabricación, de herrería y de cortapiedras se pueden usar en el mismo
    montaje.

***

*   Los <ItemLink id="processing_pattern" /> son los que dan mucha de su flexibilidad a la fabricación automática. Son
    el tipo más general, y simplemente dicen: "si un proveedor de patrones empuja estos ingredientes a los inventarios
    adyacentes, el sistema ME recibirá estos objetos en algún momento del futuro cercano o lejano". Con ellos fabricarás
    automáticamente con casi cualquier máquina de mods, con hornos y similares. Como son tan generales y les da igual lo
    que ocurra entre empujar los ingredientes y recibir el resultado, puedes hacer cosas muy extravagantes, como meter
    los ingredientes en toda una cadena de producción compleja que clasifique cosas, tome otros ingredientes de granjas
    de producción infinita, imprima el guion completo de Bee Movie... Al sistema ME le da igual, siempre que reciba el
    resultado que indica el patrón. De hecho, ni siquiera le importa si los ingredientes tienen algo que ver con el
    resultado. Podrías codificar un patrón como "1 tablones de cerezo ⇒ 1 estrella del Nether", hacer que tu granja de
    Withers mate a un Wither al recibir unos tablones de cerezo, y la automatización funcionaría.

Se pueden usar varios <ItemLink id="pattern_provider" /> con patrones idénticos, y trabajan en paralelo. Además, puedes
hacer que un patrón diga, por ejemplo, 8 de piedra labrada = 8 de piedra en vez de 1 de piedra labrada = 1 de piedra, y
el proveedor de patrones meterá 8 bloques de piedra labrada en tu montaje de fundición en cada operación en vez de uno
por uno.

## La forma más general de "patrón"

En realidad hay una forma de "patrón" todavía más general que un patrón de procesamiento. Un
<ItemLink id="level_emitter" /> con una tarjeta de fabricación se puede configurar para que emita una señal de redstone
con la que fabricar algo. Este "patrón" no define los ingredientes, ni le importan. Lo único que dice es: "si emites
redstone desde este emisor de nivel, el sistema ME recibirá este objeto en algún momento del futuro cercano o lejano".
Se suele usar para activar y desactivar granjas infinitas que no necesitan ingredientes, o para activar un sistema que
maneja recetas recursivas (que la fabricación automática normal no entiende) como, por ejemplo, "1 de piedra labrada = 2
de piedra labrada", si tienes una máquina que la duplique.

# La CPU de fabricación

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/crafting_cpus.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Las CPU de fabricación gestionan las solicitudes o trabajos de fabricación. Guardan los ingredientes intermedios
mientras se realizan trabajos de varios pasos, e influyen en lo grandes que pueden ser los trabajos y, en cierta medida,
en lo rápido que se completan. Son multibloques, y deben ser prismas rectangulares con al menos 1 almacenamiento de
fabricación.

Las CPU de fabricación se componen de:

*   (Obligatorio) [Almacenamientos de fabricación](../items-blocks-machines/crafting_cpu_multiblock.md), disponibles en
    todos los tamaños de celda habituales (1k, 4k, 16k, 64k, 256k). Guardan los ingredientes y los ingredientes
    intermedios de una fabricación, así que la CPU necesita más almacenamientos, o más grandes, para los trabajos con
    más ingredientes.
*   (Opcional) <ItemLink id="crafting_accelerator" />: hacen que el sistema envíe lotes de ingredientes desde los
    proveedores de patrones con más frecuencia. Así, por ejemplo, un proveedor de patrones rodeado de 6 ensambladores
    moleculares puede enviar ingredientes a los 6 a la vez (y por tanto usarlos) en vez de solo a uno.
*   (Opcional) <ItemLink id="crafting_monitor" />: muestran el trabajo que la CPU está realizando en ese momento. Se
    pueden colorear con un <ItemLink id="color_applicator" />
*   (Opcional) <ItemLink id="crafting_unit" />: simplemente rellenan espacio para que la CPU sea un prisma rectangular.

Cada CPU de fabricación se encarga de 1 solicitud o trabajo, así que, si quieres solicitar a la vez un procesador de
cálculo y 256 de piedra lisa, necesitas 2 multibloques de CPU.

Se pueden configurar para que atiendan solicitudes de los jugadores, de la automatización (buses de exportación e
interfaces) o de ambos.

# Proveedores de patrones

<Row>
<BlockImage id="pattern_provider" scale="4" />

<BlockImage id="pattern_provider" p:push_direction="up" scale="4" />

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/blocks/cable_pattern_provider.snbt" />
</GameScene>
</Row>

Los <ItemLink id="pattern_provider" /> son la forma principal en la que tu sistema de fabricación automática interactúa
con el mundo. Empujan los ingredientes de sus [patrones](../items-blocks-machines/patterns.md) a los inventarios
adyacentes, y se les pueden insertar objetos para meterlos en la red. A menudo se puede ahorrar un canal llevando la
salida de una máquina por una tubería de vuelta a un proveedor de patrones cercano (muchas veces, el mismo que empujó
los ingredientes) en vez de usar un <ItemLink id="import_bus" /> para llevarla a la red.

Ten en cuenta que, como empujan los ingredientes directamente desde el [almacenamiento de
fabricación](../items-blocks-machines/crafting_cpu_multiblock.md#almacenamiento-de-fabricación) de una CPU, nunca los
contienen en su inventario, así que no puedes extraerlos de ellos con una tubería. Tienes que hacer que el proveedor los
empuje a otro inventario (como un barril) y extraerlos de ahí.

Ten en cuenta también que el proveedor tiene que empujar TODOS los ingredientes a la vez: no puede empujar medios lotes.
Es algo que conviene aprovechar.

Los proveedores de patrones tienen una interacción especial con las interfaces de las
[subredes](../ae2-mechanics/subnetworks.md): si la interfaz no está modificada (no hay nada en las ranuras de
solicitud), el proveedor se salta la interfaz por completo y empuja directamente al
[almacenamiento](../ae2-mechanics/import-export-storage.md) de esa subred, sin llenar la interfaz de lotes de la receta
y, lo que es más importante, sin insertar el siguiente lote hasta que haya espacio en el almacenamiento.

Se pueden usar varios proveedores de patrones con patrones idénticos, y trabajan en paralelo.

Los proveedores de patrones intentan repartir sus lotes por turnos entre todas sus caras, y así usan en paralelo todas
las máquinas conectadas.

## Variantes

Los proveedores de patrones tienen 3 variantes: normal, direccional y plana. De ello depende por qué lados empujan
ingredientes, reciben objetos y ofrecen conexión de red.

*   Los proveedores de patrones normales empujan ingredientes por todos los lados, reciben por todos los lados y, como
    la mayoría de las máquinas de AE2, actúan como un cable que ofrece conexión de red por todos los lados.

*   Los proveedores de patrones direccionales se obtienen usando una <ItemLink id="certus_quartz_wrench" /> en un
    proveedor de patrones normal para cambiar su dirección. Solo empujan ingredientes hacia el lado seleccionado,
    reciben por todos los lados y, en concreto, no ofrecen conexión de red en el lado seleccionado. Así pueden empujar a
    máquinas de AE2 sin conectar las redes, si quieres hacer una subred.

*   Los proveedores de patrones planos son una [subparte de cable](../ae2-mechanics/cable-subparts.md), así que se
    pueden colocar varios en el mismo cable, lo que permite montajes compactos. Actúan de forma parecida al lado
    seleccionado de un proveedor de patrones direccional: proveen patrones, reciben objetos y no ofrecen conexión de red
    en su cara.

Los proveedores de patrones se pueden cambiar entre normal y plano en una cuadrícula de fabricación.

## Ajustes

Los proveedores de patrones tienen varios modos:

*   **Modo de bloqueo** impide que el proveedor empuje un nuevo lote de ingredientes si ya hay ingredientes en la
    máquina.
*   **Bloquear fabricación** puede bloquear el proveedor según varias condiciones de redstone, o hasta que se inserte el
    resultado de la fabricación anterior en ese mismo proveedor de patrones.
*   El proveedor se puede mostrar u ocultar en las <ItemLink id="pattern_access_terminal" />.

## Prioridad

Las prioridades se configuran haciendo clic en la llave inglesa de la parte superior derecha de la interfaz gráfica. Si
hay varios [patrones](../items-blocks-machines/patterns.md) para el mismo objeto, se usan los de los proveedores con
mayor prioridad antes que los de los proveedores con menor prioridad, a menos que la red no tenga los ingredientes del
patrón de mayor prioridad.

# Ensambladores moleculares

<BlockImage id="molecular_assembler" scale="4" />

El <ItemLink id="molecular_assembler" /> toma los objetos que recibe y realiza la operación definida por un
<ItemLink id="pattern_provider" /> adyacente, o por el <ItemLink id="crafting_pattern" />,
<ItemLink id="smithing_table_pattern" /> o <ItemLink id="stonecutting_pattern" /> insertado, y luego empuja el resultado
a los inventarios adyacentes.

Su uso principal es junto a un <ItemLink id="pattern_provider" />. En ese caso los proveedores de patrones se comportan
de forma especial y envían la información del patrón correspondiente junto con los ingredientes a los ensambladores
adyacentes. Como los ensambladores expulsan automáticamente los resultados a los inventarios adyacentes (y por tanto a
las ranuras de retorno del proveedor de patrones), basta con un ensamblador en un proveedor de patrones para automatizar
los patrones de fabricación.

<GameScene zoom="4" background="transparent">
<ImportStructure src="../assets/assemblies/assembler_tower.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>
