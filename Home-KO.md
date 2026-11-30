🇪🇸 [Español](Home) · 🇺🇸 [English](Home-EN) · 🇧🇷 [Português](Home-PT) · 🇫🇷 [Français](Home-FR) · 🇩🇪 [Deutsch](Home-DE) · 🇮🇹 [Italiano](Home-IT) · 🇰🇷 [한국어](Home-KO) · 🇯🇵 [日本語](Home-JA) · 🇨🇳 [中文](Home-ZH)

# 빠른 가이드 — Novel Scraper Pro

## 1. 설치 (30초)
1. [Releases](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/releases/latest)에서 `novel-scraper-pro-v*.zip`을 다운로드하고 압축을 풉니다.
2. 브라우저 확장 프로그램 페이지(`chrome://extensions` / `brave://extensions` / `edge://extensions`)를 열고 **개발자 모드**를 켭니다.
3. **압축해제된 확장 프로그램 로드**를 눌러 압축을 푼 폴더를 선택합니다.

## 2. 다운로드 엔진 (최고 속도)
1. **Turbo 목차 (병렬 — 추천):** 소설 표지/목차 페이지에서 **페이지 자동 감지**를 누르면 전체 화수를 감지(역순 자동 정렬)하고 `2x–6x` 병렬로 다운로드합니다(500화 약 1.5분, Cloudflare `429` 자동 백오프).
2. **Turbo Fetch (순차):** 목차가 여러 페이지로 나뉜 경우 1화부터 실행하세요.
3. **브라우저 (차단 방지):** 엄격한 Cloudflare/SPA 사이트용.

> **챕터만 삭제:** **저장된 챕터** 목록 오른쪽 상단의 **`✕`** 버튼으로 메타데이터와 설정을 유지한 채 챕터만 비울 수 있습니다.

## 3. 번역 스튜디오 (오프라인 & 클라우드)
- **로컬 (오프라인):** `EN <-> ES / PT / FR / DE / IT` 100% 오프라인 번역.
- **클라우드 (한국어·일본어·중국어 지원):** **Hugging Face Space**, **Modal.com** 또는 **듀얼 클라우드**를 선택하면 브라우저 RAM 0 MB로 `KO / JA / ZH <-> EN` 번역이 가능합니다.

## 4. 나만의 무료 클라우드 엔진 만들기 (선택)
- **Hugging Face Space (1클릭):** [srfrederick37/bergamot-space](https://huggingface.co/spaces/srfrederick37/bergamot-space) -> 메뉴 **⋮** -> **Duplicate this Space** -> URL 복사.
- **Modal.com (3명령어):** [`cloud/modal_app.py`](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/blob/main/cloud/modal_app.py) 다운로드 후 `pip install modal`, `modal setup`, `modal deploy modal_app.py` 실행.
