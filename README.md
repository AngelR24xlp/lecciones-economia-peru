# Lecciones de economía general e internacional: edición Perú

Adaptación al contexto peruano del manual abierto [*Lecciones de economía general e internacional*](https://librovol1.arturolorenzo.com/) de Arturo Lorenzo. Conserva el índice y la plantilla de cada tema, y sustituye los ejemplos por casos y datos del Perú (BCRP, INEI, MEF, SBS, organismos reguladores, agroexportación y minería).

## Estado

Primera versión en construcción.

- **88 temas** en el índice (sin A31 y B40, igual que el original).
- **9 capítulos redactados**: A8, A20, A30, A36, A39, A41, B2, B5 y B15.
- 79 capítulos son esqueletos con el ejemplo peruano previsto.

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
