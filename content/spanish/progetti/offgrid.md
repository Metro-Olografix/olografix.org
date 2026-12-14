---
title: "Abruzzo Off-Grid"
subtitle: "Comunicaciones off-grid para comunidades resilientes"
date: 2026-01-01
footerUrl: "https://offgrid.olografix.org/"
---

<!-- FM:Snippet:Start data:{"id":"Positioned image","fields":[{"name":"mediaUrl","value":"/images/opt/lora-1280.webp"},{"name":"alt","value":"Una antena sobre un poste con un pequeño dispositivo de radio, en una azotea con el mar y las nubes al fondo"},{"name":"positionClass","value":"w-full mb-4 md:float-right md:w-auto md:ml-4"},{"name":"sizeClass","value":"md:w-48"}]} -->
<img src="/images/opt/lora-1280.webp" alt="Una antena sobre un poste con un pequeño dispositivo de radio, en una azotea con el mar y las nubes al fondo" class="w-full mb-4 md:float-right md:w-auto md:ml-4 max-w-sm max-w-full rounded-lg shadow-md" />
<!-- FM:Snippet:End -->

Las redes de comunicación que usamos cada día (telefonía móvil e Internet) dependen de infraestructuras centralizadas, empresas privadas y alimentación eléctrica constante. Cuando una de estas falla, ya sea por una emergencia natural, una avería o porque nos encontramos en una zona sin cobertura, quedamos aislados.

LoRa (Long Range) es una tecnología de radio de bajo consumo que permite transmitir mensajes de texto a distancias de varios kilómetros sin necesidad de Internet, repetidores de telefonía móvil ni ninguna infraestructura preexistente. Los nodos de la red son dispositivos del tamaño de un paquete de cigarrillos, alimentados por batería o panel solar, que se comunican entre sí en la frecuencia libre 868 MHz y forman una red mesh: cada nodo recibe y retransmite los mensajes de los demás, y así la cobertura se amplía sola.

Metro Olografix está construyendo una red LoRa experimental en Abruzzo. Empezamos en el área de Pescara y Chieti, y hoy la red también está encendida en L'Aquila. El proyecto nace del mismo espíritu que en los años 90 nos llevó a construir las primeras BBS y las primeras redes comunitarias de Internet en la región: la convicción de que las comunidades deben poder comunicarse de forma independiente, y que la mejor manera de entender una tecnología es poner las manos en ella.

## Las dos redes

Hoy las redes son dos. La primera usa Meshtastic, un protocolo de código abierto, y cuenta con varios nodos activos entre Pescara, Chieti y la costa adriática, con pruebas en curso hacia las zonas del interior.

La segunda usa Reticulum, un protocolo con cifrado nativo que funciona por radio y también por Internet. Está abierta por radio en Pescara y L'Aquila y tiene su propio sitio, [offgrid.olografix.org](https://offgrid.olografix.org/) (en italiano), con el estado de la red, la guía para conectarse y las herramientas que hemos escrito para usarla.

{{< offgrid-sezione alt="Sección esquemática de Abruzzo desde L'Aquila hasta el Adriático. A la izquierda L'Aquila, en el centro el Gran Sasso, a la derecha Pescara y el mar. Sobre L'Aquila y sobre Pescara hay un nodo de radio del que salen ondas." caption="La red Reticulum está encendida en L'Aquila y en Pescara. Sección esquemática, no a escala." sea="Adriático" >}}

## Cómo participar

No hace falta ser experto: el proyecto está abierto a cualquier persona.

**Pasar por la sede.** Tenemos un nodo LoRa activo y conectado a una tablet: se puede ver la red en funcionamiento y hacerse una idea en persona. Nos encuentras en [Pescara]({{< relref "associazione/sede/pescara" >}}) los lunes por la noche y en [L'Aquila]({{< relref "associazione/sede/laquila" >}}) los martes por la noche.

**Encender un nodo.** Un dispositivo básico cuesta entre 20 y 50 euros. Basta con configurarlo y encenderlo: el solo hecho de tener un nodo activo en tu zona expande la red para todas y todos. Para Meshtastic, en nuestra base de conocimientos hay guías para elegir el hardware y configurarlo; para Reticulum está la [guía para conectarse](https://offgrid.olografix.org/collegarsi/) (en italiano). Ayudamos a cualquier persona a configurar su propio nodo, fijo o portátil: basta con pasar por la sede o escribirnos.

**Ofrecer un techo.** Quien viva en un punto elevado (último piso, colina, posición panorámica) y pueda alojar un pequeño dispositivo exterior, incluso alimentado por panel solar, es quien más puede ampliar la cobertura: un nodo en alto llega mucho más lejos que uno dentro de casa. Con [Mesh Planner](https://mesh-planner.olografix.org/try) se puede simular qué cubriría un nodo desde tu techo.

## Recursos

- [El sitio de la red Reticulum](https://offgrid.olografix.org/) (en italiano)
- [Base de conocimientos LoRa](https://kb.olografix.org/it/lora/home)
- [Hardware recomendado](https://kb.olografix.org/it/lora/hardware)
- [Guía Meshtastic](https://kb.olografix.org/it/lora/meshtastic)
- [Mesh Planner, para simular la cobertura de un nodo](https://mesh-planner.olografix.org/try)
- [Página de actividades](https://olografix.org/attivita/meshtastic/)
