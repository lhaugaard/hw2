# Home Assistant – Termostatstyring for Anneks og Vinterstue

**Dato:** 20. december 2026

## 1. Formål og opbygning

Anneks og Vinterstue har hver sin temperaturregulering i Node-RED.

Home Assistant bruges til:
- Visning af aktuel temperatur.
- Indstilling af ønsket temperatur.
- Visning af varmelegemets status.
- Visning af automatikstatus og fejl.

Node-RED varetager fortsat selve temperaturreguleringen, herunder eventuelle nattemperaturer og ude-funktioner.

De to rum er opbygget separat, så de ikke påvirker hinanden.

## 2. Samlet oversigt over entiteter

| Funktion | Anneks | Vinterstue |
|---|---|---|
| Temperaturføler | `sensor.opsamling36_temperature` | `sensor.opsamling18_temperature` |
| Setpunkt | `input_number.anneks_setpunkt` | `input_number.vinterstue_setpunkt` |
| Varmelegeme | `input_boolean.anneks_varmelegeme` | `input_boolean.vinterstue_varmelegeme` |
| Automatik OK | `input_boolean.anneks_automatik_ok` | `input_boolean.vinterstue_automatik_ok` |
| Termostat | `climate.anneks_termostat` | `climate.vinterstue_termostat` |
| Automatikfejl | `binary_sensor.anneks_automatik_fejl` | `binary_sensor.vinterstue_automatik_fejl` |

## 3. Home Assistant – fælles opbygning

Begge rum anvender tre helpers:

### Setpunkt
- Type: Number (`input_number`)
- Minimum: 5 °C
- Maksimum: 30 °C
- Trin: 0,5 °C
- Enhed: °C

Setpunktet kan ændres direkte på termostatkortet.

### Varmelegeme
- Type: Toggle (`input_boolean`)
- ON = Varmelegemet er aktivt.
- OFF = Varmelegemet er inaktivt.

### Automatik OK
- Type: Toggle (`input_boolean`)
- ON = Automatik fungerer.
- OFF = Automatikfejl.

Helpers er oprettet via:

**Settings → Devices & services → Helpers**

## 4. Anneks – konfigurationsfiler

Placering: `/homeassistant/packages/`

| Fil | Funktion |
|---|---|
| `anneks_termostat.yaml` | Opretter den virtuelle termostat |
| `anneks_status.yaml` | Opretter automatik-fejlsensor |

### anneks_termostat.yaml

Opretter:

`climate.anneks_termostat`

Funktioner:
- Henter aktuel temperatur fra `sensor.opsamling36_temperature`.
- Henter setpunkt fra `input_number.anneks_setpunkt`.
- Skriver ændringer i termostatkortet til samme setpunkt-helper.
- Aflæser varmelegemets status fra `input_boolean.anneks_varmelegeme`.
- Viser `heating` eller `idle`.

Termostaten understøtter kun `heat`.

Den egentlige regulering udføres fortsat af Node-RED.

### anneks_status.yaml

Opretter:

`binary_sensor.anneks_automatik_fejl`

Konfigurationen anvender:

`device_class: problem`

Tilstand:
- ON = Fejl (rødt ikon).
- OFF = OK (normal visning).

Fejlsensoren beregnes ud fra `input_boolean.anneks_automatik_ok`.

## 5. Vinterstue – konfigurationsfiler

Placering: `/homeassistant/packages/`

| Fil | Funktion |
|---|---|
| `vinterstue_termostat.yaml` | Opretter den virtuelle termostat |
| `vinterstue_status.yaml` | Opretter automatik-fejlsensor |

### vinterstue_termostat.yaml

Den tilsvarende termostat er udarbejdet med følgende entiteter:

- Temperatur: `sensor.opsamling18_temperature`
- Setpunkt: `input_number.vinterstue_setpunkt`
- Varmelegeme: `input_boolean.vinterstue_varmelegeme`

Den skal fungere på samme måde som Anneks.

### vinterstue_status.yaml

Følgende entitet er oprettet og fundet i Home Assistant:

`binary_sensor.vinterstue_automatik_fejl`

Tilstand:
- ON = Fejl (rødt ikon).
- OFF = OK (normal visning).

Beregnes ud fra:

`input_boolean.vinterstue_automatik_ok`

## 6. Dashboard – Termostater

Dashboardet indeholder eller er planlagt til følgende opbygning for hvert rum:

### Anneks
- Termostatkort: `climate.anneks_termostat`
- Varmelegeme: `input_boolean.anneks_varmelegeme`
- Automatikfejl: `binary_sensor.anneks_automatik_fejl`

### Vinterstue
- Termostatkort: `climate.vinterstue_termostat`
- Varmelegeme: `input_boolean.vinterstue_varmelegeme`
- Automatikfejl: `binary_sensor.vinterstue_automatik_fejl`

Begge termostatkort bruger:

```yaml
type: thermostat
show_current_as_primary: true
```

Statuskortene bruger `state_color: true`.

## 7. Node-RED – ansvarsfordeling

Node-RED er ansvarlig for reguleringen i begge rum.

For hvert rum skal følgende forbindelser være etableret:

| Funktion | Retning | Handling |
|---|---|---|
| Setpunkt | HA → NR | Modtag ændringer fra `input_number` |
| Setpunkt | NR → HA | Opdater HA-helper ved ændringer i NR |
| Varmelegeme | NR → HA | Opdater helper med faktisk ON/OFF-status |
| Automatikstatus | NR → HA | Opdater helper ud fra heartbeat |

### Anneks

Den eksisterende regulering i Node-RED er den autoritative styring.

Setpunkt, varmelegeme og automatikstatus er de tre forbindelser, der bruges til at udveksle information med HA.

### Vinterstue

Den eksisterende Node-RED-regulering fungerer efter samme princip som Anneks.

De nye HA-helpers skal forbindes til den eksisterende regulering:

1. `input_number.vinterstue_setpunkt`
2. `input_boolean.vinterstue_varmelegeme`
3. `input_boolean.vinterstue_automatik_ok`

Der skal ikke oprettes en ny temperaturregulering, hvis den eksisterende Vinterstue-regulering allerede fungerer.

## 8. Vigtigt om fejlsensorerne

Node-RED skal kun opdatere automatik-helpers:

- `input_boolean.anneks_automatik_ok`
- `input_boolean.vinterstue_automatik_ok`

Node-RED skal ikke opdatere binary sensorerne.

Home Assistant beregner automatisk:

- `binary_sensor.anneks_automatik_fejl`
- `binary_sensor.vinterstue_automatik_fejl`

Dermed er der kun ét sted, hvor automatikstatus registreres.

## 9. Status og resterende arbejde

### Oprettet og bekræftet
- Anneks' eksisterende termostat og statusopbygning.
- Vinterstue's tre helpers.
- `vinterstue_status.yaml`.
- `binary_sensor.vinterstue_automatik_fejl` findes i HA.
- `sensor.opsamling18_temperature` findes og viser temperatur.
- Vinterstue-termostatens YAML er udarbejdet.

### Mangler at blive kontrolleret eller færdiggjort
- At `climate.vinterstue_termostat` er oprettet korrekt.
- At Vinterstue-kortet er tilføjet og fungerer på dashboardet.
- At Node-RED sender Vinterstues faktiske varmelegeme-status til HA.
- At Node-RED sender Vinterstues heartbeat-status til HA.
- At setpunktet fungerer i begge retninger mellem HA og Node-RED.
- At fejlvisningen fungerer ved en reel fejltilstand.

## 10. Princip for fremtidige ændringer

Anneks og Vinterstue skal fortsat holdes adskilt.

Ændringer i det ene rum må ikke påvirke det andet.

Node-RED beholder ansvaret for temperaturreguleringen, mens Home Assistant står for brugerbetjening og statusvisning.