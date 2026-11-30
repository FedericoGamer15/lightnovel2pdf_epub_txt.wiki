[Español](Home) · [English](Home-EN) · [Português](Home-PT) · [Français](Home-FR) · [Deutsch](Home-DE) · [Italiano](Home-IT)

# Quick Guide — Novel Scraper Pro

## 1. Installation (30 seconds)

1. Download **`novel-scraper-pro-v7.5.0.zip`** from [Releases](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/releases/latest) and **extract it** into a permanent folder.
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
