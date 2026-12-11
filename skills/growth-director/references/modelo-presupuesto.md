# Modelo de presupuesto (marketplace)

Todas las tasas salen del histórico propio, por canal y por segmento (usados/0 km, zona).

## Lado comprador

```
consultas = Σ canal (inversión_canal / costo_por_visita_canal) × tasa_visita→consulta
consultas_calificadas = consultas × tasa_calificación
costo_por_consulta_calificada = inversión / consultas_calificadas
```
Hacia atrás: `inversión = consultas_meta / (tasa_visita→consulta × tasa_calificación) × costo_por_visita`.

## Lado vendedor

```
vendedores_nuevos = prospectos_contactados × tasa_respuesta × tasa_alta × tasa_activación
costo_por_vendedor_activo = costo_captación / vendedores_nuevos
```
Activo = publicó y respondió al menos una consulta en el período (ajustar con el Board).

## Valor y límite de gasto

```
valor_vendedor = ingreso_mensual_por_vendedor × meses_de_permanencia (bonificados: 0 de ingreso, valor por oferta)
costo_máximo_por_vendedor = valor_vendedor × % destinable
```
Si todavía no hay ingresos, el límite lo fija el Board como presupuesto de inversión; dejarlo explícito.

## Escenarios

| Escenario | Tasas | Costos |
|---|---|---|
| Conservador | P25 | P75 |
| Probable | P50 | P50 |
| Optimista | P75 | P25 |

Sensibilidad obligatoria: empeorar 30% la tasa más débil (suele ser la respuesta del vendedor).

## Notas

- Una consulta sin respuesta del vendedor no vale para el comprador ni para el vendedor; medirla.
- Inflación: fechar precios y revisar supuestos de costo cada semana.
