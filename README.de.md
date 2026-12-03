**🇩🇪 Deutsch** | [🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md)

# ★ MenuFoto

![MenuFoto: snap a menu, compare dish prices](docs/screenshot-menufoto-de.png)

![MenuFoto demo: snap, extract, save, step by step](docs/demo-menufoto-de.gif)

Web-App, dein **lokaler Speisekarten-Scanner**: Karten fotografieren, Gerichte mit Preisen und Kategorien extrahieren, Durchschnitt und billigstes Gericht sehen, Gericht suchen um zu finden wo es am billigsten ist. Alles bleibt auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 📸 Karte fotografieren + Text einfügen, auto Gerichte/Preise-Extraktion (12,50 €, € 8, EUR)
- 🍝 Auto-Kategorien (Vorspeisen, Primi, Hauptgerichte, Pizzen, Beilagen, Desserts, Getränke), 8 Gruppen
- 📊 Ø Preis, billigstes Gericht, Balkendiagramm pro Kategorie, Kartenverlauf
- 🔍 Gerichtssuche über Karten, billigste zuerst, CSV/TXT-Export, 100% offline, 🌐 5 Sprachen

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-MenuFoto.git
cd BoduareLabs-NEW-MenuFoto
```

1. `index.html` öffnen (oder `python3 server.py`).
2. + Neu: Karte fotografieren, Text einfügen, Extrahieren drücken, prüfen, Speichern.
3. Gericht suchen, um zu sehen, wo es am billigsten ist.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage). Interne Docs sind auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Geschrieben für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern Xeon, 64 GB RAM, dual AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für diese Maschine. Catalina wird weiter unterstützt: unten extra Hinweise für Monterey.

- **Browser**: auf Monterey aktuellen Chrome oder Firefox nutzen (Safari 16 reicht für Basics; Mikro und Diktat am besten auf Chrome). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: im Browser freigeben unter Systemeinstellungen → Datenschutz & Sicherheit; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: auf iPhone/Android Teilen → Zum Homebildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: bei belegtem Port wechseln (`python3 server.py 8085`) oder andere App beenden — das Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — Volltext in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
