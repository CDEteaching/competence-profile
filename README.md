# competence-profile

## Structure

- `index.html`: landing page explaining the project, the three qualification profiles and the BRIDGE study
- `profile/index.html`: comparison page that reads the Menon values from the link
- `data.js`: competences, qualification profiles, texts and course links (shared by both pages)
- `style.css`: shared styles

Landing page for the Menon competence platform. It shows a person's Menon chart next to the reference profiles of three professional fields and links to e-learning courses at [cdeteaching](https://cdeteaching.github.io/CDEteaching/).

## How the data arrives

Menon links to this page and sends only the ten values of the person's chart (scale 0 to 5) after `#`:

```
https://<account>.github.io/competence-profile/profile/#2.6-3-2.4-3.2-1.6-2.2-3.6-1.4-3.2-2.4
```

Values are separated by `-`, decimals use a dot, the order is Menon's order clockwise from the top. A field key in front (`#civil-2.6-3-…`) is optional and preselects that field (`research`, `org`, `civil`).

The part after `#` is never sent to a server. The page reads it in the browser and draws the chart. Without valid values it shows example data.

The three qualification profiles are static and live in `data.js`. A link to the landing page that carries values (`…/competence-profile/#2.6-3-…`) is forwarded to the profile page automatically.

## What to edit

Everything lives in `data.js`, in the `CONFIG` block:

- `COMPETENCES`: names and colours of the 10 Menon competences, clockwise from the top
- `FIELDS`: the three qualification profiles from the BRIDGE study 2026 (median `med` and mean `mean`, 0–5; `null` = no reference) and their texts
- `COURSES`: course title and URL per competence (placeholders)

## Publish

Settings → Pages → Deploy from branch → `main` / root.
