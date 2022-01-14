![](https://github.com/ks-no/gi-plan/blob/master/Modeller/OpprettArealplan.png)


Meldingstype: `no.ks.fiks.gi.plan.v2.oppdatering.arealplan.opprett`

[Jsonschema](https://github.com/ks-no/fiks-plan-client-dotnet/blob/main/KS.Fiks.Plan.Client/Schema/no.ks.fiks.gi.plan.v2.oppdatering.arealplan.opprett.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-client-dotnet/blob/main/KS.Fiks.Plan.Client/Samples/TildelePlanident/payload.json)

Forventet resultat: `no.ks.fiks.gi.plan.v2.oppdatering.meldingomplanident.resultat`

[Jsonschema](https://github.com/ks-no/fiks-plan-client-dotnet/blob/main/KS.Fiks.Plan.Client/Schema/no.ks.fiks.gi.plan.v2.oppdatering.meldingomplanident.resultat.schema.json)

[Returmelding](https://github.com/ks-no/gi-plan/blob/master/Eksempelklient/Planregister/ks.fiks.io.digitaltplanregister.sample/sampleNyPlanident.json)

Validering: Det kan bare tildeles en planident pr saksnummer - `no.ks.fiks.gi.plan.oppdatering.valideringsfeil.v2`

Eksempel: https://github.com/ks-no/gi-plan/blob/master/Eksempelklient/Planregister/ks.fiks.io.digitaltplanregister.sample/sampleNyPlanident.json

Tilbakemelding kan også være:

- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel