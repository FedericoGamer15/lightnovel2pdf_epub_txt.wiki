🇪🇸 [Español](Home) · 🇺🇸 [English](Home-EN) · 🇧🇷 [Português](Home-PT) · 🇫🇷 [Français](Home-FR) · 🇩🇪 [Deutsch](Home-DE) · 🇮🇹 [Italiano](Home-IT) · 🇰🇷 [한국어](Home-KO) · 🇯🇵 [日本語](Home-JA) · 🇨🇳 [中文](Home-ZH)

# Guide Rapide — Novel Scraper Pro

## 1. Installation (30 secondes)

1. Téléchargez **`novel-scraper-pro-v*.zip`** depuis [Releases](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/releases/latest/latest) et **décompressez-le** dans un dossier fixe.
2. Ouvrez la page des extensions de votre navigateur :

| Navigateur | Adresse |
| :--- | :--- |
| **Google Chrome** | `chrome://extensions/` |
| **Brave** | `brave://extensions/` |
| **Microsoft Edge** | `edge://extensions/` |
| **Opera / Opera GX** | `opera://extensions/` |
| **Vivaldi** | `vivaldi://extensions/` |

3. Activez le **Mode développeur** (en haut à droite).
4. Cliquez sur **Charger l'extension non empaquetée** et sélectionnez le dossier extrait.

---

## 2. Télécharger un Roman (3 étapes)

1. **Ouvrez le Chapitre 1** (ou la page principale) du roman.
2. Ouvrez l'extension et cliquez sur **Auto-Detect Page** *(ou utilisez **Visual Wizard**)*.
3. Indiquez la limite de chapitres (`0 = tous`) et cliquez sur **Start Download**.

---

## 3. Exporter & Traduire Hors-Ligne

- **Langue d'origine :** choisissez **PDF**, **EPUB** ou **TXT** dans le popup et cliquez sur **Download**.
- **Traduit (100% Hors-Ligne) :**
  1. Cliquez sur **Translate Offline (Open Studio)**.
  2. Choisissez la langue (`English -> Français`), la plage de chapitres, le format et (optionnel) **Puissance** (`1` par défaut ~50 Mo RAM, jusqu’à `30` en parallèle).
  3. Cliquez sur **Auto-detect names** pour protéger les noms propres (`Source = Cible`).
  4. Cliquez sur **Translate & Download**. *(Premier lancement : téléchargement unique de ~17 Mo, puis 100% hors-ligne).*

> **Moteur de traduction (Local ou Cloud) :** traduit **100 % hors ligne dans votre navigateur** par défaut. Vous pouvez aussi choisir **Cloud : Hugging Face Space**, **Cloud : Modal.com** ou **Double Cloud (HF + Modal)** avec des serveurs communautaires préconfigurés (ou votre propre URL) sans utiliser la RAM du navigateur.

## Votre propre moteur gratuit dans le cloud (Optionnel)

Le Studio inclut déjà des serveurs communautaires préconfigurés, ou vous pouvez déployer votre **propre moteur personnel gratuit** (0 Mo de RAM dans le navigateur) en 2 minutes :

### Option A — Hugging Face Space (1 clic, 100 % gratuit)
1. Créez un compte gratuit sur [huggingface.co](https://huggingface.co).
2. Ouvrez [srfrederick37/bergamot-space](https://huggingface.co/spaces/srfrederick37/bergamot-space), cliquez sur le menu **⋮** (en haut à droite) puis sur **Duplicate this Space**.
3. Gardez **ZeroGPU (Free)** -> **Duplicate Space** et attendez ~1 minute que le statut affiche **Running**.
4. Dans le Studio, choisissez **Cloud : Hugging Face Space**, collez votre URL (`https://<votre-compte>-<votre-space>.hf.space`) et cliquez sur **Tester**.

### Option B — Modal.com (3 commandes, auto-scalable)
1. Créez un compte gratuit sur [modal.com](https://modal.com) (Python requis).
2. Téléchargez [`cloud/modal_app.py`](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/blob/main/cloud/modal_app.py) et exécutez :
```bash
pip install modal
modal setup
modal deploy modal_app.py
```
3. Copiez l'URL `.modal.run` affichée, collez-la dans **Cloud : Modal.com** et cliquez sur **Tester**.

> **Double Cloud :** avec les deux URLs, choisissez **Double Cloud (HF + Modal)** pour traduire en parallèle avec bascule automatique.

## Moteurs de téléchargement (Vitesse maximale)

1. **Turbo Index (Parallèle — Recommandé) :**
   - Sur un nouveau site, utilisez l'**Assistant Visuel** (ou **Auto-Détecter**) une fois pour enregistrer les sélecteurs.
   - Ouvrez la **page sommaire / accueil** du roman et cliquez sur **Auto-Détecter** -> l'extension détecte le nombre exact de chapitres et sélectionne **Turbo Index (Parallèle)**.
   - Choisissez la concurrence (**`3x Recommandé`**, jusqu'à `6x`) et lancez **Démarrer** *(500 chapitres en ~1,5 min avec backoff anti-Cloudflare `429` automatique)*.
2. **Turbo Fetch (Rapide — Séquentiel) :** à utiliser depuis le Chapitre 1 si le sommaire est paginé.
3. **Navigateur (Anti-blocage) :** repli pour les sites Cloudflare stricts ou SPA.

> **Fonctionnement de l'index et du mode parallèle :** cliquer sur **Auto-Détecter** sur la page sommaire détecte automatiquement la liste des chapitres (en inversant l'ordre décroissant vers `1 -> N`) et inspecte le Chapitre 1 si le sélecteur de texte manque. Si le sommaire est paginé sur plusieurs pages, utilisez **Turbo Fetch** depuis le Chapitre 1.
> **Effacer uniquement les chapitres :** dans **Chapitres enregistrés**, le bouton **`✕`** en haut à droite vide uniquement les chapitres en conservant les métadonnées et réglages.
