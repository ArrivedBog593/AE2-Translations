---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Multibloque de CPU de fabricación (almacenamiento, coprocesador, monitor, unidad)
  icon: 1k_crafting_storage
  position: 210
categories:
- devices
item_ids:
- ae2:1k_crafting_storage
- ae2:4k_crafting_storage
- ae2:16k_crafting_storage
- ae2:64k_crafting_storage
- ae2:256k_crafting_storage
- ae2:crafting_accelerator
- ae2:crafting_monitor
- ae2:crafting_unit
---

# La CPU de fabricación

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/crafting_cpus.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<Row>
  <BlockImage id="1k_crafting_storage" scale="4" />

  <BlockImage id="crafting_accelerator" scale="4" />

  <BlockImage id="crafting_monitor" scale="4" />

  <BlockImage id="crafting_unit" scale="4" />
</Row>

Las CPU de fabricación gestionan las solicitudes o trabajos de fabricación. Guardan los ingredientes intermedios
mientras se realizan trabajos de varios pasos, e influyen en lo grandes que pueden ser los trabajos y, en cierta medida,
en lo rápido que se completan. Consulta [Fabricación automática](../ae2-mechanics/autocrafting.md) para más detalles.

Cada CPU de fabricación se encarga de 1 solicitud o trabajo, así que, si quieres solicitar a la vez un procesador de
cálculo y 256 de piedra lisa, necesitas 2 multibloques de CPU.

Se pueden configurar para que atiendan solicitudes de los jugadores, de la automatización (buses de exportación e
interfaces) o de ambos.

Al hacer clic derecho en una se abre una pantalla de estado de fabricación, donde puedes ver el progreso del trabajo que
está realizando la CPU.

## Ajustes

*   La CPU se puede configurar para que acepte solicitudes solo de los jugadores, solo de la automatización (como los
    <ItemLink id="export_bus" /> con <ItemLink id="crafting_card" />) o de ambos.

## Construcción

Las CPU de fabricación son multibloques, y deben ser prismas rectangulares macizos, sin huecos. Se componen de varios
componentes.

Cada CPU debe contener al menos 1 bloque de almacenamiento de fabricación (de hecho, la CPU mínima viable es un solo
almacenamiento de fabricación de 1k).

# Unidad de fabricación

<BlockImage id="crafting_unit" scale="4" />

(Opcional) Las unidades de fabricación simplemente rellenan espacio en una CPU para que sea un prisma rectangular
macizo, si no tienes suficientes componentes de los otros. También son un ingrediente básico de los demás componentes.

<RecipeFor id="crafting_unit" />

# Almacenamiento de fabricación

<Row>
  <BlockImage id="1k_crafting_storage" scale="4" />

  <BlockImage id="4k_crafting_storage" scale="4" />

  <BlockImage id="16k_crafting_storage" scale="4" />

  <BlockImage id="64k_crafting_storage" scale="4" />

  <BlockImage id="256k_crafting_storage" scale="4" />
</Row>

(Obligatorio) Los almacenamientos de fabricación están disponibles en todos los tamaños de celda habituales (1k, 4k,
16k, 64k, 256k). Guardan los ingredientes y los ingredientes intermedios de una fabricación, así que la CPU necesita más
almacenamientos, o más grandes, para los trabajos con más ingredientes.

<Column>
  <Row>
    <RecipeFor id="1k_crafting_storage" />

    <RecipeFor id="4k_crafting_storage" />

    <RecipeFor id="16k_crafting_storage" />
  </Row>

  <Row>
    <RecipeFor id="64k_crafting_storage" />

    <RecipeFor id="256k_crafting_storage" />
  </Row>
</Column>

# Unidad de coprocesamiento de fabricación

<BlockImage id="crafting_accelerator" scale="4" />

(Opcional) Los coprocesadores de fabricación hacen que el sistema envíe lotes de ingredientes desde los
<ItemLink id="pattern_provider" /> con más frecuencia, al hacer que la CPU trabaje más rápido. Así pueden seguir el
ritmo de las máquinas que procesan rápido. Un ejemplo es un proveedor de patrones rodeado de
<ItemLink id="molecular_assembler" />, que puede empujar ingredientes más rápido de lo que un solo ensamblador puede
procesarlos, y así repartir los lotes entre los ensambladores que lo rodean.

Algunas recetas complejas tienen varios pasos que se pueden hacer en paralelo, como hacer a la vez tablones y libros
para fabricar librerías. En la pantalla de estado de fabricación (que se ve haciendo clic derecho en una CPU o con el
icono del martillo de una [terminal](terminals.md)), todos esos pasos aparecerán como "Programado". Cada coprocesador
adicional permite hacer en paralelo uno más de esos pasos (que entonces aparece como "Fabricando"). Sin embargo, esto no
es tan relevante, porque normalmente tendrás más coprocesadores, solo por la velocidad de inserción, que pasos tenga una
receta que se puedan hacer en paralelo.

<RecipeFor id="crafting_accelerator" />

# Monitor de fabricación

<BlockImage id="crafting_monitor" scale="4" />

(Opcional) El monitor de fabricación muestra el trabajo que la CPU está realizando en ese momento. La pantalla se puede
colorear con un <ItemLink id="color_applicator" />.

<RecipeFor id="crafting_monitor" />
