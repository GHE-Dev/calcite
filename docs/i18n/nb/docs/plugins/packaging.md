---
title: Pakk en native plugin
description: Lag, sjekk og installer et .calcite-arkiv fra et native Calx-bibliotek og manifestet til det.
---

# Pakk en native plugin

Start i en mappe utenfor `plugins/`. Der skal du ha en ferdigbygd native Calx-plugin (den kjører direkte på maskinen) for Linux x86-64 (`libhello.so`) og `plugin.toml`-filen til den, lagret som UTF-8. Eksempelet bruker manifestet nedenfor. Behold ID-en, versjonen, API-versjonen, avhengighetene og rettighetene til din egen plugin.

```toml
id = "hello"
version = "1.0.0"
api_version = "1.0"
```

## Versjoner i pluginkatalogen {#plugin-directory-versions}

Skal pluginen publiseres i katalogen, bruker du `version = "1.2.3"` i `plugin.toml`, ikke `version = "v1.2.3"`. Manifestleseren ser bort fra en `v` i starten når den sammenligner versjoner, men katalogskjemaet krever at `approval.version` begynner med et siffer.

Godkjenningen gjelder nøyaktig plugin-ID-en, versjonsteksten i manifestet (også et eventuelt `+build`-suffiks) og SHA-256-summen til `.calcite`-arkivet. Står det `v1.2.3` i manifestet, retter du det før du pakker. Er arkivet allerede godkjent, pakker du det på nytt og får en ny godkjenning. Ikke fjern `v`-en bare i katalogoppføringen.

## Lag og sjekk arkivet {#create-and-inspect-the-archive}

Kjør disse kommandoene med `zip` og `unzip` fra Info-ZIP. Bruk en ny `package/`-mappe hver gang, fordi en eksisterende ZIP-fil som oppdateres, kan beholde gamle binærfiler. Klarer ikke `mkdir` å lage mappen, stopper du og velger en ny mappe.

```sh
mkdir package && mkdir package/native &&
cp plugin.toml package/ &&
cp libhello.so package/native/linux-x64.so &&
(cd package && zip hello.calcite plugin.toml native/linux-x64.so) &&
unzip -t package/hello.calcite &&
unzip -Z1 package/hello.calcite &&
unzip -p package/hello.calcite plugin.toml
```

Sjekk at integritetstesten går gjennom, og at manifestet som skrives ut, er likt originalen. Listen skal inneholde nøyaktig disse to stiene, uten `package/` foran:

```text
plugin.toml
native/linux-x64.so
```

## Velg plattform {#choose-the-target}

Calcite ser etter nøyaktig den stien som passer til operativsystemet og prosessoren til serveren. Skal pakken støtte flere plattformer, kopierer du et eget bygg til hver sti som gjelder, og tar med hver fil i `zip`-kommandoen. Å gi et bibliotek nytt navn endrer ikke hvilken plattform det er bygd for.

| OS | x86-64 | ARM64 |
| --- | --- | --- |
| Linux | `native/linux-x64.so` | `native/linux-arm64.so` |
| Windows | `native/windows-x64.dll` | `native/windows-arm64.dll` |
| macOS | `native/macos-x64.dylib` | `native/macos-arm64.dylib` |

## Installer og sjekk klareringen {#install-and-check-trust}

Stopp serveren, og kopier bare `package/hello.calcite` til `plugins/hello.calcite` i servermappen. Ikke pakk den ut. Hold løse biblioteker, kildekodemapper og eldre pakker med samme ID utenfor `plugins/`, så pluginen ikke blir funnet to ganger.

Nekter Calcite å laste det ferdigbygde biblioteket, sjekker du manifest-ID-en i [calcite.properties](../guide/configuration.md). `trusted-source-plugins` tillater lokale bygg med `--safe-only` når bygging fra kildekode er slått på. Den gir ikke ferdigbygde biblioteker lov til å kjøre, heller ikke med `--dev`.

Native kode kan kjøre så snart biblioteket åpnes. `trusted-plugins` gir alle rettighetene pluginen ber om, unntatt `session_op`, og stoler på ID-en, ikke på en bestemt fil. Legg ID-en til i den kommaseparerte listen bare hvis du stoler på denne binærfilen (`trusted-plugins=hello` hvis listen ellers er tom). Sjekk hver ny versjon av filen før du starter på nytt. Se etter `hello` og native-kjøremiljøet i oppstartsloggen.

## Ranger for spillere

Native plugins og WASM-plugins kan bruke `player_join` eller den globale `tick_start`. Endringer fra callbacks som lykkes, tas i bruk i rekkefølge før ticken kjører. Bruk handlet til spilleren fra hendelsen eller fra `server_players`. Pluginen som skrev sist, eier hver overstyring, og bare den pluginen kan fjerne den.

- Be om `virtual` for `player_set_prefix(player, "[Mod] ")`. Den pynter avsendernavnet i signert chat og navnet i tab-listen, og viser en egen etikett over navnet. Den endrer verken den signerte meldingen eller lagreglene. Send `""` for å fjerne den.
- Be om `world_write` for varige lag: `team_create("blue")`, `team_format("blue", 9, "[B] ", "!")`, `player_set_team(player, "blue")`. Dette erstatter lagmedlemskapet. Send `""` for å forlate laget. `team_remove("blue")` sletter laget. Farger er fra 0 til 15, eller -1 for å tilbakestille.
- For en plugin som heter `ranks`, ber du om `session_op` og setter `grant = ["session_op"]` under `[plugins.ranks]` i `plugins/capabilities.toml`. `player_admin` er ikke nok. `player_set_op_level(player, 0)` tar bort operatørtilgangen. Nivå 1 til 4 gir ekte kommandomyndighet, også til kommandoer som kan gjøre varige endringer. Når du kaller `player_clear_op_level(player)`, eller når spilleren kobler fra eller pluginen lastes ut, hentes det gjeldende nivået tilbake fra `ops.json`. Selve overstyringen blir aldri lagret.
