🇪🇸 [Español](Home) · 🇺🇸 [English](Home-EN) · 🇧🇷 [Português](Home-PT) · 🇫🇷 [Français](Home-FR) · 🇩🇪 [Deutsch](Home-DE) · 🇮🇹 [Italiano](Home-IT) · 🇰🇷 [한국어](Home-KO) · 🇯🇵 [日本語](Home-JA) · 🇨🇳 [中文](Home-ZH)

# Guía Rápida — Novel Scraper Pro

## 1. Instalación (30 segundos)

1. Descarga **`novel-scraper-pro-v*.zip`** desde [Releases](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/releases/latest/latest) y **descomprímelo** en una carpeta fija.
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

## Tu propio motor gratuito en la nube (Opcional)

El Estudio ya incluye servidores comunitarios preconfigurados, pero si prefieres tu **propio motor personal gratuito** (sin compartir tráfico ni usar RAM en tu navegador), puedes crearlo en 2 minutos:

### Opción A — Hugging Face Space (1 clic, 100% gratis)
1. Crea una cuenta gratuita en [huggingface.co](https://huggingface.co).
2. Abre [srfrederick37/bergamot-space](https://huggingface.co/spaces/srfrederick37/bergamot-space), haz clic en el menú **⋮** (arriba a la derecha) y pulsa **Duplicate this Space**.
3. Déjalo en **ZeroGPU (Free)** -> **Duplicate Space** y espera ~1 minuto a que aparezca **Running**.
4. En el Estudio de la extensión elige **Nube: Hugging Face Space**, pega tu nueva URL (`https://<tu-usuario>-<tu-space>.hf.space`) y pulsa **Probar conexión**.

### Opción B — Modal.com (3 comandos, auto-escalable)
1. Crea una cuenta gratuita en [modal.com](https://modal.com) (requiere Python instalado en tu PC).
2. Descarga [`cloud/modal_app.py`](https://github.com/FedericoGamer15/lightnovel2pdf_epub_txt/blob/main/cloud/modal_app.py) y ejecuta en la carpeta del archivo:
```bash
pip install modal
modal setup
modal deploy modal_app.py
```
3. Copia la URL `.modal.run` que imprime la consola, pégala en **Nube: Modal.com** y pulsa **Probar conexión**.

> **Nube Dual:** si configuras ambos, selecciona **Nube Dual (Hugging Face + Modal)** para repartir los capítulos en paralelo con failover automático.

## Motores de descarga (Máxima velocidad)

1. **Turbo Índice (Paralelo — Recomendado para máxima velocidad):**
   - Si es un sitio nuevo, usa primero el **Asistente Visual** (o **Auto-Detectar**) para guardar el selector de texto y metadatos.
   - Ve a la **página principal / índice** de la novela (donde aparece la lista de capítulos) y pulsa **Auto-Detectar Página** -> te avisará cuántos capítulos exactos detectó (ej. *1200 caps*) y seleccionará **Turbo Índice (Paralelo)**.
   - Elige la concurrencia (**`3x Recomendado`**; hasta `6x`), pon el límite de capítulos si deseas y pulsa **Iniciar Descarga** *(500 capítulos bajan en ~1.5 minutos; si aparece un bloqueo `429` de Cloudflare, frena y reintenta solo)*.
2. **Turbo Fetch (Rápido — Secuencial):** úsalo desde el Capítulo 1 cuando el índice esté paginado o cargue dinámicamente.
3. **Navegador (Anti-bloqueo):** úsalo como último recurso en webs con Cloudflare muy estricto o renderizado 100% JavaScript (SPA).

> **Cómo funciona el índice y el modo paralelo:** al pulsar **Auto-Detectar Página** en la portada/índice de la novela, la extensión detecta automáticamente el bloque de enlaces de capítulos (si están listados del último al primero, los invierte a `1 -> N`) y lee el Capítulo 1 en segundo plano si aún no tenía el selector de texto. Si una web pagina su índice en varias páginas, usa **Turbo Fetch** desde el Capítulo 1.
> **Borrar solo capítulos:** dentro del desplegable **Capítulos Guardados** tienes un botón **`✕`** arriba a la derecha para vaciar únicamente los capítulos descargados sin perder los metadatos ni la configuración del sitio.
