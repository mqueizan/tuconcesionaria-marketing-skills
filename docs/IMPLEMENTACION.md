# Plan de implementación

## Qué necesita cada skill

| Skill | Herramientas (MCP/conectores) | Acceso inicial | Con aprobación del Board |
|---|---|---|---|
| growth-director | Analytics, Search Console, datos del marketplace | Lectura | Campañas, presupuesto |
| panel-tuconcesionaria | MCP del panel de agentes, extensión Marketplace FB (navegador), redes | Según `config > herramientas` | Publicar, gastar |
| paid-media | Meta Ads, Google Ads, TikTok Ads, ChatGPT Ads | Lectura | Crear, pausar, escalar, gastar |
| captacion-vendedores | Email/WhatsApp comercial, planilla o CRM | Borrador | Envíos |
| crm-audiencias-email | Brevo, Meta CAPI, Google conversiones | Borrador | Subir audiencias, enviar |
| redaccion-automotor | Búsqueda web, CMS del blog | Borrador | Publicar (o calendario aprobado) |
| seo-geo | Search Console, Analytics | Lectura sin límite | Cambios en el sitio |
| mejora-continua | `learning/` | Escritura en `learning/` | Todo cambio a skills |

Las integraciones no vienen con el skill: se configuran en Paperclip (MCP/adapters). Si una no está, el agente lo dice y trabaja en modo recomendación.

## Para el equipo técnico (Simón)

1. Exponer el panel de agentes como MCP: una herramienta por función (limpiar fotos, video desde foto, leer catálogo), lecturas separadas de acciones, modo prueba, respuesta con id/URL, token por agente revocable, log de auditoría.
2. Definir cómo un agente usa la extensión de Marketplace: necesita un navegador controlado (agente con navegador en Paperclip o computadora dedicada).
3. Conectar redes con un MCP de publicación (o programador de posts) y permisos de publicar sin permisos de administrar cuenta.
4. Search Console y Analytics: acceso de lectura.
5. Eventos de conversión del lado servidor (consulta, consulta respondida, alta de vendedor).

## Orden

1. **Semana 1 – Base.** Importar el repo en Paperclip. Completar `config/proyecto.yaml`. Conectar Search Console y Analytics. Correr `growth-director` → "diagnóstico inicial de los dos lados".
2. **Semana 2 – Contenido y SEO.** `seo-geo` audita; `redaccion-automotor` produce 4 notas con publicación manual. Medir % aprobado sin cambios mayores.
3. **Semana 3 – Panel y redes.** MCP del panel en modo prueba. Calendario de redes aprobado por el Board; el agente publica solo lo del calendario.
4. **Semana 4 – Vendedores.** `captacion-vendedores` arma lista de 50 prospectos en zonas con demanda; primera tanda de contactos con aprobación.
5. **Semana 5+ – Pauta.** Primera campaña chica aprobada (compradores o vendedores, una sola). Registrar experimento y correr `mejora-continua`.
6. Subir el nivel de acceso de una función solo si pasó `docs/EVALUACION.md` dos ciclos seguidos.

## Cadencias (heartbeats de Paperclip)

| Tarea | Frecuencia | Skill |
|---|---|---|
| Control de gasto y alertas | Diaria | paid-media |
| Pauta de noticias | Diaria | redaccion-automotor |
| Revisión de los dos embudos | Semanal | growth-director |
| Seguimiento de prospectos | Semanal | captacion-vendedores |
| Search Console + set de preguntas de IA | Mensual | seo-geo |
| Retrospectiva y propuestas | Quincenal y al cerrar campaña | mejora-continua |

## Seguridad

- Credenciales en el gestor de secretos de Paperclip, nunca en el repo ni en el contexto del agente.
- Tope de gasto también configurado en cada plataforma publicitaria.
- Kill switch: Marcelo puede pausar agentes y campañas.
