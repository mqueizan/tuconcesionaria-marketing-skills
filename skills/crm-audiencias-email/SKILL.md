---
name: crm-audiencias-email
description: Datos de compradores y vendedores de Tu Concesionaria para marketing — audiencias para Meta/Google, conversiones del lado servidor, email con Brevo y WhatsApp, con consentimiento. Úsalo para segmentar, recuperar consultas, nutrir vendedores y retroalimentar plataformas. No sube datos ni envía sin aprobación.
---

# Audiencias, conversiones y email

## Principios

- Primero consentimiento, después uso. Sin registro de cómo y cuándo se obtuvo el permiso, el dato no se usa para marketing. Base: `references/consentimiento-ar.md`.
- Mínimo dato necesario. Normalizar y aplicar hash cuando la plataforma lo exija; nunca pegar datos personales crudos en chats, documentos o tickets.
- Subir audiencias, enviar eventos de conversión masivos y enviar campañas: siempre con aprobación.

## Tareas

1. **Conversiones**: definir los eventos que importan (consulta, consulta respondida, alta de vendedor) y cómo llegan a Meta/Google del lado servidor. Ver `references/conversiones.md`.
2. **Audiencias**: compradores que consultaron (para excluir o reimpactar), vendedores activos (excluir de captación), prospectos de vendedor. Siempre excluir a quien pidió baja.
3. **Email (Brevo)**: `references/brevo.md`.
   - Compradores: alertas de nuevas publicaciones según lo que buscaron (con opt-in), recordatorio de consulta sin respuesta.
   - Vendedores: activación (primeras publicaciones), resumen semanal de consultas, aviso de consultas sin responder.
4. **WhatsApp**: solo con opt-in y plantillas aprobadas por Meta; sin envíos masivos fríos.

## Calidad

- Deduplicar, validar formato de teléfono/email, marcar origen y fecha.
- Medir entregabilidad (rebotes, quejas, bajas) y cortar segmentos que la dañen.

## Entrega

Definición de segmento o flujo, campos usados, base de consentimiento, métrica de éxito y pedido de aprobación si hay envío o subida.
