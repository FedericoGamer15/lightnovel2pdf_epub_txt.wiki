🇪🇸 [Español](Home) · 🇺🇸 [English](Home-EN) · 🇧🇷 [Português](Home-PT) · 🇫🇷 [Français](Home-FR) · 🇩🇪 [Deutsch](Home-DE) · 🇮🇹 [Italiano](Home-IT) · 🇰🇷 [한국어](Home-KO) · 🇯🇵 [日本語](Home-JA) · 🇨🇳 [中文](Home-ZH)

# クイックガイド — Novel Scraper Pro

## 1. インストール（30秒）
1. [Releases](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/releases/latest) から `novel-scraper-pro-v*.zip` をダウンロードして解凍します。
2. 拡張機能ページ（`chrome://extensions` / `brave://extensions` / `edge://extensions`）で **デベロッパーモード** をオンにします。
3. **パッケージ化されていない拡張機能を読み込む** から解凍フォルダを選択します。

## 2. ダウンロードエンジン（最速）
1. **Turbo 目次（並列・推奨）:** 小説の目次ページで **ページ自動検出** を押すと全話リンクを検出（降順自動反転）し、`2x–6x` 並列ダウンロードします（500話約1.5分、Cloudflare `429` 自動バックオフ）。
2. **Turbo Fetch（順次）:** 目次が複数ページに分かれている場合は第1話から実行します。
3. **ブラウザ（ブロック対策）:** 厳格な Cloudflare / SPA サイト用。

> **話だけ削除:** **保存済みの話** の右上 **`✕`** ボタンでメタデータや設定を残したまま話だけ消去できます。

## 3. 翻訳スタジオ（オフライン＆クラウド）
- **ローカル（オフライン）:** `EN <-> ES / PT / FR / DE / IT` を100%オフライン翻訳。
- **クラウド（日本語・韓国語・中国語対応）:** **Hugging Face Space**、**Modal.com**、または **デュアルクラウド** を選ぶとブラウザ RAM 0 MB で `JA / KO / ZH <-> EN` 翻訳が可能です。

## 4. 自分専用の無料クラウドエンジン（任意）
- **Hugging Face Space（1クリック）:** [srfrederick37/bergamot-space](https://huggingface.co/spaces/srfrederick37/bergamot-space) -> **⋮** -> **Duplicate this Space** -> URL を貼り付け。
- **Modal.com（3コマンド）:** [`cloud/modal_app.py`](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/blob/main/cloud/modal_app.py) を取得し `pip install modal`、`modal setup`、`modal deploy modal_app.py` を実行。
