# Homemade Hamburger Helper, 1.34 lb

[Page](https://dpsoccerdude101.github.io/hamburger-helper-1-34-lb/) — one file (`index.html`), no build, no dependencies. Source recipe: [Salt & Lavender](https://www.saltandlavender.com/homemade-hamburger-helper-recipe/) (Natasha Bull, live page).

## Scaling

Source is 1 lb extra-lean beef, 4 servings. Target is **1.34 lb of 85/15**; factor **1.34** (21.44 oz ÷ 16 oz) applied uniformly, since liquid : pasta : beef is what holds the pot together (3 cups broth per cup dry elbows, 3 cups per lb beef).

| Ingredient | Source | ×1.34 |
|---|---|---|
| Ground beef | 1 lb | 1.34 lb (21.4 oz, 608 g) |
| Beef broth | 3 cups | 4 cups (4.02) |
| Elbow macaroni, dry | 1 cup | 1⅓ cups (4.5 oz / 130 g) |
| Sharp cheddar, grated | 2 cups | 2⅔ cups (10.7 oz / 300 g) |
| Onion, medium | ½ | ⅔ (3½ oz) |
| Tomato paste | 2 heaping tbsp | 2 tbsp + 2 tsp |
| Garlic powder | ½ tsp | ⅔ tsp |
| Chili powder | ½ tsp | ⅔ tsp |

Assumptions: cheddar 4 oz/cup; cooked volume ≈ 8 cups (2 qt). 85/15 renders ~1.1 oz more fat than the source's 90/10 — drained in step 1, nothing else changes.

## Layout

- Checklist over 6 containers, `localStorage` key `hamburger-helper-1-34-mise-v1`.
- Count-up simmer timer, no oven: warn at 13:00 (bite test), "off the heat" at 15:00, `AudioContext` beep + vibration at each.
- Mobile-first: `--col: 34rem`, 24 px checkboxes, ≥46 px rows, fixed bottom jump button.
