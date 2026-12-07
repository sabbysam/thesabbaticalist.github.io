# The Sabbaticalist

Source for [www.thesabbaticalist.com](https://www.thesabbaticalist.com): tools for planning a sabbatical or career break with real numbers.

It's a static site served by GitHub Pages from the `main` branch. There's no build step.

| File | What it is |
| --- | --- |
| `index.html` | The home page: runway calculator, itinerary generator, toolkit, sample plan, Runway Review offer |
| `guides/` | Planning guides written to answer what people search for |
| `checklist.html` | The free, printable planning checklist (ticks are saved in the visitor's browser) |
| `sample-sabbatical-plan.csv` | The downloadable sample 12-month plan |
| `CNAME` | Custom domain for GitHub Pages |
| `sitemap.xml`, `robots.txt` | Help search engines find every page. Add new guides to the sitemap |

## Editing the numbers

The hero preview and the runway calculator share one cost model, `baseByRegion` and `styleMultiplier` near the top of the script in `index.html`. Change it there and both update.

## Turning on analytics

Set `CF_ANALYTICS_TOKEN` at the bottom of `index.html` to the site token from Cloudflare Web Analytics. It's free and doesn't use cookies.
