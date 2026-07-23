# Feliz Cumpleaños — Página Web Romántica

Una experiencia narrativa interactiva diseñada como regalo de cumpleaños. La página recorre cronológicamente los momentos más importantes de la relación, con navegación fluida entre secciones tipo carrusel de pantalla completa.

---

## Tecnologías

- **React 19** + **TypeScript**
- **Vite 8**
- **Tailwind CSS 4**
- **Framer Motion 12**

---

## Instalación y ejecución local

```bash
# 1. Entrar a la carpeta del proyecto
cd regalo

# 2. Instalar dependencias
npm install

# 3. Iniciar el servidor de desarrollo
npm run dev
```

Abrí http://localhost:5173 en el navegador.

---

## Estructura del proyecto

```
regalo/
├── public/
│   ├── images/
│   │   ├── intro.jpg                    ← Foto portada
│   │   ├── primeros-momentos/
│   │   │   ├── 01.jpg
│   │   │   ├── 02.jpg
│   │   │   ├── 03.jpg
│   │   │   └── 04.jpg
│   │   ├── primer-viaje/
│   │   │   ├── 01.jpg
│   │   │   ├── 02.jpg
│   │   │   ├── 03.jpg
│   │   │   └── poster-video.jpg
│   │   ├── salidas/
│   │   │   └── 01.jpg – 06.jpg
│   │   ├── europa/
│   │   │   ├── 01.jpg – 05.jpg
│   │   │   └── poster-video.jpg
│   │   └── cierre.jpg                   ← Foto del cierre
│   ├── audio/
│   │   └── nuestra-cancion.mp3          ← Canción de la pareja
│   └── favicon.svg
├── src/
│   ├── data/
│   │   └── story.ts                     ← ★ ARCHIVO CENTRAL DE CONTENIDO
│   ├── components/
│   │   ├── Media.tsx                    (PhotoCard, VideoCard, Lightbox)
│   │   ├── Navigation.tsx               (ProgressIndicator, NavigationControls, SectionHeader)
│   │   └── MusicPlayer.tsx
│   ├── sections/
│   │   ├── HeroSection.tsx              (Portada)
│   │   ├── GridSection.tsx              (Primeros momentos)
│   │   ├── EditorialSection.tsx         (Primer viaje)
│   │   ├── MosaicSection.tsx            (Salidas)
│   │   ├── CinematicSection.tsx         (Europa)
│   │   └── ClosingSection.tsx           (Para vos)
│   ├── hooks/
│   │   └── useNavigation.ts             (swipe + teclado)
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
└── package.json
```

---

## Cómo personalizar el contenido

**Todo el contenido editable está en un único archivo:**

```
src/data/story.ts
```

### 1. Nombres y fechas

```ts
export const config = {
  herName: "Meli",
  hisName: "...",
  herBirthday: "22 de julio",
  anniversaryDate: "Desde el primer día",
  anniversaryFull: "14 de febrero de 2023",
};
```

### 2. Texto de portada

```ts
export const heroContent = {
  title: "Feliz cumpleaños,\nmi amor",
  intro: `Tu texto personalizado aquí...`,
  ctaLabel: "Empezar nuestra historia",
  mainImage: "/images/intro.jpg",
};
```

### 3. Textos de cada sección

Dentro de `storySections`, cada sección tiene:

```ts
{
  title: "Primeros momentos juntos",
  description: `Tu texto aquí...`,
  quote: "Una frase especial",
  subtitle: "El comienzo de todo",
  coordinates: "34.6037° S, 58.3816° O",  // opcional
}
```

### 4. Texto del cierre

```ts
export const closingContent = {
  message: `Tu mensaje final...`,
  quote: "Te amo.",
  subQuote: "Por muchos recuerdos más.",
};
```

---

## Cómo agregar imágenes

1. Copiá tus fotos dentro de `public/images/` en la carpeta correspondiente.
2. Los nombres deben coincidir con los que están en `story.ts`.

**Ejemplo:**

```ts
// En story.ts:
{ type: "image", src: "/images/primeros-momentos/01.jpg", caption: "..." }
```

→ El archivo debe estar en `public/images/primeros-momentos/01.jpg`

**Formatos recomendados:** JPG o WebP, máximo 2 MB por foto.  
Las fotos verticales y horizontales funcionan bien — el componente usa `object-fit: cover`.

Mientras no haya foto, se muestra un placeholder con el nombre del archivo esperado.

---

## Cómo agregar videos

1. Copiá el archivo en `public/videos/` (creá la carpeta si no existe).
2. En `story.ts`, agregá un item con `type: "video"`:

```ts
{
  type: "video",
  src: "/videos/primer-viaje-01.mp4",
  poster: "/images/primer-viaje/poster-video.jpg",  // imagen previa opcional
  caption: "Un momento especial",
  date: "Enero 2024",
  location: "Mendoza",
}
```

**Formatos recomendados:** MP4 con H.264, máximo 1080p.  
Los videos arrancan silenciados. Se detienen automáticamente al cambiar de sección.

---

## Cómo agregar la canción

1. Copiá el archivo en `public/audio/nuestra-cancion.mp3`.
2. Si querés cambiar el nombre, actualizalo en `story.ts`:

```ts
music: {
  src: "/audio/nuestra-cancion.mp3",
  label: "Nuestra canción",
  artist: "Artista",
},
```

El botón aparece en la esquina superior izquierda. No se reproduce automáticamente.

---

## Cómo agregar o quitar recuerdos

Dentro de cada sección, editá el array `media`:

```ts
media: [
  { type: "image", src: "/images/salidas/01.jpg", caption: "...", date: "...", location: "..." },
  { type: "image", src: "/images/salidas/02.jpg", caption: "..." },
  { type: "video", src: "/videos/salida.mp4" },
  // Agregá o quitá items aquí
]
```

---

## Cómo cambiar el orden de las secciones

Reordenás los objetos dentro del array `storySections` en `story.ts`. El layout de cada sección se define con `layoutVariant`:

| Valor | Sección | Descripción |
|-------|---------|-------------|
| `"grid"` | Primeros momentos | Grilla de 2 columnas |
| `"editorial"` | Primer viaje | Hero grande + fila de items |
| `"mosaic"` | Salidas | Masonry / collage |
| `"cinematic"` | Europa | Pantalla completa con slideshow |

---

## Navegación

- **Flechas del teclado** `← →`
- **Botones laterales** en pantalla
- **Swipe** en celular (deslizar izquierda/derecha)
- **Puntos de progreso** en la barra derecha (click directo)

---

## Deploy en Vercel

### Opción 1 — Desde la interfaz web

1. Subí el proyecto a GitHub.
2. Entrá a [vercel.com](https://vercel.com) y conectá el repositorio.
3. Dejá la configuración por defecto (Vercel detecta Vite automáticamente).
4. Hacé click en **Deploy**.

### Opción 2 — Con la CLI de Vercel

```bash
npm install -g vercel
vercel        # preview
vercel --prod # producción
```

### Opción 3 — Build manual

```bash
npm run build
```

Genera la carpeta `dist/`, que podés subir a cualquier hosting estático.

---

## Checklist antes de compartir

- [ ] Reemplazar todos los `[INSERTAR ...]` en `story.ts`
- [ ] Agregar foto de portada: `public/images/intro.jpg`
- [ ] Agregar fotos de cada sección en sus carpetas
- [ ] Agregar videos (opcional)
- [ ] Agregar canción: `public/audio/nuestra-cancion.mp3`
- [ ] Actualizar nombres, fechas y textos en `story.ts`
- [ ] Probar en el celular antes de enviar el link
- [ ] Deploy en Vercel y compartir el link
