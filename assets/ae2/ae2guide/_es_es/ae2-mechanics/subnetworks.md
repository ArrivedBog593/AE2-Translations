---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: Subredes
---

# Subredes

<GameScene zoom="4" interactive={true}>
<ImportStructure src="../assets/assemblies/subnet_demonstration.snbt" />

<DiamondAnnotation pos="6.5 2.5 0.5" color="#00ff00">
        Subred tubería de objetos
    </DiamondAnnotation>

<DiamondAnnotation pos="5.5 2.5 0.5" color="#00ff00">
        Subred tubería de fluidos
    </DiamondAnnotation>

<DiamondAnnotation pos="4.5 2.5 0.5" color="#00ff00">
        Plano de aniquilación con filtro
    </DiamondAnnotation>

<DiamondAnnotation pos="3.5 2.5 0.5" color="#00ff00">
        Subred con plano de formación
    </DiamondAnnotation>

<DiamondAnnotation pos="2.5 2.5 0.5" color="#00ff00">
        Subred que usa la interacción entre la interfaz y el bus de almacenamiento para actuar como un subalmacenamiento
        local al que puede acceder la red principal
    </DiamondAnnotation>

<DiamondAnnotation pos="1.5 1.5 0.5" color="#00ff00">
        Otra subred tubería de objetos, para devolver los objetos cargados al proveedor de patrones
    </DiamondAnnotation>

<IsometricCamera yaw="195" pitch="30" />
</GameScene>

"Subred" es un término definido de forma bastante laxa, pero se podría decir que una subred es cualquier
[red](../ae2-mechanics/me-network-connections.md) que apoya a tu red principal o realiza alguna tarea pequeña. Suelen
ser lo bastante pequeñas como para no necesitar controladores. Sus 2 usos principales suelen ser:

* Restringir a qué almacenamiento tienen acceso los [dispositivos](../ae2-mechanics/devices.md) (no quieres que el bus
  de importación de una subred "tubería" tenga acceso al almacenamiento de tu red principal, o meterá los objetos en tus
  celdas de almacenamiento en vez de en el inventario de destino).
* Ahorrar canales en tu red principal, por ejemplo haciendo que un proveedor de patrones empuje a una interfaz conectada
  a varios buses de almacenamiento en varias máquinas, con 1 solo canal, en vez de poner un proveedor de patrones en
  cada máquina y usar varios canales.

Al hacer una subred es muy importante controlar las [conexiones de red](../ae2-mechanics/me-network-connections.md). A
menudo la gente junta un revoltijo de interfaces, buses y demás y espera que sea una subred, cuando todos los
dispositivos siguen conectados a la red principal a través de varios dispositivos de bloque completo.

Los cables de distintos colores no tienen nada que ver con hacer una subred, aparte de que no se conectan entre sí.

Algunos ejemplos de subredes son:

* Un montaje que sustituye tu cubo de basura o mejora de vacío por toda una red de AE2 que decide cómo aprovechar mejor
  tu basura. Envía de forma inteligente los objetos a una serie de compostadores o a algún reciclador de mods según la
  disponibilidad y la demanda.
* Crear abstracciones. Gestiona todos los detalles de una operación de fabricación compleja desde tu subred, de modo
  que, desde el punto de vista de tu red principal, toda la fábrica "parezca" una sola máquina.
* Paralelismo. Sustituye una máquina lenta por 10 copias de la máquina lenta. Desde el punto de vista de tu red
  principal no ha cambiado nada, y ni siquiera usas más canales.
* Un bus de importación y un bus de almacenamiento montados para transferir objetos o fluidos de un contenedor a otro,
  como una tubería de objetos o fluidos.
* Un plano de aniquilación y un bus de almacenamiento, de modo que el único sitio donde el plano pueda poner lo que
  rompe sea el bus de almacenamiento, lo que te permite ponerle un filtro al plano.
* Una interfaz y un plano de formación, de modo que todo lo que se inserte en la interfaz se empuje al plano de
  formación y se coloque o se suelte en el mundo.
* Un montaje para hacer cuarzo certus automáticamente, regulado y controlado por un <ItemLink id="level_emitter" /> de
  la red principal.
* Un sistema de almacenamiento especializado, accesible desde la red principal mediante la interacción especial del bus
  de almacenamiento sobre una interfaz, para guardar la producción de una granja sin que desborde sin fin tu
  almacenamiento principal.
* Y así sucesivamente

Para hacer subredes es muy útil la <ItemLink id="quartz_fiber" />. Transfiere energía entre redes sin conectarlas, lo
que te permite alimentar subredes sin tener que poner aceptadores de energía y cables eléctricos por todas partes.
