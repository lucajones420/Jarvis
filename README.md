# Jarvis – Version 1

Persönliche Alltags-App (PWA) für das iPhone. Alle Daten liegen nur im Gerät (localStorage), kein Server.

Dateien: `index.html` (komplette App), `manifest.webmanifest`, `sw.js` (offline), `icons/`.

## Rezept-Import-Format

Code: `JARVIS1:` + base64url (UTF-8) eines JSON-Objekts. Link-Variante: `<App-URL>#import=<derselbe Code ohne Präfix>`.
Die App akzeptiert auch rohes JSON und mehrere Rezepte (`{"v":1,"recipes":[…]}` oder ein Array).

```json
{
  "v": 1,
  "title": "Feta-Pasta",
  "source": "https://www.tiktok.com/…",
  "servings": 2,
  "time": "30 Min",
  "tags": ["vegetarisch"],
  "ingredients": [
    { "name": "Feta", "amount": "200 g" },
    { "name": "Kirschtomaten", "amount": "400 g" },
    { "name": "Olivenöl", "pantry": true }
  ],
  "steps": ["Tomaten und Feta in eine Form.", "30 Min bei 200 °C backen."],
  "note": ""
}
```

- `ingredients` dürfen auch Strings sein (`"200 g Feta"`, `"Salz (Vorrat)"`).
- `pantry: true` = Vorrat (Salz, Öl, Gewürze), zählt beim Kühlschrank-Abgleich nicht als fehlend.
- Erzeugen (Python): `"JARVIS1:" + base64.urlsafe_b64encode(json.dumps(o, ensure_ascii=False).encode()).decode().rstrip("=")`

## Hinweise iOS
- Installation: Safari → Teilen → „Zum Home-Bildschirm“. Die installierte App hat einen eigenen Speicher (getrennt von Safari).
- Links öffnen auf iOS in Safari, nicht in der installierten App → auf dem iPhone den Code kopieren und in der App einfügen.
- Mitteilungen: ab iOS 16.4 nur als installierte App. Ohne Server prüft die App beim Öffnen und zeigt dann eine Mitteilung (max. 1 pro Tag) plus Zahl am App-Symbol. Zeitgesteuerte Erinnerungen bei geschlossener App bräuchten Web-Push mit Server.
