[![Working Software Conference 2026](https://img.shields.io/badge/Working_Software-Conference_2026-E8973A?style=for-the-badge)](https://www.agilemovement.it/workingsoftware/)

# Come il mutation testing mi ha fatto capire che la suite stava mentendo

Slide e demo del talk presentato alla **Working Software Conference 2026** — Francesco Montelli.

> La coverage ti dice se il codice viene *eseguito*. Il mutation score ti dice se i test *funzionano*. Sono due domande diverse.

## Evento

**[Working Software Conference 2026](https://www.agilemovement.it/workingsoftware/)** — la pagina ufficiale della conferenza.

## Contenuto

| Percorso | Cosa |
|----------|------|
| `slides.pdf` | Le slide del talk |
| `public/demo/before/` | Progetto .NET con una suite di test debole (mutation score ~65%) |
| `public/demo/after/` | Stessa codebase, test guidati dal report di mutazione (~92%) |
| `public/demo/saved-reports/` | Report Stryker.NET pre-generati (before / after) + coverage |

## La demo

Progetto .NET 8 · xUnit · [Stryker.NET](https://stryker-mutator.io/docs/stryker-net/introduction/).

Tre servizi (ordini, sconti, spedizione) con un bug reale nascosto: un subtotale calcolato in modo
sbagliato che la coverage al 93% non vede e che nessun test cattura — finché il mutation testing non
lo mette in evidenza.

### Eseguire il mutation testing

```bash
# Stryker.NET come tool globale
dotnet tool install -g dotnet-stryker

# before: suite debole
cd public/demo/before && dotnet stryker

# after: test guidati dal report
cd public/demo/after && dotnet stryker
```

In alternativa puoi aprire direttamente i report HTML pre-generati in `public/demo/saved-reports/`.

## Licenza

Materiale didattico. Sentiti libero di riusarlo citando la fonte.
