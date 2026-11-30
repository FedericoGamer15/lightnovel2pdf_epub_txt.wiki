🇪🇸 [Español](Home) · 🇺🇸 [English](Home-EN) · 🇧🇷 [Português](Home-PT) · 🇫🇷 [Français](Home-FR) · 🇩🇪 [Deutsch](Home-DE) · 🇮🇹 [Italiano](Home-IT) · 🇰🇷 [한국어](Home-KO) · 🇯🇵 [日本語](Home-JA) · 🇨🇳 [中文](Home-ZH)

# Guida Rapida — Novel Scraper Pro

## 1. Installazione (30 secondi)

1. Scarica **`novel-scraper-pro-v*.zip`** da [Releases](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/releases/latest/latest) ed **estrailo** in una cartella fissa.
2. Apri la pagina delle estensioni del browser:

| Browser | Indirizzo |
| :--- | :--- |
| **Google Chrome** | `chrome://extensions/` |
| **Brave** | `brave://extensions/` |
| **Microsoft Edge** | `edge://extensions/` |
| **Opera / Opera GX** | `opera://extensions/` |
| **Vivaldi** | `vivaldi://extensions/` |

3. Attiva la **Modalità sviluppatore** (in alto a destra).
4. Clicca su **Carica estensione non pacchettizzata** e seleziona la cartella estratta.

---

## 2. Scaricare un Romanzo (3 passaggi)

1. **Apri il Capitolo 1** (o la copertina) del romanzo.
2. Apri l'estensione e clicca su **Auto-Detect Page** *(o usa **Visual Wizard**)*.
3. Imposta il limite capitoli (`0 = tutti`) e clicca su **Start Download**.

---

## 3. Esportare e Tradurre Offline

- **Lingua originale:** scegli **PDF**, **EPUB** o **TXT** nel popup e clicca su **Download**.
- **Tradotto (100% Offline):**
  1. Clicca su **Translate Offline (Open Studio)**.
  2. Scegli la lingua (`English -> Italiano`), l'intervallo di capitoli, il formato e (opzionale) **Potenza** (`1` predefinito ~50 MB RAM, fino a `30` in parallelo).
  3. Clicca su **Auto-detect names** per proteggere i nomi propri (`Origine = Destinazione`).
  4. Clicca su **Translate & Download**. *(Al primo avvio scarica un pacchetto lingua di ~17 MB, poi funziona 100% offline).*

> **Motore di traduzione (Locale o Cloud):** per impostazione predefinita traduce **100% offline nel browser**. In alternativa puoi scegliere **Cloud: Hugging Face Space**, **Cloud: Modal.com** o **Dual Cloud (HF + Modal)** con server comunitari preconfigurati (o il tuo URL) usando 0 MB di RAM nel browser.

## Il tuo motore gratuito nel cloud (Opzionale)

Lo Studio include già server comunitari preconfigurati, oppure puoi creare il tuo **motore personale gratuito** (0 MB di RAM nel browser) in 2 minuti:

### Opzione A — Hugging Face Space (1 clic, 100% gratis)
1. Crea un account gratuito su [huggingface.co](https://huggingface.co).
2. Apri [srfrederick37/bergamot-space](https://huggingface.co/spaces/srfrederick37/bergamot-space), clicca sul menu **⋮** (in alto a destra) e scegli **Duplicate this Space**.
3. Lascia **ZeroGPU (Free)** -> **Duplicate Space** e attendi ~1 minuto finché appare **Running**.
4. Nello Studio seleziona **Cloud: Hugging Face Space**, incolla il tuo URL (`https://<tuo-utente>-<tuo-space>.hf.space`) e clicca **Testa**.

### Opzione B — Modal.com (3 comandi, auto-scalabile)
1. Crea un account gratuito su [modal.com](https://modal.com) (richiede Python).
2. Scarica [`cloud/modal_app.py`](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/blob/main/cloud/modal_app.py) ed esegui nella cartella del file:
```bash
pip install modal
modal setup
modal deploy modal_app.py
```
3. Copia l'URL `.modal.run` stampato nel terminale, incollalo in **Cloud: Modal.com** e clicca **Testa**.

> **Dual Cloud:** configurando entrambi, scegli **Dual Cloud (HF + Modal)** per tradurre i capitoli in parallelo con failover automatico.

## Motori di download (Massima velocità)

1. **Turbo Indice (Parallelo — Consigliato):**
   - Su un nuovo sito usa una volta l'**Assistente Visivo** (o **Auto-Rileva**) per salvare i selettori.
   - Apri la **pagina principale / indice** della novel e clicca **Auto-Rileva** -> rileva il numero esatto di capitoli e seleziona **Turbo Indice (Parallelo)**.
   - Scegli la concorrenza (**`3x Consigliato`**, fino a `6x`) e avvia il download *(500 capitoli in ~1,5 minuti con backoff automatico anti-Cloudflare `429`)*.
2. **Turbo Fetch (Veloce — Sequenziale):** da usare dal Capitolo 1 se l'indice è impaginato.
3. **Browser (Anti-blocco):** fallback per siti con Cloudflare restrittivo o SPA.

> **Come funzionano indice e modalità parallela:** cliccando **Auto-Rileva** sulla pagina indice/copertina, l'estensione rileva automaticamente tutti i link dei capitoli (invertendo le liste decrescenti in `1 -> N`) e ispeziona il Capitolo 1 se manca il selettore del testo. Se l'indice è diviso su più pagine, usa **Turbo Fetch** dal Capitolo 1.
> **Eliminare solo i capitoli:** dentro **Capitoli Salvati**, il pulsante **`✕`** in alto a destra svuota solo i capitoli mantenendo metadati e configurazione.
