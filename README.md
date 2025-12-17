# Revinova ROI Calculator — Fix for your Vercel `ERESOLVE`

Your exact error:
- Found: `eslint@9.x`
- `eslint-config-next@14.2.35` requires `eslint ^7.23.0 || ^8.0.0`

This project guarantees the fix:
- Pins `eslint` to **8.57.0**
- Pins `eslint-config-next` to **14.2.35**
- Adds `.npmrc` safety net: `legacy-peer-deps=true` so builds never fail on peer deps

## Important (so it works first try)
When you create the NEW GitHub repo, **do not include your old `package-lock.json`**.
That lockfile is how eslint 9 kept getting pulled in.

## Deploy to Vercel
1) Push this code to GitHub
2) Vercel → New Project → Import repo
3) Add env vars (Vercel → Project → Settings → Environment Variables):
   - HUBSPOT_PORTAL_ID
   - HUBSPOT_FORM_ID
4) Deploy

## HubSpot setup
Create a HubSpot **Form**, then add these internal field names to the form:
Standard: firstname, lastname, email, phone
Custom: revinova_consent, roi_url, roi_snapshot
