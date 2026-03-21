# Nota — Projectbrief voor VS Code / Claude Code

## Wat is Nota?
Nota is een Progressive Web App (PWA) waarmee je met je telefoon een foto van een bon maakt, die vervolgens automatisch wordt geüpload naar een specifieke OneDrive-map. De app is bedoeld voor zakelijk gebruik binnen Hondsrug Finance.

**Tagline:** "Van bon naar boekhouding, in één klik."

---

## Technische stack
- **Pure HTML/CSS/JS** — geen framework, één enkel bestand (`index.html`)
- **Microsoft Graph API** — voor de OneDrive upload
- **Azure AD OAuth 2.0** — voor de Microsoft login (implicit flow / token in URL fragment)
- **PWA** — service worker (`sw.js`) + manifest (`manifest.json`) voor installatie op homescreen

---

## Bestandsstructuur
```
/
├── index.html        ← De volledige app (HTML + CSS + JS in één bestand)
├── manifest.json     ← PWA manifest (naam, icoon, kleuren)
├── sw.js             ← Service worker (caching voor offline gebruik)
└── PROJECTBRIEF.md   ← Dit bestand
```

---

## Hosting
- **GitHub repository:** `https://github.com/HondsrugFinance/Nota`
- **Live URL:** `https://hondsrugfinance.github.io/Nota/`
- **Gehost via:** GitHub Pages (branch: main, map: root)

---

## Azure / Microsoft configuratie
| Gegeven | Waarde |
|---|---|
| App naam | Nota |
| Client ID | `7342f2ca-c22d-4d7f-8bea-90311c1c07ae` |
| Tenant ID | `27aea6a0-c96e-48ba-972b-8fa1e8cece7e` |
| Tenant | Hondsrug Finance |
| Redirect URI | `https://hondsrugfinance.github.io/Nota/` |
| Redirect URI type | Single-page application (SPA) |
| API machtigingen | `Files.ReadWrite`, `User.Read` |
| Login endpoint | `https://login.microsoftonline.com/27aea6a0-c96e-48ba-972b-8fa1e8cece7e/oauth2/v2.0/authorize` |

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
2. **`#screen-setup`** — Kies OneDrive-map (3 opties + vrij tekstveld)
3. **`#screen-camera`** — Live camerabeeld met sluiterknop en hoekmarkeringen
4. **`#screen-preview`** — Foto bekijken met "Opnieuw" en "Opslaan in OneDrive"
5. **`#screen-uploading`** — Laadspinner tijdens upload
6. **`#screen-success`** — Bevestiging met bestandsnaam en pad

---

## Hoe de app werkt (flow)
```
Login met Microsoft
    ↓
Azure AD stuurt access_token terug in URL fragment
    ↓
Token wordt opgeslagen in localStorage
    ↓
Gebruiker kiest OneDrive-map (eenmalig, ook opgeslagen in localStorage)
    ↓
Camera opent automatisch
    ↓
Gebruiker maakt foto → preview
    ↓
Bevestigen → PUT request naar Microsoft Graph API
    ↓
Foto staat in OneDrive onder: /[gekozen map]/bon_YYYYMMDD_HHMMSS.jpg
```

---

## Bestandsnaamgeving
Foto's krijgen automatisch een naam op basis van datum en tijd:
`bon_20241215_143022.jpg` = 15 december 2024 om 14:30:22

---

## Waar we gebleven zijn
De app is volledig gebouwd en gehost. De volgende bug moet nog opgelost worden:

### 🐛 Openstaand probleem: tenant-fout bij login
**Foutmelding:**
```
AADSTS50194: Application is not configured as a multi-tenant application.
Usage of the /common endpoint is not supported.
Use a tenant-specific endpoint or configure the application to be multi-tenant.
```

**Oorzaak:** De login-URL gebruikte `/common/` als endpoint, maar de Azure app is geconfigureerd als "Alleen één tenant - Hondsrug Finance".

**Oplossing (al doorgevoerd in lokale code, nog niet gepusht naar GitHub):**
In `index.html` zijn twee regels aangepast:

```javascript
// Oud (fout):
const url = `https://login.microsoftonline.com/common/oauth2/v2.0/authorize`

// Nieuw (correct):
const TENANT_ID = '27aea6a0-c96e-48ba-972b-8fa1e8cece7e';
const url = `https://login.microsoftonline.com/${TENANT_ID}/oauth2/v2.0/authorize`
```

**Actie:** Dit bijgewerkte `index.html` moet nog naar GitHub worden gepusht zodat de live app wordt bijgewerkt.

---

## Volgende stappen
1. ✅ Push de bijgewerkte `index.html` naar GitHub (tenant fix)
2. ✅ Test de Microsoft login op de iPhone
3. ✅ Test een eerste foto maken en uploaden naar OneDrive
4. 🔲 Eventueel: de drie standaard mapopties in `#screen-setup` aanpassen naar de echte OneDrive-mappenstructuur van Hondsrug Finance
5. 🔲 Eventueel: een eigen icoontje (`icon-192.png` en `icon-512.png`) toevoegen aan de repository voor een mooier homescreen-icoontje

---

## Bekende beperkingen
- **Token verloopt** na ~1 uur — gebruiker moet opnieuw inloggen. Token-verversing (refresh token) is nog niet geïmplementeerd.
- **Alleen Safari op iPhone** — Chrome op iOS ondersteunt geen PWA-installatie op homescreen.
- **Geen Android getest** — de app werkt theoretisch ook op Android via Chrome.
