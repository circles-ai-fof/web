# Starter Web — Circles AI

Sitio inicial self-contained para `circles-ai-fof/web` → `circles-ai.ai`.

## Qué es esto

Un `index.html` único, sin build, sin dependencias externas, listo para
servirse por GitHub Pages. Lleva la marca, los 3 pilares, el pipeline,
los productos, los stats y el contacto. Suficiente para no estar vacío
mientras armas la versión pulida con Lovable / v0 / un constructor pro.

## Cómo subirlo al repo `web`

```bash
# Después de crear el repo circles-ai-fof/web (Public)
cd <carpeta-vacía-de-trabajo>
git clone https://github.com/circles-ai-fof/web.git
cd web

# Copia los 3 archivos de esta carpeta starter aquí:
#   - index.html
#   - CNAME
#   - README.md (opcional — reemplaza el README inicial)

# Commit + push
git add .
git commit -m "feat: landing inicial Circles AI"
git push origin main
```

## Activar GitHub Pages

1. https://github.com/circles-ai-fof/web/settings/pages
2. Source: **Deploy from a branch**
3. Branch: `main` · folder: `/ (root)`
4. Custom domain: lo lee del `CNAME` (`circles-ai.ai`) automáticamente
5. Click "Save"

## Configurar DNS

Si el sitio va a vivir en `circles-ai.ai` (raíz del dominio):

En el registrar, configura **A records** apuntando a las IPs de GitHub Pages:

```
A   @   185.199.108.153
A   @   185.199.109.153
A   @   185.199.110.153
A   @   185.199.111.153
AAAA @  2606:50c0:8000::153
AAAA @  2606:50c0:8001::153
AAAA @  2606:50c0:8002::153
AAAA @  2606:50c0:8003::153
```

Para `www.circles-ai.ai` adicionalmente:
```
CNAME   www   →   circles-ai-fof.github.io
```

Si decides usar `fof.circles-ai.ai` (subdominio) en lugar de la raíz,
cambia el contenido del archivo `CNAME` a `fof.circles-ai.ai` y crea
solo el CNAME en DNS (no los A records).

## Iteración recomendada

1. Sube este starter HOY → `circles-ai.ai` ya está vivo.
2. Toma el prompt `arquitectura/prompt_landing_circles_ai_v1.txt`.
3. Pégalo en **Lovable** (https://lovable.dev) o **v0** (https://v0.dev).
4. Itera ahí hasta tener la versión pulida.
5. Cuando esté lista, reemplaza este `index.html` con el build de Lovable/v0.
6. Mantén el `CNAME` — el dominio no cambia.

## Personalización rápida sin tocar Lovable

Si quieres ajustes mínimos antes de pulir, edita directamente `index.html`:

- **Paleta:** las variables CSS están al inicio del `<style>` (líneas ~10-15).
- **Copy del hero:** busca `<h1>` y `<p class="sub">`.
- **Productos:** sección `<section id="productos">` — añade más `.product` cards.
- **Email:** busca `hola@circles-ai.ai` (aparece 1 vez en el contacto y 1 en footer).

## Score esperado

- Lighthouse Performance: > 95 (HTML estático, CSS inline, sin JS bloqueante)
- Lighthouse Accessibility: > 90 (contraste alto, semántica clara)
- Tamaño total: < 25 KB (un solo archivo, sin imágenes externas)
