# Reporte de métricas de QA

Reporte de Checkout MiniModa (datos de ejemplo, Test Run 2) armado en Data Studio a partir de una copia de Google Sheets.

- [Ver interactivo](https://datastudio.google.com/reporting/65215904-e17a-4246-89bf-8d32d17a80bf)
- [Ver PDF](mi-reporte.pdf)

## Captura del tablero (opcional)
<!-- ![Captura del reporte](captura-tablero.png) -->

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

<!-- Escribila vos (4 a 8 renglones, empezando con «Conclusión y acción:»). -->
