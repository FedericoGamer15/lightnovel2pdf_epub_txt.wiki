🇪🇸 [Español](Home) · 🇺🇸 [English](Home-EN) · 🇧🇷 [Português](Home-PT) · 🇫🇷 [Français](Home-FR) · 🇩🇪 [Deutsch](Home-DE) · 🇮🇹 [Italiano](Home-IT) · 🇰🇷 [한국어](Home-KO) · 🇯🇵 [日本語](Home-JA) · 🇨🇳 [中文](Home-ZH)

# Quick Guide — Novel Scraper Pro

## 1. Installation (30 seconds)

1. Download **`novel-scraper-pro-v*.zip`** from [Releases](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/releases/latest/latest) and **extract it** into a permanent folder.
2. Open your browser's extensions page:

| Browser | URL to open |
| :--- | :--- |
| **Google Chrome** | `chrome://extensions/` |
| **Brave** | `brave://extensions/` |
| **Microsoft Edge** | `edge://extensions/` |
| **Opera / Opera GX** | `opera://extensions/` |
| **Vivaldi** | `vivaldi://extensions/` |

3. Enable **Developer mode** (top right).
4. Click **Load unpacked** and select the extracted folder.
5. *(Optional)* Pin the extension icon to your toolbar.

---

## 2. Download a Novel (3 steps)

1. **Open Chapter 1** (or the novel cover page) in your browser.
2. Open the extension and click **Auto-Detect Page** *(if a site has an unusual layout, use **Visual Wizard**)*.
3. Set an optional chapter limit (`0 = all`) and click **Start Download**.
   - **Turbo Fetch:** fast background scraping (recommended).
   - **Browser Nav:** use only if a site blocks background requests (Cloudflare).

---

## 3. Export & Translate Offline

- **Original language:** pick **PDF**, **EPUB**, or **TXT** right in the popup and click **Download**.
- **Translated (100% Offline, no rate limits):**
  1. Click **Translate Offline (Open Studio)** — opens a dedicated tab that stays active in the background.
  2. Pick the language pair, chapter range, output format, and optional **Power** (`1` default ~50 MB RAM, up to `30` parallel workers for faster translation on multi-core CPUs).
  3. Click **Auto-detect names** to shield character names (`Peter`, `May`, etc.) or add `Source = Target` rules.
  4. Click **Translate & Download**. *(First run downloads a ~17 MB language pack once; afterwards it works 100% offline).*

---

## Quick Troubleshooting

- **Next button not detected:** run **Visual Wizard** and click the "Next Chapter" link directly.
- **Missing cover image:** open *Book Metadata* in the popup and upload any local image.
- **Updated the extension:** click **Reload (↻)** on `chrome://extensions/` and refresh the novel tab (`F5`).

> **Translation Engine (Local or Cloud):** translates **100% offline in your browser** by default. Optionally switch to **Cloud: Hugging Face Space**, **Cloud: Modal.com**, or **Dual Cloud (HF + Modal)** with preconfigured community servers (or your own URL) using 0 MB browser RAM.

## Your Own Free Cloud Translator (Optional)

The Studio already includes preconfigured community servers, or you can deploy your **own personal free engine** (dedicated speed, 0 MB browser RAM) in 2 minutes:

### Option A — Hugging Face Space (1-click, 100% free)
1. Create a free account at [huggingface.co](https://huggingface.co).
2. Open [srfrederick37/bergamot-space](https://huggingface.co/spaces/srfrederick37/bergamot-space), click the **⋮** menu (top-right), and select **Duplicate this Space**.
3. Keep **ZeroGPU (Free)** -> **Duplicate Space** and wait ~1 minute until it shows **Running**.
4. In the Studio, choose **Cloud: Hugging Face Space**, paste your URL (`https://<your-user>-<your-space>.hf.space`), and click **Test connection**.

### Option B — Modal.com (3 commands, auto-scaling)
1. Create a free account at [modal.com](https://modal.com) (requires Python installed).
2. Download [`cloud/modal_app.py`](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/blob/main/cloud/modal_app.py) and run in that folder:
```bash
pip install modal
modal setup
modal deploy modal_app.py
```
3. Copy the `.modal.run` URL printed in the terminal, paste it into **Cloud: Modal.com**, and click **Test connection**.

> **Dual Cloud:** if you set up both, pick **Dual Cloud (Hugging Face + Modal)** to split chapters in parallel with automatic failover.

## Download Engines (Maximum Speed)

1. **Turbo Index (Parallel — Recommended for fastest downloads):**
   - On a new site, run **Visual Wizard** (or **Auto-Detect**) once to save metadata & text selectors.
   - Open the novel's **main / Table of Contents page** (where the chapter list is visible) and click **Auto-Detect Page** -> it reports the exact chapter count (e.g. *1200 chaps*) and selects **Turbo Index (Parallel)**.
   - Pick concurrency (**`3x Recommended`**, up to `6x`), set an optional chapter limit, and click **Start Download** *(500 chapters download in ~1.5 minutes, with automatic anti-Cloudflare `429` backoff)*.
2. **Turbo Fetch (Fast — Sequential):** start from Chapter 1 when the site paginates its chapter list.
3. **Browser Nav (Anti-block):** fallback for strict Cloudflare or JS-rendered SPA sites.

> **How Index Detection & Parallel Mode work:** clicking **Auto-Detect Page** on the novel cover/TOC page automatically detects the chapter link list (reversing descending lists to `1 -> N`) and peeks at Chapter 1 if the text selector is missing. If a site splits its index across multiple pages, use **Turbo Fetch** from Chapter 1.
> **Clear chapters only:** inside the **Saved Chapters** dropdown, use the top-right **`✕`** button to clear only downloaded chapters while keeping metadata and site settings.
