[Español](Home) · [English](Home-EN) · [Português](Home-PT) · [Français](Home-FR) · [Deutsch](Home-DE) · [Italiano](Home-IT)

# Guía Rápida — Novel Scraper Pro

## 1. Instalación (30 segundos)

1. Descarga **`novel-scraper-pro-v7.5.0.zip`** desde [Releases](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/releases/latest) y **descomprímelo** en una carpeta fija.
2. Abre la página de extensiones de tu navegador:

| Navegador | Dirección a abrir |
| :--- | :--- |
| **Google Chrome** | `chrome://extensions/` |
| **Brave** | `brave://extensions/` |
| **Microsoft Edge** | `edge://extensions/` |
| **Opera / Opera GX** | `opera://extensions/` |
| **Vivaldi** | `vivaldi://extensions/` |

3. Activa **Modo de desarrollador** (arriba a la derecha).
4. Haz clic en **Cargar descomprimida** y selecciona la carpeta descomprimida.
5. *(Opcional)* Fija el ícono de la extensión en la barra superior para tenerla siempre a mano.

---

## 2. Descargar una Novela (3 pasos)

1. **Abre el Capítulo 1** (o la portada) de la novela en tu navegador.
2. Abre la extensión y pulsa **Auto-Detectar Página** *(si una web es rara, usa **Asistente Visual** para marcar título, portada, texto y botón Siguiente)*.
3. Elige el límite de capítulos (`0 = todos`) y pulsa **Iniciar Descarga**.
   - **Turbo Fetch:** ultra rápido en segundo plano (recomendado).
   - **Navegador:** úsalo solo si la web bloquea peticiones (Cloudflare).

---

## 3. Exportar y Traducir Offline

- **Sin traducir:** en el mismo popup elige **PDF**, **EPUB** o **TXT** y pulsa **Descargar**.
- **Traducido (100% Offline, sin límites):**
  1. Pulsa **Traducir Offline (Abrir Estudio)** — se abre una pestaña fija que no se cierra al cambiar de ventana.
  2. Elige el idioma (ej. `English -> Español`), rango de capítulos, formato y (opcional) **Potencia** (`1` por defecto ~50 MB RAM, o hasta `30` en paralelo para acelerar novelas largas).
  3. Pulsa **Auto-detectar nombres** para proteger nombres propios (`Peter`, `May`, etc.) o añade reglas `Origen = Destino` (ej. `Ancient One = La Anciana`).
  4. Pulsa **Traducir y Descargar**. *(La primera vez descarga el paquete de idioma ~17 MB y luego funciona 100% offline).*

---

## Solución rápida de problemas

- **No detecta el botón Siguiente:** usa **Asistente Visual** y haz clic directamente en el botón "Next Chapter".
- **Falta la portada:** abre *Metadatos del Libro* en el popup y sube cualquier imagen desde tu PC.
- **Actualicé la extensión y no veo cambios:** pulsa **Recargar (↻)** en `chrome://extensions/` y refresca la pestaña de la novela (`F5`).

> **Motor de traducción (Local o Nube):** por defecto traduce **100% offline en tu navegador**. Opcionalmente puedes elegir **Nube: Hugging Face Space**, **Nube: Modal.com** o **Nube Dual (HF + Modal)** con servidores comunitarios preconfigurados (o pegar tu propia URL) para traducir sin usar RAM de tu PC.
