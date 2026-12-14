# competence-profile

Landing page for the Menon competence platform. It shows a person's Menon chart next to the reference profiles of three professional fields and links to e-learning courses at [cdeteaching](https://cdeteaching.github.io/).

## How the data arrives

Menon links to this page and puts the values after `#`:

```
https://<account>.github.io/competence-profile/#civil-both-34-30-38-26-32-39-35-24-38-34-32-31-29-41-30-30
```

- `civil`: professional field (`research`, `org`, `civil`)
- `both`: view (`self`, `external`, `both`)
- then one value per competence (16)

The part after `#` is never sent to a server. The page reads it in the browser and draws the chart. Without values it shows example data.

## What to edit

Everything lives in `index.html`, in the `CONFIG` block at the top of the script:

- `MAX`: top of the Menon value scale (assumed 48)
- `COMPETENCES`: names of the 16 competences (placeholders)
- `FIELDS`: name, description and reference medians per field (sample values)
- `COURSES`: course title and URL per competence (placeholders)

## Publish

Settings → Pages → Deploy from branch → `main` / root.
