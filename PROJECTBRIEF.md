# Nota — Projectbrief

## Wat is Nota?
Nota is een Progressive Web App (PWA) waarmee je met je telefoon een foto van een bon/factuur maakt, die vervolgens automatisch wordt geüpload naar de SharePoint documentbibliotheek van Hondsrug Finance. De app is bedoeld voor zakelijk gebruik binnen Hondsrug Finance.

**Tagline:** "Van bon naar boekhouding, in één klik."

---

## Technische stack
- **Pure HTML/CSS/JS** — geen framework, één enkel bestand (`index.html`)
- **jsPDF** (via CDN) — samenvoegen van meerdere scans tot één PDF
- **Microsoft Graph API** — voor de SharePoint upload (`/drives/{driveId}/root:/path:/content`)
- **Azure AD OAuth 2.0 + PKCE** — Authorization Code flow met Proof Key for Code Exchange
- **Token refresh** — automatische tokenvernieuwing via refresh tokens
- **PWA** — service worker (`sw.js`) + manifest (`manifest.json`) voor installatie op homescreen

---

## Bestandsstructuur
```
/
├── index.html             ← De volledige app (HTML + CSS + JS in één bestand)
├── manifest.json          ← PWA manifest (naam, icoon, kleuren)
├── sw.js                  ← Service worker (network-first met offline fallback)
├── icon.svg               ← Bronbestand app-icoon (vector)
├── icon-192.png           ← App-icoon 192×192 (PWA manifest + Android)
├── icon-512.png           ← App-icoon 512×512 (PWA manifest + splash)
├── nota_app_icon.svg      ← Origineel icoon-ontwerp met voorbeelden
├── PROJECTBRIEF.md        ← Dit bestand
└── INSTALLATIEGIDS.md     ← Installatiehandleiding
```

---

## Hosting
- **GitHub repository:** `https://github.com/HondsrugFinance/Nota`
- **Live URL:** `https://hondsrugfinance.github.io/Nota/`
- **Gehost via:** GitHub Pages (branch: main, map: root)
- **Lokale map:** `C:\Users\alex\Hondsrug Finance\Hondsrug Finance - Documenten\Accountant\Nota scanner`

---

## Azure / Microsoft configuratie

| Gegeven | Waarde |
|---|---|
| App naam | Nota |
| Client ID | `7342f2ca-c22d-4d7f-8bea-90311c1c07ae` |
| Tenant ID | `27aea6a0-c96e-48ba-972b-8fa1e8cece7e` |
| Tenant | Hondsrug Finance |
| Redirect URI 1 | `https://hondsrugfinance.github.io/Nota/` |
| Redirect URI 2 | `https://hondsrugfinance.github.io/Nota/index.html` |
| Redirect URI type | Single-page application (SPA) |
| API machtigingen | `Files.ReadWrite.All`, `Sites.Read.All`, `User.Read`, `offline_access` |
| Allow public client flows | Ja (nodig voor PKCE zonder client secret) |
| Auth flow | Authorization Code + PKCE (niet implicit) |

---

## SharePoint configuratie

| Gegeven | Waarde |
|---|---|
| SharePoint domein | `hondsrugfinance275.sharepoint.com` |
| Site pad | `/sites/HondsrugFinance` |
| Document bibliotheek | "Documenten" (synct als "Hondsrug Finance - Documenten") |
| Upload map | `Accountant/Facturen` (standaard, instelbaar in de app) |
| Lokaal sync pad | `C:\Users\alex\Hondsrug Finance\Hondsrug Finance - Documenten\` |

De app ontdekt de SharePoint drive automatisch via:
1. `GET /sites/hondsrugfinance275.sharepoint.com:/sites/HondsrugFinance` → site ID
2. `GET /sites/{siteId}/drives` → zoekt "Documenten" bibliotheek → drive ID
3. `PUT /drives/{driveId}/root:/Accountant/Facturen/{bestandsnaam}:/content` → upload

---

## Design system
De app volgt het Hondsrug Finance design system met deze tokens:

| Token | Waarde | Gebruik |
|---|---|---|
| `--primary` | `#2E5644` | Hondsrug groen — knoppen, accenten |
| `--primary-fg` | `#FFFFFF` | Tekst op groene knoppen |
| `--secondary` | `#2B1E39` | Donker paars — camera overlay |
| `--bg` | `#FBF9ED` | Warme crème achtergrond |
| `--fg` | `#2B1E39` | Standaard tekstkleur |
| `--card` | `#FEFDF8` | Lichte crème voor kaarten |
| `--muted` | `#EDE8D5` | Gedempte achtergronden |
| `--muted-fg` | `#6B5A7A` | Subtekst |
| `--accent-light` | `#DEF0E8` | Licht groen accent |
| `--border` | `#E3DCC8` | Randen |
| `--destructive` | `#EF4444` | Foutmeldingen (toast) |

**Fonts:** DM Sans (body) + DM Mono (labels, badges, bestandsnamen)

---

## App-schermen
De app heeft 6 schermen die via CSS transitions wisselen (geen routing):

1. **`#screen-login`** — Microsoft login knop + handmatige invoer (map-pad + token)
2. **`#screen-setup`** — Kies SharePoint-map (3 presets + vrij tekstveld)
3. **`#screen-camera`** — Live camerabeeld met sluiterknop, bijsnijkader en paginateller in de badge
4. **`#screen-preview`** — Bijgesneden foto bekijken met thumbnail-strip en knoppen "Opnieuw", "+ Pagina" en "Opslaan"
5. **`#screen-uploading`** — Laadspinner tijdens upload
6. **`#screen-success`** — Bevestiging met bestandsnaam en pad

---

## Hoe de app werkt (flow)
```
Gebruiker opent app → klik "Inloggen met Microsoft"
    ↓
PKCE: code_verifier + code_challenge worden gegenereerd
    ↓
Redirect naar Azure AD login (response_type=code)
    ↓
Gebruiker logt in → Azure stuurt authorization code terug als query parameter
    ↓
App wisselt code + code_verifier in voor access_token + refresh_token
    ↓
Tokens worden opgeslagen in localStorage
    ↓
SharePoint drive wordt automatisch ontdekt (/sites/.../drives)
    ↓
Gebruiker kiest map (eenmalig, opgeslagen in localStorage)
    ↓
Camera opent automatisch (met bijsnijkader)
    ↓
Gebruiker maakt foto → foto wordt bijgesneden op het kader → preview
    ↓
Optioneel: "+ Pagina" → volgende pagina scannen (max 10 pagina's)
    ↓
"Opslaan" → 1 pagina: JPEG | meerdere pagina's: samengevoegd tot PDF (jsPDF)
    ↓
PUT request naar Microsoft Graph API
    ↓
Scan staat in SharePoint onder: Documenten/Accountant/Facturen/bon_YYYYMMDD_HHMMSS.jpg (of .pdf)
```

### Bijsnijkader
Op het camerascherm staat een vast rechthoekig kader (marges: 5% links/rechts, 12% boven/onder) met hoekmarkeringen en een donkere halftransparante overlay (~40%) buiten het kader. Bij het maken van de foto worden de schermcoördinaten van het kader teruggerekend naar videopixels (rekening houdend met `object-fit: cover`) en wordt de foto via de Canvas API exact op het kader bijgesneden. De preview toont altijd de bijgesneden versie.

### Meerdere pagina's & PDF
- Na elke foto kan de gebruiker kiezen: **Opnieuw** (huidige pagina vervangen), **+ Pagina** (volgende pagina scannen) of **Opslaan**
- Alle pagina's staan als thumbnails op het preview-scherm; aantikken toont die pagina, via de ✕ knop kan een pagina worden verwijderd
- De actieve pagina krijgt een groene rand (`--primary`)
- Maximum 10 pagina's per scan
- Bij "Opslaan" met meerdere pagina's worden alle scans via **jsPDF** samengevoegd tot één PDF (A4-breedte, hoogte naar verhouding) en als `application/pdf` geüpload
- Bij één pagina blijft het een JPEG
- Na een succesvolle upload wordt de pagina-lijst geleegd

### Token refresh
- Bij app-start: als token verlopen is, wordt automatisch een nieuw token opgehaald via de refresh token
- Bij upload: als een 401 terugkomt, wordt het token ververst en de upload opnieuw geprobeerd
- Als refresh ook faalt: gebruiker wordt teruggestuurd naar login

---

## Bestandsnaamgeving
Scans krijgen automatisch een naam op basis van datum en tijd (van de eerste pagina):
- Eén pagina: `bon_20241215_143022.jpg` = 15 december 2024 om 14:30:22
- Meerdere pagina's: `bon_20241215_143022.pdf` (alle pagina's in één PDF)

---

## localStorage keys
| Key | Inhoud |
|---|---|
| `bon_token` | Microsoft access token |
| `bon_refresh_token` | Microsoft refresh token |
| `bon_expires_at` | Token vervaldatum (Unix timestamp ms) |
| `bon_folder` | Gekozen map (bijv. `Accountant/Facturen`) |
| `bon_drive_id` | SharePoint drive ID (automatisch ontdekt) |
| `bon_drive_name` | SharePoint drive naam (bijv. "Documenten") |
| `pkce_verifier` | PKCE code verifier (tijdelijk, tijdens login) |

---

## Service worker strategie
De service worker (`sw.js`) gebruikt een **network-first** strategie:
- Altijd eerst de nieuwste versie ophalen van het netwerk
- Bij netwerk-fout: fallback naar cached versie
- Cache wordt automatisch bijgewerkt bij elke succesvolle fetch
- Cache versie wordt handmatig gebumpt bij updates (huidig: `bonscan-v9`)

---

## Bekende beperkingen
- **Alleen Safari op iPhone** — Chrome op iOS ondersteunt geen PWA-installatie op homescreen
- **Android niet getest** — werkt theoretisch via Chrome
- **Eén tenant** — de app werkt alleen voor Hondsrug Finance accounts (single-tenant)
- **Foto-kwaliteit** — JPEG op 92% kwaliteit, max resolutie afhankelijk van camera
- **PDF vereist internet bij eerste gebruik** — jsPDF wordt via CDN geladen (daarna gecachet door de service worker)

---

## Mappresets in de app
De folder picker (`#screen-setup`) biedt drie vooringestelde mappen:

1. `Accountant/Facturen` (standaard geselecteerd)
2. `Accountant/Bonnen`
3. `Accountant`

Plus een vrij tekstveld voor een eigen pad. Het pad is relatief aan de root van de "Documenten" bibliotheek in SharePoint.
