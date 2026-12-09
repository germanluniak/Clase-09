# Parte 0 · Preguntas de negocio · Checkout MiniModa (Test Run 2)

**Decisión:** decidir si la suite de Checkout MiniModa, después del Test Run 2, está en condiciones de avanzar a la siguiente etapa (liberación) o si hace falta otra ronda de correcciones y pruebas antes.

**Quién la toma:** el Product Owner de Checkout MiniModa. El QA Lead recomienda con base en su experiencia y la evidencia del reporte.

## Preguntas y KPI

| # | Pregunta de negocio | KPI | Numerador / denominador | Alcance | Meta de ejemplo |
|---|---------------------|-----|-------------------------|---------|-----------------|
| 1 | ¿Funciona lo que probamos? | Pass Rate (Test Run 2) | pasados / ejecutados | Corrida 2, 16 casos | ≥ 95 % |
| 2 | ¿Probamos lo que más importa? | Critical Path Coverage (+ Critical Path Approval al lado) | ejecutados del camino / planificados del camino (aprobación: pasados / ejecutados del camino) | CC-01 a CC-06 | Cobertura 100 %; aprobación 100 % |
| 3 | ¿Qué nos falta corregir y cuán grave es? | Open Defects | cantidad en estado abierto, por severidad alta / media / baja | Solo abiertos | 0 altas abiertas |
| 4 | ¿Los resultados son confiables o cambian entre corridas? | Instability | casos que cambiaron de resultado entre corrida 1 y 2 / casos ejecutados en ambas | 16 casos | ≤ 5 % |

## Valores de control (calculados a mano desde los CSV, para validar contra Data Studio)

- Pass Rate: 13/16 = 81,25 %
- Critical Path Coverage: 6/6 = 100 %; Critical Path Approval: 4/6 = 66,7 %
- Open Defects: 5 (2 altas, 2 medias, 1 baja)
- Instability: 2/16 = 12,5 %
