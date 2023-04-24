# Kravspec til verktøy for lagring av statistisk rådata for kollektivtrafikk
## Krav brukergrensesnitt / front-end
### Oversikt over alle kildene
Dette skal være en oversikt I tabellform med liste over alle tilgjengelige kilder. Hver kilde skal vise:
- Navn på kilde
- Status på sist importerte jobb
 - Ved feil skal dette varsles tydelig med rød farge og ha tilgjengelig link til melding og/eller logg på hva som skjedde.
- Dato/klokkeslett på sist importerte jobb
- Antall enheter importert sist

Videre skal det være tilgjengelig direkte eller via en underside for hver kilde:
- Valg for å importere siste jobb på nytt
- Valg for å importere en gitt dag eller periode på nytt
- Valg for å slette alle data for en gitt dag eller periode
- Det bør være mulig å konfigurere intervall på – og når kilden skal importeres.
- Link/pop-up med detaljert informasjon (liste/tabell) om de siste importene med informasjon om: dato, antall elementer importert, status.
- Det bør være mulig å få vist skjema til kildens endelige destinasjon. Dette inkluderer liste over tabeller, og liste over kolonnene under hver tabell. Der det er nødvendig skal kolonnene dokumenteres med hva slags data som ligger der, og hvilken relasjon de eventuelt har til øvrige tabeller.
- Det bør være mulig å få automatisk uttrekk av alle tilgjengelige element fra rådata (skjema). Siden hver kilde kommer i ulik form bør dette abstraheres i to nivå: Kanal (tilsvarer tabell i database) og attributt (tilsvarer kolonne i database).

### Brukerhåndtering
Dette skal være en beskyttet tjeneste som krever innlogging. Det skal være mulig å ha ulike nivå/roller på brukerne med ulike rettigheter. En superbruker skal være i stand til å opprette flere brukere og knytte roller til disse. Det skal være roller for:

- Superbrukere. Disse skal kunne lage nye brukere og tilknytte roller til brukere.
- Kildeadmin. Disse skal kunne utføre destruktive operasjoner på data fra kildene. (slette, re-import)
- Observatør. Disse får kun lese-tilgang til kildene og status.

Videre skal brukeren selv kunne:
- Angi å få varsling ved feil, og på hvilken måte (epost, sms)

## Krav til rammeverket / back-end
Systemet skal ta seg av lagring av statistisk råmateriale fra ulike kilder. Hver kilde implementeres hver for seg som en plugin eller pakke som kan legges til og fjernes fra systemet etter behov. Systemet skal ha et overordnet API både for import og lagring, samt rapportering og varsling når det oppstår feil i import fra kildene.

Følgende punkt må på plass:
- Import av kilder skal gjøres i sekvens (kø) for å avlaste database-server. Der flere kilder angir import samtidig blir det først-til-mølla.
- Kilder som feiler ved import skal prøve igjen på nytt (bakerst i køen). Antall forsøk ved feil skal konfigureres.
- Ved feil skal dette varsles om til brukere av systemet, enten via sms, epost eller begge deler, avhengig av brukervalg.
- For at brukerne ikke skal bli spammet med feil under import når importene gjentas så skal hen kun motta rapport ved første feil for en gitt import. Bare hvis etterfølgende forsøk går gjennom skal brukeren få oppfølgende varsel om at import likevel gikk gjennom.
- Meta-informasjon om hver import fra hver kilde skal lagres i database og skal inneholde:
  - Timestamp start
  - Timestamp slutt
  - Status import (ok, advarsel, feil, …)
  - Logg for hva som evt gikk galt

### Krav til datahåndtering per kilde
Hver kilde skal implementeres som en plugin/pakke i systemet og skal følge det overordnede API-et knyttet til kildehåndtering. Vi skal ha en forenklet to-nivå håndtering av data, der første trinn kun går ut på å laste ned og lagre rådata fra kilden til vår disk, mens andre trinn går ut på å håndplukke, rengjøre, prosessere og gi fornuftige navn på elementene til endelig lagring.

Mer detaljert blir det altså:
- Lage pakke/plugin som integreres i det overordnede systemet.
- Implementere API for metadata om kilden (navn, beskrivelse, o.l.)
- Implementere API for når import skal gjøres.
- Bør følge konfigurert klokkeslett/dato/intervall oppgitt via GUI.
- Implementere API for å laste ned rådata til disk. Feil her skal følge API for feilhåndtering og import skal avbrytes.
- Her i første trinn kan det også implementeres API for å hente ut tilgjengelige kanaler og attributter.
- Utplukking, prosessering, rengjøring og navngiving av attributter til endelige kolonner i database. Denne jobben må gjøres i samarbeid med de som trenger de endelige dataene.
- Implementere API-kall for liste over tabeller og kolonner med beskrivelse.
- Sensitiv informasjon (brukernavn, passord, kanskje til og med URL for nedlasting) skal ikke hardkodes, men konfigureres via f.eks environment-variabler.
