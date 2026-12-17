---
title: Kjøre Calcite
description: Oppsett, konfigurasjon, forhåndsgenerering, proxyer, konsoll og profilering.
---

# Kjøre Calcite

## Dette virker i dag {#what-works-today}

Calcite har bestått kontrollpunktene for fase 0 til 5 i [planen](../PLAN.md), og fase 6, simulering, er snart ferdig. En Minecraft: Java Edition-klient kan:

- finne serveren i serverlisten og koble til, i online-modus med Mojang-kontoer eller i offline-modus, direkte eller gjennom en Velocity-proxy
- chatte, med signert chat som sjekkes slik vanilla sjekker den
- utforske verdener som genereres slik vanilla genererer dem, i Oververdenen, Nether og Enden, med datapacks som Terralith, mens serveren lagrer og laster dem i vanillas format
- spille survival som i vanilla: knuse, plassere og bruke blokker og items, inventar, crafting, smelting, brygging, fortrylling og handel; mobs med AI, avl og spawning; redstone, væsker og tick for blokker; kamp, effekter, loot og advancements; raid, Enderdragen og Wither.

Riggen sammenligner hver av disse med vanillas egen server, pakke for pakke. [Forskjellene](../../rig/differences/README.md) som Calcite beholder med vilje, er listet opp. Vanillas kommandoer virker, blant dem `ban`, `whitelist` og `op`, sammen med funksjoner, predikater, item-modifikatorer og oppskrifter fra datapacks, `/reload` og `/datapack`. Når noen støter på noe Calcite ikke har ennå, skrives det i konsollen som «… isn't in Calcite yet». Plugins kommer i fase 7.

På Linux og macOS holder spillerne seg tilkoblet mens serveren starter på nytt med en ny versjon, og gjennom et krasj, som koster høyst omtrent et kvart sekund med spilling: se [Omstarter, krasj og hosting](../hosting.md).

## Sider {#pages}

1. [Kom i gang](start.md)
2. [Konfigurasjon](configuration.md)
3. [Omstarter, krasj og hosting](../hosting.md)
4. [Forhåndsgenerering av chunker](../pregen.md)
5. [Bak en proxy](proxies.md)
6. [Konsollen](console.md)
7. [Opptak og avspilling](recording.md)
8. [Verdener og vanilla](vanilla.md)
9. [Profilering](profiling.md)
10. [Din første native Calx-plugin](../plugins/first-plugin.md)
