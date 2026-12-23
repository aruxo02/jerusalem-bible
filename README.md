# Catholic Bible — web de la app

Página de presentación, política de privacidad y ayuda de la app **Catholic Bible** (la edición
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

Ahora `main` solo tiene una página «Coming soon». Primero, lleva este contenido a `main` (fusiona
en `main` la rama de trabajo de la web). Después: Settings → Pages → Build and deployment → Source:
**Deploy from a branch** → Branch: **main** y carpeta **/ (root)** → Save.

La app enlaza `privacidad.html` (Settings → Support the app); el nombre del fichero no debe
cambiar.

## Capturas

Hechas con la app en inglés terminada (4.4.4), en su versión web, con Playwright: región
**Estados Unidos**, jueves **28 de enero de 2027** (santo Tomás de Aquino), por la mañana. No
hay textos inventados: ninguna captura enseña experiencias ni sugerencias (la versión web no llega
al servidor, así que la tarjeta de Experiencias no sale en Inicio). Si algún día se quiere una
captura de Experiencias, que sea con experiencias reales ya publicadas.

| Carpeta | Tamaño | Ficheros |
| --- | --- | --- |
| `img/capturas/` | 430 × 932 (.webp) | `00-inicio` (la de la portada) y las nueve de abajo |
| `tienda/google-play/capturas/` | 1080 × 1920 (.png) | las nueve (Google Play admite 8: deja fuera la última) |
| `tienda/app-store/iphone-6.9/` | 1290 × 2796 (.png) | las nueve |
| `tienda/app-store/ipad-13/` | 2064 × 2752 (.png) | las nueve |

Orden: `01-misa` (Misa del día), `02-laudes`, `03-biblia` (Juan 1), `04-catena` (comentario del
Evangelio), `05-santo` (santo Tomás de Aquino), `06-cantoral` («The Lord Is My Shepherd»),
`07-catecismo`, `08-leccionario` (Leccionario con el selector de fecha), `09-oraciones`.

Falta el vídeo del servicio en primer plano (campana del silencio) que pide Google Play, grabado
con la app en inglés: ver `tienda/`.

## El nombre

La app se llama **Catholic Bible** (en las tiendas, «Catholic Bible (parallels)»; paquete
`com.lopezotero.catholicbible`). Antes se llamaba «Jerusalem Bible», que es el título de una
traducción con derechos (Darton, Longman & Todd y Penguin Random House); la app usa la World
English Bible. No usar aquel título en la web, la ficha, las palabras clave ni las imágenes, salvo
para aclarar que no es ese texto. El repositorio conserva el nombre `jerusalem-bible` porque la app
enlaza aquí su política de privacidad: no renombrarlo.

## Cuando la app esté publicada

En `index.html`, cambia los dos botones «Coming soon» por los enlaces de Google Play y del
App Store (hay un comentario justo encima que indica cómo).

Contacto: López Otero · moilopote@gmail.com
