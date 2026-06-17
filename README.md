# FIRE Calculator

A single-file FIRE (Financial Independence, Retire Early) projection tool. Vanilla HTML/CSS/JS with [Chart.js](https://www.chartjs.org/) — no build step.

**▶ Live: https://mrharigo.github.io/fire-calculator/**

## What it does

Models a personal path to financial independence across **5 phases** (pre-mortgage → mortgage + accumulation → FIRE → iDeCo unlock at 60 → pension at 65), using a **two-portfolio model** (regular/NISA investments + iDeCo). FIRE age is found by binary search: the earliest age from which the portfolio survives to 100 without going negative — not a simple SWR rule.

Adjust the sliders (savings, returns, inflation, house cost, mortgage, children, retirement spend, pension, …) and the chart and annual table update live.

> Tailored to a Japan-based profile — values are in Japanese yen (¥), and it models iDeCo, 住宅ローン控除, 国民健康保険, and 厚生年金/国民年金 specifics. See [`description.md`](description.md) for the full set of assumptions.

## Run locally

It's a static page — just open `index.html` in a browser (or `fire.html`, the original embeddable fragment).

## Files

- `index.html` — standalone page (used by GitHub Pages)
- `fire.html` — original fragment (no `<html>` wrapper; for embedding)
- `description.md` — detailed model, phases, formulas, and input reference
