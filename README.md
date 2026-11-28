# Q Living application journey: concept mockup

A single static HTML page (`QLiving_Application_Mockup.html`). It has no build step and no dependencies.

## Deploy to Vercel

1. Import this repository in Vercel (Add New → Project).
2. Leave Framework Preset as **Other**. You don't need a build or install command.
3. Deploy.

`vercel.json` serves the mockup at the site root (`/`). Query strings still work, for example `/?shot=qualified` for screenshot mode.

Or from the CLI:

```bash
npx vercel --prod
```
