**🇪🇸 Español** | [🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ MenuFoto

![MenuFoto: snap a menu, compare dish prices](docs/screenshot-menufoto-es.png)

![MenuFoto demo: snap, extract, save, step by step](docs/demo-menufoto-es.gif)

Web app, tu **escáner local de menús**: fotografía menús de restaurantes, extrae platos con precios y categorías, ve promedios y el plato más barato, busca un plato para descubrir dónde cuesta menos. Todo queda en tu dispositivo. Funciona en **Mac, PC, iOS y Android**. ★ BoduareLabs ©.

## Funciones

- 📸 Fotografía el menú + pega el texto, extracción automática de platos/precios (12,50 €, € 8, EUR)
- 🍝 Categorías automáticas (entrantes, primeros, segundos, pizzas, guarniciones, postres, bebidas), 8 grupos
- 📊 Precio medio, plato más barato, gráfico de barras por categoría, historial de menús
- 🔍 Búsqueda de platos entre menús, del más barato, exportar CSV/TXT, 100% sin conexión, 🌐 5 idiomas

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-MenuFoto.git
cd BoduareLabs-NEW-MenuFoto
```

1. Abre `index.html` (o `python3 server.py`).
2. + Nuevo: fotografía el menú, pega el texto, pulsa Extraer platos, revisa, Guarda.
3. Busca un plato para ver dónde cuesta menos.

## Privacidad

Todo queda en tu dispositivo (localStorage). La documentación interna está en italiano.

## Monterey en Mac Pro 2013 (Trashcan): CONSEJOS y SOLUCIONES

Escrito para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, último macOS oficial para esta máquina. Catalina sigue soportado: abajo notas extra para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 sirve para lo básico; micrófono y dictado mejor en Chrome). Todo corre en local: abre `index.html` o ejecuta `python3 server.py 808X`, luego http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y sin conexión**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página sin conexión. Sin cuenta, sin nube.
- **SOLUCIÓN puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
