# Planificador de Fiestas y Tradiciones del Barrio · ARA 6086

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6086/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6086/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador de Fiestas y Tradiciones del Barrio logo">

**Calendario de fiestas callejeras y del barrio.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Calendario de fiestas callejeras y del barrio. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Fija primero las fechas fijas del calendario y luego encaja las fiestas móviles.
- Confirma las fechas con los organizadores cada año; la tradición es firme, el horario no siempre.
- El progreso es información, no presión: una semana de ciudad más lenta es un dato para el plan, y la vida real marca el ritmo antes que cualquier plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus vecinos, tu casa o ti se envía a ningún lugar.

![Captura de pantalla](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:60860> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Fiestas en mi calendario** = `24.0`
- **Ya programadas** = `6.0`
- **Programadas por mes** = `2.0`
- **Meses por delante** = `6.0`

Salidas:

- **Falta programar**: `18.0`
- **Necesario por mes**: `3.0`
- **Proyección de programadas**: `18.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara6086 demo
Neighborhood Festivals & Traditions Planner
{"agent": "ara6086", "name": "Neighborhood Festivals & Traditions Planner", "inputs": [24.0, 6.0, 2.0, 6.0], "result": [18.0, 3.0, 18.0, 25.0]}
$ ./bin/ara6086 calculate 24.0 6.0 2.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6086","port":60860}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va integrada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las pruebas fijan los tres en los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus vecinos, tu casa y tus notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y ningún dato de vecinos o de tu casa se envía a ningún lugar. No reemplaza a un profesional calificado ni a los servicios de emergencia y no da recomendación personalizada de salud o seguridad. Respeta el patrimonio, las reglas locales y los permisos; en multitudes o emergencias, sigue a las autoridades locales y llama a los servicios de emergencia. Confirma las fechas con los organizadores cada año; la tradición es firme, el horario no siempre.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
