![](https://github.com/ks-no/gi-plan/blob/master/Schema/RegistrerDispensasjonPlan.png)

Meldingstype: `no.ks.fiks.gi.plan.oppdatering.registrerdispensasjonplan.v2`

[Json Schema](https://github.com/ks-no/gi-plan/blob/master/Schema/no.ks.fiks.gi.plan.oppdatering.registrerdispensasjonplan.v2.schema.json)

[Eksempel](https://github.com/ks-no/fiks-protokoll-validator/blob/pos-gi-plan/api/KS.FiksProtokollValidator.WebAPI/TestCases/no.ks.fiks.gi.plan.klient/RegistrerDispensasjonForPlanN1/sampleRegistrerDispensasjonForPlan.json)

Forventet resultat: `no.ks.fiks.gi.plan.oppdatering.mottatt.v2`
Eller: `no.ks.fiks.gi.plan.oppdatering.registrerdispensasjonplanresultat.v2` hvor dispensasjonsid leveres tilbake for å ha mulighet for å oppdatere denne senere i [Oppdater dispensasjon](Oppdater-dispensasjon)

Tilbakemelding kan også være:

- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Relaterte brukerhistorier: