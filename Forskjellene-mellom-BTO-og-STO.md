This page documents the technical side of BTO

- [X] Stefano test

## Interne/tekniske forskjeller

Forskjellen mellom en BTO og STO er mest i måten de håndteres rutinemessig, der en BTO blir behandlet av en avdelingsleder, mens en STO blir behandlet av en veileder/fagperson i Kontaktsenteret. En STB blir alltid håndtert av NAV kontoret, så NKS behandler ingen av de.

De tekniske forskjellene mellom BTO og STO er minimale, men først og fremst er Thread Type og Case Origin. En BTO vil ha Thread Type lik BTO, og for en STO vil disse være lik STO. I tillegg er det en teknisk begrensning på overføring mellom de forskjellige typene. En BTO kan aldri bli overført til en annen BTO kø, men det kan en STO. En BTO kan derimot bli overført til en STO (på en annen kø i tillegg), da vil både STO_Category__c feltet på Case endres til å reflektere overføringen og Case Origin vil bli satt til STO.

For å skille mellom en BTO og STO for veilederne og avdelingslederne vil Message Component endre header basert på type tråd, en STO vil ha hvit bakgrunn, mens en BTO vil ha grønn bakgrunn. I tillegg vil tråd typen stå stavet ut i klartekst på toppen av headeren.

## Eksterne forskjeller

For en bruker vil eneste forskjellen mellom en BTO og en STO være navigering/URL. De vil navigere seg igjennom Kontakt oss siden (vedlikeholdt av nav.no-teamet), som vil gi en forklaring på hva de forskjellige kanalene skal brukes til.