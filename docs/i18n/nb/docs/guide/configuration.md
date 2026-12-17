---
title: Konfigurasjon
description: server.properties, calcite.properties, serverikon og tilgangslister.
---

# Konfigurasjon

Mappen til en Calcite-server ser ut som mappen til en vanilla-server, og Calcite leser vanillas filer slik vanilla leser dem. Du kan altså flytte over mappen til en server uten å endre noe. Calcites egne innstillinger ligger i en egen fil, `calcite.properties`.

## server.properties {#serverproperties}

Vanillas fil, lest slik vanilla leser den: UTF-8, eller ISO-8859-1 hvis den ikke er det, med Javas regler for escape-tegn, fortsatte linjer og kommentarer. En innstilling som mangler eller ikke kan tolkes, får standardverdien.

Når serveren starter, skriver den filen tilbake slik vanilla gjør. En ny server får dermed en fil med alle innstillingene vanilla har, på standardverdien, byte for byte det samme som vanillas jar skriver, bortsett fra linjeskiftene. Nøkler som vanilla ikke leser, blir stående som de er.

Innstillingene Calcite leser så langt:

| Innstilling | Hva den gjør |
| --- | --- |
| `server-ip`, `server-port` | Hvor serveren lytter. 25565 som standard |
| `online-mode` | Sjekker spillernes kontoer hos Mojang. På som standard |
| `motd`, `max-players`, `enable-status`, `hide-online-players` | Det serverlisten viser |
| `white-list` | Slipper bare inn spillerne i `whitelist.json` og operatører. Av som standard |
| `level-name`, `level-seed`, `level-type`, `generate-structures` | Mappen til verdenen, og hvordan en ny verden lages |
| `gamemode`, `difficulty`, `hardcore` | Et navn, for eksempel `creative`, eller vanillas tall |
| `view-distance`, `simulation-distance` | Hvor langt spillerne ser, og hvor langt unna verdenen kjører, i chunker |
| `network-compression-threshold`, `rate-limit` | Pakker som er større enn dette, komprimeres. En spiller som sender flere pakker i sekundet enn `rate-limit`, blir kicket |
| `enforce-secure-profile`, `prevent-proxy-connections`, `accepts-transfers` | Signert chat, proxy-sjekker og overføringer, som i vanilla |
| `chat-spam-threshold-seconds`, `command-spam-threshold-seconds` | Hvor mange chatmeldinger og kommandoer en spiller kan sende på kort tid |
| `log-ips` | `false` logger `IP hidden` i stedet for hver adresse |
| `resource-pack`, `resource-pack-sha1`, `resource-pack-id`, `require-resource-pack`, `resource-pack-prompt` | Resource packen spillerne får tilbud om |
| `enable-code-of-conduct` | Viser `.txt`-filene i `codeofconduct/` til hver spiller på spillerens eget språk. Spilleren må godta dem for å komme inn |
| `bug-report-link` | Lenken som pausemenyen i spillet viser for å rapportere en feil |
| `region-file-compression`, `sync-chunk-writes` | Hvordan regionfiler skrives |
| `entity-broadcast-range-percentage` | Hvor langt unna spillere ser entiteter, i prosent av rekkevidden for hver type |
| `max-tick-time` | En tick som blir så mange millisekunder forsinket, stopper serveren og skriver en krasjrapport til `crash-reports/`. `-1` slår det av |

Resten skrives tilbake slik vanilla skriver dem, og tas i bruk etter hvert som det de styrer, kommer til Calcite.

## calcite.properties {#calciteproperties}

Calcites egne innstillinger, i samme format og lest på samme måte. En server som ikke har filen, skriver en selv, med hver innstilling på standardverdien og en kommentar om hva den gjør:

<!-- calcite.properties -->

En innstilling som stopper serveren, for eksempel videresending uten hemmelig nøkkel, logges som `Failed to start the minecraft server: ...`.

## Serverikonet {#the-server-icon}

`server-icon.png`, ved siden av `server.properties`, er bildet i serverlisten. Det må være en PNG på 64 × 64 piksler, slik vanilla krever.

## Hvem som kan komme inn {#who-may-join}

Calcite leser vanillas lister når serveren starter, i det formatet vanilla skriver dem, og lager en tom liste der det ikke finnes noen:

| Fil | Hva den inneholder |
| --- | --- |
| `whitelist.json` | Spillerne som `white-list=true` slipper inn, med UUID og navn |
| `ops.json` | Operatører, med `level` og om de kan komme inn på en full server, `bypassesPlayerLimit` |
| `banned-players.json` | Bannede spillere, med grunnen og når bannet slutter, hvis det gjør det |
| `banned-ips.json` | Bannede adresser |

Spillerne får de samme beskjedene som i vanilla: at de er bannet, hvorfor og til når, at de ikke står på hvitelisten, eller at serveren er full. `ban`, `pardon`, `whitelist`, `op` og `deop` endrer listene og lagrer dem, slik vanillas kommandoer gjør. En liste du har endret for hånd, leses inn på nytt når serveren starter, og hvitelisten også med `whitelist reload`.

## Innloggingsforsøk {#tries-to-log-in}

Vanilla lar en adresse prøve å logge inn så ofte den vil. På en offentlig server avviser `login-throttle=4000` i `calcite.properties` et forsøk fra en adresse som prøvde for mindre enn 4 sekunder siden, og ber spilleren vente litt.

## Språk {#language}

Calcites egne kommandoer, varsler i spillet (meldinger om omstart og krasj over hotbaren, beskjeden spillere får når de må koble til på nytt eller ved en oppgradering, fremdrift for forhåndsgenerering) og Calcites egen konsollvisning og serverlogger finnes på engelsk (`en`), forenklet kinesisk (`zh`), japansk (`ja`), spansk (`es`), brasiliansk portugisisk (`pt`) og norsk bokmål (`nb`).

Som standard står `language=auto` i `calcite.properties`:

- Hver spiller i spillet ser Calcite-meldingene på språket til Minecraft-klienten sin, og på engelsk hvis Calcite ikke har det språket ennå. En klient på nynorsk (`nn_no`) får norsk bokmål.
- Interaktive terminaler finner språket til systemet (`LC_ALL`, `LC_MESSAGES`, `LANG`). Pipes, hostingpaneler og `logs/latest.log` forblir kompatible med vanilla.
- Setter du `language=nb`, `zh`, `ja`, `es`, `pt` eller `en` (eller tagger som `zh-CN` og `pt-BR`), bestemmer du serverspråket selv. Norsk bokmål godtar også `no`, `nb-NO` og `no-NO`.
- Operatører og konsollen kan bytte språk mens serveren kjører, med `/calcite language [auto|en|zh|ja|es|pt|nb]`.
- Egne meldinger om omstart eller krasj som du har skrevet i `calcite.properties`, vises ordrett og blir ikke oversatt.

## Heartbeat {#heartbeat}

For å telle aktive Calcite-servere uten å samle inn måledata sender en server én liten HTTPS POST til `https://calcitemc.com/api/heartbeat` 3 minutter etter oppstart, og deretter én gang i timen. Forespørselen inneholder bare en tilfeldig UUID per installasjon, som lagres i `cache/heartbeat-id`:

```json
{"id":"123e4567-e89b-42d3-a456-426614174000"}
```

Ingenting annet sendes: ingen informasjon om operativsystem eller maskinvare, verken antall spillere eller navnene deres, ikke verdensnavnet, ikke MOTD og verken port eller adresse. Mottakeren slår av logging av HTTP-tilgang, fjerner videresendte IP-headere og lagrer bare `(id, last_seen)` for å telle unike servere som har vært aktive i løpet av et vindu på 90 minutter.

Heartbeat-en kjører på en bakgrunnstråd med korte tidsavbrudd, gir ingen feilmelding når serveren er offline, og kjører aldri under `--replay` eller økter i testriggen. Vil du slå den av, setter du `heartbeat=false` i `calcite.properties`.

## Oppdateringer og oppgraderinger {#updates-and-upgrades}

Calcite skiller mellom oppdateringer innenfor samme Minecraft-versjon og oppgraderinger til en ny Minecraft-versjon:

- `update` laster ned den nyeste versjonen for Minecraft-versjonen du kjører, og sjekker SHA-256-sjekksummen direkte mot `https://github.com/ellipog/calcite/releases/download/<tag>/SHA256SUMS`. Deretter lagrer den den nåværende programfilen som `calcite.prev`, bytter inn den nye og gjør en hot restart uten å kicke spillere (på Linux og macOS – på Windows får den kjørende `.exe`-filen nytt navn, og serveren gjør en vanlig omstart). Bruk `update check` for en prøvekjøring, `update <tag>` for en bestemt versjon, `update rollback` for å rulle tilbake til `calcite.prev`, og `update --plugins` når pluginbutikken er tilgjengelig.
- `upgrade` (eller `upgrade <version>`) oppgraderer til en nyere Minecraft-versjon (den nekter å nedgradere). Som standard tar den sikkerhetskopi av verdensmappen til `backups/pre-upgrade-<from>-<timestamp>/` (`--no-backup` hopper over dette), tar med pluginoppgraderinger når pluginbutikken er tilgjengelig (`--no-plugins` hopper over dem), kobler fra spillerne med beskjed om den nye versjonen og starter den oppgraderte programfilen. Bruk `upgrade check` for å se nyere Minecraft-versjoner.

For å finne nye utgivelser leser Calcite `https://calcitemc.com/api/releases.json`, slik at servere på delte hosting-IP-er slipper unna grensen for kall til GitHubs API. Alle arkiver og sjekksummer lastes likevel ned direkte fra GitHub Releases. Sett `auto-update=off|check|apply` (`check` som standard), `auto-update-when=anytime|empty` og `auto-upgrade=false` i `calcite.properties`.

## Plugins {#plugins}

Plugins ligger i `plugins/`, ved siden av `server.properties`:

| Hva | Lastes som |
| --- | --- |
| `name.calcite` | En zip med `plugin.toml` og ett eller flere bygg: `plugin.wasm`, native biblioteker (som kjører direkte på maskinen) under `native/` eller kildekode under `src/`. `data/` og `assets/` er valgfrie |
| `name.wasm` | En løs WASM-modul, med et valgfritt `name.toml`-manifest ved siden av |
| `name.so`, `name.dll`, `name.dylib` | Et native bibliotek, med sin `plugin.toml` som `name.toml` ved siden av, hvis den har en |
| En mappe med `plugin.toml` og `calx.toml` | Klarert kildekode, som bygges når `compile-source-plugins` er på eller serveren kjører med `--dev`, og mellomlagres i `cache/plugins/` |

Installer en WASM-plugin **på bare én måte**: Legg `plugins/hello.calcite` med bare `plugin.toml` og `plugin.wasm` i roten av zip-filen, eller legg `plugins/hello.wasm` og `plugins/hello.toml` side om side.

Calcite foretrekker et native bibliotek som passer til operativsystemet og CPU-en på serveren (for eksempel `native/linux-x64.so`). Står ikke plugin-ID-en i `trusted-plugins`, avviser Calcite den pakken i stedet for å falle tilbake til WASM. Finnes det ikke noe native bibliotek som passer, bruker Calcite `plugin.wasm` hvis den finnes.

Wasmtime er et delt bibliotek, atskilt fra pluginmanifestet. Når den første WASM-pluginen lastes, sjekker serveren filen som `CALCITE_WASMTIME` peker på, og ser deretter etter `libwasmtime.so`, `wasmtime.dll` eller `libwasmtime.dylib` ved siden av programfilen til serveren. Den laster ikke ned Wasmtime automatisk.

Pluginpakker må ha unike navn på oppføringene og holde seg innenfor 512 MiB både på disk og utpakket. Hver utpakket oppføring kan være på høyst 128 MiB, eller 1 MiB for `plugin.toml`. En native plugin kan logge opptil 128 linjer og 64 KiB per kall, medregnet linjeskift inne i meldingene.

Pluginene leses parallelt når serveren starter, og lastes i den rekkefølgen avhengighetene krever. Konsollen viser hvor lang tid hver av dem brukte. En plugin som får en panic eller går over `plugin-tick-budget-ms`, blir stoppet uten at serveren stopper, og skriver `crash-reports/plugin-<time>-<id>.txt`. Etter `plugin-fault-limit` slike feil innenfor `plugin-fault-window-seconds` blir den slått av, og operatørene får beskjed i chatten.

Rettigheter som en plugin ikke får bare ved å be om dem, gis i `plugins/capabilities.toml`. Hvis filen finnes, men ikke kan leses eller tolkes, lastes ingen plugins før den er rettet. Filen kan også gi en plugin egne budsjetter:

```toml
[plugins.homes]
grant = ["console"]
deny = ["files"]
tick-budget-ms = 20
heap-mb = 512
```

Når et ferdigbygd native bibliotek åpnes, kan det kjøre kode før Calcite rekker å undersøke det. Legg bare til en plugin-ID i `trusted-plugins` hvis du stoler på programfilen, enten den ligger løst eller i en `.calcite`-pakke. Bruk ID-en fra manifestet, eller for et løst bibliotek uten manifest, ID-en i avvisningsmeldingen. Klarerte plugins får alle rettighetene de ber om, unntatt `session_op`, som må gis eksplisitt i `plugins/capabilities.toml`.

Under utvikling legger du bare til ID-er med kildekode du stoler på, i `trusted-source-plugins` (kommaseparert). Det tillater bygg med `--safe-only` uten å gi ekstra rettigheter fra hosten eller tillate ferdigbygde biblioteker. Det er ingen sandbox: Selv en hjelpemodul kan skrive filer eller stoppe serveren. Kildekode som bruker `unsafe`, `extern`, C (`[c]`) eller ekstra avhengigheter, krever `trusted-plugins` i stedet.

Verken `--dev` eller `compile-source-plugins` gjør en plugin klarert. Calcite sjekker klareringen for mapper, kildekode i pakker og mellomlagrede bygg, og kontrollerer mellomlagrede biblioteker mot byggeregisteret. Sørg for at `plugins/` og `cache/plugins/` er under serverens kontroll. En plugin som krasjer serveren, blir værende i karantene til du kjører `quarantine release <id>`.

### Flytte pluginfiler {#migrating-plugin-files}

Oppdaterer du fra en versjon der fil-API-et for plugins brukte `plugins/<id>/` direkte, flytter ikke Calcite eksisterende filer for deg.

1. Stopp serveren og ta sikkerhetskopi av `plugins/`.
2. Flytt bare datafiler som pluginen bruker gjennom fil-API-et, til `plugins/<id>/files/`. La manifester (`plugin.toml`), programfiler, konfigurasjon (`config.toml`) og SQLite-databaser (`plugin.sqlite`) ligge der de er.
3. Behold hver relative sti. Lag for eksempel `plugins/maps/files/tiles/` om nødvendig, og flytt `plugins/maps/tiles/spawn.json` til `plugins/maps/files/tiles/spawn.json`. Finnes målfilen fra før, må du ikke overskrive den. Sammenlign de to kopiene og løs eventuelle forskjeller før du starter serveren på nytt.
