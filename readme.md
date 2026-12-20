# San Diego Restaurant Dartboard (v1.2)

An interactive San Diego map that helps pick where to eat by "throwing a dart" at the board.

**[Live Demo](https://www.google.com/search?q=https%3A%2F%2Frrjdelg04.github.io%2Fsd-restaurant-dartboard%2F)**

## Features

* **10 San Diego regions:** Toggle which areas are in play (`North County Coastal`, `North County Inland`, `Mira Mesa / North City`, `La Jolla & Beaches`, `Kearny Mesa / Convoy`, `Uptown & Balboa`, `Downtown San Diego`, `Coronado`, `East County`, and `South Bay`).
* **112 curated restaurants:** Pre-loaded with 12 personal favorites plus 100 dining spots across the $50–$120 range (10 per region), all pinned accurately inside smoothed regional boundaries.
* **Real restaurant photos (111/112):** Embedded photos for the original 12 favorites and verified HTTPS links for 99 new spots, with graceful `onerror` fallbacks if an external site blocks hotlinking.
* **Cuisine-matched reveals:** Custom confetti bursts, striped ribbons, borders, target rings, and card tints tailored to each restaurant's cuisine (including Italian, Mexican, Hawaiian, Vietnamese, Thai, American, Cafe, French, Seafood, Steakhouse, Japanese, Korean, Chinese, Indian, and Mediterranean).
* **Animated dart throw & audio:** Smooth flying dart trajectory with Web Audio API sound effects (mutable), target lock-on ring, and winner card pop-in.
* **Raise odds:** Star any restaurant to boost its chances in the random pool.
* **Quick actions:** Built-in **Open in Maps** and **Share Pick** buttons directly on every winner card, plus a custom inline SVG dartboard favicon.
* **Browser saving & backup:** Add custom spots directly inside any region (with optional map pin drops), pause closed spots, view dart throw history, auto-sync new defaults via `localStorage`, and export/import your list as JSON.

## Built With

* HTML5, CSS3, and Vanilla JavaScript (single-file architecture)
* Leaflet.js for interactive regional mapping
* Web Audio API for procedural dart sound effects
* GitHub Pages for live hosting

## Planned Updates

* Add a photo for **Sono North Park** once updated imagery is published online.
* Add a public **"Suggest a Spot"** submission and approval workflow.
