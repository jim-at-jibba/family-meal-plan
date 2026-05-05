# 🌱 3-Week Vegan Family Meal Plan

A single-file, zero-dependency meal planning web app for a 3-week vegan rotation. Drop `index.html` into a browser and go.

## What it does

Rotating 3-week meal plan with shopping lists, snack ideas, and staples reference. Auto-detects the current week of the rotation based on a fixed start date (21 Apr 2025) so "This Week" always shows the right meals.

## Sections

- **📆 This Week** — Today's meals plus the rest of the week at a glance.
- **🛒 Shopping** — Grocery list for the active week.
- **📅 All Meals** — Full 3-week rotation with macros and prep notes.
- **🍎 Snacks** — Snack options.
- **🫙 Staples** — Pantry staples to keep stocked.

## Running it

```sh
open index.html
```

Or serve the directory with any static server:

```sh
python3 -m http.server 8000
```

No build step, no dependencies, no install. Just HTML, CSS, and vanilla JavaScript in one file.

## Stack

- Plain HTML + CSS + vanilla JS in `index.html`
- Google Fonts (Syne, Newsreader, Playfair Display, JetBrains Mono, Courier Prime)
- No bundler, no framework, no package.json

## Customising

The meal data, dates, and rotation logic all live inside `index.html`. Edit in place.
