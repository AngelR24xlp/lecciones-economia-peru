# Lecciones de economía general e internacional: edición Perú

Manual de Lecciones de economía general e internacional en base a las fuentes de de datos macional del Peru,  ejemplos por casos y datos del Perú (BCRP, INEI, MEF, SBS, organismos reguladores, agroexportación y minería).

## Estado

Primera versión en construcción.

- **88 temas** en el índice (sin A31 y B40, igual que el original).
- **21 capítulos redactados**: A8, A20, B2, B5 y B15, y todo el bloque de Macroeconomía (A29 a A45).
- 67 capítulos son esqueletos con el ejemplo peruano previsto.

## Cómo compilar

Requiere [Quarto](https://quarto.org/) 1.4 o superior.

```bash
quarto preview   # servidor local con recarga
quarto render    # genera el sitio en _book/
```

## Publicación

El flujo `.github/workflows/publish.yml` compila el libro y lo publica en GitHub Pages en cada *push* a `main`. Para activarlo, en el repositorio entra en **Settings → Pages** y elige **Source: GitHub Actions**.

## Datos

Las cifras reales llevan enlace a la fuente y fecha de corte (noviembre de 2026). Los ejemplos con hogares, empresas o proyectos hipotéticos se marcan como **ilustrativos**.

## Licencia y atribución

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es), la misma licencia de la obra original. Es una adaptación no oficial: el autor original no la ha revisado ni avalado. Más detalles en `creditos.qmd`.
