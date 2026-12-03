**🇮🇹 Italiano** | [🇬🇧 English](README.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ MenuFoto

![MenuFoto: snap a menu, compare dish prices](docs/screenshot-menufoto-it.png)

![MenuFoto demo: snap, extract, save, step by step](docs/demo-menufoto-it.gif)

Web app, il tuo **scanner di menu locale**: fotografa i menu dei ristoranti, estrai piatti con prezzi e categorie, vedi medie e piatto più economico, cerca un piatto per scoprire dove costa meno. Tutto resta sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzionalità

- 📸 Fotografa il menu + incolla il testo, estrazione automatica piatti/prezzi (12,50 €, € 8, EUR)
- 🍝 Categorie automatiche (antipasti, primi, secondi, pizze, contorni, dolci, bevande), 8 gruppi
- 📊 Prezzo medio, piatto più economico, grafico a barre per categoria, storico menu
- 🔍 Ricerca piatto tra i menu, dal più economico, export CSV/TXT, 100% offline, 🌐 5 lingue interfaccia

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-MenuFoto.git
cd BoduareLabs-NEW-MenuFoto
```

1. Apri `index.html` (oppure `python3 server.py`).
2. + Nuovo: fotografa il menu, incolla il testo, premi Estrai piatti, controlla, Salva.
3. Cerca un piatto per vedere dove costa meno.

## Privacy

Tutto resta sul tuo dispositivo (localStorage).

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Scritto per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, ultimo macOS ufficiale per questa macchina. Catalina resta supportato: sotto note extra per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le basi; microfono e dettatura meglio su Chrome). Tutto gira in locale: apri `index.html` o lancia `python3 server.py 808X`, poi http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
