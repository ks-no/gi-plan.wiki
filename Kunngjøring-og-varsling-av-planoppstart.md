Varsel om oppstart 
Forslagsstiller er selv ansvarlig for å kunngjøre planoppstart og varsle de som skal varsles om at planarbeidet setter i gang. I samråd med kommunen lager forslagsstiller oversikt over hvilke berørte naboer, vel, myndigheter og interesseorganisasjoner som skal varsles. Krav til kunngjøring og varsling om oppstart står i § 5 i forskrift om behandling av private planforslag. 

![](https://github.com/ks-no/gi-plan/blob/master/Schema/KunngjøringOgVarslingAvPlanoppstart.png)

Meldingstype: `no.ks.fiks.gi.plan.oppdatering.registrerPlanbehandling.v2`

[Json Schema](https://github.com/ks-no/gi-plan/blob/master/Eksempelklient/Planregister/ks.fiks.io.digitaltplanregister.sample/Schema/no.ks.fiks.gi.plan.oppdatering.registrerplanbehandling.v2.schema.json)

[Eksempel](https://github.com/ks-no/fiks-protokoll-validator/blob/main/api/KS.FiksProtokollValidator.WebAPI/TestCases/no.ks.fiks.gi.plan.klient/Kunngj%C3%B8ringOgVarslingAvPlanoppstartN1/sampleKunngj%C3%B8ringOgVarslingAvPlanoppstart.json)

Forventet resultat: `no.ks.fiks.gi.plan.oppdatering.mottatt.v2`

Tilbakemelding kan også være:

- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Relaterte brukerhistorier:
- (44) Jeg ønsker i minst mulig grad å manuelt håndtere, lete etter, laste ned  dokument for å kunne vise dem i planregisteret. 
- (45) Jeg ønsker at planregisteret viser aktuelle milepæler og høringsfaser direkte fra sakssystemet, inkludert tilhørende dokument.
- (48) Jeg ønsker primært at alle dokumenter som vises i planregisteret er lenkes fra kommunens saksarkivløsning, slik at dokumenter ikke dobbeltlagres. 
- (99)  Jeg ønsker å kunne hente inn en konkret milepæl/kunngjøringshendelse slik at tilhørende dokumenter tilgjengeliggjøres uten at jeg må gjøre et manuelt arbeid/dobbeltlagre. 
- (100) "Jeg ønsker en PlanDialog med definerte planfaser og milepæler. Faser og milepæler hentes via tjenestegrensesnittet GI Saksfaser. Alle dokumenter som tilhører saksfasen vises i brukergrensesnittet Saksfase for høring og ev klage merkes og dokumenter knyttet til dette vises for innbygger"
- (101) Dokumenter i planregistret versjoneres og knyttes til en milepæl slik at jeg slipper å gjøre manuell tilpasning av versjoner som skal vises 
- (132) Jeg ønsker å se og få tilgang til de dokumenter som tilhører en aktuell milepæl/kunngjøring/høring 