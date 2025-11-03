# GoodBarber Proxy (Vercel)

Serverless Express-Proxy, der Anfragen von deiner GoodBarber-App annimmt und sicher an die GoodBarber API weiterleitet.

## Endpunkte

- `GET /api/health` → Healthcheck
- `POST /api/goodbarber/add-to-group` → Body: `{ groupId, email? | userId? }`
- `GET /api/goodbarber/groups/:groupId/members` → Mitgliederliste (optional)

## Env Variablen (in Vercel → Einstellungen → Umgebungsvariablen)

- `GB_APP_ID` (z. B. `3392885`)
- `GB_API_KEY` (rotierter GoodBarber API-Key)
- `GB_API_BASE` (z. B. `https://app.goodbarber.dev/v2`)

## Upload/Deploy

1. Entpacke dieses ZIP.
2. Lade `api/` und `package.json` in dein GitHub-Repo hoch (oder nutze Vercel „Manuelles Hochladen“).
3. Verbinde das Repo mit Vercel und setze die Env-Variablen.
4. Teste `https://<dein-projekt>.vercel.app/api/health`.
