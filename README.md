# SAMA Logger

Estación autónoma de monitoreo IoT (nivel de río, lluvia, Meteorologicas y Sirena). Este repositorio contiene el
**hardware (PCB)** y el **firmware** de la estación en un solo lugar, para que cada
unidad desplegada en campo pueda rastrearse a una revisión de placa + versión de
código exactas.

## Estructura

```
hardware/   → Proyecto KiCad (esquemático, PCB, gerbers)
firmware/   → Proyecto PlatformIO (ESP32)
docs/       → Notas, diagramas, hojas de datos, registro de despliegues
```

## Estado actual

| Componente | Versión / Revisión | Notas                          |
|------------|--------------------|--------------------------------|
| Firmware   | v0.0.1             | SAMA logger SCT-013-50A        |
| Firmware   | v0.0.2             | SAMA logger SCT-013-10A        |
| Firmware   | v0.0.3             | SAMA logger Ventilación Activa |
| Firmware   | v0.1.3             | SAMA logger Cambio de RTC y Sensor de corriente DC |
| PCB        | Rev 1.1            |                                |
| PCB        | Rev 1.2            |                                |

## Convenciones de versionado

- **Firmware:** versionado semántico `MAYOR.MENOR.PARCHE` (ej. `1.3.0`).
  - MAYOR → cambio incompatible
  - MENOR → función nueva compatible
  - PARCHE → corrección de errores
- **Hardware:** versionado semántico `MAYOR.MENOR`(ej. `1.0`).
  La revisión va **impresa en el serigrafiado de la placa**.
- Cada estado que se fabrica o se despliega en campo se marca con un **tag** de Git
  (ej. `fw-v1.3.0`, `hw-Rev1.0`).

## Registro de despliegues
Notas:Apartir de la 3086 se cambio en el payload fecha por timestamp.

| Serie / ID unidad | PCB     | Firmware | Ubicación          | Fecha       |Notas   |
|-------------------|-------- |----------|--------------------|-------------|--------|
| SA-3081           | Rev 1.1 | v 0.0.1  | Necoclí            | 08/09/26    | SOLAR  |
| SA-3082           | Rev 1.1 | v 0.0.2  | Remedios           | 25/09/26    | SOLAR  Xbee Sin Bidi|
| SA-3064           | Rev 1.1 | v 0.0.2  | San Pedro de Úraba | 02/10/26    | 110VAC |
| SP-185            | Rev 1.1 | v 0.0.2  | Remedios           | 20/10/26    | SOLAR  |
| SA-3083           | Rev 1.1 | v 0.0.2  | Apartadó           | 26/10/26    | SOLAR con Pilotos  |
| SA-3084           | Rev 1.1 | v 0.0.2  | Carepa             | 26/10/26    | SOLAR              |
| SA-3085           | Rev 1.1 | v 0.0.3  | San Juan Uraba     | 03/11/26    | SOLAR Gab Viejo    |
| SA-3086           | Rev 1.1 | v 0.0.3  | Arboletes          | 03/11/26    | SOLAR Gab Viejo    |
| SA-3087           | Rev 1.1 | v 0.0.3  | San Pedro de Úraba | 09/11/26    | SOLAR Gab Viejo    |
| SA-3088           | Rev 1.1 | v 0.0.3  | Chigorodo          | 09/11/26    | SOLAR Gab Viejo    |
| SA-3089           | Rev 1.2 | v 0.1.3  | Vigia del Fuerte   | 11/11/26    | SOLAR sin Transmisión|
| SA-3049           | Rev 1.2 | v 0.1.3  | Murindo 1          | 17/11/26    | SOLAR con Pilotos    |
| SA-3058           | Rev 1.2 | v 0.1.3  | Murindo 2          | 07/11/26    | SOLAR con Pilotos    |
| SA-3045           | Rev 1.2 | v 0.1.3  | Chigorodo          | 23/11/26    | SOLAR con Pilotos    |
| SA-3090           | Rev 1.2 | v 0.1.3  | Zaragoza           | 23/11/26    | SOLAR con Pilotos    |
| SA-3091           | Rev 1.2 | v 0.1.3  | Turbo              | 23/11/26    | SOLAR con Pilotos    |
| SA-3031           | Rev 1.2 | v 0.1.3  | Arboletes          | 14/12/26    | SOLAR con Pilotos    |
| SA-3047           | Rev 1.2 | v 0.1.3  | Dabeiba            | 23/12/26    | SOLAR con Pilotos    |
| SA-3051           | Rev 1.2 | v 0.1.3  | Caracoli           | 23/12/26    | SOLAR con Pilotos    |
| SA-3038           | Rev 1.2 | v 0.1.3  | Caceres            | 23/12/26    | SOLAR con Pilotos    |
|                                                                                                  |
| SG-001            | Rev 1.0 | v 0.0.1  | Las Changas        | 19/11/26    | Geofono con RUT      |
| SG-002            | Rev 1.0 | v 0.0.1  | Las Changas        | 19/11/26    | Geofono con RUT      |
| SG-003            | Rev 1.0 | v 0.0.1  | Las Changas        | 19/11/26    | Geofono con RUT      |
| SG-004            | Rev 1.0 | v 0.0.2  | El aburrido        | 01/12/26    | Geofono con Antena   |
| SG-005            | Rev 1.0 | v 0.0.2  | El aburrido        | 01/12/26    | Geofono con Antena   |
| SG-006            | Rev 1.0 | v 0.0.2  | El aburrido        | 01/12/26    | Geofono con Antena   |
| SG-007            | Rev 1.0 | v 0.0.2  | El aburrido        | 01/12/26    | Starlink             |
| SG-008            | Rev 1.0 | v 0.0.2  | El aburrido        | 01/12/26    | Repetidor 5G         |

