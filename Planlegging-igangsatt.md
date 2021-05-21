Kommunen har besluttet at planprosessen starter opp. 

![](https://github.com/ks-no/gi-plan/blob/master/Schema/PlanleggingIgangsatt.png)

Meldingstype: `no.ks.fiks.gi.plan.oppdatering.planleggingigangsatt.v2`

Json Schema: https://github.com/ks-no/gi-plan/blob/master/Schema/no.ks.fiks.gi.plan.oppdatering.planleggingigangsatt.v2.schema.json

Eksempel: https://github.com/ks-no/gi-plan/blob/master/Eksempelklient/ePlansak/ks.fiks.io.eplansak.sample/ks.fiks.io.eplansak.sample/samplePlanleggingIgangsatt.json

Forventet resultat: `no.ks.fiks.gi.plan.oppdatering.mottatt.v2`

Tilbakemelding kan også være:

- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Relaterte brukerhistorier: