# LAPO fundraiser thermometer

A static page you can embed on any site, Squarespace included. There's no build step and nothing to install.

## Update the numbers

Edit `public/config.json` and push. Vercel redeploys in a few seconds.

```json
{ "raised": 37009, "goal": 80000 }
```

You can also put the numbers in the embed URL, which overrides `config.json`:
`https://YOUR-APP.vercel.app/?raised=4500&goal=10000`

## Deploy to Vercel

1. Push this folder to a GitHub repo.
2. In Vercel, go to **Add New → Project**, import the repo, and leave every setting at its default. Framework: **Other**, output directory: `public`. Vercel usually detects both on its own.
3. Deploy. You'll get a URL like `https://fundraising-thermometer.vercel.app`.

If you use the CLI instead: run `npx vercel` from this folder, then `npx vercel --prod`.

## Embed in Squarespace

Edit the page, then **Add Block → Code**. Paste this and set the URL:

```html
<iframe
  src="https://YOUR-APP.vercel.app/?style=bar"
  style="width:100%;height:130px;border:0;background:transparent"
  title="Fundraising progress"
  loading="lazy"></iframe>
```

For the vertical thermometer, use `?style=thermometer` and set `height:300px`.

## Styling options (URL params)

| Param   | Example         | What it does                 |
|---------|-----------------|------------------------------|
| `style` | `thermometer`   | `bar` (default) or `thermometer` |
| `color` | `e13e33`        | fill color (hex, no `#`)     |
| `track` | `ececec`        | empty part of the bar        |
| `text`  | `ffffff`        | text color (for dark sections) |
| `font`  | `Georgia`       | font family                  |
| `raised`| `4500`          | overrides config.json        |
| `goal`  | `10000`         | overrides config.json        |

Example: `?style=thermometer&color=c62828&text=ffffff&raised=6200&goal=10000`
