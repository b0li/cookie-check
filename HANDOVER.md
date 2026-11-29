# Cookie-Check – Handover

## Projekt
- **Lokaler Pfad:** `/Users/lakestudio/localhost/claude/apps/cookie-check/`
- **Repo:** https://github.com/b0li/cookie-check
- **Live:** https://b0li.github.io/cookie-check/
- **Stack:** Single `index.html` – Vanilla JS, kein Build-Step, keine Dependencies, kein Backend

---

## Zweck

Analyse der Cookies einer Website: Klassifizierung, Laufzeit, Security-Flags und
DSGVO-/TTDSG-Einwilligungspflicht. Browser-Sicherheit (CORS, gesperrter `Set-Cookie`-Zugriff)
verhindert, dass ein reines Frontend fremde Cookies selbst abruft – deshalb werden die
Cookies auf der Zielseite eingesammelt und hier eingefügt.

---

## Eingabe (3 Formate, Auto-Erkennung)

1. **Console-Snippet (empfohlen)** – oben per Button kopierbar, auf der Zielseite in die
   DevTools-Konsole einfügen. Nutzt `cookieStore.getAll()` inkl. Domain, Laufzeit,
   `Secure`, `SameSite`; Ergebnis liegt dank `copy()` in der Zwischenablage:
   ```js
   copy( JSON.stringify( await ( self.cookieStore?.getAll() ?? document.cookie.split( '; ' ).map( c => { const i = c.indexOf( '=' ); return { name: c.slice( 0, i ), value: c.slice( i + 1 ) }; } ) ), null, 2 ) )
   ```
2. **`document.cookie`-String** – nur Name/Wert, keine Attribute.
3. **`Set-Cookie`-Zeilen** – mit Attributen (Domain, Path, Expires, Max-Age, Secure, HttpOnly, SameSite).

---

## Features

- **Dashboard:** Cookies gesamt · einwilligungspflichtig · notwendig · Security-Warnungen
- **Kategorie-Breakdown:** notwendig / funktional / Statistik / Marketing / unbekannt
- **Pro Cookie:** Kategorie-Badge, Anbieter, Laufzeit (Session / Tage / Monate / Jahre),
  Domain, Flags `Secure` / `HttpOnly` / `SameSite`, Einwilligungs-Status
- **Security-/DSGVO-Warnungen:**
  - `SameSite=None` ohne `Secure` (vom Browser blockiert)
  - Tracking-Cookie mit Laufzeit > 13 Monate (DSGVO-kritisch)
  - fehlendes `SameSite` (Hinweis, Default Lax)
- **Anbieter-Erkennung** per Regex-DB: WordPress, WooCommerce, PHP/Java/ASP.NET-Session,
  Consent-Tools (Borlabs, Real Cookie Banner, Complianz, CookieYes …), Cloudflare, AWS,
  WPML/Polylang, Google Analytics / GA4, Matomo, Hotjar, Microsoft Clarity, Amplitude,
  Jetpack, Meta Pixel, Google Ads/DoubleClick/Google, LinkedIn, YouTube, Bing Ads,
  Pinterest, TikTok, Twitter/X
- **Beispiel laden** – Demo-Datensatz zum Testen

### Grenze
`HttpOnly`-Cookies sind für JavaScript unsichtbar und tauchen im Snippet / `document.cookie`
nicht auf. Vollständiger ist der Export über DevTools → Application → Cookies (als
`Set-Cookie`-Zeilen oder JSON einfügbar).

---

## Design System (LS-CI, identisch zu den anderen Apps)

### CSS Custom Properties
```css
:root {
	--bg: #1a1d23;
	--surface: #22262e;
	--surface-2: #2a2f39;
	--border: #333844;
	--accent: #d4a55a;
	--accent-dim: rgba( 212, 165, 90, 0.15 );
	--green: #6abf69;
	--red: #e06c6c;
	--text: #e8eaf0;
	--text-dim: #8a909e;
	--radius: 10px;
}
```

### Fonts
```html
@import url('https://api.fontshare.com/v2/css?f[]=general-sans@400,500,600,700&display=swap');
```
- **h1:** `General Sans`, 2rem, weight 500, `letter-spacing: -0.01em`, `var(--accent)`, zentriert
- **Body/UI:** `General Sans`, system-ui Fallback
- **Mono (Werte/Cookie-Namen):** `ui-monospace, 'SF Mono', Menlo, Consolas, monospace`

### Komponenten
- **Karten:** `var(--surface)`, 1px `var(--border)`, `var(--radius)`
- **Buttons primär:** `var(--accent)` BG, Text `#1a1d23`
- **Buttons secondary:** `var(--surface-2)`, Hover → Accent-Border
- **Kategorie-Badges & Flags:** Pill (border-radius 999px), ok grün / warn accent / err rot
- **Hintergrund-Muster:** Grid über `body::before` mit radialer Maske
- **Accordions:** `<details class="faq">` – was macht das Tool, Einsammeln, Kategorien & Flags

---

## Code-Style (LS-Standard)

- **Tabs** für Einrückung
- **Spaces inside Parentheses:** `document.querySelector( '.foo' )`
- **Space nach `!`:** `if ( ! el ) return;`
- **Closing Callbacks:** `});` (kein Space vor `}`)
- Leerzeilen zwischen logischen Blöcken, Kommentare auf Englisch
- Vanilla JS, kein Framework, IIFE + `"use strict"`
- Alles in einer `index.html` (inline `<style>` + `<script>`)
- Barrierefreiheit: Skip-Link, `role="status"`, `:focus-visible`

---

## Cookie-Datenbank erweitern

Neue Cookies in das `DB`-Array im `<script>` eintragen (erste passende Regex gewinnt):
```js
{ re: /^cookie_name$/i, cat: "analytics", provider: "Anbieter", desc: "Beschreibung." }
```
`cat`: `necessary` | `functional` | `analytics` | `marketing`. Ohne Treffer → `unknown`
(wird als einwilligungspflichtig behandelt).

---

## Deployment

```bash
# GitHub Pages: main branch, root /
git add index.html
git commit -m "..."
git push
# → live auf https://b0li.github.io/cookie-check/
```
