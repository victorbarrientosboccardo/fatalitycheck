# FatalityCheck — CHANGELOG v2.05 · S572

**Fecha de auditoría:** 2026-12-04  
**Corpus:** S572 · 1,656 registros · 1995–2026  

---

## Versión v2.05 (2026-12-04)

### Correcciones aplicadas al generador de checklists

#### P1-A — Títulos Sección B: nominales → imperativos
- **54 títulos** convertidos de forma nominal a imperativo directo
- Ejemplo: `"Aislamiento total del equipo"` → `"Bloquea, etiqueta y verifica cero energía antes de intervenir"`
- Resultado: **63/63 títulos únicos en imperativo** (100%)

#### P1-B — Ítems Sección A: condicionales → afirmativos directos
- **7 ítems** (+ 2 variantes de texto exacto) convertidos
- Se eliminaron frases `"Si..."` y `"Antes de..."` como inicio de ítem
- Ejemplo: `"Si tengo una duda sobre la tarea, pregunto antes de empezar."` → `"Pregunto cuando tengo dudas. No empiezo con incertidumbre."`
- Resultado: **0 condicionales en Sección A** (100%)

#### P2-A — Fallback por tipo de accidente
- Implementado sistema de categorías de respaldo para combos con <3 controles B
- **37 → 8 checklists** con solo 3 ítems B (reducción 78%)
- Los 8 restantes son casos genuinamente edge (N/D, asfixia, Longwall, Herramienta manual portátil)

#### P2-B — Ítem largo acortado
- 1 ítem con 134 caracteres en Sección A reformateado para mejor legibilidad

---

### Cobertura de checklists

| Métrica | Valor |
|---------|-------|
| Total checklists generados | **320** |
| Tipos de accidente únicos | 20 |
| Equipos únicos | 111 |
| Cobertura corpus | Exhaustiva (todos los combos tipo×equipo con ≥1 fatalidad) |
| Combos con solo 1 registro | 168 (52.5%) |
| Combos excluidos (equipo N/D) | 2 |

### Archivos actualizados

- `index.html` — versión v2.05, APP_VERSION, service worker
- `README.md` (web) — sección checklists v2.05
- `data/summary_v572.json` — sección `checklists` con auditoría completa
- `app/src/main/res/values/strings.xml` (Android) — corpus_version + checklists_version
- `app/src/main/res/raw/summary_v572.json` (Android) — sincronizado con web

---

## Versión v2.04 (2026-11-19)

Generación inicial de 320 checklists desde corpus S572.  
Formato: Sección A (sesgos cognitivos) + Sección B (controles de seguridad).

---

**Invictum SPA · Copiapó, Chile · 2026**
