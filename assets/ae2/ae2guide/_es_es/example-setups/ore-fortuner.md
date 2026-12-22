---
navigation:
  parent: example-setups/example-setups-index.md
  title: Aplicador automático de fortuna a menas
  icon: minecraft:raw_iron
---

# Automatización de la fortuna en menas

El <ItemLink id="annihilation_plane" /> se puede encantar con cualquier encantamiento de pico, incluida la fortuna, así
que un uso evidente es encantar unos cuantos con fortuna y hacer que varios <ItemLink id="formation_plane" /> y
<ItemLink id="annihilation_plane" /> coloquen y rompan menas rápidamente.

Ten en cuenta que, como los <ItemLink id="import_bus" /> "van cogiendo velocidad", el montaje empezará despacio y
alcanzará su velocidad máxima en unos segundos.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/ore_fortuner.snbt" />

  <BoxAnnotation color="#dddddd" min="2.7 0 2" max="3 1 3">
        (1) Bus de importación: tiene unas cuantas tarjetas de aceleración.
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 0 2" max="2 1 2.3">
        (2) Planos de formación: con su configuración por defecto.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 0 0.7" max="2 1 1">
        (3) Planos de aniquilación: no tienen interfaz gráfica que configurar, pero están encantados con Fortuna.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 0 0" max="3 1 1">
        (4) Bus de almacenamiento: con su configuración por defecto.
  </BoxAnnotation>

<DiamondAnnotation pos="3.5 0.5 2.5" color="#00ff00">
        Entrada
    </DiamondAnnotation>

<DiamondAnnotation pos="3.5 0.5 0.5" color="#00ff00">
        Salida
    </DiamondAnnotation>

<DiamondAnnotation pos="4 0.5 1.5" color="#00ff00">
        A la red principal
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configuraciones

*   El <ItemLink id="import_bus" /> (1) tiene unas cuantas <ItemLink id="speed_card" />. Hacen falta más cuantos más
    planos de formación haya en el conjunto, porque hacen que el bus de importación tome más objetos a la vez.
*   Los <ItemLink id="formation_plane" /> (2) tienen su configuración por defecto.
*   Los <ItemLink id="annihilation_plane" /> (3) no tienen interfaz gráfica y no se pueden configurar, pero están
    encantados con Fortuna.
*   El <ItemLink id="storage_bus" /> (4) tiene su configuración por defecto.

## Cómo funciona

1.  El <ItemLink id="import_bus" /> de la subred verde importa bloques del primer barril al [almacenamiento de
    red](../ae2-mechanics/import-export-storage.md)
2.  El único almacenamiento de la subred verde es el <ItemLink id="formation_plane" />, que coloca los bloques.
3.  El <ItemLink id="annihilation_plane" /> de la subred naranja rompe los bloques y les aplica la fortuna.
4.  El <ItemLink id="storage_bus" /> de la subred naranja guarda en el segundo barril lo que se obtiene al romperlos.
