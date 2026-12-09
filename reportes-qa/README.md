# Reporte de métricas de QA

Reporte de Checkout MiniModa (datos de ejemplo, Test Run 2) armado en Data Studio a partir de una copia de Google Sheets.

- [Ver interactivo](https://datastudio.google.com/reporting/65215904-e17a-4246-89bf-8d32d17a80bf)
- [Ver PDF](mi-reporte.pdf)

## KPI

| Nombre | Fórmula | Decisión que informa | Valor (corrida 2) |
|--------|---------|----------------------|-------------------|
| Pass Rate (Test Run 2) | casos pasados / casos ejecutados, en la corrida 2 | Si lo que se probó funciona lo suficiente para avanzar a liberación | 81,25 % (13/16) |
| Critical Path Coverage | ejecutados del camino crítico / planificados del camino crítico (al lado, Critical Path Approval: pasados / ejecutados del camino) | Si se probó lo que más importa y si ese camino está aprobado, no solo cubierto | 100 % (6/6); Approval 66,67 % (4/6) |
| Open Defects | cantidad de defectos en estado abierto, por severidad (alta, media, baja); los cerrados no entran | Cuánto falta corregir y cuán grave es antes de liberar | 5 (2 altas, 2 medias, 1 baja) |
| Instability | casos que cambiaron de resultado entre corrida 1 y 2 / casos ejecutados en ambas | Si los resultados son confiables o cambian de una corrida a otra | 12,50 % (2/16) |

## Cómo leer los colores

Cada tarjeta se colorea según qué tan lejos está de su meta (metas de ejemplo definidas en [parte-0-preguntas-de-negocio.md](parte-0-preguntas-de-negocio.md)):

- **Verde:** cumple la meta.
- **Amarillo:** cerca de la meta.
- **Naranja:** alerta.
- **Rojo:** crítico.

En el gráfico de defectos abiertos, la severidad usa rojo (alta), naranja (media) y amarillo (baja). En la tabla, las filas con resultado «fallado» se resaltan en rosado. El color nunca va solo: cada tarjeta tiene su título y el reporte incluye una leyenda.

## Datos de ejemplo

- [resultados-largo.csv](resultados-largo.csv): resultados por caso y corrida.
- [defectos.csv](defectos.csv): defectos con estado y severidad.

Son datos ficticios de práctica, sin información real ni personal.

## Conclusión y acción

Conclusión y acción: Con los datos de la corrida 2, el checkout todavía no está listo para liberarse. El Pass Rate es 81,25 % (13 de 16 casos), por debajo de la meta de 95 %. El camino crítico está 100 % cubierto, pero solo 66,67 % aprobado (4 de 6): se probó todo lo importante, pero dos de esos casos fallan, así que la cobertura sola da una falsa tranquilidad. Hay 5 defectos abiertos, 2 de ellos de severidad alta, y la meta es cero altas abiertas. Además, la inestabilidad es de 12,50 % (2 de 16 casos cambiaron de resultado entre corridas), por encima del 5 % esperado, así que parte de los resultados todavía no es confiable. Acción: no liberar; corregir primero los 2 defectos altos y los 2 casos fallidos del camino crítico, y repetir la ejecución de esos casos más los 2 inestables en una corrida 3 antes de volver a decidir.
