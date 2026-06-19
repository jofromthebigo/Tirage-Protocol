# Tirage Protocol

Sparkling wine yeast culture & tirage procedure generator.

Enter your wine volume, gluc/fruc result, and intended bottling date to generate a printable PDF protocol with all scaled quantities and a chronological checklist.

## Updating rates or products

All dosage rates and product names live in **`config.json`**. To change a rate, edit that file — no need to touch the app logic.

## Deploying changes

1. Edit any file in this repository
2. Commit the change
3. Netlify auto-deploys within ~30 seconds — all users see the update immediately

## Project structure

```
tirage-protocol/
├── index.html      — the app
├── config.json     — all rates, product names, TDS notes
├── netlify.toml    — deployment config
└── README.md       — this file
```
