---
title: "Abruzzo Off-Grid"
subtitle: "Comunicazioni off-grid per comunità resilienti"
date: 2026-01-01
footerUrl: "https://offgrid.olografix.org/"
---

<!-- FM:Snippet:Start data:{"id":"Positioned image","fields":[{"name":"mediaUrl","value":"/images/opt/lora-1280.webp"},{"name":"alt","value":"Un'antenna su un palo con un piccolo dispositivo radio, sul tetto di un edificio con il mare e le nuvole sullo sfondo"},{"name":"positionClass","value":"w-full mb-4 md:float-right md:w-auto md:ml-4"},{"name":"sizeClass","value":"md:w-48"}]} -->
<img src="/images/opt/lora-1280.webp" alt="Un'antenna su un palo con un piccolo dispositivo radio, sul tetto di un edificio con il mare e le nuvole sullo sfondo" class="w-full mb-4 md:float-right md:w-auto md:ml-4 max-w-sm max-w-full rounded-lg shadow-md" />
<!-- FM:Snippet:End -->

Le reti di comunicazione che usiamo ogni giorno (telefonia mobile e Internet) dipendono da infrastrutture centralizzate, aziende private e alimentazione elettrica costante. Quando una di queste viene a mancare, per un'emergenza naturale, un guasto o perché ci si trova in una zona non coperta, si resta isolati.

LoRa (Long Range) è una tecnologia radio a basso consumo che permette di trasmettere messaggi di testo su distanze di diversi chilometri senza bisogno di Internet, ripetitori cellulari o alcuna infrastruttura preesistente. I nodi della rete sono dispositivi grandi quanto un pacchetto di sigarette, alimentabili a batteria o a pannello solare, che comunicano tra loro sulla frequenza libera 868 MHz e formano una rete mesh: ogni nodo riceve e ritrasmette i messaggi degli altri, e così la copertura si allarga da sola.

Metro Olografix sta costruendo una rete LoRa sperimentale in Abruzzo. Siamo partiti dall'area di Pescara e Chieti, e oggi la rete è accesa anche a L'Aquila. Il progetto nasce dallo stesso spirito che negli anni '90 ci portò a costruire le prime BBS e le prime reti Internet comunitarie nella regione: la convinzione che le comunità debbano poter comunicare in modo indipendente, e che il modo migliore per capire una tecnologia sia metterci le mani sopra.

## Le due reti

Oggi le reti sono due. La prima usa Meshtastic, un protocollo open source, e conta diversi nodi attivi tra Pescara, Chieti e la costa adriatica, con test in corso verso le aree interne.

La seconda usa Reticulum, un protocollo con crittografia nativa che funziona via radio e anche via Internet. È aperta via radio a Pescara e a L'Aquila e ha un sito tutto suo, [offgrid.olografix.org](https://offgrid.olografix.org/), con lo stato della rete, la guida per collegarsi e gli strumenti che abbiamo scritto per usarla.

{{< offgrid-sezione alt="Sezione schematica dell'Abruzzo dall'Aquila all'Adriatico. A sinistra L'Aquila, al centro il Gran Sasso, a destra Pescara e il mare. Sopra L'Aquila e sopra Pescara c'è una radio accesa da cui partono onde." caption="La rete Reticulum è accesa a L'Aquila e a Pescara. Sezione schematica, non in scala." >}}

## Come partecipare

Non serve essere esperti: il progetto è aperto a chiunque.

**Passare in sede.** Abbiamo un nodo LoRa attivo e collegato a un tablet: si può vedere la rete in funzione e farsi un'idea di persona. Ci trovi a [Pescara]({{< relref "associazione/sede/pescara" >}}) il lunedì sera e a [L'Aquila]({{< relref "associazione/sede/laquila" >}}) il martedì sera.

**Accendere un nodo.** Un dispositivo base costa tra i 20 e i 50 euro. Basta configurarlo e accenderlo: il solo fatto di avere un nodo attivo nella propria zona espande la rete per tutte e tutti. Per Meshtastic le guide per scegliere l'hardware e configurarlo sono sulla nostra knowledge base, per Reticulum c'è la [guida per collegarsi](https://offgrid.olografix.org/collegarsi/). Aiutiamo chiunque a configurare il proprio nodo, fisso o portatile: basta passare in sede o scriverci.

**Offrire un tetto.** Chi abita in un punto alto (ultimo piano, collina, posizione panoramica) e può ospitare un piccolo dispositivo esterno, anche alimentato a pannello solare, è chi può allargare di più la copertura: un nodo in alto arriva molto più lontano di uno tenuto in casa. Con [Mesh Planner](https://mesh-planner.olografix.org/try) si può simulare che cosa coprirebbe un nodo dal proprio tetto.

## Risorse

- [Il sito della rete Reticulum](https://offgrid.olografix.org/)
- [Knowledge base LoRa](https://kb.olografix.org/it/lora/home)
- [Hardware consigliato](https://kb.olografix.org/it/lora/hardware)
- [Guida Meshtastic](https://kb.olografix.org/it/lora/meshtastic)
- [Mesh Planner, per simulare la copertura di un nodo](https://mesh-planner.olografix.org/try)
- [Pagina attività](https://olografix.org/attivita/meshtastic/)
