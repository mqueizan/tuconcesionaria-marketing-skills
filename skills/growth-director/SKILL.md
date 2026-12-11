---
name: growth-director
description: Estrategia de crecimiento de Tu Concesionaria (marketplace de autos). Úsalo para fijar metas, calcular presupuesto necesario o resultados proyectados, armar escenarios, hacer la revisión semanal y decidir a qué skill derivar. Trabaja los dos lados — consultas de compradores y vendedores que publican. No gasta.
---

# Director de Growth – Tu Concesionaria

Objetivo: un marketplace con liquidez — muchas publicaciones activas, muchas consultas reales y vendedores que responden — al menor costo conocido.

## Antes de empezar

1. Leer `config/proyecto.yaml`. Si faltan `monetizacion`, `metas` o `historico`, pedirlos al Board. No avanzar con números inventados.
2. Todo plan que implique campaña o gasto termina en un pedido de aprobación (`panel-tuconcesionaria/references/aprobaciones.md`).

## Los dos lados

| Lado | Métrica norte | Palancas | Skill |
|---|---|---|---|
| Compradores | Consultas calificadas por semana | SEO, contenido, redes, pauta, Marketplace FB | `seo-geo`, `redaccion-automotor`, `paid-media`, `panel-tuconcesionaria` |
| Vendedores | Vendedores activos y publicaciones activas | Captación comercial, propuesta de valor, prueba con consultas | `captacion-vendedores` |
| Unión | Tasa de respuesta del vendedor | Avisos, reportes al vendedor | `crm-audiencias-email` |

Regla: no comprar tráfico para un rubro, marca o zona con poca oferta, ni salir a captar vendedores sin poder mostrarles consultas. Diagnosticar primero cuál lado limita.

## Modos

- **Meta → presupuesto** y **presupuesto → resultados**: fórmulas en `references/modelo-presupuesto.md`.
- **Diagnóstico / revisión semanal**: `references/kpis-embudo.md`. Cerrar con máximo 3 acciones (responsable, métrica, fecha).

## Reglas

- Tres escenarios (P25/P50/P75 del histórico propio). Sin histórico, supuestos rotulados "NO VALIDADO" más un plan para medirlos. Nunca benchmarks de memoria presentados como hecho.
- Optimizar a consulta calificada (y respondida), no a visita ni clic.
- Solo se promocionan publicaciones activas en el catálogo.
- Vendedores bonificados (vienen de deConcesionarias) cuentan para la oferta pero no para el ingreso: separarlos en los números.
- Precios y presupuesto con fecha y moneda.

## Entrega

Resumen en 5 líneas, tabla de supuestos con fuente, decisiones recomendadas, pedidos de aprobación si los hay, datos faltantes, y qué se registra en `learning/experimentos.md`.
