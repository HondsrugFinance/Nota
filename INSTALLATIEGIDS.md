# Nota — Installatiegids

## Wat je nodig hebt
- Een Microsoft 365 account van Hondsrug Finance
- Een iPhone met Safari (of Android met Chrome)
- Toegang tot Azure Portal (portal.azure.com) als admin

---

## De app is al live

De app draait op GitHub Pages:
**`https://hondsrugfinance.github.io/Nota/`**

De broncode staat in:
**`https://github.com/HondsrugFinance/Nota`**

---

## Azure App Registratie

De app "Nota" is al geconfigureerd in Azure. Mocht je het opnieuw moeten instellen:

### Redirect URIs (type: Single-page application)
- `https://hondsrugfinance.github.io/Nota/`
- `https://hondsrugfinance.github.io/Nota/index.html`

### API machtigingen (gedelegeerd, met admin consent)
| Machtiging | Doel |
|---|---|
| `Files.ReadWrite.All` | Bestanden uploaden naar SharePoint |
| `Sites.Read.All` | SharePoint site en drive ontdekken |
| `User.Read` | Gebruikersprofiel lezen (standaard) |
| `offline_access` | Refresh tokens voor langere sessies |

### Overige instellingen
- **Allow public client flows:** Ja (Authentication > Advanced settings)
- **Supported account types:** Single tenant (alleen Hondsrug Finance)

---

## App op je telefoon zetten

### iPhone (Safari)
1. Open Safari en ga naar `https://hondsrugfinance.github.io/Nota/`
2. Tik op het **Deel-icoontje** (vierkantje met pijltje omhoog)
3. Scroll naar beneden → **"Zet op beginscherm"**
4. Naam: "Nota" → "Voeg toe"
5. Het groene bon-icoontje verschijnt op je homescreen

### Android (Chrome)
1. Open Chrome en ga naar de URL
2. Tik op de **drie puntjes** (rechtsboven)
3. Tik **"Toevoegen aan startscherm"**
4. Bevestig → icoontje verschijnt

---

## Eerste keer gebruiken

1. Open Nota via je homescreen
2. Tik **"Inloggen met Microsoft"**
3. Log in met je Hondsrug Finance account (alex@hondsrugfinance.nl)
4. Kies de map waar bonnen/facturen naartoe moeten (standaard: `Accountant/Facturen`)
5. Klaar — maak je eerste foto!

---

## Code aanpassen

De hele app zit in één bestand: `index.html`. Om wijzigingen door te voeren:

1. Open de map in VS Code: `C:\Users\alex\Hondsrug Finance\Hondsrug Finance - Documenten\Accountant\Nota scanner`
2. Bewerk `index.html` (CSS: regel 14-531, HTML: 533-686, JavaScript: 687-einde)
3. Commit en push naar GitHub:
   ```
   git add index.html
   git commit -m "beschrijving van wijziging"
   git push
   ```
4. GitHub Pages update automatisch (~1 minuut)
5. Op je telefoon: sluit de app en open opnieuw (network-first service worker haalt nieuwste versie op)

### Service worker bijwerken
Als je `sw.js` aanpast, bump de cache versie (bijv. `bonscan-v8` → `bonscan-v9`) zodat de oude cache wordt gewist.

---

## Problemen oplossen

**Login werkt niet**
→ Controleer of de redirect URI in Azure Portal overeenkomt met de URL in de browser.
→ Er zijn twee URIs nodig: eentje met `/Nota/` en eentje met `/Nota/index.html`.

**"SharePoint site niet bereikbaar"**
→ Controleer of `Sites.Read.All` machtiging is toegevoegd en admin consent is verleend.

**"Sessie verlopen, log opnieuw in"**
→ De refresh token is verlopen (na langere inactiviteit). Log opnieuw in.

**Camera doet het niet**
→ Controleer of Safari/Chrome toestemming heeft voor de camera.
→ Instellingen > Privacy > Camera > zoek de browser.

**Foto upload mislukt**
→ Check internetverbinding. De app probeert automatisch het token te vernieuwen bij een 401-fout.

**App toont oude versie**
→ Verwijder de app van homescreen, wis Safari websitedata, en voeg opnieuw toe.

---

## Beveiliging
- Microsoft tokens worden alleen lokaal opgeslagen op het apparaat (localStorage)
- Geen server-side tussenlaag — de app communiceert rechtstreeks met Microsoft Graph API
- PKCE beschermt de auth flow tegen code interception
- Foto's worden alleen naar de eigen SharePoint omgeving gestuurd
- De app is single-tenant: alleen Hondsrug Finance accounts kunnen inloggen
