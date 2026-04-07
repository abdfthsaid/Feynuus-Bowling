# Feynuus Bowling Station Frontend

Temporary single-station React/Vite frontend for testing Feynuus Bowling
against the current Render `UsersBackend`.

- Station code: `59`
- Station IMEI target: `WSEP161741066502` via Render `STATION_59_IMEI`
- Backend: same-origin `/api/*` proxy to `https://usersbackend-6yhs.onrender.com`
- Flow: Waafi preauthorization, HeyCharge unlock, Waafi commit/cancel

Vercel routes `/api/*` to Render through `vercel.json`, so production browsers do not call Render directly.

Optional local environment variables:

```bash
VITE_USERS_BACKEND_URL=https://usersbackend-6yhs.onrender.com
VITE_STATION_CODE=59
```

Run locally:

```bash
npm install
npm run dev
```
