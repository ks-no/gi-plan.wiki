Planinitiativ registeres med [planområde for planlegging igangsatt](https://dibk.atlassian.net/wiki/spaces/FP/pages/2056060932/Datamodell+for+Planomr+de+for+planlegging+igangsatt)(kalt også planomriss, planavgrensning, varslingsgrense, mm) i planregister

![](https://github.com/ks-no/gi-plan/blob/master/Modeller/RegistrerPlanavgrensning.png)

Meldingstype: `no.ks.fiks.gi.plan.v2.oppdatering.planavgrensning.registrer`

[Json Schema](https://github.com/ks-no/fiks-plan-client-dotnet/blob/main/KS.Fiks.Plan.Client/Schema/no.ks.fiks.gi.plan.v2.oppdatering.planavgrensning.registrer.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-client-dotnet/blob/main/KS.Fiks.Plan.Client/Samples/RegistrerPlanavgrensing/payload.json)

[Plandokumenter](https://github.com/ks-no/fiks-plan-client-dotnet/tree/main/KS.Fiks.Plan.Client/Samples/RegistrerPlanavgrensing/Attachments)

Forventet resultat: `no.ks.fiks.gi.plan.v2.oppdatering.mottatt`

Tilbakemelding kan også være:

- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Relaterte brukerhistorier: