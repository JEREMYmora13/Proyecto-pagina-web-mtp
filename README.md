# TRAZO & PRECISIÓN — Portafolio de Dibujo Técnico

> **Proyecto:** Página Web MTP (`Proyecto-pagina-web-mtp`)  
> **Tipo:** Aplicación web estática (Single-Page Application) de portafolio digital para dibujo técnico, arquitectura, geometría descriptiva y planos técnicos.

---

## Descripción General

**TRAZO & PRECISIÓN** es una aplicación web autocontenida en un único archivo (`index.html`) diseñada con una estética minimalista inspirada en Apple combinada con retículas milimetradas y simbología de dibujo técnico bajo normativa **ISO 128**.

La aplicación permite exhibir láminas, planos arquitectónicos, construcciones geométricas y documentos PDF técnicos en una galería pública filtrable, además de contar con un **panel de administración privado** donde el usuario puede subir, editar, publicar, ocultar y eliminar sus propios proyectos con persistencia local en el navegador mediante **IndexedDB**.

---

## Estructura del Proyecto

```text
Proyecto-pagina-web-mtp/
├── index.html      # Aplicación web completa (HTML5 + Tailwind CDN + CSS + JS + IndexedDB)
└── README.md       # Documentación técnica, funcionamiento y guía de ejecución
```

---

## Cómo Funciona la Página

La interfaz se organiza en **3 vistas públicas** y **1 panel privado de administración**, sin recargas de página:

### 1. Inicio (`#view-inicio`)
- **Hero editorial:** Presentación principal con ilustración vectorial SVG interactiva de una lámina técnica (`LÁMINA_01`), que incluye una planta arquitectónica acotada en milímetros, ejes de referencia, proyección isométrica de una pieza mecánica y cajetín técnico.
- **Fundamentos (Bento Grid):** Cuatro pilares clave del dibujo técnico: *Visión Espacial*, *Precisión Milimétrica*, *Normalización ISO* y *Rigor Metodológico*.
- **Láminas y planos recientes:** Muestra automáticamente los 3 primeros proyectos marcados como **publicados**.

### 2. Nosotros (`#view-nosotros`)
- **Filosofía de trabajo:** Explica el propósito académico y profesional del portafolio, acompañado de una ilustración vectorial SVG de instrumentos clásicos (escuadra de 45°/90°, compás y portaminas 0.5 mm HB).
- **Visión y Objetivo:** Tarjetas informativas sobre la proyección y estándares del portafolio.
- **Metodología en 3 etapas:** *Análisis y Bocetado*, *Trazado y Valoración*, y *Acotación y Archivo Digital*.

### 3. Galería de Proyectos (`#view-galeria`)
- **Buscador en tiempo real:** Filtra proyectos publicados por título, descripción o categoría.
- **Filtros por categoría:** Píldoras interactivas para las 8 especialidades oficiales:
  - `Trazados geométricos`
  - `Tipos de líneas`
  - `Construcciones geométricas`
  - `Proyecciones`
  - `Dibujo arquitectónico`
  - `Perspectivas`
  - `Planos técnicos`
  - `Otros proyectos`
- **Visor ampliado (Modal Lightbox):** Al hacer clic en cualquier tarjeta se abre una vista detallada que incluye:
  - **Plano / Imagen HD:** Con función de zoom interactivo (`100%` / `165%`) y botón de descarga.
  - **Documento PDF integrado:** Si el proyecto tiene un PDF adjunto, se habilita una pestaña con visor embebido (`<iframe>` mediante `Blob URL`) y botón de descarga directa.
  - **Ficha de Archivo:** Muestra las rutas virtuales dentro de `/proyectos`.

### 4. Mis Proyectos — Panel de Administración (`#view-admin`)
Área privada protegida por contraseña para gestionar el portafolio:
- **Contraseña inicial predeterminada:** `admin2026` *(puede cambiarse dentro del panel en la pestaña **Seguridad y Contraseña**; mínimo 4 caracteres)*.
- **Gestión de Proyectos (CRUD):**
  - **Crear / Editar:** Formulario modal para título, categoría, descripción técnica, estado de publicación y carga real de archivos desde tu equipo (`.jpg`, `.jpeg`, `.png`, `.webp` para portada/lámina y `.pdf` para documentos) con vista previa instantánea.
  - **Publicar / Ocultar:** Interruptor directo en cada tarjeta para alternar entre estado *Publicado* (visible en Inicio y Galería) y *Oculto* (borrador solo visible en el panel).
  - **Eliminar:** Modal de confirmación personalizado para borrar el proyecto y sus archivos asociados.
- **Explorador de carpeta `/proyectos`:** Vista estilo Finder organizada en tres subdirectorios virtuales:
  - `/proyectos/portadas`
  - `/proyectos/imagenes`
  - `/proyectos/documentos-pdf`

---

## Persistencia de Datos y Ejemplos Iniciales

La aplicación no requiere servidor ni base de datos externa para funcionar:

- Utiliza **IndexedDB** (`TrazoPrecisionPortfolioDB`, versión `1`) con los almacenes `projects` y `settings` para guardar tus proyectos, imágenes, PDFs y contraseña directamente en tu navegador.
- El estado de inicio de sesión del administrador se mantiene mientras la pestaña/sesión esté abierta mediante `sessionStorage` (`trazo_admin_auth`).
- **Precarga automática:** La primera vez que abres la página (cuando la base de datos está vacía), `seedInitialProjectsIfEmpty()` genera **4 proyectos de ejemplo** con láminas dibujadas dinámicamente en **HTML5 Canvas** (`1200×800 px`) y documentos **PDF** válidos generados en memoria (`Planta Arquitectónica — Pabellón Modular`, `Proyecciones Ortogonales — Sistema Diédrico`, `Enlace de Tangencias y Polígonos Inscritos` y `Plano de Conjunto Mecánico y Tolerancias`).

> **Nota sobre seguridad:** Al tratarse de una aplicación 100% client-side, la validación de contraseña se realiza en el navegador del usuario sobre IndexedDB. Si deseas usar este proyecto en un entorno multiusuario con archivos privados reales en servidor, se recomienda añadir un backend y almacenamiento en la nube.

---

## Tecnologías Utilizadas

- **HTML5** semántico
- **Tailwind CSS** (vía CDN) + utilidades personalizadas para retículas técnicas y glassmorphism
- **Google Fonts:** `Inter` y `JetBrains Mono`
- **JavaScript (ES6+)** vanilla:
  - `IndexedDB API` (almacenamiento persistente)
  - `FileReader API` y `Blob URLs` (carga y visualización de imágenes/PDFs)
  - `HTML5 Canvas` y `SVG` (gráficos técnicos y generación de ejemplos)
  - `IntersectionObserver` (animaciones de aparición al hacer scroll)

---

## Cómo Correr el Proyecto

Al ser una página web estática autocontenida, puedes ejecutarla de cualquiera de las siguientes formas:

### Opción 1: Abrir directamente en el navegador (más rápida)
1. Descarga o clona este repositorio:
   ```bash
   git clone https://github.com/JEREMYmora13/Proyecto-pagina-web-mtp.git
   cd Proyecto-pagina-web-mtp
   ```
2. Haz doble clic sobre el archivo `index.html` para abrirlo en Chrome, Edge, Firefox o Safari.

> **Nota:** Para que Tailwind CSS CDN y las fuentes de Google Fonts carguen correctamente, se necesita conexión a internet.

### Opción 2: Con servidor local en Python
Si prefieres servirlo mediante HTTP local (`http://localhost:8000`):
```bash
cd Proyecto-pagina-web-mtp
python -m http.server 8000
```
Luego abre `http://localhost:8000` en tu navegador.

### Opción 3: Con Live Server (Visual Studio Code)
1. Abre la carpeta `Proyecto-pagina-web-mtp` en **VS Code**.
2. Instala la extensión **Live Server** (si no la tienes).
3. Haz clic derecho sobre `index.html` y selecciona **Open with Live Server**.

### Opción 4: Con Node.js
```bash
npx serve .
```

### Opción 5: Publicar en línea con GitHub Pages
1. Entra al repositorio en GitHub: `Settings` → `Pages`.
2. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Elige la rama `main` y la carpeta `/ (root)` y guarda.
4. En unos momentos GitHub generará la URL pública del portafolio.

---

## Uso Rápido del Panel Administrativo

1. Haz clic en el botón **Mis Proyectos** en la barra superior derecha (o en el pie de página).
2. Ingresa la contraseña predeterminada: `admin2026`.
3. Haz clic en **Nuevo proyecto** para subir una portada, una lámina opcional y un PDF opcional.
4. Cambia la contraseña cuando lo desees desde la pestaña **Seguridad y Contraseña**.
