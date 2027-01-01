# Slim Tariefbeheer met een vast tarief

**Automatisch schakelen tussen normaal- en daltarief, met gescheiden energieverbruik en kostenberekening.**

Versie: 1.1  
---

## 1. Inleiding

Met dit project laat je Home Assistant automatisch bepalen wanneer het normaal- of daltarief van toepassing is.
Op werkdagen geldt overdag het normaaltarief. In de avond, nacht, weekenden en op geselecteerde officiële feestdagen geldt het daltarief.
We combineren de tariefregeling met de Utility Meter-integratie van Home Assistant. 
Hierdoor wordt het energieverbruik automatisch verdeeld over twee afzonderlijke tellers:

- Verbruik tijdens normaaluren.
- Verbruik tijdens daluren.

Vervolgens berekent Home Assistant de bijbehorende energiekosten.

Als praktijkvoorbeeld gebruiken we een Quooker met een slimme stekker die het energieverbruik in kWh registreert.
Dezelfde opzet kan later ook worden toegepast op bijvoorbeeld een wasmachine, droger, koelkast, NAS of ander elektrisch apparaat.

## Hoe werkt het systeem?

De werking bestaat uit drie belangrijke onderdelen.

**Tariefbepaling**

Home Assistant bepaalt aan de hand van de dag, de tijd en de feestdagenkalender welk tarief actief moet zijn.

```mermaid
flowchart TD
    A[Datum en tijd] --> B[Feestdagenkalender]
    B --> C[Tariefautomatisering]
    C --> D[Utility Meter tariefkeuze]
    E[Slimme stekker kWh] --> D
    D --> F[Normaal verbruik]
    D --> G[Dalverbruik]
    F --> H[Kostenberekening]
    G --> H
    I[Tariefinstellingen] --> H
    H --> J[Dashboard]
    C --> J
```

**Verbruiksregistratie**

De Utility Meter registreert hoeveel energie tijdens normaal- en daluren wordt verbruikt.

**Kostenberekening**

Een templatesensor vermenigvuldigt beide verbruikstotalen met de bijbehorende tarieven.

## De tariefregeling

De volgende tijden worden gehanteerd:

| Dag | Tijd | Tarief |
|---|---|---|
| Maandag t/m vrijdag | 07:00–23:00 | Normaal |
| Maandag t/m vrijdag | 23:00–07:00 | Dal |
| Zaterdag | Hele dag | Dal |
| Zondag | Hele dag | Dal |
| Officiële feestdagen | Hele dag | Dal |

Het weekend begint op vrijdagavond om 23:00 uur en eindigt op maandagmorgen om 07:00 uur.

### Feestdagen

De volgende feestdagen worden automatisch berekend:

| Feestdag | Berekening |
|---|---|
| Nieuwjaarsdag | 1 januari |
| Eerste Paasdag | Automatisch berekend |
| Tweede Paasdag | Pasen + 1 dag |
| Koningsdag | 27 april, of 26 april als 27 april zondag is |
| Hemelvaartsdag | Pasen + 39 dagen |
| Eerste Pinksterdag | Pasen + 49 dagen |
| Tweede Pinksterdag | Pasen + 50 dagen |
| Eerste Kerstdag | 25 december |
| Tweede Kerstdag | 26 december |

Goede Vrijdag en Bevrijdingsdag zijn bewust niet opgenomen.

### Waarom een dynamische kalender?

Pasen, Hemelvaart en Pinksteren vallen ieder jaar op andere datums.
De templates berekenen deze datums automatisch met de computus-methode. Er zijn dus geen vaste jaartallen nodig.
Ook Koningsdag heeft een aanvullende regel: wanneer 27 april op een zondag valt, wordt 26 april als feestdag gebruikt.

Voor het praktijkvoorbeeld gebruiken we:

`sensor.watt_in_kwh_smart_plug_quooker`

**Belangrijk:** dit moet een oplopende energieteller zijn in kWh, met een geschikte state class, bij voorkeur `total_increasing`. Een momentane vermogenssensor in watt is hiervoor niet geschikt.

## Helpers

We gebruiken twee helpers om de energieprijzen in te stellen.

```yaml
input_number.normaaltarief_per_kwh
    icon: mdi:currency-eur
    min: 0
    max: 2
    step: 0.001
    mode: box
    unit_of_measurement: "€/kWh"

input_number.daltarief_per_kwh
    icon: mdi:currency-eur
    min: 0
    max: 2
    step: 0.001
    mode: box
    unit_of_measurement: "€/kWh"
```

Na het aanmaken van de helpers vul je zelf de gewenste tarieven in.

Voorbeeld:

| Helper | Voorbeeldprijs |
|---|---:|
| Normaaltarief | € 0,300 |
| Daltarief | € 0,250 |

Dit zijn voorbeeldbedragen.

## Utility Meter

De Utility Meter verdeelt het energieverbruik automatisch over normaal- en daluren.

```yaml
quooker_stroom:
  source: sensor.watt_in_kwh_smart_plug_quooker
  cycle: daily
  tariffs:
    - normaal
    - dal
```

### Instellingen

Voor een gewone slimme stekker met een oplopende kWh-meter gelden de volgende uitgangspunten:

- Net consumption: UIT.
- Delta values: UIT.
- Periodically resetting: UIT als de bronmeter niet reset.
- Sensor always available: AAN indien beschikbaar.

Home Assistant maakt automatisch de volgende entiteiten aan:

| Entiteit | Functie |
|---|---|
| `select.quooker_stroom` | Selecteert het actieve tarief |
| `sensor.quooker_stroom_normaal` | Verbruik tijdens normaaluren |
| `sensor.quooker_stroom_dal` | Verbruik tijdens daluren |


### Waarom dagelijks resetten?

We gebruiken `cycle: daily`.

Hierdoor beginnen de twee verbruikstellers `sensor.quooker_stroom_normaal` en `sensor.quooker_stroom_dal` iedere dag opnieuw.
De historische gegevens blijven beschikbaar in Home Assistant, maar de actuele sensoren tonen het verbruik van de huidige dag.

## Template

De template bevatten de centrale feestdagenkalender en de kostenberekening.

De volgende entiteiten ontstaan:

| Entiteit | Functie |
|---|---|
| `sensor.tarief_feestdagenkalender` | Centrale feestdagenlijst |
| `binary_sensor.tarief_feestdag_vandaag` | Vandaag een feestdag? |
| `binary_sensor.tarief_gisteren_feestdag` | Gisteren een feestdag? |
| `sensor.kosten_quooker_dynamisch` | Berekende kosten van vandaag |

### Centrale feestdagenkalender

De kalender berekent automatisch de feestdagen voor het huidige jaar.
Andere onderdelen van Home Assistant kunnen de feestdagenlijst rechtstreeks uitlezen.
Hierdoor hoef je een extra feestdag maar op één plaats toe te voegen.

### Kostenberekening

De kostensensor berekent:

```text
Normaalverbruik × Normaaltarief
+
Dalverbruik × Daltarief
=
Totale dagelijkse kosten
```

### Belangrijk bij de kostenberekening

De berekening gebruikt de actuele tarieven uit de helpers.
Als je halverwege de dag een tarief wijzigt, worden ook de eerder berekende kosten opnieuw berekend.
Voor een historische kostenadministratie met verschillende tarieven binnen één dag is aanvullende prijsregistratie nodig.

## Automatiseringen

De automation bepaalt welk tarief actief moet zijn.

Er wordt geschakeld op:

- 07:00 uur.
- 23:00 uur.
- Het starten van Home Assistant.

Bij het starten wordt direct opnieuw gecontroleerd welk tarief van toepassing is.
De automation gebruikt de centrale feestdagenkalender.

De volgende entiteit wordt aangestuurd:

`select.quooker_stroom`

De mogelijke opties zijn:

- `normaal`
- `dal`

### Waarom geen controle iedere minuut?

Een controle iedere minuut is niet noodzakelijk.
De tariefregeling verandert op vaste tijdstippen. Daarom voeren we de controle alleen uit op de relevante momenten en bij het starten van Home Assistant.

## Dashboard

Het dashboard toont:

- Het momenteel actieve tarief.
- De ingestelde normaal- en dalprijzen.
- De feestdagenstatus.
- Het energieverbruik tijdens normaaluren.
- Het energieverbruik tijdens daluren.
- De berekende dagelijkse kosten.
- De tariefgeschiedenis.


### Feestdagstatus

Controleer:

- `binary_sensor.tarief_feestdag_vandaag`
- `binary_sensor.tarief_gisteren_feestdag`

Op een gewone werkdag moeten beide sensoren uit staan.

### Tariefschakeling

Voer de automation handmatig uit.
De automation moet het juiste tarief selecteren op basis van de huidige datum en tijd.

### Kostenberekening

Gebruik als test:

| Onderdeel | Verbruik | Tarief | Kosten |
|---|---:|---:|---:|
| Normaal | 12 kWh | € 0,30 | € 3,60 |
| Dal | 8 kWh | € 0,25 | € 2,00 |
| **Totaal** | **20 kWh** | | **€ 5,60** |

Controleer of de kostensensor de juiste uitkomst geeft.

## Zelf een extra feestdag toevoegen

De centrale feestdagenkalender is eenvoudig uit te breiden.
Stel dat je Oudjaarsdag ook als daltarief wilt behandelen.
Voeg dan in het template de volgende regel toe:

```jinja2
{% set dagen = dagen + [y ~ '-12-31'] %}
```

Voor Sinterklaas:

```jinja2
{% set dagen = dagen + [y ~ '-12-05'] %}
```

Daarna hoef je alleen de templates opnieuw te laden.
Alle onderdelen die de centrale kalender gebruiken, beschikken automatisch over de nieuwe datum.
Let op: dit zijn geen officiële feestdagen.

## Uitbreiden naar andere apparaten

Een groot voordeel van deze opzet is dat je de architectuur kunt hergebruiken.
Voor een tweede apparaat hoef je niet opnieuw een feestdagenkalender te maken.
Je maakt alleen een eigen Utility Meter aan met de juiste bron.

Bijvoorbeeld:

```yaml
wasmachine_stroom:
  source: sensor.wasmachine_energie_totaal
  cycle: daily
  tariffs:
    - normaal
    - dal
```

De volgende entiteiten ontstaan:

- `select.wasmachine_stroom`
- `sensor.wasmachine_stroom_normaal`
- `sensor.wasmachine_stroom_dal`

De tariefautomatisering moet vervolgens ook deze select-entiteit aansturen.
De kostenberekening krijgt eigen sensoren en kan dezelfde twee tariefhelpers gebruiken.
Zo ontstaat een herbruikbare oplossing voor meerdere apparaten.

## Licentie

Dit project is beschikbaar onder de Creative Commons
Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0).

Je mag dit project gratis gebruiken, kopiëren, aanpassen en delen,
mits je Henk Hoekema als oorspronkelijke maker vermeldt.

Commercieel gebruik is niet toegestaan zonder voorafgaande
schriftelijke toestemming.

Licentievoorwaarden:
https://creativecommons.org/licenses/by-nc/4.0/