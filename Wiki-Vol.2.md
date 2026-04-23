# DS Encyclopedia — User Guide

## About

The DS Encyclopedia is a Progressive Web Application built with Ionic and Angular for the Front-End Web Development module. It catalogues every console in Nintendo's dual-screen handheld family — from the original Nintendo DS (2004) to the New 2DS XL (2017) — with detailed specs, release history, fun facts, and a live feed of top-rated games for each platform.

The project originally started as a 3DS-only encyclopedia but was expanded to cover the full DS line, giving the app a more complete and cohesive scope.

## Tech Stack

- **Framework:** Angular (standalone components)
- **UI:** Ionic 7+
- **Native features:** Capacitor (Share plugin)
- **Data persistence:** `@ionic/storage-angular`
- **Local data:** JSON file bundled with the app (console specs, images, history, fun facts)
- **External API:** [RAWG Video Games Database](https://rawg.io/apidocs) (live game ratings per platform)
- **Hosting:** Firebase Hosting

## Installation & Setup

To run the app locally after cloning:

```bash
git clone <your-repo-url>
cd 3DS-App
npm install
ionic serve
```

The app will open automatically in your default browser. No additional configuration is required — the RAWG API key is bundled for grading purposes.

## Using the App

The app is organised into four tabs, accessible from the bottom navigation bar.

### 1. Home

The landing page. Gives a brief introduction to the DS family (2004–2017, 230M+ units sold) and a summary of what the app does.

### 2. Models

A scrollable list of every console in the DS family, each showing a thumbnail, name, release date, launch price, and a badge indicating whether it's a DS or 3DS model.

**Search:** The search bar at the top filters the list in real time as you type. The search is case-insensitive and matches any part of the console name.

**Viewing details:** Tap any console to open its detail page, which includes:

- Full technical specs (CPU, RAM, screen size, battery life, colours available)
- Launch details (release date, launch price, launch game, predecessor)
- Sales figures and a short written history
- Fun facts
- A live list of top-rated games for that platform, pulled from the RAWG API

The toolbar on each detail page is themed to match the console's signature colour.

**Favourite (heart icon):** Tap the heart in the top-right of a detail page to save a console to your favourites. Tap again to remove it.

**Share (share icon):** Tap the share icon to open your device's native share sheet (on mobile via Capacitor) or the browser share dialog (on desktop). This shares a short summary of the console including name, release date, launch price, and history.

### 3. Favourites

All consoles you've hearted from the detail pages appear here for quick access. Favourites are saved using `@ionic/storage-angular`, so they persist across browser refreshes and app restarts. Tap a favourite to re-open its detail page, or use the remove button to delete it from the list.

### 4. Compare

Pick any two consoles from the dropdowns to view them side-by-side in a comparison table. The table covers release date, launch price, CPU, RAM, screen size, battery life, colours, launch game, predecessor, and units sold — useful for seeing exactly what each hardware revision changed.

## Data Sources

- **Console specs, history, and fun facts** are stored in a local JSON file (`src/assets/3ds-models.json`) and loaded via `HttpClient` as an Observable.
- **Game ratings and cover images** are fetched live from the RAWG API, filtered by platform ID (9 for DS, 8 for 3DS) and sorted by Metacritic score.

Console images are bundled locally in `src/assets/images/`.

## Credits

- Game data provided by [RAWG.io](https://rawg.io)
- Console imagery sourced from Wikimedia Commons
- Built by <your name> for <your module code / lecturer name>, <your college>, 2026