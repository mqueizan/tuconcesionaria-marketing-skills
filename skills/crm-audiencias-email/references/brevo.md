# Brevo

Si hay MCP de Brevo, usarlo primero en lectura (listas, segmentos, plantillas, estadísticas). Crear borradores está permitido según config; enviar requiere aprobación.

## Flujos base

| Flujo | Público | Disparador | Objetivo |
|---|---|---|---|
| Alerta de búsqueda | Compradores con opt-in | Nueva publicación que coincide | Consultas |
| Consulta sin cerrar | Compradores que consultaron | X días sin actividad | Retomar contacto con el vendedor |
| Activación vendedor | Vendedores nuevos | Alta | Primeras 5 publicaciones en 7 días |
| Resumen vendedor | Vendedores activos | Semanal | Mostrar consultas y visitas; empujar a responder |
| Consultas sin responder | Vendedores | Consulta sin respuesta 24 h | Tasa de respuesta |

## Buenas prácticas

- Dominio de envío autenticado (SPF, DKIM, DMARC): verificar con el equipo técnico.
- Asunto concreto; un llamado a la acción.
- Probar con envío de prueba antes de pedir aprobación.
- Medir: entregados, aperturas (con cautela), clics, bajas, quejas y, sobre todo, la acción final (consulta, publicación).
