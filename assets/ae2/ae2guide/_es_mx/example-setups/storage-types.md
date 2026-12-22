---
navigation:
  parent: example-setups/example-setups-index.md
  title: Tipos de almacenamiento y limpieza de la red
  icon: drive
---

# Distintos tipos de almacenamiento y cómo mantener tu red organizada

Con filtros, [particiones](../items-blocks-machines/cell_workbench.md) y [prioridad de
almacenamiento](../ae2-mechanics/import-export-storage.md#prioridad-de-almacenamiento) puedes montar varios niveles de
almacenamiento para distintos tipos de cosas.

Los tipos de almacenamiento suelen ser:
* Almacenamiento general, para todas esas cosas variadas de las que tienes desde unas pocas hasta unos miles. Usa
  [celdas](../items-blocks-machines/storage_cells.md) pequeñas, como las de 4k o 16k.
* Almacenamiento a granel, para todo aquello de lo que tienes más de unos miles, como la piedra labrada o el hierro. Usa
  celdas grandes, como las de 256k o las del complemento MEGA.
* Almacenamiento local en las granjas, como se describe en [Almacenamiento local
  especializado](specialized-local-storage.md) y en las [distintas](simple-certus-farm.md)
  [granjas](semiauto-certus-farm.md) de [certus](advanced-certus-farm.md).

Las prioridades se configuran para que, cuando se vuelcan objetos en la red principal, primero intente guardarlos en el
almacenamiento especializado, a granel o local y, si no se puede (por los filtros y las particiones), los ponga en el
almacenamiento general. Esto significa que los objetos NO SE MUEVEN ACTIVAMENTE de un almacenamiento a otro, sino que
van "migrando" a medida que entran y salen de la red. Para mover objetos activamente, usa un <ItemLink id="io_port" />.

<GameScene zoom="3" interactive={true}>
  <ImportStructure src="../assets/assemblies/network_storage_types.snbt" />

    <BoxAnnotation color="#33dd33" min="11 0 1" max="12 1.3 2" thickness="0.05">
        Almacenamiento a granel. En este caso, un bus de almacenamiento con filtro en un almacenamiento de gran
        capacidad, como un cajón. Este bus de almacenamiento tiene un filtro de carbón. Tiene una prioridad alta, así
        que, cuando entra carbón en la red, va a este bus de almacenamiento, y cuando se saca carbón de la red, sale de
        *cualquier sitio menos de aquí*, de modo que el carbón "migra" a este cajón.

        NOTA IMPORTANTE: los inventarios grandes y optimizados, como los cajones, van bien para esto, pero los
        inventarios grandes y *no* optimizados con muchas ranuras, como los cofres colosales, son terribles para el
        rendimiento cuando se usan con buses de almacenamiento.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="11 0 3" max="12 1 4" thickness="0.05">
        Almacenamiento a granel. En este caso, una celda de 256k particionada en una unidad con prioridad alta. Esta
        celda está particionada para piedra labrada y hierro. Tiene una tarjeta de distribución equitativa, así que no
        se llenará por completo de piedra labrada sin dejar espacio para el hierro. La unidad tiene una prioridad alta,
        así que, cuando entra piedra labrada o hierro en la red, va a esta celda, y cuando se saca de la red, sale de
        *cualquier sitio menos de aquí*, de modo que la piedra labrada y el hierro "migran" a esta celda.
    </BoxAnnotation>

    <BoxAnnotation color="#33dddd" min="11 0 5" max="12 1 6" thickness="0.05">
        Almacenamiento general. En este caso, una unidad llena de celdas de 16k. Estas celdas no están particionadas. La
        unidad tiene una prioridad neutra (en este caso 0), así que, cuando algo entra en la red, va primero al
        almacenamiento especializado, a granel o local, y cuando algo se saca de la red, sale primero de aquí, de modo
        que los objetos con almacenamiento especializado "migran" de forma natural fuera del almacenamiento general.
    </BoxAnnotation>

    <BoxAnnotation color="#88ff88" min="11 0 8" max="12 1 9" thickness="0.05">
        Este puerto de E/S tiene un papel importante para mantener la red organizada. Como la prioridad de
        almacenamiento no mueve objetos *activamente*, de vez en cuando hay que "barajar" las celdas del almacenamiento
        general en un puerto de E/S, para mover a su almacenamiento especializado los objetos que tengan sitio en él.
        Esto "desfragmenta" el almacenamiento y evita que las cosas estén guardadas en varios sitios.
    </BoxAnnotation>

    <BoxAnnotation color="#dd3333" min="14 0 11" max="15 1 12" thickness="0.05">
        Almacenamiento local en una granja de mobs. Esta unidad tiene celdas particionadas para el botín que quieres
        conservar, como huesos y flechas. A la propia unidad no se le da prioridad, porque lo que influye en ella es el
        bus de almacenamiento que accede a la subred desde la red principal. Las celdas tienen tarjetas de distribución
        equitativa y tarjetas de destrucción de desbordamiento.
    </BoxAnnotation>

    <BoxAnnotation color="#dd3333" min="14 1 10" max="15 2.3 11" thickness="0.05">
        Almacenamiento local en una granja de mobs. Este montaje de bus de almacenamiento e interfaz permite que la red
        principal acceda al almacenamiento de esta subred. El bus de almacenamiento tiene una prioridad alta y un filtro
        de las cosas que se guardan en las celdas de la subred.

        IMPORTANTE: como la subred tiene un montaje de cubo de basura, ¡asegúrate de ponerle un filtro a este bus de
        almacenamiento, o empezará a tirar *absolutamente todos los objetos, fluidos, etc. que entren en la red*!
    </BoxAnnotation>

    <BoxAnnotation color="#dd3333" min="14 0 9" max="15 1.3 10" thickness="0.05">
        Almacenamiento local en una granja de mobs. Este bus de almacenamiento, sobre un condensador de materia, tiene
        menor prioridad que la unidad. Esto significa que el botín de los mobs que no pueda entrar en las celdas de la
        unidad se desbordará aquí y se eliminará. Es importante para evitar que la subred se atasque de basura variada,
        como arcos casi rotos.
    </BoxAnnotation>

    <BoxAnnotation color="#dd33dd" min="8 1 11.7" max="9 2.3 13" thickness="0.05">
        Almacenamiento local en una granja de sandías. Este montaje usa un método parecido al de los distintos ejemplos
        de granjas de certus. Un bus de almacenamiento de la subred mete lo que se cultiva en un barril. Otro bus de
        almacenamiento de la red principal (con filtro de rebanadas de sandía y prioridad alta) da a la red principal
        acceso a lo que se cultiva.
    </BoxAnnotation>

  <IsometricCamera yaw="270" pitch="30" />
</GameScene>
