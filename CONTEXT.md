# URLittle – Kontext für Codex

## Ziel
Frontend (Vue 3) für einen LinkShortener nach dem Mockup bauen.
UI: Card zentriert, Input für lange URL, Button "SHORTEN LINK",
Ergebnisfeld mit Copy-Button, unten "Network Status" mit 2 Kacheln:
- Total links shortened
- My links shortened

## Tech-Stack
- Frontend: Vue 3 + Vite (läuft auf Port 5173)
- Backend: REST API (falls vorhanden) auf Port 3000
- DB: MongoDB in Docker (Containername: mongodb, Port 27017, Auth aktiv)

## Docker / Compose
Mongo läuft über docker-compose:
- Service: mongo (image mongo:7)
- User: admin
- Pass: admin123
- authSource: admin
Verbindung von Containern: mongodb://admin:admin123@mongo:27017/?authSource=admin
Lokal (Compass): mongodb://admin:admin123@localhost:27017/?authSource=admin

## API Vertrag (Frontend erwartet)
POST /api/links
Body: { "url": "<longUrl>" }
Response: { "originalUrl": "...", "shortUrl": "...", "code": "..." }

GET /api/stats
Response: { "totalLinks": number, "myLinks": number }  (myLinks optional)

## UI Anforderungen
- Dark theme, neon/teal accents wie im Mockup
- Copy-to-clipboard für shortUrl
- Fehleranzeige wenn API down oder URL ungültig
