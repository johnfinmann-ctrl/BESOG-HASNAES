# Besøg Hasnæs

Digital gæsteguide (PWA) til besøgende og turister i Hasnæs. Separat, offentligt
projekt – uafhængigt af Hasnæs Vejlaug-appen. Ingen login, ingen foreningsinfo.

Foreslået GitHub repo: `Besog-Hasnaes`
Foreslået URL (GitHub Pages): `https://johnfinmann-ctrl.github.io/Besog-Hasnaes/`

---

## Status – hvad er leveret nu (fase 1–3 af planen)

- ✅ Frontend-skelet: forside, hero, sprogvalg, bundmenu (Hjem / Kort / Natur / Praktisk / Hjælp)
- ✅ Alle undersider fra specifikationen: Kort, Strand, Natur, Gåture, Cykling,
  Parkering, Hund, Affald, Bål/grill/brand, Trafik, Nødhjælp, Oplevelser i nærheden
- ✅ 6 sprog (DA/EN/DE/NL/NO/SV) – dansk er kildesprog, de øvrige 5 er
  **AI-oversatte udkast** og bør læses igennem af en dansktalende + evt.
  modersmålstjek, før appen går officielt i drift
- ✅ Sprog vælges automatisk ud fra browserens sprog ved første besøg, og kan
  altid skiftes manuelt (gemmes i `localStorage`)
- ✅ PWA: `manifest.json`, `sw.js` (offline-first), ikoner (192/512/apple-touch)
- ✅ Trafikbudskab ("Kør langsomt – 15 km/t") vist fremtrædende på forsiden
- ✅ Nødhjælpsside med 112 og valgfri GPS-position via browserens geolocation

## Ikke leveret endnu (kommende faser)

- ⏳ **Supabase-integration** (fase 5): al tekst ligger p.t. i `content.js`.
  Strukturen er bevidst nøgle/værdi pr. sprog, så den senere kan hentes fra
  en `translations`-tabel uden at ændre resten af appen.
- ⏳ **Admin-CMS** (fase 6): ingen redigeringsflade endnu. Indtil da rettes
  tekst, links og kortpunkter direkte i `content.js` / `index.html`.
- ⏳ **Rigtige billeder fra Hasnæs**: hero og kort bruger p.t. en tegnet
  SVG-illustration (kystmotiv) i stedet for fotos, da jeg ikke har adgang til
  jeres egne billeder. Skift dem ind, når I har dem.
- ⏳ **Gåture/cykelruter**: kun ét eksempel ("Kystruten") er indsat som
  placeholder. Rigtige ruter, distancer og kort mangler.
- ⏳ **Officielle kilder/regler** (hund, strand, bål): bevidst IKKE
  hardcodet, da de kan ændre sig. Der er sat plads af med noter i appen.
- ⏳ **Kortpunkter** (indkørsel, stier, udsigtspunkter): kun links til Google
  Maps/Apple Maps søgning på "Hasnæs" – ingen præcise pins endnu.

## Filstruktur

```
Besog-Hasnaes/
├── index.html        Hele appen: struktur, styling, SPA-navigation
├── content.js         Alt tekstindhold, ét objekt pr. sprog (da/en/de/nl/no/sv)
├── manifest.json      PWA-manifest
├── sw.js              Service worker (offline-first cache)
├── icon-192.png
├── icon-512.png
├── apple-touch-icon.png
├── favicon-48.png
└── README.md
```

## Sådan retter du tekst

Åbn `content.js`. Hvert sprog er ét objekt (`da: {...}`, `en: {...}` osv.)
med samme nøgler. Ret værdien – ikke nøglen (nøglen bruges af appen til at
finde teksten). Eksempel:

```js
mapHeading: "Kort over Hasnæs",
```

## Installation / test lokalt

Ingen build-trin nødvendigt. Åbn `index.html` i en browser, eller kør en
simpel lokal server (så service worker og manifest virker korrekt):

```bash
npx serve .
# eller
python3 -m http.server 8080
```

## GitHub Pages-klargøring

1. Opret nyt repo `Besog-Hasnaes` på GitHub
2. Upload alle filer i denne mappe til roden af repoet
3. Gå til **Settings → Pages**
4. Vælg **Deploy from a branch**, branch `main`, mappe `/ (root)`
5. Appen er herefter tilgængelig på
   `https://<dit-brugernavn>.github.io/Besog-Hasnaes/`
6. Brug denne URL direkte i QR-koden på det fysiske skilt

## QA-tjekliste (foreløbig)

- [ ] Testet i Safari på iPhone (adresselinje, safe-area, "Føj til hjemmeskærm")
- [ ] Testet i Chrome på Android ("Installer app")
- [ ] Sprogskift testet på alle 6 sprog
- [ ] GPS-knap testet med tilladt/afvist placering
- [ ] Offline-test: åbn appen, slå wifi/mobildata fra, genindlæs
- [ ] Alle links til Google Maps / Apple Maps åbner korrekt
- [ ] Oversættelser gennemlæst af dansk-/modersmålstalende

## Kontakt

Udviklet af Nordic Operations.
