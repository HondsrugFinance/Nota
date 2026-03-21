# BonScan — Installatiegids

## Wat je gaat doen
1. De app-bestanden online zetten (GitHub Pages — gratis)
2. Een Microsoft Azure app-registratie aanmaken (~10 min)
3. De app op je telefoon zetten als PWA

---

## Stap 1 — Bestanden online zetten via GitHub Pages

1. Ga naar **github.com** en maak een gratis account (of log in)
2. Klik op **"New repository"**
   - Naam: `bonscan`
   - Zet op **Public**
   - Klik "Create repository"
3. Upload de drie bestanden: `index.html`, `manifest.json`, `sw.js`
   - Klik "uploading an existing file"
   - Sleep de bestanden erin → "Commit changes"
4. Ga naar **Settings → Pages**
   - Source: `main` branch, map `/` (root)
   - Klik "Save"
5. Na ~1 minuut is je app live op:
   `https://JOUWGEBRUIKERSNAAM.github.io/bonscan/`

---

## Stap 2 — Azure App Registratie (Microsoft login)

1. Ga naar **portal.azure.com** en log in met je werk/school account
2. Zoek bovenaan: **"App registrations"** → klik "New registration"
3. Vul in:
   - **Name**: BonScan
   - **Supported account types**: "Accounts in any organizational directory and personal Microsoft accounts"
   - **Redirect URI**: kies "Single-page application (SPA)"
   - URL: `https://JOUWGEBRUIKERSNAAM.github.io/bonscan/`
4. Klik **"Register"**
5. Kopieer de **Application (client) ID** — die heb je zo nodig

### Permissies instellen
6. Ga naar **"API permissions"** (links in het menu)
7. Klik "Add a permission" → "Microsoft Graph" → "Delegated permissions"
8. Zoek en vink aan:
   - `Files.ReadWrite`
   - `offline_access`
9. Klik "Add permissions"
10. Klik **"Grant admin consent"** (als je admin bent) of vraag dit aan IT

---

## Stap 3 — Client ID invullen in de app

1. Open `index.html` in VS Code
2. Zoek deze regel (regel ~200):
   ```
   const CLIENT_ID = 'YOUR_CLIENT_ID_HERE';
   ```
3. Vervang `YOUR_CLIENT_ID_HERE` door jouw Application ID (uit stap 5 hierboven)
4. Upload het bijgewerkte `index.html` opnieuw naar GitHub

---

## Stap 4 — App op je telefoon zetten

### iPhone (Safari)
1. Open Safari en ga naar `https://JOUWGEBRUIKERSNAAM.github.io/bonscan/`
2. Tik op het **Deel-icoontje** (vierkantje met pijltje omhoog)
3. Scroll naar beneden → **"Zet op beginscherm"**
4. Naam: "BonScan" → "Voeg toe"
5. Het icoontje verschijnt op je homescreen ✓

### Android (Chrome)
1. Open Chrome en ga naar de URL
2. Tik op de **drie puntjes** (rechtsboven)
3. Tik **"Toevoegen aan startscherm"**
4. Bevestig → icoontje verschijnt ✓

---

## Stap 5 — Eerste keer gebruiken

1. Open BonScan via je homescreen
2. Tik **"Inloggen met Microsoft"**
3. Log in met je werk/school account
4. Kies de OneDrive-map waar bonnen naartoe moeten
5. Klaar — maak je eerste foto!

---

## Bestandsnamen
Foto's krijgen automatisch een naam op basis van datum en tijd:
`bon_20241215_143022.jpg` = 15 december 2024, 14:30:22

---

## Problemen?

**Camera doet het niet**
→ Controleer of Safari/Chrome toestemming heeft voor de camera
(Instellingen → Privacy → Camera → zoek de browser)

**Upload mislukt**
→ Je token is verlopen — tik op de instellingen-knop en log opnieuw in

**App verschijnt niet offline**
→ Open de app eerst één keer met internet, daarna werkt hij ook offline (voor de UI — uploaden vereist altijd internet)

---

## Beveiliging
- Je Microsoft token wordt alleen lokaal opgeslagen op jouw telefoon
- Er gaat niets via een tussenpersoon — de app praat rechtstreeks met Microsoft Graph
- Foto's worden nooit ergens anders heen gestuurd
