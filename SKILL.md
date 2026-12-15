---
name: activos
description: Escribe el kit de comunicación de un cliente de Mister Robot (profesional de la salud) a partir de la información de su negocio o su propuesta de valor; son 8 activos en archivos separados: propuesta de valor, 3 anuncios de 1 minuto, 12 reels educativos, 12 ideas de historias con stickers, guion de chat Conectar → Calificar → Convertir, bio de Instagram, textos de landing y guion de llamada de venta. Antes de escribir junta los datos que falten (de la carpeta del cliente, su marca o preguntándole a Gus en un solo mensaje). Usar cuando el usuario escribe /activos con un cliente, texto o archivo, o pide "armá los activos / el kit de contenido de <cliente>", "propuesta de valor, anuncios y reels para…", "los textos del chat / la bio / la landing / el guion de llamada de <cliente>" (`/activos <cliente> <activo>` hace solo ese).
---

# /activos — negocio del cliente → 8 activos de comunicación

Hablarle al usuario en español rioplatense, corto. Es la versión en skill de un GPT cuyas instrucciones están en `instrucciones-gpt.md`, en esta misma carpeta: si se cambia una regla de escritura acá, cambiarla también allá (y al revés).

**En otra compu:** donde dice «Gus», es quien usa la skill. Si no existe `~/Documents/Mister Robot/Producción/`, preguntar una vez en qué carpeta están los clientes y usar esa. Las marcas, `qmd` y las skills `/marca`, `/motion` y `/edicion` son opcionales: si no están, seguir sin ellas y no ofrecerlas.

## 0 · Entrada y datos
1. **Cliente:** sacarlo del pedido. Carpeta = `~/Documents/Mister Robot/Producción/<Cliente>/` (buscar por nombre aproximado con `ls`). Si no existe, preguntar si se crea.
2. **Juntar lo que ya hay, sin preguntar:**
   - Texto o archivo que pasó Gus (propuesta de valor, notas de la llamada, sitio).
   - La carpeta del cliente: propuestas, `*_MARCA/.work/web.json` y `textos.json`, `guiones_*.md`, `.srt`, LEEME.
   - Su marca, si existe: `~/.config/motion/brands/<slug>/IDENTIDAD.md` y `brand.json` (tono y adjetivos).
   - Opcional: `qmd search "<nombre>" -c boveda -n 10` desde `~/Documents/Mister Robot/Knowledge/` (notas de cliente en `20 Wiki/`). Abrir el archivo antes de usar un dato.
3. **Datos necesarios** (los 10 del GPT): nombre, título y especialidad · consultorio o marca · ciudad y modalidad · tratamiento principal a vender · paciente ideal (edad, género, situación, qué probó) · problemas que resuelve y qué consigue el paciente · diferencial · tono · canal de contacto · datos reales usables (años, casos, testimonios).
   - **Imprescindibles:** nombre y título, tratamiento, paciente ideal, problemas. Si falta alguno, preguntar **todo lo que falte en un solo mensaje** y no escribir nada hasta tenerlo.
   - El resto se completa con criterio prudente y se lista como duda al entregar.
4. **Alcance:** por defecto los 8. Si Gus nombra uno o algunos (`/activos maria-gomez anuncios bio`), solo esos.

## 1 · Escribir
Seguir las secciones **«Idioma y voz»**, **«Paso 3 · Generar»** y **«Reglas que nunca se rompen»** de `instrucciones-gpt.md` (leerlo entero antes de escribir). Diferencias con el GPT:
- Se escriben todos seguidos, sin preguntar «¿Sigo?».
- **No repetir temas:** los reels y anuncios no repiten temas de `guiones_*.md` ni de videos que el cliente ya tenga en la carpeta. Los 12 reels de acá son educativos: no reemplazan a los 10 de venta y 10 orgánicos de `/marca guiones`.
- Para la voz de anuncios y reels vale también, si existe, `~/.claude/skills/marca/assets/guiones/GUIA.md` (secciones Voz y Nunca).
- Bio: contar los caracteres con `python3 -c 'print(len("…"))'`, no a ojo.
- Datos de otros clientes o de Mandarina: nunca.

## 2 · Guardar
En `Producción/<Cliente>/activos/`, un archivo por activo (si ya existe la carpeta, preguntar si se pisa o se crea `activos-<AAAA-MM-DD>/`):

```
01-propuesta-de-valor.md
02-anuncios.md
03-reels.md
04-historias.md
05-chat.md
06-bio-instagram.md
07-landing.md
08-llamada-de-venta.md
```
- Cada archivo empieza con `# <Activo> — <Nombre del profesional>` y no tiene notas internas: es para mandarle al cliente.
- Las dudas (datos completados con criterio, cosas a confirmar) van en `00-dudas.md`, que no se le manda al cliente, y en el chat.
- Antes de entregar: `grep -rnE '\b(tú|usted|puedes|tienes|quieres)\b' activos/` no tiene que devolver nada (voseo). Revisar que ningún anuncio afirme una condición de salud de quien lee.

## 3 · Entregar
`SendUserFile` con los archivos y respuesta corta: dónde quedaron, qué datos se completaron con criterio (de `00-dudas.md`) y, si corresponde, que los anuncios se pueden pasar a `/motion` o `/edicion` y la bio o la landing a `/marca`.

## Nunca
- Publicar ni subir estos textos a artifacts o servicios externos sin el OK de Gus: tienen datos del cliente.
- Inventar cifras, años, títulos, resultados, testimonios ni casos.
