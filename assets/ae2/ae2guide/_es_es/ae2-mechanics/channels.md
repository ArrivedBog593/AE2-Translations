---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: Canales
  icon: controller
---

# Canales

Las [redes ME](me-network-connections.md) de Applied Energistics 2 necesitan canales para dar soporte a los
[dispositivos](../ae2-mechanics/devices.md) que usan el almacenamiento de red u otros servicios de la red. Piensa en los
canales como cables USB que van a todos tus dispositivos. Un ordenador solo tiene un número limitado de puertos USB, y
solo admite ese número de dispositivos conectados. La mayoría de las máquinas, los dispositivos de bloque completo y los
cables normales solo dejan pasar hasta 8 canales. Puedes imaginar los dispositivos de bloque completo y los cables
normales como un haz de 8 "hilos de canal". Los [cables densos](../items-blocks-machines/cables.md#cable-denso), en
cambio, admiten hasta 32 canales. Los únicos otros dispositivos capaces de transmitir 32 son el
<ItemLink id="me_p2p_tunnel" /> y el [puente de red cuántico](../items-blocks-machines/quantum_bridge.md). Cada vez que
un dispositivo usa un canal, imagina que sacas un "hilo" USB del haz, lo que obviamente significa que ese "hilo" ya no
está disponible más adelante.

<GameScene zoom="7" interactive={true}>
  <ImportStructure src="../assets/assemblies/channel_demonstration_1.snbt" />

  <LineAnnotation color="#33ff33" from="1 .4 .7" to="2.4 .4 .7" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .6 .7" to="2.4 .6 .7" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .4 .6" to="2.6 .4 .6" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .6 .6" to="2.6 .6 .6" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .6 .6" to="2.6 .6 .6" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="2.4 .6 .7" to="2.4 .6 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.4 .4 .7" to="2.4 .4 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.6 .6 .6" to="2.6 .6 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.6 .4 .6" to="2.6 .4 1.5" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="2.1 .6 1.5" to="2.4 .6 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.6 .4 1.5" to="2.9 .4 1.5" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="2.6 .6 1.5" to="2.6 .9 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.4 .1 1.5" to="2.4 .4 1.5" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="1 .6 .4" to="3.5 .6 .4" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .4 .4" to="3.5 .4 .4" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="3.5 .6 .4" to="3.5 .9 .4" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="3.5 .1 .4" to="3.5 .4 .4" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="1 .6 .3" to="1.5 .6 .3" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .4 .3" to="1.5 .4 .3" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="1.5 .6 .3" to="1.5 .9 .3" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1.5 .1 .3" to="1.5 .4 .3" alwaysOnTop={true}/>

  <LineAnnotation color="#ff3333" from="3.5 .5 .5" to="5.5 .5 .5" alwaysOnTop={true}>
  Los 8 canales del cable ya están en uso, así que la unidad se queda sin canal.  
  </LineAnnotation>

  <LineAnnotation color="#993333" from="1 .5 .5" to="1.25 .5 .5" alwaysOnTop={true}/>
  <LineAnnotation color="#993333" from="1.5 .5 .5" to="1.75 .5 .5" alwaysOnTop={true}/>
  <LineAnnotation color="#993333" from="2 .5 .5" to="2.25 .5 .5" alwaysOnTop={true}/>
  <LineAnnotation color="#993333" from="2.5 .5 .5" to="2.75 .5 .5" alwaysOnTop={true}/>
  <LineAnnotation color="#993333" from="3 .5 .5" to="3.25 .5 .5" alwaysOnTop={true}/>

  <DiamondAnnotation pos="3.6 0.5 0.5" color="#ff0000">
        Los 8 canales del cable ya están en uso, así que la unidad se queda sin canal.
    </DiamondAnnotation>

  <IsometricCamera yaw="15" pitch="30" />
</GameScene>

Una forma sencilla de ver cómo se usan y se reparten los canales por tu red son los [cables
inteligentes](../items-blocks-machines/cables.md), que muestran en ellos los caminos y el uso de los canales.

Los canales consumen 1⁄128 AE/t por cada nodo que atraviesan. Esto significa que, si añades un
<ItemLink id="controller" /> a una red con 8 dispositivos y más de 96 nodos, puede que tu consumo de energía baje,
porque cambia la forma de asignar los canales.

Ten en cuenta que **LOS CANALES NO TIENEN NADA QUE VER CON EL COLOR DE LOS CABLES**. Lo único que hace el color es
impedir que los cables se conecten.

## Reparto de canales

Cuando se usa un <ItemLink id="controller" />, los canales se reparten en 3 pasos. Primero toman el camino más corto a
través de las máquinas adyacentes hasta el [cable normal](../items-blocks-machines/cables.md) más cercano (de cristal,
cubierto o inteligente). Luego toman el camino más corto por ese cable normal hasta el [cable
denso](../items-blocks-machines/cables.md) más cercano (denso o denso inteligente). Por último toman el camino más corto
por ese cable denso hasta el <ItemLink id="controller" />. Si el camino más corto ya está al máximo, puede que algunos
[dispositivos](devices.md) no reciban los canales que necesitan; aprovecha los cables de colores, los anclajes de cable
y los túneles para que tus canales vayan por donde quieres.

Por ejemplo, en este caso algunas unidades no reciben canales porque, aunque los cables tienen capacidad suficiente, los
canales intentan tomar el camino más corto y sobrecargan unos cables mientras otros quedan vacíos.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/channel_path_length_issue.snbt" />

  <LineAnnotation color="#33ff33" from="3 .5 1.4" to="0.4 0.5 1.4" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="0.4 .5 1.4" to="0.4 0.5 3.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="0.4 0.5 3.6" to="1.4 0.5 3.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="1.4 0.5 3.6" to="1.4 0.5 5" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#33ff33" from="3 0.5 3.6" to="1.6 0.5 3.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="1.6 0.5 3.6" to="1.6 0.5 5" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#ff3333" from="3 .5 1.6" to="0.6 .5 1.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#ff3333" from="0.6 .5 1.6" to="0.6 .5 3.4" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#ff3333" from="0.6 .5 3.4" to="1.4 .5 3.4" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#ff3333" from="3 .5 3.4" to="1.6 .5 3.4" alwaysOnTop={true} thickness="0.05"/>

  <BoxAnnotation color="#dddddd" min="1.2 0.2 3.2" max="1.8 0.8 3.8" alwaysOnTop={true} thickness="0.05">
        Por aquí intentan pasar más de 8 canales, así que algunos se quedan fuera.
  </BoxAnnotation>

  <IsometricCamera yaw="90" pitch="90" />

</GameScene>

Esto se arregla limitando con más cuidado los caminos que pueden tomar los canales. Las redes deberían tener forma de
árbol (o de arbusto). Hay que reducir al mínimo los bucles y los caminos ambiguos.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/channel_path_length_issue_fix.snbt" />

  <LineAnnotation color="#33ff33" from="3 .5 1.4" to="0.4 0.5 1.4" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="0.4 .5 1.4" to="0.4 0.5 5.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="0.4 0.5 5.6" to="1 0.5 5.6" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#33ff33" from="3 0.5 3.6" to="1.6 0.5 3.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="1.6 0.5 3.6" to="1.6 0.5 5" alwaysOnTop={true} thickness="0.05"/>

  <IsometricCamera yaw="90" pitch="90" />

</GameScene>

## Redes ad hoc

Una red sin <ItemLink id="controller" /> se considera ad hoc, y admite hasta 8 dispositivos que usen canales. Si pasas
de 8, los dispositivos de la red que usan canales se apagarán. Puedes quitar dispositivos o añadir un
<ItemLink id="controller" />.

A diferencia de las redes con controlador, en las redes ad hoc los [cables
inteligentes](../items-blocks-machines/cables.md) muestran el número de canales en uso en toda la red, y no el número de
canales que pasan por ese cable en concreto.

En las redes ad hoc, cada dispositivo usa 1 canal en toda la red. Esto es muy diferente de cómo los asigna un
<ItemLink id="controller" />, que se basa en la ruta más corta.

## Diseño

Como ya se dijo en el [reparto de canales](channels.md#reparto-de-canales), lo mejor es diseñar tu red en forma de
árbol: cables densos que salen del controlador, cables normales que salen de los densos, y
[dispositivos](../ae2-mechanics/devices.md) en grupos de 8 o menos en los cables normales.

Aquí tienes un ejemplo de lo que no hay que hacer:

Siguiendo los caminos de los canales:

1. Nada más salir del controlador hacia la derecha, tenemos un cuello de botella de 8 canales, porque la unidad actúa
   como un cable normal. Sin embargo, como aquí no usamos un cable inteligente, no podemos ver cuántos canales hay en
   uso. Quedan 8 canales.
2. La unidad toma un canal. Quedan 7 canales.
3. 2 canales suben a las terminales. Quedan 5 canales.
4. Siguiendo a la derecha, la interfaz toma otro canal. Quedan 4 canales.
5. 1 canal sube al proveedor de patrones. Quedan 3 canales.
6. Siguiendo a la derecha, 1 canal sube al bus de importación. Quedan 2 canales.
7. El grupo de proveedores de patrones que alimenta a los ensambladores solo recibe 2 canales, así que 2 de los
   proveedores se quedan sin canal.

En definitiva, el error está en crear un cuello de botella y no pensar cómo se van a repartir los canales.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/bad_network_structure.snbt" />

<LineAnnotation color="#33ff33" from="6.5 .5 1.5" to="6 .5 1.5" alwaysOnTop={true} thickness="0.4">
  32 canales
</LineAnnotation>

<LineAnnotation color="#33ff33" from="6 .5 1.5" to="5.5 .5 1.5" alwaysOnTop={true} thickness="0.2">
  8 canales
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 .5 1.5" to="5.5 1.5 1.5" alwaysOnTop={true} thickness="0.1">
  2 canales
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 .5 1.5" to="5.5 .3 1.5" alwaysOnTop={true} thickness="0.071">
  1 canal
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 1.5 1.5" to="5.5 2.5 1.5" alwaysOnTop={true} thickness="0.071">
  1 canal
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 2.5 1.5" to="5.5 2.5 1.1" alwaysOnTop={true} thickness="0.071">
  1 canal
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 .5 1.5" to="4.5 .5 1.5" alwaysOnTop={true} thickness="0.158">
  5 canales
</LineAnnotation>

<LineAnnotation color="#33ff33" from="4.5 .5 1.5" to="4.5 .3 1.5" alwaysOnTop={true} thickness="0.071">
  1 canal
</LineAnnotation>

<LineAnnotation color="#33ff33" from="4.5 .5 1.5" to="4.5 1.5 1.5" alwaysOnTop={true} thickness="0.071">
  1 canal
</LineAnnotation>

<LineAnnotation color="#33ff33" from="4.5 .5 1.5" to="3.5 .5 1.5" alwaysOnTop={true} thickness="0.122">
  3 canales
</LineAnnotation>

<LineAnnotation color="#33ff33" from="3.5 .5 1.5" to="3.5 2.5 1.5" alwaysOnTop={true} thickness="0.071">
  1 canal
</LineAnnotation>

<LineAnnotation color="#33ff33" from="3.5 2.5 1.5" to="3.7 2.5 1.5" alwaysOnTop={true} thickness="0.071">
  1 canal
</LineAnnotation>

<LineAnnotation color="#33ff33" from="3.5 .5 1.5" to="1.5 .5 1.5" alwaysOnTop={true} thickness="0.1">
  2 canales
</LineAnnotation>

<LineAnnotation color="#33ff33" from="1.5 0.5 1.5" to="1.5 0.3 1.5" alwaysOnTop={true} thickness="0.071">
  1 canal
</LineAnnotation>

<LineAnnotation color="#33ff33" from="1.5 0.5 1.5" to="0.5 0.5 1.5" alwaysOnTop={true} thickness="0.071">
  1 canal
</LineAnnotation>

<LineAnnotation color="#33ff33" from="0.5 0.5 1.5" to="0.5 0.5 0.5" alwaysOnTop={true} thickness="0.071">
  1 canal
</LineAnnotation>

<LineAnnotation color="#ff3333" from="0.5 1.5 1.5" to="0.5 1.3 1.5" alwaysOnTop={true} thickness="0.071">
  sin canales
</LineAnnotation>

<LineAnnotation color="#ff3333" from="1.5 1.5 0.5" to="1.5 1.3 0.5" alwaysOnTop={true} thickness="0.071">
  sin canales
</LineAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

---

Aquí tienes un ejemplo de una buena estructura:

<GameScene zoom="2.5" interactive={true}>
  <ImportStructure src="../assets/assemblies/treelike_network_structure.snbt" />

    <BoxAnnotation color="#dddddd" min="6.9 0 4.9" max="9.1 4 7.1" thickness="0.05">
        Fíjate en que los proveedores de patrones están en grupos separados de 8.
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="5 4 4" max="8 5 5" thickness="0.05">
        Si se juntan dos cables normales llenos de canales, necesitas un cable denso.
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="5 0 13" max="8 1 14" thickness="0.05">
        Se usan cables de distintos colores para impedir que los cables adyacentes se conecten.
    </BoxAnnotation>


  <IsometricCamera yaw="315" pitch="30" />
</GameScene>

## Modos de canales

AE2 10.0.0 para Minecraft 1.18 introduce nuevas opciones para cambiar cómo se comportan los canales de AE2 en tu mundo.
Hay una nueva opción en la sección general de la configuración (`channels`) que lo controla, y un nuevo comando para que
los operadores cambien el modo y la configuración desde dentro del juego. El comando es `/ae2 channelmode <mode>` para
cambiarlo y `/ae2 channelmode` para mostrar el modo actual. Cuando se cambia el modo dentro del juego, todas las redes
existentes se reinician y usan el nuevo modo de inmediato.

Esto recupera y mejora la opción que existía en Minecraft 1.12, y ofrece mejores opciones a los jugadores que quieren
una partida algo más relajada pero sin eliminar la mecánica por completo.

La siguiente tabla enumera los modos disponibles tanto en el archivo de configuración como en el comando.

| Ajuste | Descripción |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `default` | El modo normal, con las capacidades de canales de los cables y las redes ad hoc que se describen en toda esta guía |
| `x2` | Todas las capacidades de canales se duplican (16 en cable normal, 64 en cable denso, las redes ad hoc admiten 16 canales) |
| `x3` | Todas las capacidades de canales se triplican (24 en cable normal, 92 en cable denso, las redes ad hoc admiten 24 canales) |
| `x4` | Todas las capacidades de canales se cuadruplican (32 en cable normal, 128 en cable denso, las redes ad hoc admiten 32 canales) |
| `infinite` | Se eliminan todas las restricciones de canales. Los controladores siguen reduciendo *considerablemente* el consumo de energía de las redes. Los cables inteligentes solo alternan entre apagados del todo (ningún canal) y encendidos del todo (1 o más canales). |