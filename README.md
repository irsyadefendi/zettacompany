# Zetta Company v1.0 — prototype

## Windows / Node.js
Install Node.js 22 LTS (or compatible newer LTS). Extract ZIP. Open PowerShell in the extracted `zetta-company` folder.

```powershell
npm install
npm run dev
```
Open the URL printed by Vite. Ctrl+C to stop.

## Cloudflare Workers
```powershell
npx wrangler login
npm run deploy
```
Open the workers.dev URL printed by Wrangler. Add your custom domain in Cloudflare dashboard > Workers & Pages > zetta-company > Settings > Domains & Routes > Add > Custom Domain. Your domain must be a zone in your Cloudflare account. Before adding real data, configure Cloudflare Access and verify unauthenticated requests are denied on both the custom domain and any alternate workers.dev/preview URLs (disable those if not needed).

## Scope
This is a front-end prototype with a Worker static-assets deployment and a health endpoint. All chart values are illustrative, not actual trading or server data. AI prompts are local simulation only, no external requests. The virtual office uses procedural Three.js geometry, not commercial LEGO assets. Six characters can be selected; demo prompts trigger a short typing animation. Other menu pages are placeholders. No authentication, storage, trading execution, telemetry, or 9Router/Hermes integration is enabled. Do not put secrets in frontend code.

Next: implement authenticated telemetry ingestion, durable storage and event stream, 9Router gateway and Hermes event collector after auditing installed versions. Keep trading read-only. No firewall or WSL network changes required by this prototype.
