# Januartreffen Zimmerbuchung 🎲

Interaktive Zimmerbelegung für das Januartreffen der Brettspielfamilie.

## Features

- Interaktiver Grundriss mit klickbaren Betten
- Echtzeit-Buchungssystem mit PostgreSQL
- Responsive Design für alle Geräte

## Deployment mit Dokploy

1. Git Repository pushen
2. In Dokploy als "Application" hinzufügen
3. Environment Variable `DATABASE_URL` setzen
4. Domain `januartreffen.brettspielfamilie.de` konfigurieren

## Lokale Entwicklung

```bash
npm install
DATABASE_URL="postgresql://..." npm start
```

## Zimmerübersicht

| Zimmer | Betten | Plätze |
|--------|--------|--------|
| Zi 0 | 1 Doppelbett | 2 |
| Zi 1 | 2 Einzelbetten | 2 |
| Zi 2 | 2 Einzelbetten | 2 |
| Zi 3 | 1 Einzelbett | 1 |
| Zi 4 | 1 Doppel + 1 Einzel | 3 |
| Zi 5 | 1 Doppel + 1 Einzel | 3 |
| Zi 6 | 1 Einzelbett | 1 |
| Pfarrhaus Zi 7 | 1 Einzelbett | 1 |
| Pfarrhaus Zi 8 | 1 Einzelbett | 1 |
| **Gesamt** | | **16** |
