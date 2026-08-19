Welcome to the petter-os wiki!

# 1 Features/functionalities
Hvilken funksjonaliteter skal petter-os inkludere. 

## 1.1 Trening/velvære data

<details>

<summary>Relevante datapunkter: </summary>

* Sleepscore (fra apple health)
  * Varighet, og kvalitet ++
* Blodtrykk
* HRV (Heart rate variability)
* Resting heart rate
* Mood tracking (1-5)
* Stress score
* Kognitiv kapasitet (subjektiv: klarhet, fokus, drive, etc). 
* Skritt
* Vekt
* Styrke PR
  * Kalkulere basert på reps. For eksempel: 5RM = 80% 1RM
* Treningsfrekvens mot plan
* Kalorier brent (move circle Apple health)
* Recovery score

</details>

### 1.1.1 Treningsapp
* Tilgjengelig gjennom appstore slik at man kan loggføre på telefon
* Forsikre seg om at ut data blir på en måte som kan sammenlignes med Apple health:
  * En styrkeøkt i petter-os må registreres som en styrkeøkt i Apple health og viceverca?

### 1.1.2 Personlig PT
* Hver 2. måned skriver AI et nytt treningsprogram

### 1.1.3 Matplanlegger
* Planlegge kcal, protein basert på treningsmål
* Foreslå middager
  * Mulig å bestille middag dersom man får opp Oda-integrasjon


## 1.2 Tracking av mat 

### 1.2.1 Matplanlegger
* Planlegge kcal + protein basert på treningsmål 
* Foreslå middager
  * Mulig å gjøre bestillinger dersom vi får en fungerende Oda-integrasjon. 


## 1.3 Investeringer
* 

## 1.4 Journaling
* 

## 1.5 Kalendere 
* Sammenkoble privat og business kalender slik at dashbordet alltid er "base of operations"
* Når Liverpool spiller fotballkamper

## 1.6 Kvartalsrapport

## 1.7 Årsrapport

## 1.8 Aksje- og selskapsanalyse
* Legge egen investeringsstrategi på børs 
  * Starte med Norske selskaper.
* Gjennomgå fundamentale analyser av norske selskaper. Lese årsrapporter, tyde nøkkeltall, bygge analysemal

## 1.9 Privatøkonomi og skatt 
* Et prosjekt med oversikt over holdingstruktur, fritaksmetoden-notater, utbyttestrategi og årshjul for frister (skattemelding, aksjonærregisteroppgave, Altinn-greier). Holde styr på PBA Kapital og Kapelvo. 
* Cashflow-tracking
* Sparerate
* Formue
* Holdings-strukturkart
* Skattefrister + automatiske påminnelser
* Svenario-simulator: Hva skjer dersom man endrer sparerate, utbytte etc. 

## 1.10 Rating av restauranter

## 1.11 Habittracker

## 1.12 Goal revision
* 01/06 every year

## 1.13 Consistency-calendar
* Tilgjengelig i dashbordet slik at man kan se hvordan hvorvidt konsistent man har vært ift. planen sin

## 1.14 Realtion-os
* People CRM: Notater om mennesker jeg bryr meg om
  * Bursdager og andre viktige datoer 
  * Friendship health score (basert på kontaktfrekvens)

## 1.15 Personlig strategi-modul
* Årlige mål 
* Kvartalsvise OKR
* Monthly review
* Goal revision 
* Life domains score: helse, jobb, relasjoner, økonomi, læring, krativitet

## 1.16 Korrelasjons-motor (Automatisk)
* Eksempel: Hvilepuls/HRV korrelerer med treningskonsistens 

## 1.17 Anomaly detection
* For eksempel: 20% mindre søvn siste ukene, trent mindre enn vanlig, lest mindre bøker etc. 

## 1.18 🥇 "Petter-Score"
En samlet score som kombinerer: 
* Helse
* Produktivitet
* Økonomi 
* Relasjoner
* Velvære 

## 1.19 Life operating rythm 
Et system som automatisk
* Genererer weekly/monthly/quarterly/yearly review-spørsmål
* Foreslår nye vaner
* Evaluerer gamle vaner
* Oppdaterer mål basert på data
* Gir tilbakemelding på hvordan man ligger an ift målene man har satt

## 1.20 Petter-GPT
* Analyserer treningsdata
* Foreslår mat (måltider og næringsstoffer) baert på mål 
* Gir økonomiske innsikter - diverse statistikker: ved denne spareraten vil du ha x innen y år. 
* Foreslår mål basert på historikk (nye mål eller oppdatere hårete mål ved mye/lite trening etc). 

## 1.21 Momory Bank 
Memorybank er strukturerte datapunkter som kan brukes i dashboards, grafer, årsrapporter og analyser. 
Objektive datapunkter om livet mitt: 
* Reiser
* bøker lest
* filmer sett
* viktige hendelser
* highligts
* milepæler
* achievements
### 1.22 Reise-modul utvidet 
* Ikke bare "reiser" i Memory Bank: kart over besøkte land/byer, kostnad per tur, rating. Kobles til årsrapport.

## 1.23 Weather API
* Koble på værdata til: 
  * Journal
  * Reise

# Kladd

<details>

<summary>Ytterligere kommentarer Claude: </summary>

Data & infrastruktur (fundamentet)

Data lineage / kildeprioritering - Når Apple Health, treningsapp og manuell logging overlapper: hvilken kilde vinner? Trenger en "golden record"-regel per datapunkt. Du kjenner problemet fra Fabric.
Ukesbatch-import med validering - Anomalisjekk på inndata (vekt 8,2 kg = feilregistrering, ikke anomali).
Eksport/backup-strategi - Alt i åpne formater (parquet/csv). Om 10 år vil du ha dataene, ikke appen.

Helse & trening

Deload/overtrenings-varsling - Kombiner HRV-trend + søvn + treningsvolum → "ta en rolig uke"-signal. Mer verdifullt enn ren korrelasjon.
Skadelogg - Skader/smerter med kroppsdel og varighet. Korrelér mot volum og øvelsesvalg over tid.
Blodprøve-tracking - Årlige markører (ferritin, D-vitamin, lipider, testosteron). Lav frekvens, høy verdi i årsrapporten.
Alkohol/koffein-logg - Sannsynligvis din største søvn-confounder. Uten den blir korrelasjonsmotoren misvisende.

Økonomi

Netto formue-snapshot månedlig - Automatisk fra bank-API (Neonomics/Tink har norske integrasjoner), Nordnet-eksport og boligverdi (Eiendomsverdi-estimat).
FIRE/frihetsgrad-måler - "X måneder runway ved null inntekt" og "Y % av utgifter dekket av passiv inntekt". Mer motiverende enn ren sparerate.
Abonnements-audit - Årlig gjennomgang av faste trekk, flagg de du ikke har brukt.
Kapelvo-modul - Timer investert vs. inntekt, slik at sidegeskjeften får egen P&L i årsrapporten.

Livsdata

Bil-modul (MG S5) - Ladekostnad per kWh/økt, kr/mil, verditap. Offentlig lading i Oslo har stor prisvarians - god kandidat for optimalisering.
Hunde-modul - Veterinær, vekt, kostnad. Også: turer med hund = skritt-confounder verdt å tagge.
Reise-modul utvidet - Ikke bare "reiser" i Memory Bank: kart over besøkte land/byer, kostnad per tur, rating. Kobles til årsrapport.
Foto-highlights - Månedens 5 bilder inn i kvartals-/årsrapport. Gjør rapportene noe du faktisk gleder deg til.

System & intelligens

Decision log - Store beslutninger med begrunnelse og forventet utfall → gjennomgang etter 6/12 mnd. Kalibrerer dømmekraften din over tid.
Ukentlig briefing (søndag kveld) - Push-notat: forrige ukes score, denne ukens kalender, 3 fokuspunkter. Petter-GPT som avsender.
"Petter-Score" med konfidensintervall - Vis usikkerhet når datadekning er lav, ellers blir scoren støy du slutter å stole på.
Streak-forsikring - Habittracker med 1-2 "jokere" per måned. Forskningen er klar på at all-or-nothing-streaks dør ved første miss.
Time-tracking light - Grov kategorisering av tid (jobb/Kapelvo/trening/sosialt/skjerm) via kalender + Screen Time API. Uten den mangler Petter-Score produktivitets-benet reell data.

Relation-OS-utvidelser

"Reach out"-kø - Ukentlig forslag: "Du har ikke snakket med X på 6 uker". Friendship health score uten handling er bare dårlig samvittighet i tallform.
Gavelogg - Hva du ga hvem, ideer fanget gjennom året.

Ett arkitektur-råd: Bygg Memory Bank og datamodellen først, dashboards sist. Alt i 1.16-1.20 (korrelasjoner, anomalier, Petter-GPT) er bare spørringer på toppen av en god stjerneskjema - du vet dette bedre enn de fleste. Fakta-tabeller per domene, felles datodimensjon, og du har gjenbrukt halve Fabric-kompetansen din gratis.

</details>