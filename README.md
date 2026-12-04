# FatalityCheck — Sitio Web

Corpus longitudinal de accidentes fatales en minería EE.UU. · MSHA 30 CFR Part 50 · 1995–2026

**URL:** https://invictumspa.github.io/fatalitycheck/

## Estructura

```
fatalitycheck-web/
├── index.html          # Página principal + KPIs + gráficos + generador de checklists
├── corpus.html         # Explorador del corpus (búsqueda + filtros)
├── statistics.html     # Estadísticas detalladas
├── bias.html           # Análisis de sesgos cognitivos MAP-v1
├── about.html          # Información del proyecto
├── 404.html            # Página de error
├── manifest.json       # PWA manifest
├── robots.txt          # SEO
├── sitemap.xml         # SEO sitemap
├── _config.yml         # GitHub Pages (Jekyll)
├── css/style.css       # Estilos globales
├── js/
│   ├── data.js         # Motor de consultas y datos
│   └── app.js          # Componentes UI y charts
├── data/
│   ├── corpus_v572.json   # Corpus completo (1,656 registros)
│   ├── summary_v572.json  # Resumen estadístico
│   └── corpus_v572.csv    # Exportación CSV
└── .github/workflows/
    └── deploy.yml      # GitHub Actions (auto-deploy)
```

## Deploy en GitHub Pages

1. Crear repositorio GitHub: `invictumspa/fatalitycheck`
2. Subir todos los archivos al branch `main`
3. Ir a: Settings → Pages → Source: Deploy from branch `main` `/` (root)
4. O bien: usar GitHub Actions (`.github/workflows/deploy.yml`)
5. URL resultante: `https://invictumspa.github.io/fatalitycheck/`

## Tecnologías

- HTML5 / CSS3 / JavaScript vanilla (sin frameworks)
- Chart.js 4.4 (CDN) para gráficos
- Sin backend — datos estáticos en JSON
- Compatible con GitHub Pages (Jekyll estático)

## Corpus S572

_Métricas de cobertura/correlación: validación S541-S542 (no recalculadas; conteos S572: 1,656 registros, 2026 = 25)._

- 1,656 registros activos · 79 parámetros
- Cobertura 99.7% · Pearson r=0.970
- Completitud 99.9% (≥75/79 campos)
- total_errors: 0

## Checklists v2.05 (auditados 2026-12-04)

Generados automáticamente desde el corpus. 320 combinaciones únicas tipo×equipo.

- **320 checklists** · cobertura exhaustiva del corpus S572
- **20 tipos de accidente** × **111 equipos** únicos
- Formato v2.05: Sección A (sesgos cognitivos, 1ª persona positiva) + Sección B (controles de seguridad, imperativo)
- Correcciones aplicadas: P1-A (54 títulos nominales → imperativos), P1-B (7 ítems condicionales → afirmativos directos), P2-A (fallback por tipo para combos con <3 controles B), P2-B (ítem largo acortado)
- Auditoría: 100% cumplimiento formato · 0 condicionales en Sección A · 63/63 títulos B en imperativo

**Invictum SPA · Copiapó, Chile · 2026**
