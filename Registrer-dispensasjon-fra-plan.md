![](https://github.com/ks-no/gi-plan/blob/master/Modeller/RegistrerDispensasjonPlan.png)

Meldingstype: `no.ks.fiks.gi.plan.v2.oppdatering.dispensasjonplan.registrer`

[Json Schema](https://github.com/ks-no/fiks-plan-client-dotnet/blob/main/KS.Fiks.Plan.Client/Schema/no.ks.fiks.gi.plan.v2.oppdatering.dispensasjonplan.registrer.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-client-dotnet/blob/main/KS.Fiks.Plan.Client/Samples/RegistrerDispensasjonFraPlan/payload.json)

[ReferanseDokumentfil](https://github.com/ks-no/fiks-plan-client-dotnet/blob/main/KS.Fiks.Plan.Client/Samples/RegistrerDispensasjonFraPlan/Attachments/vedtak.pdf)

Forventet resultat: `no.ks.fiks.gi.plan.v2.oppdatering.dispensasjonplan.resultat` hvor dispensasjonsid leveres tilbake for å ha mulighet for å oppdatere denne senere i [Oppdater dispensasjon](Oppdater-dispensasjon)

[Json Schema](https://github.com/ks-no/fiks-plan-client-dotnet/blob/main/KS.Fiks.Plan.Client/Schema/no.ks.fiks.gi.plan.v2.oppdatering.dispensasjonplan.resultat.schema.json)

Tilbakemelding kan også være:

- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Relaterte brukerhistorier: