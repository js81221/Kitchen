# Mealie and Paprika: what fits

## What I built (works in the app now)
- Recipes tab > Import: reads Mealie JSON, any schema.org Recipe JSON, and Paprika .paprikarecipes files.
  Ingredients are matched to items you already have. Unmatched ones are added as "needed" so they land in Shop.
  The original lines ("2 cups flour") are kept under "Ingredients as written".
- Recipe sheet > Export (or Settings > Export recipes for Mealie): copies schema.org Recipe JSON.
  In Mealie: Create > Recipe HTML or JSON > paste.

## Why it fits cleanly
Our recipes are lists of items, and Mealie and Paprika recipes are lists of ingredient lines.
Matching lines to items (longest name wins, gear is skipped, "canned" lines prefer canned items) is the only translation step.
Amounts are not tracked per item here, so they ride along as text.

## Verified from sources
- Mealie: has a token-based REST API, and an endpoint that takes schema.org Recipe JSON. Its migrations list includes Paprika.
- Paprika: the .paprikarecipes file is a zip of gzipped JSON recipe files (per Tandoor docs and open-source parsers).
  I found no official public Paprika API, so Paprika is file-based only.

## Not tested
- The Paprika reader was tested on a file I built to that description, not a real Paprika export.
  Field names (name, ingredients, directions, servings, cook_time, notes) are from my knowledge of the format.
- Mealie import was tested against schema.org JSON and a Mealie-style export shape, not a live Mealie server.

## Live sync to Mealie: feasible later, with one big catch
- The app is served over https. Browsers block it from calling a Mealie server on plain http (your LAN address).
  Mealie would need its own https address (reverse proxy, Tailscale, or similar).
- Mealie would also have to allow requests from the app's address (CORS). I have not verified Mealie's setting.
- The app would store a Mealie API token in the browser, like the GitHub token.
- Safest design: one-way push (app to Mealie) using the same JSON the Export button makes.
  Two-way sync is harder: Mealie recipes carry images, tags and structured ingredients that this app does not model.

## Paprika
- Import: done. Export to a .paprikarecipes file: possible (zip plus gzip in the browser), not built yet.
- Live sync: not possible without an official API.
