# GTM Service-Fit Qualifier

A working lead qualifier that scores companies against published Outbound, ABM and RevOps criteria and sends the matches to HubSpot, with Slack alerts.

**Live demo:** https://qualifier.arsalansheikh.com (sample data only)
**Case study:** add your portfolio link here

> Unofficial portfolio project. It is built on the publicly published service criteria of Workflows.io and is not affiliated with or endorsed by them. Results are indicative; final fit is confirmed on a discovery call.

## What it does

- **Qualify a company:** enter a company's details by hand. The app scores it out of 2 for each service line (Outbound, ABM, RevOps). Only 2/2 counts as a fit, and every result shows the rule behind it.
- **Clay leads:** lists companies that Clay sourced and enriched. Selected "Matched" rows can be imported to HubSpot, and Slack is notified on import.
- **Workflows tab:** explains how each automation works.

## How it works

Clay sources and enriches companies -> n8n scores them and writes to Google Sheets -> the app lists the leads -> selected rows are imported to HubSpot -> Slack notifies the team. A separate n8n workflow scores manual inbound entries.

## Demo and live versions

The same page runs in two modes depending on the path. The public demo uses the bundled `sample-leads.json` and never calls a backend. The private live version (behind Cloudflare Access plus a passcode) talks to n8n webhooks.

## Repo contents

| Path | What it is |
|---|---|
| `public/index.html` | The whole app (HTML, CSS, JS) |
| `public/sample-leads.json` | Invented sample leads for the demo |
| `public/_headers` | Security headers for Cloudflare |
| `wrangler.jsonc` | Cloudflare static-assets deploy config |
| `workflows/clean/Qualifier.json` | n8n workflow: scores a manually entered company, adds a short summary, writes to HubSpot and Google Sheets, notifies Slack |
| `workflows/clean/Lead-Finder-API-V2.json` | n8n workflow: lists Clay leads for the app and imports selected Matched rows to HubSpot |
| `workflows/clean/Clay-Callback.json` | n8n workflow: earlier Clay callback with a Slack alert |

## Workflows

The n8n exports in `workflows/clean/` are cleaned: webhook URLs, sheet IDs, credential references and instance IDs were removed or replaced with placeholders. To use one, import it into n8n, create your own credentials, and replace `YOUR_SHEET_ID`, the Slack and Clay placeholders, and `CHANGE_ME` in the key check.

## Stack

Static HTML on Cloudflare Pages, n8n (Docker on an Oracle Ubuntu server behind a Cloudflare Tunnel), Clay, Google Sheets, HubSpot, Slack, Groq (short company summaries in the manual qualifier).

## Known limits

- Clay auto-run needs to be force-run at the moment.
- Some company data (for example market size) is estimated, and the app does not yet show a confidence note.
- The live version depends on one small server, so it can be offline. The demo does not.

## Safety notes

- No keys, passcodes or webhook secrets are stored in this repo. They live in n8n credentials and server settings.
- All data in this repo is invented sample data.

## Run it locally

Open `public/index.html` in a browser. It shows the demo with sample data.
