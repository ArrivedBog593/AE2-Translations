---
navigation:
  title: Consejos y trucos
  position: 20
---

# Consejos y trucos

Un montón de pequeñas recomendaciones variadas

* Elimina OptiFine
* Puedes girar y hacer zoom en las escenas de la guía que tienen los botones de zoom y de mostrar/ocultar anotaciones
* Mantén tu red en forma de árbol y evita los bucles
* Agrupa los [dispositivos](ae2-mechanics/devices.md) de bloque completo de 8 en 8 o menos, a menos que entiendas a
  fondo cómo se reparten los [canales](ae2-mechanics/channels.md) por una red
* Elige un tipo de madera y úsalo en todos tus [patrones](items-blocks-machines/patterns.md). Sí, activar las
  sustituciones en los patrones a veces funciona, pero usar la misma madera en todas partes ahorra muchas molestias.
* Coloca tus [patrones](items-blocks-machines/patterns.md) en vertical en la <ItemLink id="pattern_access_terminal" />,
  es decir, repártelos entre tus [proveedores](items-blocks-machines/pattern_provider.md), para que las recetas se
  puedan hacer en paralelo.
* Añade una [celda de energía](items-blocks-machines/energy_cells.md) para que tu red pueda soportar los picos de
  consumo.
* Puedes usar agua en el <ItemLink id="condenser" />
* La mejor forma de mantener limpia tu red es no meter en ella botín variado de mobs, como espadas y armaduras. Cada
  combinación única de encantamientos y durabilidad es otro [tipo](ae2-mechanics/bytes-and-types.md).
* Al devolver el resultado de un [patrón de procesamiento](items-blocks-machines/patterns.md) tiene que producirse un
  evento de "entrada de un objeto en el sistema", por ejemplo a través de un <ItemLink id="import_bus" />, una
  <ItemLink id="interface" /> o la ranura de retorno de un <ItemLink id="pattern_provider" />. No basta con llevar el
  resultado por una tubería a un cofre con un <ItemLink id="storage_bus" />.
* No olvides que puedes girar y hacer zoom en las escenas de la guía que tienen los botones de zoom y de mostrar/ocultar
  anotaciones
* El <ItemLink id="pattern_provider" /> solo empuja lotes completos de la receta, y por un solo lado. Esto sirve para
  que las máquinas no reciban lotes a medias, pero a veces quieres que los ingredientes vayan a varios sitios. Puedes
  conseguirlo con una <ItemLink id="interface" />, ya sea en una [subred "tubería"](example-setups/pipe-subnet.md) o
  aprovechando que puede contener a la vez muchos objetos, fluidos, químicos, etc. diferentes, para usarla como una
  especie de cofre/tanque intermedio.
* Puedes hacer zoom y girar las escenas de la guía que tienen los botones de zoom y de mostrar/ocultar anotaciones