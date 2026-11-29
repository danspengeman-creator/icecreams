# Lillian's Ice Cream Tracker

A single-page web app for logging every ice cream flavor Lillian tries, where she had it, and how she'd rate it.

## What it does

- Log a visit: pick a place (or add a new one), name the flavor, give it a 1–10 cone rating, and add optional notes
- Tap any place to see its flavors ranked best to worst
- An "All Flavors" tab lists everything across every place, sortable by rating, place, or name
- Tap a logged flavor to edit its name, rating, or notes, or delete it
- Playful touches: a daily melting-cone splash screen, a reacting mascot face tied to the rating, floating sparkles, and a confetti burst on save

## How it's built

- `index.html` — the entire app: markup, styles, and JS in one file, no build step
- Data is stored in a Cloudflare D1 database (`ice-cream-db`), reached through a Cloudflare Worker at `https://ice-cream-db.danspengeman.workers.dev`
- The Worker exposes `GET /data`, `POST /place`, `POST /flavor`, `PUT /flavor/:id`, and `DELETE /place/:id` / `DELETE /flavor/:id`
- Hosted on GitHub Pages at `https://danspengeman-creator.github.io/icecreams/`

## Making changes

Edit `index.html` and push to `main`; GitHub Pages picks it up automatically. Changes to the data model (new columns, etc.) also need a matching update to the Worker code and, if needed, a migration run in the D1 console.
