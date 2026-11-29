# Legendary Motorsport

A fan-made, high-fidelity recreation of the **Legendary Motorsport** in-game dealership website from *Grand Theft Auto V*, built as a single self-contained page and deployed on **GitHub Pages**.

**Live site:** https://bryanyuanziyao-design.github.io/legendary-motorsport/

## Features

- 12 GTA V vehicles with in-game pricing (GTA$), class badges and marketing copy
- Class / manufacturer / max-price filters, live search and sorting
- Vehicle detail modal with GTA-style segmented stat bars (top speed, acceleration, braking, traction)
- Garage (cart) with localStorage persistence and a fake checkout flow
- Dark showroom aesthetic with AI-generated vehicle photography
- Fully responsive (desktop / tablet / mobile)

## Tech

Single `index.html` (vanilla HTML/CSS/JS, no build step). Vehicle imagery is fetched at deploy time from signed storage links (valid ~6 days) — if the links expire, refresh the URLs in `.github/workflows/deploy.yml`. Deployed via GitHub Actions (`actions/deploy-pages`).

## Disclaimer

Unofficial fan project for educational purposes. *Grand Theft Auto*, *GTA V* and *Legendary Motorsport* are trademarks of Rockstar Games. No affiliation with or endorsement by Rockstar Games. All vehicle imagery is AI-generated and unbranded.
