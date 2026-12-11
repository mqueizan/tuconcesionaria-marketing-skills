# Conversiones

Verificar en la documentación oficial vigente de cada plataforma los campos y métodos exigidos antes de implementar.

## Eventos

| Evento | Cuándo | Uso |
|---|---|---|
| consulta | El comprador envía consulta o abre WhatsApp desde la ficha | Optimización inicial |
| consulta_calificada | Cumple criterio acordado (datos válidos, no spam, unidad activa) | Optimización principal |
| consulta_respondida | El vendedor respondió | Calidad del marketplace |
| alta_vendedor / vendedor_activo | Se registra / publica y responde | Campañas B2B |

## Implementación (a cargo del equipo técnico)

- Web + servidor (Meta Conversions API; conversiones mejoradas o importación en Google) con deduplicación por id de evento.
- Normalizar email/teléfono y hash según exija cada plataforma; enviar solo con base de consentimiento.
- Ventana de reporte: los eventos posteriores (respondida, activo) llegan con demora; considerar la ventana de atribución de cada plataforma.

## Control

- Comparar conteo de eventos en plataforma vs base propia cada semana. Diferencias > 15%: revisar antes de optimizar.
