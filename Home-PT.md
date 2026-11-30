🇪🇸 [Español](Home) · 🇺🇸 [English](Home-EN) · 🇧🇷 [Português](Home-PT) · 🇫🇷 [Français](Home-FR) · 🇩🇪 [Deutsch](Home-DE) · 🇮🇹 [Italiano](Home-IT) · 🇰🇷 [한국어](Home-KO) · 🇯🇵 [日本語](Home-JA) · 🇨🇳 [中文](Home-ZH)

# Guia Rápido — Novel Scraper Pro

## 1. Instalação (30 segundos)

1. Baixe **`novel-scraper-pro-v*.zip`** em [Releases](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/releases/latest/latest) e **extraia** em uma pasta fixa.
2. Abra a página de extensões do seu navegador:

| Navegador | Endereço |
| :--- | :--- |
| **Google Chrome** | `chrome://extensions/` |
| **Brave** | `brave://extensions/` |
| **Microsoft Edge** | `edge://extensions/` |
| **Opera / Opera GX** | `opera://extensions/` |
| **Vivaldi** | `vivaldi://extensions/` |

3. Ative o **Modo do desenvolvedor** (canto superior direito).
4. Clique em **Carregar sem compactação** e selecione a pasta extraída.

---

## 2. Baixar uma Novel (3 passos)

1. **Abra o Capítulo 1** (ou a capa) da novel no navegador.
2. Abra a extensão e clique em **Auto-Detectar Página** *(ou use o **Assistente Visual**)*.
3. Defina o limite de capítulos (`0 = todos`) e clique em **Iniciar Download**.
   - **Turbo Fetch:** download rápido em segundo plano (recomendado).
   - **Navegador:** use apenas se o site bloquear requisições (Cloudflare).

---

## 3. Exportar e Traduzir Offline

- **Idioma original:** escolha **PDF**, **EPUB** ou **TXT** no popup e clique em **Baixar**.
- **Traduzido (100% Offline, sem limites):**
  1. Clique em **Traduzir Offline (Abrir Estúdio)**.
  2. Escolha o idioma (`English -> Português`), intervalo de capítulos, formato e (opcional) **Potência** (`1` padrão ~50 MB RAM, até `30` em paralelo para acelerar).
  3. Clique em **Auto-detectar nomes** para proteger nomes próprios ou adicione regras `Origem = Destino`.
  4. Clique em **Traduzir e Baixar**. *(Na primeira vez baixa o pacote de idioma ~17 MB; depois funciona 100% offline).*

> **Motor de tradução (Local ou Nuvem):** por padrão traduz **100% offline no navegador**. Opcionalmente você pode escolher **Nuvem: Hugging Face Space**, **Nuvem: Modal.com** ou **Nuvem Dupla (HF + Modal)** com servidores comunitários pré-configurados (ou sua própria URL) sem usar RAM do PC.

## Seu próprio motor gratuito na nuvem (Opcional)

O Estúdio já inclui servidores comunitários pré-configurados, mas se quiser seu **próprio motor pessoal gratuito** (0 MB de RAM no navegador), configure em 2 minutos:

### Opção A — Hugging Face Space (1 clique, 100% grátis)
1. Crie uma conta grátis em [huggingface.co](https://huggingface.co).
2. Abra [srfrederick37/bergamot-space](https://huggingface.co/spaces/srfrederick37/bergamot-space), clique no menu **⋮** (canto superior direito) e escolha **Duplicate this Space**.
3. Mantenha **ZeroGPU (Free)** -> **Duplicate Space** e aguarde ~1 minuto até aparecer **Running**.
4. No Estúdio, selecione **Nuvem: Hugging Face Space**, cole sua URL (`https://<seu-usuario>-<seu-space>.hf.space`) e clique em **Testar conexão**.

### Opção B — Modal.com (3 comandos, auto-escalável)
1. Crie uma conta grátis em [modal.com](https://modal.com) (requer Python instalado).
2. Baixe [`cloud/modal_app.py`](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/blob/main/cloud/modal_app.py) e execute na pasta do arquivo:
```bash
pip install modal
modal setup
modal deploy modal_app.py
```
3. Copie a URL `.modal.run` exibida no terminal, cole em **Nuvem: Modal.com** e clique em **Testar conexão**.

> **Nuvem Dupla:** configurando ambos, escolha **Nuvem Dupla (Hugging Face + Modal)** para dividir capítulos em paralelo com failover automático.

## Motores de download (Velocidade máxima)

1. **Turbo Índice (Paralelo — Recomendado para máxima velocidade):**
   - Em um site novo, use o **Assistente Visual** (ou **Auto-Detectar**) uma vez para salvar metadados e seletores.
   - Abra a **página principal / índice** da novel (onde está a lista de capítulos) e clique em **Auto-Detectar Página** -> mostrará o total exato de capítulos e selecionará **Turbo Índice (Paralelo)**.
   - Escolha a concorrência (**`3x Recomendado`**, até `6x`), defina um limite se quiser e clique em **Iniciar Download** *(500 capítulos em ~1,5 minuto, com backoff automático anti-Cloudflare `429`)*.
2. **Turbo Fetch (Rápido — Sequencial):** use a partir do Capítulo 1 quando o índice for paginado.
3. **Navegador (Anti-bloqueio):** alternativa para sites com Cloudflare rígido ou SPA em JavaScript.

> **Como funciona o índice e o modo paralelo:** ao clicar em **Auto-Detectar Página** na capa/índice da novel, a extensão detecta automaticamente a lista de capítulos (invertendo listas decrescentes para `1 -> N`) e analisa o Capítulo 1 em segundo plano se faltar o seletor de texto. Se o índice for paginado em várias páginas, use **Turbo Fetch** a partir do Capítulo 1.
> **Apagar apenas capítulos:** dentro de **Capítulos Salvos**, use o botão **`✕`** no topo direito para limpar somente os capítulos mantendo metadados e configurações.
