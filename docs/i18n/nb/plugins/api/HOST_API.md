---
title: Skisse av host-API-et
description: Den ene kontrakten som både native Calx-plugins og WASM-addons bygges mot.
---

# Skisse av host-API-et

Status: v0-skisse (`P0.5`). Dette er den ene kontrakten begge plugintypene bygges mot. Native Calx-bindinger, WASM-imports og referansedokumentasjonen genereres alle fra den, så alt her må virke i begge typer plugins. Kallene er skrevet slik en Calx-plugin ser dem, i den tenkte syntaksen fra [eksempeladdonene](../samples/README.md). Den virkelige definisjonen skrives i fase 7 (`P7.1`).

## Regler {#rules}

Reglene kommer fra [`docs/decisions.md`](../../docs/decisions.md):

- **Kall i bolker.** Ett kall flytter en hel bolk med data, ikke én enkelt blokk.
- **Instanser.** Hver plugin kjører som én instans per region pluss én global instans, og instansene snakker sammen via meldinger (D16). Regionkoden har ingen egen tilstand (D42).
- **Views og handles.** Levende objekter er views som bare varer i én handler. Handles kan lagres og sendes (D24, D43). Et utdatert handle gir en feil som pluginen må håndtere.
- **Begrensninger.** Native plugins (som kjører direkte på maskinen) får bare dette API-et, med mindre de er merket som klarert i serverkonfigurasjonen (D15).
- **Determinisme.** Tilfeldighet og tid kommer fra hosten (D44). Resultatene av I/O fra plugins regnes som inndata (D21).
- **Semver.** En plugin som er bygget mot hovedversjon N, lastes i enhver Calcite-versjon med samme hovedversjon (D35).
- **Dokumentert.** Alle funksjoner, typer og hendelser har en dokumentasjonskommentar, og bygget stopper hvis en mangler. Referansedokumentasjonen genereres fra disse kommentarene (D41).

## Hva god pluginutvikling trenger fra dette API-et {#what-great-plugin-development-needs-from-this-api}

Dette er kravene skissen må oppfylle. Hvert punkt skal bare ta noen få linjer.

| Behov | Hvor det dekkes |
| --- | --- |
| **Typede hendelser** med prioriteter og kansellering, som kjøres i regionen der hendelsen skjedde | [Hendelser](#events) |
| **Kommandoer** deklarert som trær i Brigadier-stil og sendt til klienten, slik at pluginkommandoer får samme tab-fullføring og argumentsjekk som vanillas | [Kommandoer](#commands) |
| **Varige data** per spiller, entitet, chunk og verden, lagret i Calcites egne filer ved siden av verdenen (D36). Data som må følge et item eller en entitet, bruker vanillas `custom_data`-komponent | [Data](#persistent-and-session-data) |
| **Tekst** bygget av komponenter, med en kort formateringssyntaks for farger og stiler | [Tekst](#text) |
| **Planlegging** etter tick, i regionen eller den globale instansen | [Planlegging](#scheduling) |
| **Meldinger** mellom instansene til en plugin, også for å overlate en spiller fra én region til en annen | [Meldinger](#messages) |
| **API-er mellom plugins**: en plugin kan eksportere typede funksjoner og meldinger til andre plugins | [Det plugins eksponerer](#plugins-expose) |
| **Tillatelser**: tillatelsesnoder med standardverdier etter op-nivå | [Tillatelser](#permissions) |
| **Eget innhold uten klientmods**: datakomponenter, itemmodeller, dialoger og datapack-registre | [Items](#items-and-custom-content) |
| **Profilering**: tick-tid per plugin og per handler, alltid på | [Grenser og profilering](#limits-panics-and-profiling) |

## To lag {#two-layers}

API-et har to lag, og bare det nederste er den stabile kontrakten:

1. **ABI-en.** Flate funksjoner med enkle argumenter: heltall, flyttall, handles (64 bit), bytebuffere og UTF-8-strenger som peker og lengde. Native plugins får den som en tabell med funksjonspekere. WASM-addons får de samme funksjonene som imports fra modulen `calcite_v1`. Den versjoneres etter API-ets hovedversjon, og mindre versjoner legger bare til funksjoner. Det er dette laget semver (D35) gjelder for.
2. **`calcite`-biblioteket.** Det pluginkoden faktisk bruker: views, attributter, `t"..."`-tekst, typede hendelser og kommandotreet som lages fra funksjonssignaturene. Det kompileres inn i pluginen og kaller ABI-en. Det kan endre seg fra utgivelse til utgivelse uten å ødelegge plugins som allerede er bygget. Et WASM-SDK for et annet språk (`P9.6`) er et eget bibliotek oppå samme ABI.

### Hvordan biblioteket møter ABI-en {#how-the-library-meets-the-abi}

- **Hvert kall har med seg en kontekst**: handler-kallet det kom fra. Slik vet hosten hvilken region det gjelder, sjekker at en view brukes på riktig sted, fører tiden på pluginen og håndhever budsjettene. Man kan ikke stole på at en WASM-plugin behandler views som annenrangs verdier, så hosten sjekker under kjøring det Calx-kompilatoren allerede har sjekket.
- **Views er handles pluss konteksten.** `Player` i en handler er spillerens handle, og det gjelder bare i det kallet og bare i den regionen.
- **Lagrede data, øktdata og meldinger er bytes.** Biblioteket koder dem som en NBT-compound med feltnavnene som nøkler. Den kan leses med vanlige NBT-verktøy, tar imot nye felt med standardverdiene sine og har samme format enten dataene lagres, holdes av til senere levering eller sendes mellom regioner. Hosten eier bytene, så data kan følge en spiller mellom regioner og overleve at pluginen lastes inn på nytt. Biblioteket dekoder en verdi første gang en handler rører den, og skriver den tilbake på slutten av handleren hvis den er endret.
- **Tekst går over som NBT-tekstkomponenter**, samme koding som protokollen har brukt siden 1.20.3, så hosten kan sjekke den og sende den videre uten konvertering.
- **Regioninstanser er utskiftbare.** Siden regionkoden ikke har tilstand (D42), trenger ikke hosten én instans per region. Den holder én per arbeidstråd og kjører arbeidet til den regionen som står for tur. Det koster ikke plugins noe at regioner deles eller slås sammen.

## Hvor koden kjører {#where-code-runs}

| Sted | Kjører | Kan bruke |
| --- | --- | --- |
| `region { }` | Hendelser, spillerkommandoer, meldinger til en spiller eller en posisjon, oppgaver på en spiller | Views av alt i regionen, og alt under «hvor som helst» |
| `global { }` | `@every`-timere, meldinger til `global`, `@load` og `@unload` | Sine egne `@save`-felt, spillerkatalogen og alt under «hvor som helst». Ingen views: den globale fasen ser regioner bare gjennom meldinger |
| Toppnivå | Typer, konfigurasjon, tillatelser, items og kommandoer som konsollen kan kjøre | Bare det som virker begge steder: `config`, `server`, `send` og avsenderen |

En spillers kommando kjører i spillerens region under pakkefasen. En konsollkommando kjører ved barrieren (D50). Derfor får en kommando som konsollen kan kjøre, bare det som virker begge steder.

## Manifestet {#the-manifest}

Kompilatoren gjør attributtene om til et manifest inne i binærfilen til pluginen. Hosten leser det ved lasting, før noe av pluginens kode kjører:

- `@plugin`: ID, navn, versjon, API-ets hovedversjon, avhengigheter
- Hver `@command`: stien, argumenttypene, tillatelsen og hvilken kontekst den kjører i
- Hver `@on`: hendelsen og prioriteten. Hosten sender bare ut hendelser som en plugin abonnerer på, så en hendelse ingen bruker, koster ingenting
- Hver `@permission`-, `@item`-, `@config`-, `@save`-, `@session`- og `@message`-type, med skjemaet sitt
- Hver `@export` og hver `@event` som pluginen definerer

## Server og tid {#server-and-time}

| Kall | Hvor | Hva det gjør |
| --- | --- | --- |
| `server.tick() -> Tick` | hvor som helst | Antall tick siden verdenen ble laget (vanillas spilltid) |
| `server.now() -> Instant` | hvor som helst | Klokketid som leses én gang ved starten av denne ticken og føres i inndataloggen (D44) |
| `server.players() -> List<PlayerInfo>` | hvor som helst | Spillerkatalogen slik den var ved starten av denne ticken, i fast rekkefølge. `PlayerInfo` har `ref`, `name()`, `uuid`, `world`, `location` og `block_position()` |
| `server.broadcast(text, permission: Permission? = none)` | hvor som helst | Sender til alle påloggede spillere, eller til alle som har tillatelsen. Fordeles ved barrieren, i samme tick |
| `server.broadcast_sound(sound, volume: f32 = 1.0, pitch: f32 = 1.0)` | hvor som helst | Spiller av en lyd for alle påloggede spillere, der hver av dem står |
| `Tick`, `Ticks`, `Instant`, `Duration` | typer | Spilltid og sanntid er ulike typer, så de kan ikke blandes. `Ticks.seconds(n)` er `20 * n` tick |

## Spillere og handles {#players-and-handles}

| Kall | Hvor | Hva det gjør |
| --- | --- | --- |
| `p.ref() -> PlayerRef` | region | Et handle til denne spilleren som kan lagres og sendes |
| `p.name() -> String`, `p.uuid() -> Uuid` | region | |
| `p.send(text)` | region | En systemmelding i chatten |
| `p.location() -> Location`, `p.block_position() -> BlockPos`, `p.eye_position() -> Vec3` | region | `Location` er verden, posisjon og rotasjon, en vanlig verdi |
| `p.has(permission) -> bool` | region | |
| `p.heal(amount: f32)` | region | Livspoeng, begrenset til maks liv |
| `p.teleport(to: Location)` | region | En forespørsel. Innenfor regionen skjer den med en gang. Ellers overleveres spilleren ved barrieren, etter at chunkene på målet er lastet |
| `p.teleport_to(target: PlayerRef, on_fail: \|Player, TeleportError\|)` | region | Finner posisjonen til `target` ved barrieren, så spilleren havner der målet er akkurat da |
| `p.after(ticks: Ticks, \|Player\| { }) -> Task` | region | Se [Planlegging](#scheduling) |
| `p.data(T) -> view of T` | region | Se [Data](#persistent-and-session-data) |
| `ref.name() -> String`, `ref.online() -> bool` | hvor som helst | Fra katalogen. Virker også for spillere som er offline, hvis serveren har sett dem før |
| `ref == other` | hvor som helst | Handles sammenlignes etter spiller |

Entiteter har samme form: en `Entity`-view med `kind`, `ref() -> EntityRef`, posisjon, `data(T)` og kallene for levende entiteter (`heal`, effekter, attributter) der typen har dem.

## Verden og blokker {#world-and-blocks}

| Kall | Hvor | Hva det gjør |
| --- | --- | --- |
| `region.world -> World` | region | Verdenen denne regionen ligger i. En view |
| `world.block(pos) -> BlockState` | region | `state.is(Block.chest)` sjekker blokktypen |
| `world.set_block(pos, state, drops: bool = false)` | region | Oppdaterer naboer og klienter slik vanillas `setBlock` gjør med standardflaggene |
| `world.blocks(box) -> BlockBuffer`, `world.set_blocks(buffer)` | region | Bolkversjonene: ett kall for en hel boks med blokktilstander |
| `world.top_y(x, z, Heightmap) -> i32` | region | Den øverste blokken etter et av vanillas heightmaps |
| `world.block_entity(pos, T) -> T?` | region | Et typet handle til en blokkentitet, for eksempel `Chest`, eller none hvis det ikke er en |
| `chest.set_loot_table(key, seed: i64)` | region | Loot som trekkes første gang kisten åpnes, slik som for kistene i dungeons |
| `world.chunk_at(pos) -> Chunk` | region | En view av chunken, for `data(T)` |
| `world.play_sound(sound, at: Vec3, volume, pitch)`, `world.particles(particle, at, count, spread)` | region | Sendes til spillere innenfor rekkevidde, slik vanilla gjør |
| `region.random() -> Random` | region | Pluginens egen tilfeldighetsstrøm i denne regionen (D44) |
| `global.random() -> Random` | global | Pluginens egen tilfeldighetsstrøm i den globale instansen |

En posisjon utenfor regionens chunker er en feil. Med D47 skjer det bare når koden prøver å nå over ulastet område, og da trengs en melding i stedet.

## Varige data og øktdata {#persistent-and-session-data}

| Deklarasjon | Lever | Lagres | Følger med |
| --- | --- | --- | --- |
| `@save(per: Player) struct T` | Med spilleren, med UUID som nøkkel | Ved siden av verdenen (D36) | Spilleren |
| `@save(per: Entity) struct T` | Med entiteten, med UUID som nøkkel | Ved siden av verdenen | Entiteten |
| `@save(per: Chunk) struct T` | Med chunken | Ved siden av verdenen, sammen med chunken | Chunken, gjennom delinger og sammenslåinger |
| `@session(per: Player) struct T` | Med den påloggede spilleren | Aldri | Spilleren, helt til utlogging |
| `@save var x` i `global { }` | Den globale instansen | Ved siden av verdenen | Ingenting, det finnes bare én |

- `x.data(T)` gir en view av dataene. Første gang lages den med standardverdiene for feltene.
- Data som må følge et item, eller overleve en tur gjennom vanilla på en entitet, legger du heller i vanillas `custom_data`-komponent.
- Det er trygt å legge til et felt. `@was("old_name")` på et felt leser data som ble lagret under det gamle navnet. `@migrate fn` på typen konverterer data fra en eldre versjon av pluginen når felttypene er endret.
- Data lagres når verdenen autolagres, og når serveren slås av.

## Konfigurasjon {#config}

- `@config struct Config` lastes fra `plugins/<id>/config.toml`. Nøkler som mangler, får standardverdiene for feltene, og hosten skriver en komplett fil første gang pluginen kjører.
- `config` er lik overalt i løpet av en tick. En ny innlasting (`/calcite reload <plugin>`) trer i kraft ved barrieren.
- `@derived`-felt beregnes etter hver innlasting og deles skrivebeskyttet.
- En ugyldig konfigurasjon stopper innlastingen og viser feilen, og den gamle konfigurasjonen blir stående.

## Tekst {#text}

- `t"<green>Hello <white>{name}"` bygger en tekstkomponent under kompilering. Taggene ligner MiniMessage (farger, stiler, `<click:...>` og `<hover:...>`) og sjekkes av kompilatoren. Interpolerte strenger blir escapet. Interpolert `Text` settes inn som en komponent.
- `text.on_click(run: String)`, `on_click(suggest: String)`, `on_click(open_url: String)`, `text.on_hover(Text)`.
- `a + b` og `Text.join(separator, list)` slår sammen tekst.
- `Text.translatable(key, args)` bruker språket til klienten.

## Kommandoer {#commands}

- `@command(path, permission:)` på en funksjon. Ordene i stien er literaler (`"chatfilter mute"`), og parameterne etter avsenderen er argumenter, i rekkefølge. En parameter med standardverdi er valgfri.
- Den første parameteren sier hvem som kan kjøre kommandoen: `Player` (bare spillere, i sin egen region) eller `Sender` (spillere og konsollen, så funksjonen må ligge på toppnivå).
- Argumenttypene kommer fra vanillas parsere (`i32` med grenser, `f64`, `bool`, `String` som ett ord, en streng i anførselstegn eller resten av linjen, `BlockPos`, `Vec3`, `Duration`, og argumenter for items, blokker og entiteter) eller fra en type i pluginen som implementerer `Argument`:

```calx
interface Argument {
    const parser: Brigadier       // det klienten sjekker mens du skriver
    fn parse(raw: String) -> Self ! Text
    fn suggest(s: Suggest, sender: Player)
}
```

- `PlayerRef`-argumenter fullføres med alle spillere serveren har sett, online eller offline, slik som `/ban`.
- Avslutter funksjonen med en feil av typen `Text`, ser avsenderen den i rødt, slik som vanillas kommandofeil.
- Hosten sender pluginkommandoer til klientene som en del av vanillas kommandotre, filtrert etter tillatelse, så klientene ser bare det de kan kjøre.

## Hendelser {#events}

- `@on(Event, priority: early | normal | late | observe)` på en funksjon i `region { }`.
- Handlere kjører i regionen der hendelsen skjer, på det stedet i vanillas kode der den skjer, før vanilla gjør noe med utfallet.
- Innenfor en prioritet kjører plugins i fast rekkefølge: avhengigheter først, deretter etter plugin-ID. Ingenting avhenger av når ting lastes.
- `early`, `normal` og `late` kan endre utfallet. `observe` kjører sist, ser det endelige utfallet og kan ikke endre det.
- En kansellert hendelse forblir kansellert, med mindre en senere handler eksplisitt opphever kanselleringen.
- Hendelser har med seg views for ting i regionen og øyeblikksbilder for ting som kan være andre steder.

Hendelsene eksemplene trenger:

| Hendelse | Felt | Kan endre |
| --- | --- | --- |
| `PlayerMoveBlock` | `player`, `from`, `to: BlockPos`, `cause: MoveCause` (`Walk`, `Teleport`, `Vehicle`, `Pushed`) | kansellere (setter spilleren tilbake) |
| `PlayerChat` | `player`, `message: String` | `cancel()`, `mask(range)` (D45) |
| `EntityDeath` | `entity`, `player_kill: PlayerRef?` (en spiller skadet den i løpet av de siste 100 tickene), `weapon: ItemStack?` (et øyeblikksbilde), `drops: List<ItemStack>`, `xp: i32` | `drops`, `xp` |
| `ItemConsumed` | `player`, `item: ItemStack` | kansellere (spilleren beholder itemet og får ingen mat) |
| `ContainerOpen` | `player`, `block_position: BlockPos?`, `container` | kansellere |

Det første komplette settet (fase 7) dekker også innlogging og utlogging, knusing og plassering av blokker, samhandling med blokker og entiteter, skade, klikk i inventaret, når items slippes og plukkes opp, respawn, bytte av verden, eksplosjoner og portaler.

## Planlegging {#scheduling}

| Kall | Hvor | Hva det gjør |
| --- | --- | --- |
| `p.after(ticks: n) \|p\| { }` | region | Kjører i den regionen spilleren er i når den utløses. Forkastes hvis spilleren logger ut. Returnerer en `Task` |
| `e.after(ticks: n) \|e\| { }`, `chunk.after(...)` | region | Det samme for en entitet eller en chunk |
| `task.cancel()` | hvor som helst | `Task` er et handle, så det kan lagres i øktdata eller lagrede data |
| `@every(ticks: n)` | global | En timer som gjentas i den globale fasen. `n` leses på nytt etter hver kjøring |

Closuren til en oppgave kan bare fange verdier som kan sendes (D43). Biblioteket koder de fangede verdiene, så oppgaven overlever at spilleren flytter til en annen region.

## Meldinger {#messages}

| Kall | Hvor | Hva det gjør |
| --- | --- | --- |
| `send player_ref Msg { }` | hvor som helst | Til regionen spilleren er i. Forkastes hvis spilleren er offline |
| `send player_ref Msg { }, offline: keep` | hvor som helst | Holdes av sammen med spillerens data til spilleren kommer inn |
| `send global Msg { }` | region | Til den globale instansen til denne pluginen |
| `send region_at(world, pos, load: true) Msg { }` | hvor som helst | Til regionen som eier chunken når meldingen leveres. Laster chunken først |
| `send region_at(world, pos, load: false) Msg { }` | hvor som helst | Holdes av sammen med chunken til den lastes neste gang (D46) |
| `@receive fn f(p: Player, m: Msg)` | region | En melding til en spiller |
| `@receive fn f(m: Msg)` | region eller global | En melding til en posisjon, eller til `global` |

- En melding håndteres neste gang mottakeren kjører (D50).
- Leveringen sorteres etter avsenderregion og deretter etter rekkefølgen meldingene ble sendt i (D20).
- `@message`-typer inneholder bare verdier som kan sendes: vanlige data og handles.

## Tillatelser {#permissions}

- `@permission("node", default: everyone | op | op(level))` deklarerer en node.
- `p.has(node)` sjekker den.
- Native plugins og WASM-plugins med `providers` kan kalle `provider_claim(PROVIDER_PERMISSIONS, "", PROVIDER_MODE_REPLACE, priority)` mens de lastes. Høyeste prioritet vinner. Ved likhet vinner pluginen som ble lastet først. Vil du velge hvilken plugin som får kravet etter ID, setter du `permissions = "ranks"` på øverste nivå i `plugins/overrides.toml`. Calcite melder fra om konflikter i loggen og i operatørchatten.
- I `CALL_KIND_PROVIDER` er målet selve kravet. Les `invocation_input`: operasjonen som little-endian `u32` (sjekk = 0), spillerens handle som little-endian `u64` og til slutt noden i UTF-8. Bruk `player_uuid`, `player_location` og `world_name` i denne callbacken for regionen. Skriv én byte med `invocation_output`: 1 gir tillatelse, 0 nekter, og 2 overlater avgjørelsen til forelderen.
- Vanilla-nodene begynner med `minecraft.command.<command>`. Hver påfølgende literal legger til et ledd. `gamemode` har også egne noder for de fire modusene: `minecraft.command.gamemode.creative` dekker `gmc`. `tell` og `w` bruker `minecraft.command.msg`. Et barn overstyrer forelderen sin. Uten avgjørelse eller uten provider gjelder vanillas krav. En tillatelse endrer ikke operatørnivået til spilleren, og den gir ikke tilgang til selektorer. `execute run` sjekker den nestede kommandoen for seg.
- Avgjørelsene utløper hver tick. Når en rang eller gruppe er endret, kan den aktive provideren kalle `permission_invalidate()` fra en callback for nettverk, global eller region, men ikke midt i en tillatelsessjekk. Avgjørelsene utløper så snart callbacken er fullført uten feil. Calcite går gjennom kommandotrærne til påloggede spillere etter tur og sender endringene uten at noen må koble til på nytt. Kommandoer bruker de gjeldende avgjørelsene, ikke det siste treet som ble sendt. Rekker ikke pluginen å svare på en nødvendig sjekk, kan ikke kommandoen kjøres.

## Items og eget innhold {#items-and-custom-content}

- `@item("id") const X = CustomItem { base: Item.x, components: [...] }` deklarerer et item laget av et vanilla-item og datakomponenter. Klientene trenger verken mod eller resource pack.
- Hosten merker hver stack med `{"calcite:item": "<plugin>:<id>"}` i `custom_data`. `stack.is(X)` sjekker merket, og `X.stack(count:)` lager en stack.
- `Component.*` dekker vanillas datakomponenter (navn, lore, sjeldenhet, glød, maks stackstørrelse, konsumerbar, mat, itemmodell og resten), generert fra vanillas registre.
- Senere (`P9.7`): dialoger, itemmodeller fra en resource pack som pluginen leverer, og registeroppføringer i datapacks (enchantments, loot tables, skadetyper).
- Plugins kan ha med en datapack i `plugins/<id>/data/`, som lastes sammen med verdenens. Loot tablen i supply drops-eksemplet ligger i en slik datapack.

## Registre {#registries}

Typede konstanter for alt i vanillas registre, generert fra vanillas data (fase 2): `Block`, `Item`, `EntityKind`, `Enchantment`, `Sound`, `Particle`, `Heightmap`, `MobEffect`, og nøkler som `LootTableKey` og `WorldKey`. De har navn etter vanilla-ID-en (`Item.red_dye`). Datapack-oppføringer som ikke er kjent ved kompilering, slås opp etter nøkkel ved lasting.

## I/O for plugins {#plugin-io}

`async_file` slår nå opp stier under `plugins/<id>/files/` i stedet for `plugins/<id>/`. Fortsett å sende inn `tiles/spawn.json`, ikke `files/tiles/spawn.json`. `maps`-pluginen leser nå `plugins/maps/files/tiles/spawn.json`.

Skriv opp de relative stiene pluginen din bruker, i [oppdateringsinstruksjonene](../../docs/guide/configuration.md#migrating-plugin-files). Bare data fra fil-API-et flyttes. La manifester, binærfiler, konfigurasjon og SQLite-databaser ligge der de er. Finnes målet allerede, sammenligner du begge kopiene i stedet for å overskrive det.

For HTTP-, fil- og databaseoperasjoner:

- `http.get(url) then |response| { }` og lignende kall starter I/O-en utenfor tick-trådene.
- Resultatet kommer tilbake i en senere tick som inndata og føres i inndataloggen, så en avspilling gir samme resultat uten å gjøre I/O-en på nytt (D21).
- WASM-addons får I/O bare gjennom disse kallene, og bare med de rettighetene serverkonfigurasjonen gir dem. Klarerte native plugins kan også kalle C direkte (D15).

## Det plugins eksponerer {#plugins-expose}

- **Livssyklus:** `@load`- og `@unload`-funksjoner i `global { }`.
- **Hot reload:** ved en barriere slutter hosten å sende til den gamle versjonen, beholder dataene til alle plugins (det er bytes som hosten eier), bytter ut koden og kjører `@load` på nytt. Regionkoden har ingen tilstand, så ingenting annet må flyttes. `@save`-feltene til den globale instansen blir med over gjennom samme koding, med `@was` og `@migrate` for endringer.
- **Eksporterte API-er:** `@export fn` og `@export interface` gjør funksjoner kallbare for andre plugins, men bare med argumenter som kan sendes. Et kall fra regionkode kjører den andre pluginens regionkode synkront, i samme region og samme handler-kontekst. Manifestet lister eksportene, og en plugin deklarerer hvilke plugins den er avhengig av.
- **Pluginhendelser:** `@event struct E` deklarerer en hendelse som andre plugins kan bruke `@on` på. `fire E { }` sender den ut i den gjeldende regionen, med de samme prioritetsreglene.

## Grenser, panics og profilering {#limits-panics-and-profiling}

- En panic i en handler stopper den plugininstansen, og regionen fortsetter å ticke. En plugin som får panic gang på gang, blir deaktivert (D25).
- Tick-budsjetter: native plugins får budsjettsjekker som kompilatoren setter inn på løkkenes tilbakehopp (`P7.3`). WASM bruker avbrytelsen i runtimen. En handler som går over budsjettet, stoppes på samme måte som ved en panic.
- Native plugins får bare dette API-et, med mindre de er klarert (D15). WASM-addons får aldri noe annet enn dette API-et.
- Hosten tar tiden på hver utsending, så tick-tid per plugin og per handler er alltid tilgjengelig (`P7.6`).

## Versjonering {#versioning}

- Manifestet oppgir API-ets hovedversjon. En plugin lastes i enhver Calcite-versjon med samme hovedversjon (D35).
- Mindre versjoner legger bare til funksjoner. `host.has(feature)` sjekker under kjøring om en funksjon finnes, så en plugin kan bruke nye kall når de er der.
- Å fjerne eller endre et kall krever en ny hovedversjon og en utfasingsperiode. Utfasede kall gir en advarsel ved lasting.

## Dekning av eksemplene (G0.3) {#coverage-of-the-samples-g03}

Alle kall de fem eksemplene gjør, og hvor de dekkes her:

| Eksempel | Kall | Seksjoner |
| --- | --- | --- |
| Homes | `@config`, `@permission`, `@save`, `@session`, `Argument`, `Suggest.add`, `@command`, `p.data`, `p.has`, `p.location`, `p.send`, `p.teleport`, `p.after`, `Task.cancel`, `@on(PlayerMoveBlock)`, `MoveCause`, `on_click`, `on_hover`, `Text.join` | Konfigurasjon, Tillatelser, Data, Kommandoer, Spillere, Planlegging, Hendelser, Tekst |
| Chatfilter | `@derived`, `@on(PlayerChat)`, `e.cancel`, `e.mask`, `server.broadcast(permission:)`, `server.now`, `Instant`, `Duration`, `Sender`, `PlayerRef`-argumenter, `send ..., offline: keep`, `@receive` | Konfigurasjon, Hendelser, Server, Kommandoer, Meldinger |
| Zombiehjerte | `@item`, `CustomItem`, `Component.*`, `@on(EntityDeath)`, `e.player_kill`, `e.weapon`, `enchantment_level`, `e.drops`, `HEART.stack`, `region.random`, `@on(ItemConsumed)`, `e.item.is`, `p.heal`, `p.eye_position`, `world.particles`, `EntityKind`, `Item`, `Enchantment`, `Particle` | Items, Hendelser, Verden, Spillere, Registre |
| Teleportforespørsler | `@message`, `send player_ref`, `@receive` med en spiller, `p.ref`, `p.name`, `ref.name`, `ref.online`, `p.teleport_to`, `TeleportError`, `p.after`, `LinkedMap` (standardbiblioteket) | Meldinger, Spillere, Planlegging |
| Supply drops | `global { }`, `@save var`, `@every`, `server.players`, `PlayerInfo`, `global.random`, `send region_at(load:)`, `send global`, `server.broadcast`, `server.broadcast_sound`, `server.tick`, `world.top_y`, `Heightmap`, `world.set_block(drops:)`, `world.block`, `world.block_entity(_, Chest)`, `set_loot_table`, `@save(per: Chunk)`, `world.chunk_at`, `world.play_sound`, `@on(ContainerOpen)`, datapacks i plugins | Server, Meldinger, Data, Verden, Hendelser, Items |

## Åpne spørsmål {#open-questions}

- **Asynkron kode over flere tick.** Med `await` på tvers av tick kunne flyter i flere steg, som teleportforespørslene, leses ovenfra og ned (README for eksemplene).
- **Regioncacher.** Hvis en ekte plugin trenger tilstand per region: en cache som hosten kan kaste ved enhver deling eller sammenslåing (D42).
- **Meldinger som ikke kan leveres.** Om en plugin kan be om å få beskjed når en melding blir forkastet.
- **Kall mellom plugins på tvers av regioner.** Bare kall innenfor samme region er skissert. Alt annet er en melding.
