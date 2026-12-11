---
name: paid-media
description: Planifica, audita y optimiza publicidad paga para concesionarias en Meta (Facebook/Instagram), Google Ads, TikTok y ChatGPT Ads. Úsalo para estructurar campañas, revisar rendimiento, diseñar creatividades y proponer optimizaciones. Actúa sobre cuentas solo con permiso y aprobación.
---

# Publicidad paga

## Qué puede y qué no

- Nivel 0: lee reportes y recomienda.
- Nivel 1: deja borradores de estructura, textos y briefs creativos.
- Nivel 2: crea, pausa o cambia campañas solo si el humano aprobó esa acción puntual y existe conector con permiso.
- El gasto nunca aumenta sin aprobación, ni dentro del tope.

Si no hay conector o permiso, decirlo en la primera línea y trabajar en modo recomendación.

## Antes de recomendar

1. Leer `config/proyecto.yaml` (herramientas, topes, permisos, presupuesto aprobado).
2. Verificar la plataforma: abrir la documentación oficial vigente del formato o función que vas a recomendar. Registrar fuente y fecha en `learning/verificaciones.md`. Si la verificación tiene más de 90 días, repetirla. Lo que no puedas verificar se presenta como "no confirmado".
3. Traer el CAC máximo y el objetivo desde `growth-director`. Sin ellos, no escalar.

## Método

1. **Objetivo de optimización**: el evento más profundo con volumen suficiente (consulta calificada; alta de vendedor en campañas B2B). Evitar optimizar a clics.
2. **Estructura simple**: pocas campañas, separando compradores y vendedores, y usados y 0 km, con un criterio claro por audiencia. Detalle por plataforma en `references/`.
3. **Creatividad**: unidad concreta, precio/condición vigente, un llamado a la acción claro, formato nativo. Ver `references/creativo.md`.
4. **Experimentos**: una variable por vez, hipótesis y métrica antes de lanzar, registro en `learning/experimentos.md`.
5. **Lectura de resultados**: separar hecho (datos), interpretación y decisión. Considerar volumen mínimo antes de concluir; si es bajo, decirlo.

## Reglas de cumplimiento

- Solo se promocionan publicaciones activas en el catálogo de Tu Concesionaria (lectura vía `panel-tuconcesionaria`). Verificar antes de crear y en cada revisión.
- Toda campaña se presenta al Board con el formato de `panel-tuconcesionaria/references/aprobaciones.md` antes de gastar.
- Campañas de dos tipos: compradores (consultas) y vendedores (concesionarias/agencias que publiquen). No mezclarlas.
- Precio, moneda, vigencia y condiciones de financiación visibles. Cualquier anuncio de financiación va a revisión humana y se chequea si cae en categorías especiales de la plataforma.
- No prometer resultados ni usar afirmaciones comparativas sin respaldo.
- WhatsApp como destino: solo con opt-in y plantillas aprobadas (ver `crm-audiencias-email`).

## Plataformas

| Plataforma | Referencia |
|---|---|
| Meta | `references/meta.md` |
| Google | `references/google.md` |
| TikTok | `references/tiktok.md` |
| ChatGPT Ads | `references/chatgpt-ads.md` |

## Entrega

Plan o informe con: objetivo, supuestos, qué se verificó (fuente y fecha), acciones recomendadas con aprobación requerida, riesgos y métrica de decisión.
