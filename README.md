# Závod autíček

Kreslený 3D závod autíček pro malé děti. Běží v prohlížeči, na iPadu i offline.

**Hrát:** https://undycz.github.io/auticka/

## Na iPadu jako aplikace
1. Otevři odkaz výše v Safari.
2. Klepni na **Sdílet** → **Přidat na plochu**.
3. Na ploše se objeví ikona Autíčka. Hra se pak spouští přes celou obrazovku a funguje i bez internetu.

Zatáčet jde tlačítky, klepnutím na levou/pravou půlku obrazovky, nebo **nakláněním iPadu**
(v menu zvol *Ovládání → Náklon*, Safari se jednou zeptá na povolení).

## Co ve hře je
- 3 tratě: Louka, Zima, Pláž (tunel, most, skokánky, zvířátka u cesty)
- hvězdičky a dárkové krabice: turbo, magnet, skok, bublina
- rychlost Šnek nebo Raketa
- odemykání aut za poháry: Policie (1), Hasiči (3), Traktor (6), ukládá se v zařízení
- stupně vítězů s ohňostrojem, hudba pro každou trať

## Soubory
- `index.html` – celá hra
- `three.min.js` – knihovna three.js r128 (MIT, `three-LICENSE.txt`)
- `fonts/` – písmo Baloo 2 (SIL OFL, `fonts/OFL.txt`)
- `sw.js`, `manifest.json`, ikony – instalace na plochu a hraní offline.
  Po změně hry zvyš verzi `CACHE` v `sw.js`, ať si iPad stáhne novou verzi.
