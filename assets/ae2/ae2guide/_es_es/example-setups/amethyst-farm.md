---
navigation:
  parent: example-setups/example-setups-index.md
  title: Granja de amatista
  icon: minecraft:amethyst_shard
---

# Cultivo de amatista

Aunque el <ItemLink id="growth_accelerator" /> funciona con la amatista, los métodos habituales para filtrar los [brotes
de certus](../items-blocks-machines/budding_certus.md) con un <ItemLink id="annihilation_plane" /> no funcionan con los
brotes de amatista. A diferencia de los brotes de certus sin madurar, que sueltan <ItemLink id="certus_quartz_dust" />,
los brotes de amatista sin madurar no sueltan nada, así que un plano de aniquilación siempre los romperá, porque una red
siempre puede almacenar "nada".

La solución es encantar el plano de aniquilación con Toque de seda. Entonces los brotes de amatista sin madurar *sí*
sueltan algo (las distintas etapas de los propios bloques de brote), y por tanto se pueden filtrar.

Luego un <ItemLink id="formation_plane" /> tiene que volver a colocar el <ItemLink id="minecraft:amethyst_cluster" />,
para que otro <ItemLink id="annihilation_plane" /> sin Toque de seda lo vuelva a romper y así conseguir
<ItemLink id="minecraft:amethyst_shard" />.

Ten en cuenta que, por la orientación del cúmulo, debe haber una cara de bloque sólida justo enfrente del plano de
formación.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/amethyst_farm.snbt" />

  <BoxAnnotation color="#dddddd" min="2.7 1 1" max="3 2 2">
        (1) Plano de aniquilación n.º 1: no tiene interfaz gráfica que configurar, pero está encantado con Toque de
        seda.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 1 1" max="2.3 2 2">
        (2) Plano de formación: con filtro de cúmulo de amatista.
        <ItemImage id="minecraft:amethyst_cluster" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.3 0.7 1" max="2 1 2">
        (3) Plano de aniquilación n.º 2: no tiene interfaz gráfica que configurar, pero se puede encantar con Fortuna.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 0 1" max="1.3 1 2">
        (4) Bus de almacenamiento n.º 1: con filtro de fragmento de amatista.
        <ItemImage id="minecraft:amethyst_shard" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 0 .7" max="1 1 1">
        (5) Bus de almacenamiento n.º 2: con filtro de fragmento de amatista. Tiene mayor prioridad que tu
        almacenamiento principal.
        <ItemImage id="minecraft:amethyst_shard" scale="2" />
  </BoxAnnotation>

<DiamondAnnotation pos="0 0.5 0.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configuraciones

* El primer <ItemLink id="annihilation_plane" /> (1) no tiene interfaz gráfica y no se puede configurar, pero debe estar
  encantado con Toque de seda.
* El <ItemLink id="formation_plane" /> (2) tiene un filtro de <ItemLink id="minecraft:amethyst_cluster" />.
* El segundo <ItemLink id="annihilation_plane" /> (3) no tiene interfaz gráfica y no se puede configurar, pero se puede
  encantar con Fortuna.
* El primer <ItemLink id="storage_bus" /> (4) tiene un filtro de <ItemLink id="minecraft:amethyst_shard" />.
* El segundo <ItemLink id="storage_bus" /> (5) tiene un filtro de <ItemLink id="minecraft:amethyst_shard" />, y su
  [prioridad](../ae2-mechanics/import-export-storage.md#prioridad-de-almacenamiento) es mayor que la de tu
  almacenamiento principal.

## Cómo funciona

1. El primer <ItemLink id="annihilation_plane" /> intenta romper lo que tiene delante, pero solo puede romper
   <ItemLink id="minecraft:amethyst_cluster" />, porque el único almacenamiento de la subred es el
   <ItemLink id="formation_plane" />, con filtro de cúmulo de amatista. Esto solo funciona porque el plano está
   encantado con Toque de seda; si no, podría romper los brotes sin madurar, porque no sueltan nada.
2. El <ItemLink id="formation_plane" /> coloca el cúmulo en el bloque que tiene enfrente.
3. El segundo <ItemLink id="annihilation_plane" /> rompe el cúmulo y produce <ItemLink id="minecraft:amethyst_shard" />.
4. El primer <ItemLink id="storage_bus" /> guarda los fragmentos en el barril. Técnicamente no necesita filtro, porque
   lo único que debería encontrarse el segundo plano de aniquilación son cúmulos completamente crecidos.
5. El segundo <ItemLink id="storage_bus" /> da a la red principal acceso a todos los fragmentos de amatista del barril.
   Tiene una [prioridad](../ae2-mechanics/import-export-storage.md#prioridad-de-almacenamiento) alta para que los
   fragmentos vuelvan preferentemente al barril en vez de a tu almacenamiento principal.
