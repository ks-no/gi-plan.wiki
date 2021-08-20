![](https://github.com/ks-no/gi-plan/blob/master/Schema/OpprettArealplan.png)


Meldingstype: `no.ks.fiks.gi.plan.oppdatering.opprettarealplan.v2`

Json schema: https://github.com/ks-no/gi-plan/blob/master/Schema/no.ks.fiks.gi.plan.oppdatering.opprettarealplan.v2.schema.json

Eksempel: https://github.com/ks-no/gi-plan/blob/master/Eksempelklient/ePlansak/ks.fiks.io.eplansak.sample/ks.fiks.io.eplansak.sample/sampleOpprettePlan.json

[Returmelding](https://github.com/ks-no/gi-plan/blob/master/Eksempelklient/Planregister/ks.fiks.io.digitaltplanregister.sample/sampleNyPlanident.json)

Forventet resultat: `no.ks.fiks.gi.plan.oppdatering.meldingomplanident.v2`

Validering: Det kan bare tildeles en planident pr saksnummer - `no.ks.fiks.gi.plan.oppdatering.valideringsfeil.v2`

Eksempel: https://github.com/ks-no/gi-plan/blob/master/Eksempelklient/Planregister/ks.fiks.io.digitaltplanregister.sample/sampleNyPlanident.json

Tilbakemelding kan også være:

- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel