🇪🇸 [Español](Home) · 🇺🇸 [English](Home-EN) · 🇧🇷 [Português](Home-PT) · 🇫🇷 [Français](Home-FR) · 🇩🇪 [Deutsch](Home-DE) · 🇮🇹 [Italiano](Home-IT) · 🇰🇷 [한국어](Home-KO) · 🇯🇵 [日本語](Home-JA) · 🇨🇳 [中文](Home-ZH)

# 快速指南 — Novel Scraper Pro

## 1. 安装（30 秒）
1. 前往 [Releases](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/releases/latest) 下载 `novel-scraper-pro-v*.zip` 并解压。
2. 打开扩展程序页面（`chrome://extensions` / `brave://extensions` / `edge://extensions`）并开启 **开发者模式**。
3. 点击 **加载已解压的扩展程序**，选择解压后的文件夹。

## 2. 下载引擎（极速模式）
1. **Turbo 目录（并行 — 推荐）:** 打开小说主页/目录页并点击 **自动检测页面**，扩展会自动识别全部章节（倒序目录自动翻转为 `1 -> N`）并以 `2x–6x` 并行下载（500 章约 1.5 分钟，内置 Cloudflare `429` 自动退避）。
2. **Turbo Fetch（顺序）:** 若目录分页加载，请从第 1 章启动。
3. **浏览器（防拦截）:** 适用于严格 Cloudflare 或 SPA 站点。

> **仅清空章节:** 在 **已保存章节** 折叠面板右上角点击 **`✕`** 按钮，可仅清空章节并保留书名、封面和站点配置。

## 3. 翻译工作室（离线与云端）
- **本地（离线）:** 支持 `EN <-> ES / PT / FR / DE / IT` 100% 离线翻译。
- **云端（支持中/日/韩）:** 选择 **Hugging Face Space**、**Modal.com** 或 **双云端**，零浏览器内存占用，支持 `ZH / JA / KO <-> EN` 翻译。

## 4. 部署个人免费云端引擎（可选）
- **Hugging Face Space（一键）:** 打开 [srfrederick37/bergamot-space](https://huggingface.co/spaces/srfrederick37/bergamot-space) -> **⋮** -> **Duplicate this Space** -> 复制 `.hf.space` 地址。
- **Modal.com（3 条命令）:** 下载 [`cloud/modal_app.py`](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/blob/main/cloud/modal_app.py) 后运行 `pip install modal`、`modal setup`、`modal deploy modal_app.py`。
