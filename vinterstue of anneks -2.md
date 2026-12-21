# HOME ASSISTANT – TERMOSTATER
## Anneks og Vinterstue

**Arkitektur:** Home Assistant (HA) viser termostater og status. Node-RED (NR) står for den egentlige temperaturregulering.

---

# 1. Fælles princip

Node-RED er fortsat ansvarlig for:

- Temperaturregulering
- Nattemperatur / natsænkning
- Fraværstilstand
- Styring af varmelegeme
- Automatik og overvågning

Home Assistant fungerer som brugergrænseflade og kommunikationsled.

**Kommunikation mellem HA og NR:**

| Funktion | Retning |
|---|---|
| Setpunkt | HA → NR |
| Setpunkt | NR → HA |
| Varmelegemets status | NR → HA |
| Automatikstatus | NR → HA |

---

# 2. ANNEKS

## 2.1 Home Assistant-entiteter

| Funktion | Entity ID |
|---|---|
| Temperaturføler | `sensor.opsamling36_temperature` |
| Setpunkt | `input_number.anneks_setpunkt` |
| Varmelegeme | `input_boolean.anneks_varmelegeme` |
| Automatik OK | `input_boolean.anneks_automatik_ok` |
| Virtuel termostat | `climate.anneks_termostat` |
| Automatikfejl | `binary_sensor.anneks_automatik_fejl` |

## 2.2 YAML-filer

### `packages/anneks_termostat.yaml`

Opretter den virtuelle termostat.

- Aktuel temperatur læses fra temperaturføleren.
- Setpunkt læses fra `input_number.anneks_setpunkt`.
- Ændring af setpunkt i HA skrives til helperen.
- Varmeindikering læses fra `input_boolean.anneks_varmelegeme`.
- Selve reguleringen foretages ikke af HA.

### `packages/anneks_status.yaml`

Opretter en binær fejlsensor:

`binary_sensor.anneks_automatik_fejl`

Tilstand:

- `on` = Fejl
- `off` = OK

Fejlsensoren beregnes ud fra `input_boolean.anneks_automatik_ok`.

## 2.3 Dashboard

Dashboard: **Termostater**

Kortet består af:

1. Thermostat card – Anneks
2. Entities card – Anneks status

Status viser:

- Varmelegeme
- Automatik (opsamling36)

---

# 3. VINTERSTUE

## 3.1 Home Assistant-entiteter

| Funktion | Entity ID |
|---|---|
| Temperaturføler | `sensor.opsamling18_temperature` |
| Setpunkt | `input_number.vinterstue_setpunkt` |
| Varmelegeme | `input_boolean.vinterstue_varmelegeme` |
| Automatik OK | `input_boolean.vinterstue_automatik_ok` |
| Virtuel termostat | `climate.vinterstue_termostat` |
| Automatikfejl | `binary_sensor.vinterstue_automatik_fejl` |

## 3.2 YAML-filer

### `packages/vinterstue_termostat.yaml`

Opretter den virtuelle termostat.

- Aktuel temperatur læses fra `sensor.opsamling18_temperature`.
- Setpunkt læses fra `input_number.vinterstue_setpunkt`.
- Ændring af setpunkt i HA skrives til helperen.
- Varmeindikering læses fra `input_boolean.vinterstue_varmelegeme`.
- Selve reguleringen foretages ikke af HA.

### `packages/vinterstue_status.yaml`

Opretter en binær fejlsensor:

`binary_sensor.vinterstue_automatik_fejl`

Tilstand:

- `on` = Fejl
- `off` = OK

Fejlsensoren beregnes ud fra `input_boolean.vinterstue_automatik_ok`.

## 3.3 Dashboard

Dashboard: **Termostater**

Kortet består af:

1. Thermostat card – Vinterstue
2. Entities card – Vinterstue status

Status viser:

- Varmelegeme
- Automatik (opsamling18)

---

# 4. NODE-RED – OPGAVER

Node-RED skal kommunikere med de tilhørende HA-helpers.

## 4.1 Setpunkt

For hvert rum:

- HA → NR: Læs ændringer i `input_number`.
- NR → HA: Skriv det aktuelle setpunkt til samme helper.

Anneks:
`input_number.anneks_setpunkt`

Vinterstue:
`input_number.vinterstue_setpunkt`

Vær opmærksom på at undgå unødvendige tilbagekoblinger mellem HA og NR.

## 4.2 Varmelegeme

Node-RED skal sende den faktiske varmelegemestatus til HA.

Anneks:
`input_boolean.anneks_varmelegeme`

Vinterstue:
`input_boolean.vinterstue_varmelegeme`

- Varme ON → `input_boolean.turn_on`
- Varme OFF → `input_boolean.turn_off`

Brug den faktiske status fra reguleringen og ikke blot kommandoen om at tænde/slukke.

## 4.3 Automatikstatus

Node-RED skal løbende opdatere HA med status på automatikken.

Anneks:
`input_boolean.anneks_automatik_ok`

Vinterstue:
`input_boolean.vinterstue_automatik_ok`

- Automatik OK → `input_boolean.turn_on`
- Automatikfejl → `input_boolean.turn_off`

HA beregner selv den modsatte fejlsensor.

**Vigtigt:** Node-RED skal ikke forsøge at skrive til `binary_sensor.*_automatik_fejl`. Den er en HA-template-sensor.

---

# 5. VIGTIGE PRINCIPPER

1. Node-RED er fortsat den eneste regulator.
2. HA-termostaterne er virtuelle og fungerer som brugergrænseflade.
3. Setpunkt deles mellem HA og NR via `input_number`.
4. Varmelegemestatus vises i HA via `input_boolean`.
5. Automatikstatus vises via `input_boolean` og en beregnet binær fejlsensor.
6. Ændringer i HA må ikke føre til, at der opstår to uafhængige reguleringer.

---

# 6. STATUS OG RESTERENDE ARBEJDE

| Del | Anneks | Vinterstue |
|---|---|---|
| Temperaturføler | Eksisterer | Eksisterer |
| HA helpers | Oprettet | Oprettet |
| Virtuel termostat | Konfigureret | YAML foreslået |
| Fejlsensor | Konfigureret | Oprettet og synlig |
| Dashboard | Konfigureret | Under opbygning |
| NR setpunktssynkronisering | Eksisterende løsning | Skal kontrolleres |
| NR varmelegemestatus | Eksisterende løsning | Skal kontrolleres |
| NR automatikstatus | Eksisterende løsning | Skal forbindes/kontrolleres |

**Bemærkning:** Vinterstuens konkrete heartbeat/global-variabel i Node-RED er endnu ikke fastlagt her. Den skal identificeres, før automatikstatus forbindes.

---

*Dokumentation for Home Assistant og Node-RED – Anneks og Vinterstue.*