🇪🇸 [Español](Home) · 🇺🇸 [English](Home-EN) · 🇧🇷 [Português](Home-PT) · 🇫🇷 [Français](Home-FR) · 🇩🇪 [Deutsch](Home-DE) · 🇮🇹 [Italiano](Home-IT) · 🇰🇷 [한국어](Home-KO) · 🇯🇵 [日本語](Home-JA) · 🇨🇳 [中文](Home-ZH)

# Kurzanleitung — Novel Scraper Pro

## 1. Installation (30 Sekunden)

1. Lade **`novel-scraper-pro-v*.zip`** unter [Releases](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/releases/latest/latest) herunter und **entpacke** das Archiv in einen festen Ordner.
2. Öffne die Erweiterungsseite deines Browsers:

| Browser | Adresse |
| :--- | :--- |
| **Google Chrome** | `chrome://extensions/` |
| **Brave** | `brave://extensions/` |
| **Microsoft Edge** | `edge://extensions/` |
| **Opera / Opera GX** | `opera://extensions/` |
| **Vivaldi** | `vivaldi://extensions/` |

3. Aktiviere den **Entwicklermodus** (oben rechts).
4. Klicke auf **Entpackte Erweiterung laden** und wähle den entpackten Ordner aus.

---

## 2. Novel herunterladen (3 Schritte)

1. **Öffne Kapitel 1** (oder die Startseite) der Novel.
2. Öffne die Erweiterung und klicke auf **Auto-Detect Page** *(oder **Visual Wizard**)*.
3. Kapitellimit setzen (`0 = alle`) und **Start Download** klicken.

---

## 3. Exportieren & Offline übersetzen

- **Originalsprache:** Wähle **PDF**, **EPUB** oder **TXT** im Popup und klicke auf **Download**.
- **Übersetzt (100% Offline):**
  1. Klicke auf **Translate Offline (Open Studio)**.
  2. Wähle Sprache (`English -> Deutsch`), Kapitelbereich, Format und optional **Leistung** (`1` Standard ~50 MB RAM, bis zu `30` parallel).
  3. Klicke auf **Auto-detect names**, um Eigennamen zu schützen (`Quelle = Ziel`).
  4. Klicke auf **Translate & Download**. *(Beim ersten Mal wird einmalig ein ~17-MB-Sprachpaket geladen).*

> **Übersetzungs-Engine (Lokal oder Cloud):** übersetzt standardmäßig **100 % offline im Browser**. Optional kannst du **Cloud: Hugging Face Space**, **Cloud: Modal.com** oder **Dual-Cloud (HF + Modal)** mit vorkonfigurierten Community-Servern (oder eigener URL) ohne Browser-RAM nutzen.

## Eigene kostenlose Cloud-Engine (Optional)

Das Studio enthält bereits vorkonfigurierte Community-Server – oder du startest in 2 Minuten deine **eigene kostenlose Cloud-Engine** (0 MB Browser-RAM):

### Option A — Hugging Face Space (1 Klick, 100 % kostenlos)
1. Erstelle ein kostenloses Konto auf [huggingface.co](https://huggingface.co).
2. Öffne [srfrederick37/bergamot-space](https://huggingface.co/spaces/srfrederick37/bergamot-space), klicke oben rechts auf **⋮** und wähle **Duplicate this Space**.
3. Belasse **ZeroGPU (Free)** -> **Duplicate Space** und warte ~1 Minute, bis **Running** erscheint.
4. Wähle im Studio **Cloud: Hugging Face Space**, füge deine URL (`https://<dein-name>-<dein-space>.hf.space`) ein und klicke auf **Testen**.

### Option B — Modal.com (3 Befehle, automatisch skalierend)
1. Erstelle ein kostenloses Konto auf [modal.com](https://modal.com) (Python erforderlich).
2. Lade [`cloud/modal_app.py`](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/blob/main/cloud/modal_app.py) herunter und führe aus:
```bash
pip install modal
modal setup
modal deploy modal_app.py
```
3. Kopiere die angezeigte `.modal.run`-URL, füge sie unter **Cloud: Modal.com** ein und klicke auf **Testen**.

> **Dual-Cloud:** Wenn du beide einrichtest, wähle **Dual-Cloud (HF + Modal)** für parallele Übersetzung mit automatischem Failover.

## Download-Engines (Maximale Geschwindigkeit)

1. **Turbo Index (Parallel — Empfohlen):**
   - Auf einer neuen Seite einmal **Visueller Assistent** (oder **Auto-Erkennung**) nutzen, um Selektoren zu speichern.
   - Öffne die **Haupt-/Inhaltsverzeichnis-Seite** der Novel und klicke **Auto-Erkennung** -> erkennt alle Kapitel automatisch und wählt **Turbo Index (Parallel)**.
   - Wähle die Parallelität (**`3x Empfohlen`**, bis `6x`) und starte den Download *(500 Kapitel in ~1,5 Min. mit automatischem Anti-Cloudflare-`429`-Backoff)*.
2. **Turbo Fetch (Schnell — Sequenziell):** ab Kapitel 1 nutzen, wenn das Inhaltsverzeichnis paginiert ist.
3. **Browser (Anti-Block):** Fallback für strenge Cloudflare- oder JS-SPA-Seiten.

> **So funktionieren Index-Erkennung & Parallel-Modus:** Ein Klick auf **Auto-Erkennung** auf der Übersichtsseite erkennt automatisch alle Kapitellinks (kehrt absteigende Listen auf `1 -> N` um) und prüft Kapitel 1, falls der Text-Selektor fehlt. Bei mehrseitigen Inhaltsverzeichnissen nutze **Turbo Fetch** ab Kapitel 1.
> **Nur Kapitel löschen:** Im Bereich **Gespeicherte Kapitel** löscht der **`✕`**-Button oben rechts nur die Kapitel, während Metadaten und Einstellungen erhalten bleiben.
