# SK-TERMINAL

**A Bloomberg-style market terminal for the BRVM — the regional stock exchange of West Africa (UEMOA).**
*Un terminal de marché pour la BRVM, la bourse régionale de l'Afrique de l'Ouest.*

![Node.js](https://img.shields.io/badge/Node.js-24-339933?logo=node.js&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![No framework](https://img.shields.io/badge/dependencies-1-informational)
![Vercel ready](https://img.shields.io/badge/deploy-Vercel-000000?logo=vercel)

[English](#english) · [Français](#français) · [Full documentation (FR)](outputs/brvm-terminal/README.md)

---

## English

West African equities are hard to follow: no free terminal, scattered prices, news spread across a dozen outlets. SK-TERMINAL puts it all on one dark, dense, keyboard-driven screen — inspired by professional market workstations, with no affiliation to Bloomberg.

### Features

| Module | What it does |
|---|---|
| **Markets** | Indices and quotes, sort/filter, watchlist, heatmap of daily moves |
| **Charts** | Line and OHLC candles, volume, 20-day moving average, 1 month → full history, daily to yearly bars |
| **Comparator** | Two instruments rebased to 100 at their first common date |
| **News** | Google News RSS, African financial press (BRVM, BCEAO, Financial Afrik, Jeune Afrique, Le Monde Afrique, Africanews) or NewsAPI |
| **Macro** | Growth / inflation / market regimes, 6-month US recession probability, 14 indicators with 10-year percentile and z-score |
| **Countries** | World Bank indicators per country (GDP, inflation, FDI, current account…) |
| **FX** | XOF, EUR, USD, GBP, NGN, GHS conversion and history |
| **Portfolio & alerts** | Manual positions with unrealised P&L, price-threshold alerts — stored locally only |
| **CSV export** | History of the active instrument at the selected frequency |

Command line (`Ctrl+K`) with terminal-style mnemonics: `SNTS GP` (Sonatel chart), `SNTS DES` (description), `COMP`, `FX`, `NEWS`, `MACRO`… and `Alt+1…0` shortcuts, AZERTY-aware.

### Data

- **67 price histories**: 49 BRVM equities and 18 indices, refreshed from public daily data. No simulated prices.
- **Stock splits detected automatically.** BRVM caps daily moves at ±7.5 %, so a close-to-close ratio near 2, 3, 5, 10… is treated as a split and past prices are adjusted (e.g. Sonatel 1:10, October 2026).
- Every free source is listed with its terms of use in the [full documentation](outputs/brvm-terminal/README.md#sources-gratuites--conditions-dutilisation).

### Quick start

```bash
cd outputs/brvm-terminal
npm install
npm start          # http://127.0.0.1:4173
npm test           # parsing, aggregation, FX, moving averages, split adjustment
npm run update:data
```

Optional keys go in `outputs/brvm-terminal/.env.local` (see `.env.example`): `NEWS_API_KEY`, `AFRICA_API_KEY`, `DATABASE_URL`. Everything else works without a key. Deployment notes: [VERCEL.md](outputs/brvm-terminal/VERCEL.md).

### Scope

Built on free, public data: no order book, tick data, fundamentals, bonds or order execution. Charts are split-adjusted but not dividend-adjusted. Not investment advice.

---

## Français

Les actions ouest-africaines sont difficiles à suivre : pas de terminal gratuit, des cours éparpillés, une actualité répartie sur une dizaine de médias. SK-TERMINAL rassemble tout sur un seul écran sombre, dense et piloté au clavier — inspiré des stations de marché professionnelles, sans affiliation avec Bloomberg.

### Fonctions

| Module | Rôle |
|---|---|
| **Marchés** | Indices et cotations, tri et filtre, favoris, carte des variations |
| **Graphiques** | Courbes et bougies OHLC, volumes, MM20, de 1 mois à l'historique complet, du quotidien à l'annuel |
| **Comparateur** | Deux instruments en base 100 à leur première date commune |
| **Actualités** | Google Actualités, presse financière africaine (BRVM, BCEAO, Financial Afrik, Jeune Afrique, Le Monde Afrique, Africanews) ou NewsAPI |
| **Macro** | Régimes de croissance, d'inflation et de marché, probabilité de récession US à 6 mois, 14 indicateurs avec percentile 10 ans et z-score |
| **Pays** | Indicateurs Banque mondiale par pays (PIB, inflation, IDE, solde courant…) |
| **Devises** | Conversion et historique XOF, EUR, USD, GBP, NGN, GHS |
| **Portefeuille et alertes** | Positions manuelles avec plus-value latente, alertes de seuil — stockage local uniquement |
| **Export CSV** | Historique de l'instrument actif à la périodicité choisie |

Ligne de commande (`Ctrl+K`) avec mnémoniques façon terminal : `SNTS GP` (graphique Sonatel), `SNTS DES` (fiche valeur), `COMP`, `FX`, `NEWS`, `MACRO`… et raccourcis `Alt+1…0`, compatibles AZERTY.

### Données

- **67 historiques** : 49 actions BRVM et 18 indices, actualisés depuis des données quotidiennes publiques. Aucun cours simulé.
- **Divisions du nominal détectées automatiquement.** La BRVM plafonnant la variation quotidienne à ±7,5 %, un rapport de clôtures proche de 2, 3, 5, 10… est traité comme une division et les prix antérieurs sont ajustés (ex. Sonatel 1:10, octobre 2026).
- Chaque source gratuite est listée avec ses conditions d'utilisation dans la [documentation complète](outputs/brvm-terminal/README.md#sources-gratuites--conditions-dutilisation).

### Démarrer

```bash
cd outputs/brvm-terminal
npm install
npm start          # http://127.0.0.1:4173
npm test           # lecture CSV, agrégations, devises, moyennes mobiles, divisions
npm run update:data
```

Les clés facultatives vont dans `outputs/brvm-terminal/.env.local` (voir `.env.example`) : `NEWS_API_KEY`, `AFRICA_API_KEY`, `DATABASE_URL`. Tout le reste fonctionne sans clé. Déploiement : [VERCEL.md](outputs/brvm-terminal/VERCEL.md).

### Périmètre

Construit sur des données publiques et gratuites : pas de carnet d'ordres, de tick par tick, de données fondamentales, d'obligations ni d'exécution d'ordres. Les graphiques sont ajustés des divisions, pas des dividendes. Ceci n'est pas un conseil en investissement.

---

Built by / Réalisé par [Kemil Alberto Sowah](https://github.com/kemil200) · Lomé, Togo
