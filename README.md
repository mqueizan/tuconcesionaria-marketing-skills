# tuconcesionaria-marketing-skills

Skills para los agentes de marketing y crecimiento de **Tu Concesionaria** (tuconcesionaria.com.ar), marketplace de autos de Argentina.

El marketplace tiene dos lados y los skills trabajan los dos:
- **Compradores**: más consultas reales sobre publicaciones activas.
- **Vendedores**: más concesionarias y agencias publicando y respondiendo.

Compatibles con Paperclip, Claude Code y Claude: cada skill es una carpeta con `SKILL.md` (frontmatter `name` + `description`) y `references/` que se cargan solo cuando hacen falta.

## Skills

| Skill | Para qué | Ejecuta | Requiere aprobación del Board |
|---|---|---|---|
| `growth-director` | Estrategia, metas, presupuesto, escenarios, revisión semanal, coordina | Planes, modelos, informes | Toda campaña y todo gasto |
| `panel-tuconcesionaria` | Usar las herramientas vía MCP: panel de agentes (video desde foto, limpieza de fotos), extensión de Marketplace, redes, Search Console, Analytics | Lecturas y acciones permitidas por `config` | Publicar, gastar, enviar |
| `paid-media` | Meta, Google, TikTok, ChatGPT Ads | Diagnóstico y borradores | Lanzar, escalar, gastar |
| `captacion-vendedores` | Conseguir concesionarias y agencias que publiquen | Listas, propuestas, borradores | Envíos |
| `crm-audiencias-email` | Audiencias, conversiones, Brevo, WhatsApp, consentimiento | Segmentos y borradores | Subir datos, envíos |
| `redaccion-automotor` | Investigación, notas, edición, derivados para redes | Notas y borradores | Publicación (salvo calendario aprobado) |
| `seo-geo` | SEO del marketplace + visibilidad en respuestas de IA | Auditorías, briefs | Cambios en el sitio |
| `mejora-continua` | Retrospectivas y propuestas de cambio con evidencia | Propuestas en `learning/` | Todo cambio a skills |

Un SKILL.md no da acceso a nada por sí solo. El acceso lo dan los MCP/conectores configurados en Paperclip y los permisos de `config/proyecto.yaml`.

## Estructura

```
skills/      Un directorio por skill (importable)
config/      proyecto.example.yaml: negocio, herramientas MCP, permisos
learning/    Experimentos, propuestas, verificaciones, evaluaciones
docs/        AUDITORIA, IMPLEMENTACION, EVALUACION
```

## Cargar en Paperclip

1. Subir este repo a GitHub.
2. En la página Skills de la empresa, pegar la URL del repo y Add. Paperclip detecta cada `SKILL.md` y lo fija a un commit.
3. Asignar skills a agentes (sugerido):
   - CMO / Growth: `growth-director`, `paid-media`, `crm-audiencias-email`, `panel-tuconcesionaria`, `mejora-continua`
   - Contenido / SEO: `redaccion-automotor`, `seo-geo`, `panel-tuconcesionaria`
   - Comercial: `captacion-vendedores`, `crm-audiencias-email`
4. Configurar en Paperclip los MCP del panel y de las redes, y completar `config/proyecto.yaml`.

## Regla de oro

Toda campaña la aprueba el Board (Marcelo). El agente presenta: qué es, cómo va a ser, objetivo, duración y presupuesto. Formato en `skills/panel-tuconcesionaria/references/aprobaciones.md`.
