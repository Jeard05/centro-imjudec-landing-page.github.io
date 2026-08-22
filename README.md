# Sitio IMJUDEC

Landing page de una sola página: carrusel de imágenes, botones de redes sociales y mapa interactivo de sedes. Sin frameworks ni build — es HTML/CSS/JS puro, así que se sube tal cual a GitHub Pages.

## 1. Estructura de archivos

```
imjudec-site/
├── index.html
├── README.md
└── images/
    ├── logo.png       ← tu logo (fondo transparente recomendado)
    ├── slide1.jpg      ← imagen vertical 1654x2539 px
    ├── slide2.jpg      ← imagen vertical 1654x2539 px
    └── slide3.jpg      ← imagen vertical 1654x2539 px
```

Crea la carpeta `images/` y coloca ahí tus 3 fotos del carrusel más el logo, con esos nombres exactos (o cambia las rutas dentro de `index.html`, están marcadas con comentarios `<!-- Reemplaza src por... -->`).

## 2. Qué personalizar antes de publicar

Abre `index.html` y busca estos puntos (todos están comentados):

- **Logo**: `<img src="images/logo.png" ...>` dentro de `.logo-emblem`.
- **Redes sociales**: los tres `<a class="social-btn" href="...">` — reemplaza `tu_usuario` / `tu_pagina` por tus enlaces reales de Instagram, Facebook y TikTok.
- **Carrusel**: los tres bloques `.carousel-slide` — cambia `images/slide1.jpg`, `slide2.jpg`, `slide3.jpg` y los textos de cada `.caption` (eyebrow + título).
- **Sedes / mapa**: el arreglo `const sedes = [...]` cerca del final del archivo. Ya incluye la Sede Administrativa (Av. Cnel. Gregorio Méndez Magaña, Col. Atasta de Serra) con coordenadas aproximadas — verifícalas y agrega el resto de tus unidades deportivas copiando el mismo formato:

```js
{
  nombre: "Nombre de la sede",
  direccion: "Dirección completa",
  telefono: "(993) 352 3710",
  lat: 17.9995,
  lng: -92.9515
}
```

Para obtener `lat`/`lng`: abre Google Maps, clic derecho sobre el punto exacto → aparecen las coordenadas → cópialas.

## 3. Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `imjudec-web`).
2. Sube el contenido de esta carpeta (`index.html`, `README.md`, `images/`) a la raíz del repositorio:
   ```bash
   git init
   git add .
   git commit -m "Sitio IMJUDEC"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/imjudec-web.git
   git push -u origin main
   ```
3. En GitHub, entra al repositorio → **Settings** → **Pages**.
4. En **Build and deployment → Source**, elige **Deploy from a branch**.
5. En **Branch**, selecciona `main` y la carpeta `/ (root)` → **Save**.
6. Espera 1–2 minutos. Tu sitio quedará publicado en:
   `https://TU_USUARIO.github.io/imjudec-web/`

Si más adelante usas un dominio propio, agrégalo en el mismo panel de **Pages** (campo *Custom domain*) y crea el registro DNS correspondiente con tu proveedor.

## 4. Notas técnicas

- El mapa usa **Leaflet** + **OpenStreetMap** (gratuito, sin necesidad de API key).
- El carrusel es JavaScript nativo: autoplay cada 5s, flechas, puntos indicadores y soporte de swipe táctil.
- Todo el diseño respeta `prefers-reduced-motion` y tiene estados de foco visibles para navegación por teclado.
- Las proporciones del carrusel están fijadas a 1654×2539 (relación de aspecto vertical) — si usas imágenes con otra proporción, ajusta `aspect-ratio` en la clase `.carousel` dentro de `index.html`.
