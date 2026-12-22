# Jerusalem Bible — web de la app

Página de presentación, política de privacidad y ayuda de la app **Jerusalem Bible** (la edición
en inglés) para Android e iOS, publicada con GitHub Pages:

- Presentación: https://aruxo02.github.io/jerusalem-bible/
- Política de privacidad: https://aruxo02.github.io/jerusalem-bible/privacidad.html
- Ayuda (URL de asistencia): https://aruxo02.github.io/jerusalem-bible/ayuda.html
- Ficha para las tiendas: https://aruxo02.github.io/jerusalem-bible/tienda/

La web está en inglés. Sigue la misma estructura que
[biblia-jerusalen](https://github.com/aruxo02/biblia-jerusalen), la de la app en español.

## Qué hay

| Ruta | Contenido |
| --- | --- |
| `index.html` | Presentación de la app |
| `privacidad.html` | Política de privacidad (la que piden Google Play y App Store) |
| `ayuda.html` | Preguntas frecuentes y contacto |
| `tienda/` | Textos para copiar, respuestas a los cuestionarios, icono, gráfico destacado y capturas |
| `css/`, `fuentes/`, `img/` | Estilos, letras (Literata e Inter, licencia OFL) e imágenes |

Es HTML estático, sin dependencias ni compilación: se edita el fichero y GitHub Pages lo
publica en un minuto.

## Activar GitHub Pages (una sola vez)

Settings → Pages → Build and deployment → Source: **Deploy from a branch** → Branch:
**main** y carpeta **/ (root)** → Save.

## Faltan las capturas

Se harán con la app en inglés terminada. Mientras, `img/capturas/` tiene imágenes provisionales
(«Screenshot coming soon»): basta con sustituirlas, con el mismo nombre y tamaño.

| Carpeta | Tamaño | Ficheros |
| --- | --- | --- |
| `img/capturas/` | 430 × 932 (.webp) | `01-inicio` … `09-utilidades` |
| `tienda/google-play/capturas/` | 1080 × 1920 (.png) | los mismos nueve nombres |
| `tienda/app-store/iphone-6.9/` | 1290 × 2796 (.png) | los mismos nueve nombres |
| `tienda/app-store/ipad-13/` | 2064 × 2752 (.png) | los mismos nueve nombres |

Nombres: `01-inicio`, `02-biblia`, `03-versiculo`, `04-laudes`, `05-lecturas`, `06-rosario`,
`07-comparar`, `08-mapa`, `09-utilidades`.

Al subir las de `tienda/`, cambia en `tienda/index.html` cada lista de nombres por enlaces de
descarga. Falta también el vídeo del servicio en primer plano (campana del silencio), grabado con
la app en inglés.

## Cuando la app esté publicada

En `index.html`, cambia los dos botones «Coming soon» por los enlaces de Google Play y del
App Store (hay un comentario justo encima que indica cómo).

Contacto: López Otero · moilopote@gmail.com
