Hvis en dispensasjon blir endret eller opphevet gjennom klagebehandling så kan den oppdateres i planregister med denne meldingen.

![](https://github.com/ks-no/gi-plan/blob/master/Schema/OppdaterDispensasjon.png)

Meldingstype: `no.ks.fiks.gi.plan.oppdatering.oppdaterdispensasjon.v2`

[Json Schema](https://github.com/ks-no/gi-plan/blob/master/Schema/no.ks.fiks.gi.plan.oppdatering.oppdaterdispensasjon.v2.schema.json)

[Eksempel](https://github.com/ks-no/fiks-protokoll-validator/blob/main/api/KS.FiksProtokollValidator.WebAPI/TestCases/no.ks.fiks.gi.plan.klient/OppdaterDispensasjonN1/sampleOppdaterDispensasjon.json)


Forventet resultat: `no.ks.fiks.gi.plan.oppdatering.mottatt.v2`

Tilbakemelding kan også være:

- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Relaterte brukerhistorier: