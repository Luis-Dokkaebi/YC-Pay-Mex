# YC-Pay-Mex

13 startups PAY MEX × KIILONOVA, presentadas como demo de orquestación (PAY MEX FINANCE). Cada startup tiene su grafo de agentes, ficha (producto, agentes, economía, mercado, riesgo, roadmap, investor, prompt) y un flujo de teléfono con aprobación humana.

> **Sin afiliación con Y Combinator.** El material está *diseñado para evaluarse con criterios de YC*; no usa logos de YC ni afirma relación alguna.
>
> **SIMULACIÓN — NO SON RESULTADOS.** No hay clientes, ARR, licencias ni métricas reales. Las cifras de economía son escenarios ilustrativos.

## Qué contiene

| Ruta | Contenido |
| --- | --- |
| `index.html` | Página estática (sin build). |
| `n4/` | Motor compartido `finance-n4`, idéntico al de Pay-Mex-Pro y PayMexFounder. |
| `site/data.js` | 13 startups, scorecard de 10 criterios, plan de 90 días (Corridor OS), pitch, data room, registro de riesgos, mapa de investigación, jurisdicciones y tesis. |
| `site/boot.js` | Arranque del motor. |
| `brand/` | Logos PAYMEX BTC. |
| `vercel.json` | Cabeceras de seguridad y CSP. |

## Correr local

```bash
python3 -m http.server 8080
```

`?s=N` abre directamente la startup N (0-based).
