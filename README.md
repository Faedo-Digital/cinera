# Ciñera

Web informativa de **Ciñera** (La Pola de Gordón, León): historia, webcam en directo, archivo fotográfico, cultura y gastronomía. Sitio estático hecho con [Astro](https://astro.build) y [Tailwind CSS](https://tailwindcss.com).

**URL:** [https://cinera.es](https://cinera.es)

## Páginas

| Ruta | Contenido |
| --- | --- |
| `/` | Portada con la webcam de fondo |
| `/historia` | Poblado minero, cronología, mujeres del carbón, Faedo y ferrocarril |
| `/directo` | Webcam en directo y tiempo actual |
| `/memoria` | Archivo de fotografías antiguas por décadas |
| `/cultura` | Fiestas y tradiciones |
| `/gastronomia` | Dónde comer |

## Desarrollo

Requiere la versión de Node de [`.nvmrc`](.nvmrc) y [pnpm](https://pnpm.io).

```bash
pnpm install
pnpm dev
```

| Comando | Acción |
| --- | --- |
| `pnpm dev` | Servidor de desarrollo en `localhost:4321` |
| `pnpm build` | Genera el sitio en `dist/` |
| `pnpm preview` | Sirve el sitio ya generado |
| `pnpm check` | Revisa los tipos |
| `pnpm test` | Ejecuta los tests |

GitHub Actions ejecuta `check`, `test` y `build` en cada pull request y en `main`. Cloudflare Pages publica `main`.

`PUBLIC_GSC_VERIFICATION` (opcional) añade la verificación de Google Search Console.

## Estructura

```text
src/
├── assets/       Imágenes y vídeos (memoria/ guarda las fotos antiguas)
├── components/   Componentes de Astro
├── content/      Fichas de las fotografías de Memoria
├── data/         Datos de los establecimientos
├── lib/          Lógica de la webcam y del tiempo
├── pages/        Páginas del sitio
├── styles/       Estilos globales
└── consts.ts     Nombre, descripción y ubicación
```

## Añadir una fotografía a Memoria

1. Guarda la imagen en `src/assets/memoria/`.
2. Crea una ficha `.md` en `src/content/memoria/`, tomando otra como modelo. Los campos están definidos en [`src/content.config.ts`](src/content.config.ts).
3. Si la fecha no es segura, usa `yearCertain: false`: aparecerá como «Pendiente de identificar».

## Webcam

El funcionamiento, los límites y la depuración están en [`docs/webcam.md`](docs/webcam.md).

## JavaScript y navegación

El sitio usa `ClientRouter`, que cambia de página sin recargar. Los scripts de cada página solo se ejecutan una vez, así que deben volver a montarse en `astro:page-load`.
