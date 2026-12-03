**🇫🇷 Français** | [🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇩🇪 Deutsch](README.de.md)

# ★ MenuFoto

![MenuFoto: snap a menu, compare dish prices](docs/screenshot-menufoto-fr.png)

![MenuFoto demo: snap, extract, save, step by step](docs/demo-menufoto-fr.gif)

Web app, votre **scanner local de menus** : photographiez les menus des restaurants, extrayez plats avec prix et catégories, voyez moyennes et plat le moins cher, cherchez un plat pour découvrir où il coûte moins. Tout reste sur votre appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctionnalités

- 📸 Photographiez le menu + collez le texte, extraction auto plats/prix (12,50 €, € 8, EUR)
- 🍝 Catégories auto (entrées, pâtes & riz, plats, pizzas, accompagnements, desserts, boissons), 8 groupes
- 📊 Prix moyen, plat le moins cher, graphique à barres par catégorie, historique des menus
- 🔍 Recherche de plat entre menus, du moins cher, export CSV/TXT, 100% hors-ligne, 🌐 5 langues

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-MenuFoto.git
cd BoduareLabs-NEW-MenuFoto
```

1. Ouvrez `index.html` (ou `python3 server.py`).
2. + Nouveau : photographiez le menu, collez le texte, touchez Extraire les plats, vérifiez, Enregistrez.
3. Cherchez un plat pour voir où il coûte moins.

## Confidentialité

Tout reste sur votre appareil (localStorage). La doc interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : CONSEILS et ASTUCES

Écrit pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous notes extra pour Monterey.

- **Navigateur** : sur Monterey utilisez Chrome ou Firefox à jour (Safari 16 suffit pour les bases ; micro et dictée au mieux sur Chrome). Tout tourne en local : ouvrez `index.html` ou lancez `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : accordez-le au navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'écran d'accueil ; sur Mac/PC fonctionne comme page hors-ligne. Sans compte, sans cloud.
- **ASTUCE ports** : si le port est occupé changez-le (`python3 server.py 8085`) ou quittez l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
