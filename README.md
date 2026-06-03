# PatientSim (AI-versie)

Een browsergebaseerde trainingsapp waarin zorgprofessionals en studenten moeilijke patiëntgesprekken oefenen met een AI-simulatiepatiënt. De gebruiker voert een gesprek via tekst; een taalmodel (LLM) speelt de patiënt en geeft na afloop een consultanalyse met feedback op empathie, uitleg, de-escalatie en meer.

Dit document beschrijft **hoe het dataverkeer in elkaar zit**, **welke privacyrisico's er zijn** en **waar je op moet letten** als je de app inzet — zeker in een onderwijs- of zorgcontext.

---

## 1. Wat is dit voor app, technisch gezien

PatientSim-AI is **één enkel HTML-bestand** met HTML, CSS en JavaScript. Er is:

- **geen backend / geen eigen server**: de app draait volledig in de browser van de gebruiker;
- **geen database**: er wordt niets centraal opgeslagen;
- **geen accountsysteem**: er is geen login, geen gebruikersregistratie.

De app heeft één externe afhankelijkheid om te functioneren: een **API van een LLM-aanbieder** (Anthropic of OpenAI). De gebruiker levert daarvoor zijn of haar **eigen API-sleutel** aan.

> Let op: er bestaat ook een **offline versie** (`patientsim.html`) die helemaal geen internet of API gebruikt. Die heeft een ingebouwde, regelgebaseerde patiëntmotor en stuurt geen data naar buiten. Voor breed gebruik door studenten zonder eigen sleutel is die versie vaak geschikter. Dit document gaat specifiek over de **AI-versie**.

---

## 2. Hoe het dataverkeer loopt

### 2.1 Het basisprincipe

Wanneer de gebruiker een bericht typt, stuurt de browser dat bericht — samen met de gesprekgeschiedenis en een systeeminstructie — **rechtstreeks naar de gekozen LLM-aanbieder**. Het antwoord komt rechtstreeks terug naar de browser. Er zit **geen tussenserver** van deze app in.

```
   Gebruiker (browser)
        │
        │  HTTPS-verzoek met:
        │   - systeeminstructie (rol van de patiënt)
        │   - volledige gesprekgeschiedenis
        │   - API-sleutel van de gebruiker
        ▼
   LLM-aanbieder
   (api.anthropic.com  óf  api.openai.com)
        │
        │  HTTPS-antwoord: reactie van de "patiënt" + spanningsniveau
        ▼
   Gebruiker (browser)
```

Concreet roept de app één van deze twee endpoints aan, afhankelijk van wat de gebruiker kiest:

- **Anthropic**: `https://api.anthropic.com/v1/messages`
- **OpenAI**: `https://api.openai.com/v1/chat/completions`

### 2.2 Wat er precies wordt verstuurd

Bij **elk** bericht gaat de **volledige gesprekgeschiedenis tot dan toe** mee (dat is nodig: een LLM heeft geen geheugen tussen verzoeken). Het verzoek bevat:

1. De **systeeminstructie**: de rol van de patiënt, het scenario, het patiënttype en de moeilijkheidsgraad.
2. De **gesprekgeschiedenis**: alle berichten van de gebruiker én alle eerdere reacties van de simulatiepatiënt.
3. De **API-sleutel** van de gebruiker, in de verzoek-header (`x-api-key` bij Anthropic, `Authorization: Bearer` bij OpenAI).

Bij het afronden van het consult wordt het **volledige transcript** nog één keer verstuurd, met het verzoek om er een beoordeling van te maken.

### 2.3 Wat er NIET wordt verstuurd

- Er gaat **niets** naar een server van deze app of van de maker — die bestaat niet.
- De app verzamelt **geen** analytics, cookies of trackers.
- Er wordt **geen** naam, e-mailadres of ander identificerend gegeven gevraagd of meegestuurd, tenzij de gebruiker dat zelf in een gespreksbericht typt (zie de risico's hieronder).

---

## 3. Waar de API-sleutel blijft

- De sleutel wordt **alleen lokaal in de browser** opgeslagen, in `localStorage` van het apparaat.
- De sleutel blijft daardoor bewaard tot de gebruiker op **Wissen** klikt, de browseropslag leegmaakt, of een andere browser/apparaat gebruikt.
- De sleutel gaat **uitsluitend** naar de gekozen LLM-aanbieder, als onderdeel van elk API-verzoek. Niet naar deze app, niet naar GitHub, niet naar een derde partij.

> **Belangrijk:** `localStorage` is leesbaar voor JavaScript dat op dezelfde pagina draait en voor wie fysiek toegang heeft tot het apparaat/de browser. Gebruik de app daarom **niet** met een gedeelde sleutel op een openbare of gedeelde computer zonder de sleutel daarna te wissen.

---

## 4. Privacyrisico's

### 4.1 Gespreksinhoud gaat naar een derde partij (buiten de EU)

Alles wat de gebruiker in het gesprek typt, wordt verstuurd naar Anthropic of OpenAI. Deze partijen zijn **Amerikaanse bedrijven**; verwerking kan (deels) buiten de EER plaatsvinden. Dit is het belangrijkste aandachtspunt.

**Risico:** als een gebruiker echte, herleidbare gegevens in het gesprek typt — bijvoorbeeld een echte patiëntcasus, namen, geboortedata of medische details — dan worden die **bijzondere persoonsgegevens** naar een derde partij buiten de EU gestuurd. Dat is in een zorg-/onderwijscontext vrijwel altijd ongewenst en mogelijk in strijd met de AVG.

**Maatregel:** de app is bedoeld voor **gesimuleerde, fictieve** gesprekken. Instrueer gebruikers expliciet om **nooit echte patiëntgegevens** in te voeren. Overweeg dit ook in de app zelf of in lesmateriaal te benadrukken.

### 4.2 Bewaren en (her)gebruik door de aanbieder

Wat de aanbieder met de verzonden data doet, valt **buiten de controle van deze app** en hangt af van het account en het abonnement van de gebruiker:

- Aanbieders kunnen verzoeken tijdelijk loggen (bijvoorbeeld voor misbruikdetectie).
- Standaard-API-gebruik wordt door de grote aanbieders doorgaans **niet** gebruikt om modellen te trainen, maar dit verschilt per aanbieder, per accounttype en kan in de tijd veranderen.
- Voor zekerheid moet de gebruiker het actuele **privacy-/databeleid** en eventuele **Zero Data Retention**-opties van de gekozen aanbieder zelf raadplegen.

**Maatregel:** verwijs gebruikers naar het databeleid van de aanbieder, en — bij institutioneel gebruik — naar een eventueel afgesloten verwerkersovereenkomst (DPA) of zakelijk account met aangepaste retentie-instellingen.

### 4.3 De API-sleutel kan misbruikt worden

Een API-sleutel is in feite een wachtwoord dat aan kosten gekoppeld is. Wie de sleutel bemachtigt, kan op kosten van de eigenaar verzoeken sturen.

**Maatregelen:**
- Gebruik bij voorkeur een sleutel met een **uitgavelimiet** (spending cap).
- **Hardcode nooit een sleutel** in de broncode van deze app of in de GitHub-repo. Doe je dat wel en is de repo publiek, dan ligt de sleutel op straat.
- Wis de sleutel na gebruik op een gedeeld apparaat.

### 4.4 Geen versleuteling "at rest" op het apparaat

De sleutel staat als platte tekst in `localStorage`. Dat is gangbaar voor dit soort client-side apps, maar betekent dat iemand met toegang tot de browser de sleutel kan uitlezen.

---

## 5. Aandachtspunten voor inzet in onderwijs (AVG-context)

Als deze app binnen een onderwijsinstelling wordt aangeboden, horen daar enkele governance-overwegingen bij:

- **Doelbinding en grondslag**: leg vast dat de app uitsluitend voor trainingsdoeleinden met fictieve casuïstiek wordt gebruikt.
- **Geen echte persoonsgegevens**: maak dit tot een harde gebruiksregel en herhaal het in instructies.
- **Verwerker buiten de EU**: beoordeel of het versturen van (zelfs fictieve) gespreksdata naar een Amerikaanse aanbieder past binnen het databeleid van de instelling. Betrek hierbij de functionaris gegevensbescherming (FG) en, indien relevant, een DPIA.
- **Sleutelbeheer**: bepaal wie sleutels aanmaakt en beheert. Een gedeelde institutionele sleutel met limiet is beheersbaarder dan losse persoonlijke sleutels, maar vraagt om duidelijke afspraken.
- **Alternatief zonder dataverkeer**: voor groepen waar databescherming zwaar weegt, is de **offline versie** (`patientsim.html`) een veiliger startpunt, omdat die geen enkele data naar buiten stuurt.

---

## 6. Disclaimer over de inhoud

PatientSim is een **trainingssimulatie**, geen medisch hulpmiddel. De app:

- geeft **geen** echte medische diagnose of behandeladvies;
- is **geen** vervanging voor supervisie of begeleiding door docenten/opleiders;
- genereert reacties met een taalmodel, dat **fouten kan maken** en niet medisch gevalideerd is.

Laat scenario's en de inzet ervan toetsen door medische docenten voordat de app voor toetsing of beoordeling wordt gebruikt.

---

## 7. Bestanden in deze repo

| Bestand | Omschrijving | Internet nodig? | API-sleutel nodig? |
|---|---|---|---|
| `patientsim-ai.html` | AI-versie met echte LLM-patiënt | Ja | Ja (eigen sleutel) |
| `patientsim.html` | Offline versie met regelgebaseerde motor | Nee | Nee |

---

## 8. Gebruik

1. Open `patientsim-ai.html` in een moderne browser (of host het via GitHub Pages).
2. Kies bovenaan een aanbieder (Anthropic of OpenAI) en volg het uitklapblok "Hoe kom ik aan een sleutel?".
3. Plak de eigen API-sleutel en kies een model.
4. Stel het scenario, patiënttype, niveau en de modus in en start het consult.
5. Wis de sleutel na afloop op gedeelde apparaten.

---

*Deze app is bedoeld voor educatieve simulatie. Voer nooit echte patiëntgegevens in.*
