---
title: Profilering
description: Innebygd profiler i serveren, /tps, /mspt, /health, profilering av avspillinger, calcitemc.com/profile og perf på Linux.
---

# Profilering

Calcite har en innebygd profiler, en opptaker for lag spikes som alltid står på, kommandoer som viser ytelsen live, og en nettvisning på [calcitemc.com/profile](https://calcitemc.com/profile). Den virker på Linux, Windows og macOS uten ekstra rettigheter eller tilgang til et skall.

## Live-kommandoer {#live-commands}

| Kommando | Nivå | Hva den viser |
| --- | --- | --- |
| `/tps` | 2 (gamemaster) | Glidende TPS (5 s, 10 s, 1 min, 5 min, 15 min), median, p95 og maks for MSPT over 10 s, CPU-bruken til prosessen og RAM |
| `/mspt` | 2 (gamemaster) | Persentiler for hvor lenge en tick varer (snitt, p50, p95, p99, maks) over 10 s, 1 min og 5 min, og fasene i ticken som tar mest tid |
| `/health` | 2 (gamemaster) | Full helsesjekk: TPS, MSPT, CPU, RAM, chunker som er lastet inn og som tickes, entiteter, blokkentiteter, køene til arbeidertrådene og de siste lag spikes |
| `/profile ...` | 3 (admin) | Innebygd profiler for dypere analyse, og visning av lag spikes (finnes også som `/calcite profile ...`) |

## Innebygd profiler {#built-in-profiler}

Start et opptak i chatten eller i konsollen:

```text
/profile start 30s
/profile stop
/profile stop --share
/profile stop --local
```

Mens profileren kjører, måler Calcite hver fase i ticken per dimensjon (tiden mellom tick, planlagte oppgaver, funksjoner i datapacks, blokk- og væske-tick, delfasene når chunker tickes, blokkhendelser, entiteter, blokkentiteter, nettverk og lagring), hver entitetstype som tickes, hver blokkentitetstype som tickes, hvilke chunker som er travlest, og funksjoner i datapacks.

Når du stopper den:

- Hele rapporten blir lagret lokalt i `debug/profiling/calcite-<timestamp>.calcite-profile.json`.
- Med mindre du bruker `--local` eller har satt `profile-upload=false` i `calcite.properties`, laster Calcite opp en gzip-komprimert kopi i bakgrunnen (uten at det noen gang holder igjen en tick) til `profile-url` (standard er `https://calcitemc.com`), og skriver ut en lenke du kan klikke på.
- Som standard er profileringer som lastes opp, **midlertidige**. Alle som har den tilfeldige URL-en, kan lese den mens lenken er åpen (opptil 2 timer). Den første nettleserfanen som åpner den, eier økten og sletter den 15 sekunder etter at fanen lukkes. Klikk **Share for 24h** i visningen (eller kjør `/profile stop --share`) for å lage en lenke som alle kan lese, og som varer i 24 timer.
- Profileringene inneholder aldri spillernavn, UUID-er eller IP-adresser. De inneholder koordinatene til travle chunker, ID-er for dimensjoner og datapack-funksjoner, OS, antall CPU-kjerner og mengde RAM, og hvilken commit serveren er bygd fra.

Andre underkommandoer til `/profile`:

| Underkommando | Hva den gjør |
| --- | --- |
| `/profile status` | Hvor lang tid som har gått, og hvor mange tick som er tatt opp |
| `/profile cancel` | Forkaster opptaket som kjører, uten å lagre eller laste opp |
| `/profile spikes` | Viser de siste lag spikes som opptakeren som alltid står på, har fanget opp automatisk (tick på `profile-spike-ms` eller mer, standard 50 ms) |
| `/profile entities` | Antall entiteter og aktive blokkentiteter akkurat nå, etter type og dimensjon |
| `/profile chunks` | De tetteste chunkene som er lastet inn, med `/tp`-koordinater du kan klikke på |
| `/profile monitor [ms\|stop]` | Sender trege tick over `ms` (standard 50) til chatten eller konsollen (høyst én gang i sekundet) |

`/perf start|stop` fra vanilla bruker den samme profileren og skriver fullstendige, hierarkiske oversikter til `server/profiling.txt` og `server/profile.json` inne i `debug/profiling/*.zip` (som kan slippes rett på `calcitemc.com/profile`).

## Profilering av avspillinger og A/B-sammenligning {#replay-profiling-and-ab-diffs}

Den deterministiske avspillingsmodusen i Calcite kan kjøre med den innebygde profileren:

```sh
./calcite --replay recordings/2026-12-10-1.inputs --profile before.calcite-profile.json
```

Slipp `before.calcite-profile.json` på `calcitemc.com/profile`, og klikk **Compare file** med `after.calcite-profile.json` for å se nøyaktig hvor mye hver fase og hver entitet har endret seg med helt like inndata.

## Varsler om overbelastning {#overload-warnings}

Akkurat som vanilla varsler Calcite når tick-løkken ligger mer enn `1 s + 20 * step` på etterskudd (2 s ved 20 TPS), og det har gått minst `10 s + 100 * step` spilltid (15 s, eller 300 tick ved 20 TPS) siden forrige varsel. `logs/latest.log` og `console-style=vanilla` beholder den nøyaktige linjen fra vanilla: `Can't keep up! Is the server overloaded? Running Xms or Y ticks behind`.

På grunn av dette vinduet på 300 tick viser en jevn overbelastning hvor mye som har hopet seg opp i hele vinduet, ikke én enkelt frys. Med et snitt på 85 ms/tick tar 300 tick omtrent 25,5 s i virkeligheten, mens spilltiden går 15 s fram. Det gir et varsel på ca. 10 500 ms (ca. 210 tick) omtrent hvert 25. sekund. Med `console-style=calcite` viser varselet lengden på vinduet og gjennomsnittlig tick-tid direkte (for eksempel `10500 ms på etterskudd de siste 25 s (snitt 85 ms/tick), hopper over 210 tick`). Bruk `/mspt` eller `/profile spikes` for å skille jevn overbelastning fra enkeltstående stopp.

## Native CPU-profilering med Linux `perf` {#native-cpu-profiling-with-linux-perf}

Nightly-versjonene for Linux beholder frame pointeren til hver funksjon, så `perf record -g` følger hele kallstakken for hver måling. De er heller ikke strippet, så perf kan gi hver funksjon navn. Frame pointerne koster ingen målbar tid: seks avspillinger av det samme opptaket tok 8,7 til 10,4 sekunder med dem og 9,2 til 10,6 sekunder uten.

### Servertråden {#the-server-thread}

Tickene kjører på den første tråden i prosessen, og den har samme ID som prosessen. Denne kommandoen tar 499 målinger av den i sekundet i 15 sekunder:

```sh
perf record -F 499 -g -t "$(pidof calcite)" -o calcite.data -- sleep 15
```

Med `-p` i stedet for `-t` måles alle trådene, også arbeidertrådene til chunkgeneratoren og nettverket. Kjør `tick query` eller `tps` i konsollen mens den tar opp.

Slik leser du resultatet:

| Kommando | Viser |
| --- | --- |
| `perf report -i calcite.data --children --sort symbol -g none` | Andelen av målingene i hver funksjon og det den kaller |
| `perf report -i calcite.data --no-children --sort symbol -g none` | Andelen i hver funksjons egen kode |
| `perf report -i calcite.data --no-children --sort symbol -g caller --symbol-filter=NAME` | Stakkene som førte til `NAME` |

Navnet på en funksjon er stien til modulen og funksjonens eget navn, satt sammen med `__`: `server_level__Level__structure_starts_at` er `Level.structure_starts_at` i `src/server/level.calx`.

### Ikke `--call-graph dwarf` {#not---call-graph-dwarf}

`--call-graph dwarf` kopierer høyst 64 KB av stakken for hver måling, og nøster opp kallene fra den kopien. Noen av funksjonene som hver tick går gjennom, legger mer enn det på stakken. `Network.tick_level` bruker 150 KB, så stakkene der stopper en ramme eller to over målingen. `-g` følger frame pointerne i stedet.

### I Docker {#in-docker}

For å bruke perf i en container må containeren startes med `--cap-add PERFMON`. perf på vertsmaskinen kan også måle serveren, ut fra prosess-ID-en som vertsmaskinen ser.

### Ditt eget bygg {#your-own-build}

`CALX_PROFILE=1` beholder frame pointerne når du bygger fra kildekode:

```sh
CALX_PROFILE=1 calx build --release src/calcite.calx -o calcite
```

Bygg for Windows trenger dem ikke. Profilere på Windows nøster opp kallene fra tabellene som alle x64-programmer har.
