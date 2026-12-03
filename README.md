# Schoolflow – öffentliche Seite

Statisch über GitHub Pages: Datenschutzerklärung (`/datenschutz/`) und die zentrale
Schulkonfiguration der App (`/v1/schools/<schulnummer>.json`, Entscheidung A8). Die Dateien
enthalten nur Schalter und öffentliche Kennungen, nie Zugangsdaten oder Schuldaten.
Format und Prüfung: `packages/core/src/config/schoolConfig.ts` im App-Repository.

## Schul-Logo (optional)

Eine Schule kann ein eigenes Logo bekommen; die App zeigt es oben links statt des Hütchens.

1. Logo als `v1/schools/<schulnummer>/logo.png` (oder `logo.svg`) ablegen.
2. In `v1/schools/<schulnummer>.json` ergänzen:

   ```json
   "branding": { "logo": "logo.png", "logoDark": "logo-dark.png" }
   ```

   `logoDark` ist optional (Variante für den Dunkelmodus, gleicher Ordner).

Regeln: Dateiname klein (`a–z 0–9 - _`), Endung `.png` oder `.svg`, quadratisch, höchstens
256 KB; PNG 64–1024 px (empfohlen 512 × 512), SVG mit `viewBox`, ohne Skripte und externe
Verweise. Vor dem Push im App-Repository prüfen:

```bash
node scripts/check-school-config.mjs ~/Projects/schoolflow-site/v1/schools/<schulnummer>.json
```

Die App übernimmt das Logo spätestens nach 6 Stunden. Ein ungültiger `branding`-Block lässt das
Hütchen stehen, schaltet aber keine Bereiche ab. Nur Logos ablegen, die die Schule selbst
geliefert und freigegeben hat.
