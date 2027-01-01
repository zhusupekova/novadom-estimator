# NovaDom

Apartment renovation estimator in Kyrgyz som, built with HTML, CSS and JavaScript.

[Portfolio](https://sezim-zhusupekova.ai.studio/) · [Browser test](tests/preview.test.mjs) · [CI](https://github.com/zhusupekova/novadom-estimator/actions/workflows/verify.yml)

![NovaDom — renovation cost calculator](docs/preview.jpg)

## Walkthrough

Start with 62 m², switch the property type and add a design package. The estimate separates work, materials and design before applying a price range. All rates are illustrative. The lead form is a visual sample.

## Where to start

| Source | What to look for |
| --- | --- |
| [`site/script.js`](site/script.js) | Rate table, rounding, cost range and schedule |
| [`site/index.html`](site/index.html) | Calculator inputs, service tiers and project cards |

## Run locally

Use Node.js 22.13+ and npm, plus Python 3 for the static server.

```sh
npm ci
npm run dev
```

## Verify

The smoke test opens the local app in Chrome at 1280 and 390 CSS pixels. It blocks external requests and checks that the estimate changes when the area changes.

```sh
npm test
```

---

Portfolio edition by [Sezim Zhusupekova](https://github.com/zhusupekova). Demo content and sample interactions only. Brand names belong to their respective owners.
