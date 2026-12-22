# Display iframe widget sample

Sample iframe widget package for Digimaker Display. It contains one widget, **CRM Sales**, that shows sample sales figures as a pie or bar chart.

## Contents

```
.
├── README.md
├── dmdisplay.json
├── widgets.json
├── assets/
│   └── crm-sales.jpg
└── app/
    └── index.html
```

### `dmdisplay.json`

Package metadata: provider, version, and the widget catalog entry.

- Provider: `sample-vendor`
- Widget identifier: `sample-crm-sales`
- Cover image: `crm-sales.jpg`

### `widgets.json`

Widget definition used by the editor.

- Type: `sample-crm-sales`
- Default period: `1month`
- Default chart: `pie`
- Settings:
  - **Period**: `1month` or `3month`
  - **Show As**: `pie` or `bar`
- `app_type`: `local` (content is loaded from `app/`)

### `app/index.html`

The iframe content. It renders sample CRM sales for the selected period:

- Revenue, deals won, and win rate
- Sales by source: new business, renewals, upsell, and services
- Pie or bar chart, depending on **Show As**

The page uses `period` and `showAs` from the query string, or from a `postMessage` payload. If neither is set, it shows the last 1 month as a pie chart.

### `assets/crm-sales.jpg`

Demo cover image for the CRM Sales widget.

## Deployment

- Put the package in a zip file, for example `iframe-widget-sample.zip`.
- Upload it to [dev.digimaker.com](https://dev.digimaker.com).
- We will test it and communicate with you to get it approved.
