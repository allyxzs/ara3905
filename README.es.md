# Planificador del Frasco de Metas · ARA 3905

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador del Frasco de Metas logo">

**Planificador financiero de ahorro y metas con metas, plazos y prioridades ajustables.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planificador financiero de ahorro y metas con metas, plazos y prioridades ajustables. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Una meta con plazo se vuelve un número mensual: lo que falta dividido por los meses restantes.
- Las prioridades las ordenas tú: este planificador solo hace la cuenta que pides.
- Si el valor mensual no cabe, cambia el plazo o la meta, no la cuenta.
- Revisa cada mes: el porcentaje de progreso muestra si el ritmo aún coincide con el plan.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:39050> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Valor de la meta** = `12000.0`
- **Ya apartado** = `2000.0`
- **Aporte mensual** = `600.0`
- **Meses hasta el plazo** = `18.0`

Salidas:

- **Falta apartar**: `10000.0`
- **Valor mensual necesario**: `555.56`
- **Proyección al plazo (ritmo actual)**: `12800.0`
- **Progreso hasta aquí (%)**: `16.67`

```console
$ ./bin/ara3905 demo
Goal Jar Planner
{"agent": "ara3905", "name": "Goal Jar Planner", "inputs": [12000.0, 2000.0, 600.0, 18.0], "result": [10000.0, 555.56, 12800.0, 16.67]}
$ ./bin/ara3905 calculate 12000.0 2000.0 600.0 18.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3905","port":39050}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números financieros nunca salen de esta máquina; la exportación e importación son archivos JSON locales que tú controlas.

## Límites honestos

Herramienta educativa de organización solamente: sin recomendación financiera personalizada, sin conectar cuenta bancaria, sin promesa de retorno y sin recomendación de producto, inversión, préstamo, impuesto o seguro para tu caso. Cada número lo escribes tú, las tasas son supuestos que eliges y los escenarios son aritmética, no previsión. Las decisiones reales piden tu propia investigación y, cuando importa, un profesional cualificado y fuentes oficiales (extractos, contratos, hacienda, aseguradora).

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso financiero verificado a mano, variante, validación, límites educativos en los tres idiomas, exportación/importación locales, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, textos alternativos - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (39xx · Personal Finance & Everyday Economy).
