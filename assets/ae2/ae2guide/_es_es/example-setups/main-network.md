---
navigation:
  parent: example-setups/example-setups-index.md
  title: Un ejemplo de "red principal"
  icon: controller
---

# Un ejemplo de "red principal"

Muchos otros montajes hacen referencia a una "red principal". Puede que también te preguntes cómo se combinan todos
estos [dispositivos](../ae2-mechanics/devices.md) en un sistema funcional. Aquí tienes un ejemplo:

<GameScene zoom="2.5" interactive={true}>
  <ImportStructure src="../assets/assemblies/small_base_network.snbt" />

    <BoxAnnotation color="#33dd33" min="5 1 10" max="9 7 14" thickness="0.05">
        Un gran grupo de proveedores de patrones y ensambladores da mucho espacio para patrones de fabricación, de
        cortapiedras y de herrería. La disposición en tablero de ajedrez permite que los proveedores usen varios
        ensambladores en paralelo sin dejar de ser compacta. Los grupos de 8 impiden que los canales se repartan mal.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="13 10 12" max="14 11 14" thickness="0.05">
        En realidad no necesitas un controlador tan grande; todos esos diseños de anillos y cubos enormes que ves en las
        bases de la gente son sobre todo para presumir.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="13 12 13" max="14 13 14" thickness="0.05">
        Toda buena red tiene una celda de energía, para permitir una mayor entrada de energía por tick del juego y
        suavizar las fluctuaciones.
    </BoxAnnotation>
    
    <BoxAnnotation color="#33dd33" min="2 1 10" max="4 4 13" thickness="0.05">
        Probablemente quieras usar la fuente de energía de otro mod: un reactor, un panel solar, un generador o lo que
        sea. Las cámaras de vibración no están mal, pero AE2 está pensado para usarse en un modpack con el generador
        principal de tu base.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="15 1 9" max="16 3 14" thickness="0.05">
        Se pueden usar fachadas para ocultar cosas detrás de las paredes.
    </BoxAnnotation>
    <BoxAnnotation color="#33dd33" min="15 3 12" max="16 10 14" thickness="0.05">
        Se pueden usar fachadas para ocultar cosas detrás de las paredes.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="13 9 7" max="14 10 9" thickness="0.05">
        No necesitas tantas unidades y celdas para tu almacenamiento general: con 2–4 unidades de celdas de 4k o 16k
        casi siempre es suficiente.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="13 9 10" max="14 11 11" thickness="0.05">
        Para el almacenamiento a granel, te convienen celdas grandes con filtro de objetos específicos, en unidades
        separadas con mayor prioridad.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="10 9 13" max="11.7 13 14" thickness="0.05">
        Reserva automática basada en interfaces.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="6 10 12" max="9 12 15" thickness="0.05">
        La ampliación lógica de la automatización del cargador a varios cargadores.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="2 10 12" max="5 11 15" thickness="0.05">
        Otra forma de automatizar los procesadores, ya que en la 1.20 los prensadores pueden expulsar la salida
        automáticamente.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="3 10 10" max="4 12 11" thickness="0.05">
        Otra forma de automatizar los procesadores, ya que en la 1.20 los prensadores pueden expulsar la salida
        automáticamente.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="7.2 9.2 8.2" max="7.8 10 8.8" thickness="0.05">
        El punto de acceso inalámbrico está en el centro porque su alcance es esférico.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="14 1 2" max="16 5 7" thickness="0.05">
        Lo típico es tener 1–2 CPU de fabricación grandes para los trabajos grandes y unas cuantas más pequeñas para los
        trabajos secundarios mientras las grandes están ocupadas.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="5 3 6" max="6 4 7" thickness="0.05">
        A veces las subredes pueden necesitar su propio controlador si tienen más de 8 dispositivos (como al distribuir
        a más de 8 sitios).
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="7.3 1 3.3" max="9.7 4 6" thickness="0.05">
        Granja de certus.
    </BoxAnnotation>

    <BoxAnnotation color="#33dd33" min="10.3 1 2.3" max="12.7 3.7 5" thickness="0.05">
        Automatización de arrojar al agua.
    </BoxAnnotation>

  <IsometricCamera yaw="135" pitch="15" />
</GameScene>
