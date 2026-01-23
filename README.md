# Januartreffen Zimmerbuchung 🎲

Interaktive Zimmerbelegung für das Januartreffen der Brettspielfamilie.

## Features

- 📱 Mobile-optimiert (Touch-freundlich)
- 🗺️ Interaktiver Grundriss mit klickbaren Betten
- 🖼️ Original-Grundriss als Bild verfügbar
- 💾 Echtzeit-Buchungssystem mit PostgreSQL
- 🎨 Responsive Design für alle Geräte

## Zimmerübersicht

### Haupthaus (14 Plätze)

| Zimmer | Betten | Plätze |
|--------|--------|--------|
| Zi 0 | 1 Doppelbett | 2 |
| Zi 1 | 2 Einzelbetten | 2 |
| Zi 2 | 2 Einzelbetten | 2 |
| Zi 3 | 1 Einzelbett | 1 |
| Zi 4 | 1 Doppel + 1 Einzel | 3 |
| Zi 5 | 1 Doppel + 1 Einzel | 3 |
| Zi 6 | 1 Einzelbett | 1 |

### Pfarrhaus (5 Plätze)

5 Einzelbetten im Nebengebäude

**Gesamt: 19 Schlafplätze**

## Deployment mit Dokploy

1. Git Repository pushen
2. In Dokploy als "Application" hinzufügen (Dockerfile)
3. Environment Variable `DATABASE_URL` setzen
4. Domain `januartreffen.brettspielfamilie.de` konfigurieren
5. Port: 3000

## Lokale Entwicklung

```bash
npm install
DATABASE_URL="postgresql://..." npm start
```

Server läuft dann auf http://localhost:3000
