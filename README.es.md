<p align="center">
  <img src="media/banner.webp" alt="SapphireCraft — 261 módulos, 268 efectos, 12 categorías, ~1.500 presets, 65 transiciones">
</p>

# SapphireCraft

**Una suite de efectos cinematográficos clean-room y solo para CPU para [EffectCraft](https://effectcraft.studio).**

261 módulos · 268 efectos · 12 categorías · ~1.500 presets con nombre · 65 transiciones

[**Descargar la última versión**](https://github.com/justanshh/sapphirecraft/releases/latest) · [Guía de instalación](INSTALL.md) · [Todos los efectos](docs/effects.md) · [Registro de cambios](CHANGELOG.md)

Idiomas: [English](README.md) · [简体中文](README.zh-CN.md) · [हिन्दी](README.hi.md) · **Español** · [日本語](README.ja.md) · [العربية](README.ar.md)

---

SapphireCraft trae a EffectCraft los looks cinematográficos que buscan los editores: bloom, rayos de luz, aurora, glint, daño de película, grano, transiciones… como módulos WebAssembly independientes. Funciona en la CPU que ya tienes, se instala en un paso y da a cada efecto presets con nombre y un modo **Custom** totalmente editable.

Sin GPU. Sin scripts. Sin recursos externos. Sin código, presets ni recursos de Boris FX.

## Qué incluye

| | |
| ---: | --- |
| **261** | módulos publicados |
| **268** | efectos en 12 categorías |
| **~1.500** | presets con nombre |
| **65** | transiciones |
| **0** | GPU necesaria |

- Cada efecto es su propio módulo `.wasm` (WebAssembly ABI 2), con presets con nombre y un juego completo de controles.
- Los nombres empiezan por `S_`, así que toda la suite se agrupa en el menú de efectos.
- Los efectos se añaden en **Custom**, así que empiezan en valores neutros en lugar del primer look con nombre.
- Los efectos que varían con el tiempo (shake, flicker, daño de película, barridos de luz) se animan al desplazarse por la línea de tiempo.
- Un uso prudente de la memoria y etapas a resolución reducida mantienen las previsualizaciones ágiles en CPU.

261 de los 268 efectos están en esta compilación. Los otros siete son efectos de tiempo que esperan un import del host; consulta [Límites conocidos](#límites-conocidos).

## Categorías

| Categoría | Efectos |
| --- | ---: |
| Adjust (ajuste) | 8 |
| Blur & Sharpen (desenfoque y nitidez) | 19 |
| Color Correction (corrección de color) | 15 |
| Composite (composición) | 1 |
| Distort (distorsión) | 38 |
| Generate (generación) | 27 |
| Keying (clave) | 4 |
| Light (luz) | 25 |
| Render (render) | 3 |
| Stylize (estilización) | 53 |
| Time (tiempo) | 10 |
| Transition (transición) | 65 |
| **Total** | **268** |

Consulta **[docs/effects.md](docs/effects.md)** (en inglés) para cada efecto y lo que hace.

## Instalación

1. Descarga **`SapphireCraft-1.4.3.zip`** desde [Releases](https://github.com/justanshh/sapphirecraft/releases/latest).
2. Descomprímelo.
3. En EffectCraft, elige **Effect ▸ Install Effect Plug-in Bundle (Folder)…**
4. Selecciona la carpeta **`Prism Suite Bundle`**, la que contiene directamente los archivos `.wasm`.

Los efectos aparecen en el menú como `S_…`. Consulta **[INSTALL.md](INSTALL.md)** (en inglés) para actualizar, desinstalar y resolver problemas.

## Presets y Custom

Cada efecto incluye entre cinco y ocho looks con nombre, más **Custom** para el juego completo de controles.

Seleccionar un preset aplica sus valores al renderizar. El host actual de EffectCraft no mueve los controles al seleccionar un preset: es una limitación del host, no una carencia de la suite. Para animar un control con keyframes, usa **Custom**; un preset con nombre posee los controles que menciona.

## Requisitos

- **EffectCraft 0.26 o posterior** con soporte de WebAssembly ABI 2.
- **Solo CPU** — no hace falta GPU, CUDA ni Metal.
- Windows es la plataforma probada; los módulos son WebAssembly portátil.

### Límites conocidos

- Siete efectos de tiempo necesitan el import `ec.source_at` del host y no están en esta compilación: `S_FreezeFrame`, `S_TimeDisplace`, `S_TimeAverage`, `S_TimeSlice`, `S_TimeWarpRGB`, `S_Trails`, `S_TrailsDiffuse`.
- Los efectos que necesitan una segunda entrada de imagen (Z-depth, composites por capas, matching de mattes) o tracking tipo Mocha no están incluidos.
- Seleccionar un preset todavía no mueve los controles (limitación del host).
- Son aproximaciones clean-room basadas en descripciones públicas de comportamiento, no copias de ningún producto comercial.

## Clean-room

SapphireCraft es una implementación independiente. No contiene código, presets, valores de parámetros, recursos, miniaturas ni binarios descompilados de Boris FX / Sapphire. Se construyó a partir de descripciones públicas de comportamiento y código original.

**SapphireCraft no está afiliada a Boris FX, ni respaldada ni patrocinada por ella.**

## Comentarios

Abre un [issue](https://github.com/justanshh/sapphirecraft/issues) con:

- tu versión de EffectCraft y sistema operativo,
- el nombre del efecto y el preset (o los ajustes de Custom),
- qué esperabas y qué ocurrió, y si puedes un fotograma o un clip corto.

## Licencia

SapphireCraft es **freeware**: gratuito para descargar y usar en trabajos personales y comerciales. No puedes vender, cambiar de marca ni redistribuir compilaciones modificadas. Consulta [LICENSE](LICENSE).

---

Hecho por **Prism Studio**.
