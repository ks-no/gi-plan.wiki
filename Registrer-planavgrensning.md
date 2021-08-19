Planinitiativ registeres som omriss i planregister

![](https://github.com/ks-no/gi-plan/blob/master/Schema/RegistrerPlanavgrensning.png)

Meldingstype: `no.ks.fiks.gi.plan.oppdatering.registrerplanavgrensning.v2`

[Json Schema](https://github.com/ks-no/gi-plan/blob/master/Schema/no.ks.fiks.gi.plan.oppdatering.registrerplanavgrensning.v2.schema.json)

[Eksempel](https://github.com/ks-no/fiks-protokoll-validator/blob/pos-gi-plan/api/KS.FiksProtokollValidator.WebAPI/TestCases/no.ks.fiks.gi.plan.klient/RegistrerPlanavgrensingN1/sampleRegistrerPlanavgrensing.json)

Forventet resultat: `no.ks.fiks.gi.plan.oppdatering.mottatt.v2`

Tilbakemelding kan også være:

- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Relaterte brukerhistorier: