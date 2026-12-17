---
title: Asynkron lesing av filer
description: Slik sender du en leseforespørsel og spiller av resultatet på nytt i pluginhosten.
---

# Asynkron lesing av filer

SDK-en og `ServiceHost` støtter asynkron lesing. Serverløkken henter ikke inn disse resultatene og kaller ikke `@io` ennå, så det holder ikke å slå på `record-inputs` på en server for å kjøre dette eksempelet.

Be om `capabilities = ["files"]` i `plugin.toml`. ABI-en krever `files` (`CAP_FILES`). Skriv `hello` i `plugins/notes/files/note.txt`. Stiene er relative til `plugins/<id>/files/`. En lesing sender ingen bytes, derfor `[]`.

```calx
import calcite.{AbiError, GlobalCtx, LOG_LEVEL_INFO, LOG_LEVEL_WARN}
import calcite.attrs.{every, io, plugin}
import calcite.kit
import calcite.kit.{FileOp, IoResult}

@plugin(id: "notes", name: "Notes", version: "0.1.0")
pub struct Notes {
    refresh: Refresh
    loaded: Loaded
}

@every(ticks: 1200)
pub fn refresh(ctx: GlobalCtx) ! AbiError {
    _ = try kit.file(ctx, FileOp.Read, String("note.txt"), [], Loaded.callback())
}

@io
pub fn loaded(ctx: GlobalCtx, r: IoResult) ! AbiError {
    if r.ok {
        try kit.log(ctx, LOG_LEVEL_INFO, "Read {r.data.len()} bytes")
    } else {
        try kit.log(ctx, LOG_LEVEL_WARN, String("Read failed"))
    }
}
```

## Forespørsel og resultat {#submission-and-completion}

Hver 1 200. tick ber `refresh` om en lesing. Mangler pluginen rettigheten, eller er stien ugyldig (for eksempel `../note.txt`), sender `try` en `AbiError` videre med en gang. En forespørsel som blir avvist, får ingen callback.

Blir forespørselen godtatt, får du en `AsyncOp`, ikke selve bytene. `@io` lager `Loaded.callback()` fra `loaded`. Ta med begge delene i `Notes`. Her bruker begge funksjonene `GlobalCtx`. Ellers kan du koble en forespørsel for en region med en handler som tar `RegionCtx`. Forespørsler for en region står i kø til barrieren.

En egen tråd leser filen, utenom tick-tråden. Når lesingen er ferdig, sjekker du `r.ok` før du bruker `r.data`. Finnes ikke filen, eller er den større enn 16 MiB, blir `r.ok == false`, og `r.error` forteller hvorfor. Lesing av en tom fil kan lykkes.

Vil du kunne avbryte, tar du vare på handlet i stedet for å kaste det, og kaller `try kit.cancel_io(ctx, op)` fra samme plugin. Når avbrytelsen har trådt i kraft, forkaster hosten resultater som kommer etterpå. Den kan ikke gjøre om arbeid som allerede er gjort. Handlet til en ferdig lesing utløper ved neste innhenting.

## Opptak og avspilling {#recording-and-replay}

Ved hver innhenting (`ServiceHost.cut`) der det finnes operasjoner som ikke er ferdige, lagrer en `Link` som tar opp, en `PLUGIN_IO`-bunt, også når den er tom. Oppføringene inneholder handlet til operasjonen, det kodede resultatet og et sluttflagg, sortert etter handle. Ved avspilling kobles de samme operasjonene sammen etter handle, og buntene leveres på de samme tidspunktene uten at filen leses på nytt.

Hold opptakene for deg selv. De kan inneholde hele filinnholdet og feilmeldinger, selv om pluginen bare logger hvor mange bytes den leste.
