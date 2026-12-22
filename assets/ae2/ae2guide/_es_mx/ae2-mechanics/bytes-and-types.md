---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: Bytes y tipos
  icon: creative_storage_cell
---

# Bytes y tipos

<Row>
    <ItemImage id="item_storage_cell_1k" scale="4" />

    <ItemImage id="item_storage_cell_4k" scale="4" />

    <ItemImage id="item_storage_cell_16k" scale="4" />

    <ItemImage id="item_storage_cell_64k" scale="4" />

    <ItemImage id="item_storage_cell_256k" scale="4" />
  </Row>

Las [celdas de almacenamiento](../items-blocks-machines/storage_cells.md) se definen por sus *bytes* y sus *tipos*. Los
bytes, como en tu ordenador de verdad, miden la cantidad total de "cosas" que hay en una celda de almacenamiento. Los
tipos miden cuántos *tipos* de cosas diferentes se guardan en una celda. Cada tipo representa un objeto único, así que
4,096 bloques de piedra labrada son 1 tipo, pero 16 espadas diferentes con encantamientos distintos son 16 tipos.

Cada celda de almacenamiento puede guardar una cantidad fija de datos. Cada tipo consume de entrada cierto número de
bytes (que varía según el tamaño de la celda), y cada objeto consume un bit de almacenamiento, así que ocho objetos
consumen un byte y un stack completo de 64 consume 8 bytes, sin importar cómo se apile el objeto fuera de una red ME.
Por ejemplo, 64 sillas de montar idénticas no ocupan más espacio que 64 de piedra.

De nuevo, cada objeto es 1 bit, así que 8 objetos equivalen a 1 byte. En las celdas de fluidos, son 8 cubetas por byte.

Mucha gente se queja del número limitado de tipos que caben en una celda, pero es una ***limitación necesaria***. Las
celdas guardan sus datos en una etiqueta NBT del propio objeto, lo que las hace bastante estables. Sin embargo, eso
significa que meter demasiados datos en una celda puede hacer que se envíen demasiados datos a un jugador, con un efecto
parecido al "book ban" de Minecraft vainilla. Además, tener demasiados tipos diferentes en tu sistema aumenta la carga
de ordenar y gestionar los objetos. Aun así, esta limitación no acaba siendo muy restrictiva. Una
<ItemLink id="drive" /> llena de celdas son 630 tipos, que en realidad es bastante, siempre que no guardes montones de
objetos únicos que no se apilan.

Por este motivo existen los tipos: para "disuadirte firmemente" de volcar en tu sistema ME los cientos de armaduras y
herramientas con daños al azar de una granja de mobs. Cada pieza de armadura con daño y encantamientos únicos tiene que
guardarse como una entrada aparte, y eso lo hincha todo. Se recomienda filtrarlas antes de que lleguen a tu sistema.

Ir directamente a por las celdas de almacenamiento del nivel más alto no suele ser la mejor idea, porque usas más
recursos pero no consigues más tipos. Esto significa que las celdas de todos los tamaños siguen siendo útiles incluso al
final de la partida, porque cada una tiene sus ventajas e inconvenientes.

A continuación hay una tabla que compara los niveles de celdas de almacenamiento, cuánto guardan y una estimación
aproximada de su coste.

## Contenido y coste de las celdas de almacenamiento

| Celda | Bytes | Tipos | Bytes por tipo | Certus | Redstone | Oro | Piedra luminosa |
| ---------------------------------------- | ------: | ----: | -------------: | -----: | -------: | ---: | --------: |
| <ItemLink id="item_storage_cell_1k" /> | 1,024 | 63 | 8 | 4 | 5 | 1 | 0 |
| <ItemLink id="item_storage_cell_4k" /> | 4,096 | 63 | 32 | 14.25 | 20 | 3 | 0 |
| <ItemLink id="item_storage_cell_16k" /> | 16,384 | 63 | 128 | 45 | 61 | 9 | 4 |
| <ItemLink id="item_storage_cell_64k" /> | 65,536 | 63 | 512 | 137.25 | 184 | 27 | 16 |
| <ItemLink id="item_storage_cell_256k" /> | 262,144 | 63 | 2048 | 414 | 553 | 81 | 48 |

## Capacidad de almacenamiento según el número de tipos

El coste inicial de los tipos hace que una celda con 1 tipo pueda guardar 2 veces más que una celda con los 63 tipos en
uso.

| Celda | Capacidad total de la celda con 1 tipo en uso | Capacidad total de la celda con 63 tipos en uso |
| ---------------------------------------- | ----------------------------------------: | ------------------------------------------: |
| <ItemLink id="item_storage_cell_1k" /> | 8,128 | 4,160 |
| <ItemLink id="item_storage_cell_4k" /> | 32,512 | 16,640 |
| <ItemLink id="item_storage_cell_16k" /> | 130,048 | 66,560 |
| <ItemLink id="item_storage_cell_64k" /> | 520,192 | 266,240 |
| <ItemLink id="item_storage_cell_256k" /> | 2,080,768 | 1,064,960 |

![Una celda con 1 tipo](../assets/diagrams/1_type_cell.png)

![Una celda con 63 tipos](../assets/diagrams/63_type_cell.png)
