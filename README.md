# Fe-N Portfolio

An open literature map and synthesis planner for iron nitride (Fe16N2) magnets, built with Claude Code.

Fe16N2 is a promising rare-earth-free magnet, but it is metastable and decomposes below about 200 °C, which makes synthesis hard. This project collects what the published literature says about making it and turns that into two tools:

- **Literature map**: every Fe-N paper from OpenAlex, with Ms, Hc, phase fraction and synthesis conditions extracted into a table, charted, and linked back to each DOI.
- **Synthesis planner**: a Bayesian optimization (Gaussian process plus expected improvement) planner that runs in the browser. Public mode uses literature data. Private mode reads your own CSV locally and uploads nothing.

Everything public is plain files on GitHub Pages, so there is no server to maintain.

## How the pieces fit

| Step | What it does | Where it lives |
|------|--------------|----------------|
| Harvest | Python script queries the OpenAlex API for Fe-N papers and writes `papers.csv`. A weekly GitHub Action reruns it later on. | `scripts/`, `data/papers/` |
| Extract | In a Claude Code session, papers become rows: Ms, Hc, phase fraction and method, route, nitriding T, time, gas, precursor, plus an evidence quote and confidence. | `data/extracted/` |
| Map | Interactive charts: Ms against Hc by route, a heatmap of untried conditions, click any point to its DOI. | `docs/map/` |
| Plan | GP with expected improvement in plain JavaScript, plus an offline Python notebook. | `docs/planner/`, `notebooks/` |

## Folder layout

```
docs/           GitHub Pages site (homepage, map, planner)
  map/          interactive literature map
  planner/      browser BO planner (public and private modes)
scripts/        harvest and helper scripts (Python)
data/
  papers/       raw paper lists from OpenAlex
  extracted/    extracted property and synthesis rows
notebooks/      offline Python planner (BoTorch / Ax)
private/        your unpublished lab data; ignored by git, never committed
CLAUDE.md       house rules Claude Code reads every session
```

## Roadmap

Nine afternoon sessions across three weeks, one visible win each.

**Week 1: site and data in**
1. Site live
2. Look and voice
3. Harvest the literature (a real count of Fe-N papers, charted)

**Week 2: literature map**
4. Schema and pilot (a measured extraction precision)
5. Scale and map (the interactive map is live)
6. What the papers say

**Week 3: BO planner**
7. BO teaching demo (visitors can run a virtual campaign)
8. Private mode
9. Self-updating map and launch

## Publishing the site

In the repo on GitHub: Settings, Pages, then under "Build and deployment" choose "Deploy from a branch", branch `main`, folder `/docs`. The site appears at `https://priyankshyam.github.io/fe-n-portfolio/`.

## Data and licence notes

Extracted values cite their source DOI and an evidence quote. Unpublished lab data belongs in `private/` or the browser-only planner mode and is never committed.
