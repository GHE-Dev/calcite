<img src="../../assets/logo/calcite-banner.png" alt="Calcite" width="100%">

<p align="center">
  <a href="../../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <strong>Norsk</strong>
</p>

<p align="center">
  <a href="https://calcitemc.com/discord"><img alt="Discord" src="https://img.shields.io/badge/Discord-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

En server for Minecraft Java Edition, skrevet fra bunnen av i [Calx](https://calxlang.com).

Mål:

- **Utvikling av plugins.** Native Calx-plugins (de kjører direkte på maskinen) i full fart og WASM-tillegg i sandbox, begge bygd mot det samme dokumenterte host-API-et.
- **Ytelse.** Verdensgenerering, lysberegning, lesing og skriving av chunker, koding av pakker, komprimering og lagring kjører på flere kjerner, utenom tick-tråden, og gir samme resultat på én tråd som på 32. Tickene i simuleringen kjører fortsatt på én tråd. Parallelle regioner som går i lockstep, er planlagt.
- **Samsvar med vanilla.** Verdensgenereringen er lik vanilla blokk for blokk, og oppførselen er lik vanilla. Orakelriggen sjekker det bit for bit. Bugs og exploits blir rettet og listet opp.

Status: Fase 0 til 5 har bestått sluttkravene sine, og fase 6, simulering, er i gang. Den omfatter mobs og hjernene deres, redstone, væsker, kamp, hva items brukes til, systemene som gjelder hele verdenen, og kommandoene fra vanilla, og alt sammenlignes med vanilla i øktene til riggen. Før fase 5 kom designet, orakelriggen, datatabellene som genereres fra vanilla-jar-filen, kjernen i Calx-kompilatoren og protokollen. Mojangs egen klient kommer inn i online-modus, går rundt og chatter med signert chat. Testene for innlogging og konfigurasjon er like vanilla pakke for pakke, og en økt som er tatt opp, spilles av helt likt. Calx kjører tick-løkke-benchmarken fra fase 3 på omtrent 0,7 ganger tiden til referansen i Rust ([resultater](https://github.com/ellipog/calx#performance)).

Fase 5 laget verdenen: chunker, lagring, regioner og verdensgenerering. På referansemaskinen til [benchmarkene](../../bench/README.md), en i9-13900K:

- **Verdensgenereringen er lik vanilla.** Oververdenen, Nether og Enden består testene for verdensgenerering på riggens rutenett av seeds. Med Terralith og Terratonic har hver eneste av 264 utvalgte chunker det som må være likt vanilla. Blokkene som er ulike, er de som avhenger av rekkefølgen chunkene blir dekorert i, og den ligger ikke fast i vanilla heller.
- **Verdener kan flyttes begge veier** mellom vanilla og Calcite. Verdensgenerering, lysberegning og lesing og skriving av chunker gir helt like resultater på én tråd og på mange, ut fra den samme inndataloggen.
- **Generering:** I [benchmarken for verdensgenerering](../../bench/README.md#worldgen-benchmark) (Minecraft 26.3 på Linux, median av 3 roterende runder), med Terralith og Terratonic og satt opp slik C2ME setter opp sin egen benchmark, forhåndsgenererer Calcite 239,5 chunker i sekundet gjennom hele serveren på én tråd, 1 398,0 på 8 og 1 771,6 på 32. På samme maskin klarer C2ME 57,2, 442,8 og 848,7, Paper 60,9, 369,3 og 398,7, og vanilla 40,4, 86,5 og 90,2. Uten datapackene klarer Calcite 484,9 chunker i sekundet på én tråd og 3 824,4 på 32 (mot 82,8 og 1 265,4 for C2ME, 90,1 og 796,9 for Paper, og 63,1 og 253,0 for vanilla).
- **En ekte klient:** Når Mojangs klient kommer inn i en ny verden med render distance 32, har den alle 3 725 chunkene på 3,2 s. Når den flyr 25 ganger så fort som i vanilla, 269 blokker i sekundet, har den i snitt 98,4 % av synsfeltet sitt og aldri under 93,6 %.
- **Minne:** Serveren bruker 176 MiB når den går på tomgang, 791 MiB med én spiller som står stille med render distance 32, og høyst 1 365 MiB mens den spilleren flyr i 25 ganger vanilla-fart.
- **Lys** beregnes 1,4 til 1,6 ganger så fort som med lysmotoren i vanilla på terrengtestene i riggen, med nøyaktig det samme lyset ned til hver nibble.

Acta-tavle: aaen-studios/calcite ([åpne](https://acta.aaenz.no/aaen-studios/calcite)). Calx har sin egen tavle, aaen-studios/clx ([åpne](https://acta.aaenz.no/aaen-studios/clx)). Kravene for hver fase ligger her.

## Last ned

Det finnes ingen utgivelse ennå. Hver natt blir den nyeste commiten som besto testene, bygd for Windows, Linux og macOS (x86-64 og ARM64): [calcitemc.com/download](https://calcitemc.com/download) eller [GitHub Releases](https://github.com/ellipog/calcite/releases) (de siste 30 dagene med daterte nightly-versjoner og endringslogger, pluss vedlikeholdsversjoner for eldre Minecraft-versjoner). Dette er utviklingsversjoner, så ta sikkerhetskopi av verdenen før du åpner den med en av dem. På Linux trenger serveren glibc og libcurl med CA-sertifikater, noe som mangler i minimale containerimages ([hva du må installere](../guide/start.md#download-a-nightly)). [Kom i gang](../guide/start.md) forklarer hvordan du starter en av dem, eller bygger den selv.

## Dokumentasjon

- [Kjøre Calcite](../guide/README.md): bygge og starte en server, innstillingene, proxyer, konsollen, opptak og flytting av verdener
- [Byggeplan](../PLAN.md): faser, oppgaver og krav
- [Beslutningslogg](../decisions.md): alt som er bestemt, og hvorfor
- [Forhåndsgenerere chunker](../pregen.md): `/pregen`, Chunky innebygd
- [Utkast til host-API-et](../../plugins/api/HOST_API.md): kontrakten for plugins
- [Kildekode](../../src/README.md): Calx-modulene til Calcite og testene deres
- [Orakelriggen](../../rig/README.md): hvordan Calcite sjekkes mot vanilla, bit for bit
- [Benchmarks](../../bench/README.md): serveren målt med 100 spillere, per commit. Generering av en verden med Terralith og Terratonic, ved siden av vanilla, Paper og C2ME, og uten pakkene. Mojangs egen klient som kommer inn og flyr, med minnebruken til serveren. Lysmotoren sammenlignet med den i vanilla
- [Datagenerator og tabeller](../../oracle/datagen/README.md): tabellene som kodegenereringen i Calcite leser, generert fra jar-filen
- [Nettsiden](../../site/README.md): den offentlige nettsiden og merkevareguiden, bygd fra filene ovenfor

## Lisens

Calcite er åpen kildekode under [MIT-lisensen](../../LICENSE).

Plugin-API-et og eksempelpluginene er MIT, så plugins kan bruke hvilken lisens som helst. Calx, språket Calcite er skrevet i, er også MIT. [NOTICE](../../NOTICE) lister opp alt som har andre lisenser, og [CONTRIBUTING](../../CONTRIBUTING.md) forklarer hvordan du kan bidra.

Calcite inneholder ingen kode eller ressurser fra Mojang. Serveren leser dataene til vanilla fra Mojangs offisielle klient-jar: fra kopien til spillet hvis det er installert, og ellers ved å laste ned bare den delen av jar-filen som inneholder dataene, første gang den starter.
