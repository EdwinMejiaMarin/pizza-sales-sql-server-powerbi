# Análisis de Ventas de Pizza con SQL Server y Power BI

**Español** | [English](README.md)

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-CSV%20source-217346?logo=microsoftexcel&logoColor=white)

**Demo en vivo:** [Abrir el dashboard interactivo de ventas de pizza](https://edwinmejiamarin.github.io/pizza-sales-sql-server-powerbi/) — demanda por mes/día/hora, mezcla de categorías y tamaños, pizzas top (demo estático en GitHub Pages, sin instalación).

![Dashboard de ventas de pizza](image.png)

Análisis de ventas de 2015 de una cadena de pizzas usando **SQL Server** para la exploración y **Power BI** para un dashboard ejecutivo. El proyecto responde preguntas prácticas: ¿cuánto vendimos, qué piden los clientes y cuándo está más ocupada la tienda?

---

## Problema de negocio y KPIs

Una pizzería necesita planificar personal, preparación y foco del menú. El análisis monitorea:

| KPI | Por qué importa |
|---|---|
| Ingresos, pedidos, pizzas vendidas, AOV | Demanda general y tamaño del ticket |
| Pizzas por pedido | Tamaño de la canasta y carga de preparación |
| Participación de ingresos por categoría y tamaño | Mezcla del menú y precios |
| Pedidos por día de semana, mes y hora | Programación de personal y preparación |
| Pizzas top / bottom e ingredientes | Racionalización del menú e inventario |

**Datos:** una tabla (`pizza_sales.csv`), 12 columnas, **48,620 líneas de pedido**, **21,350 pedidos**, **49,574 pizzas**, 2015-01-01 a 2015-12-31.

---

## Resultados principales

*Las métricas de abajo se recalcularon desde el `pizza_sales.csv` comprometido en el repo.*

| Métrica | Valor verificado |
|---|---:|
| Ingresos totales | **$817,860.05** |
| Pedidos | **21,350** |
| Pizzas vendidas | **49,574** |
| Valor promedio de pedido (AOV) | **$38.31** |
| Pizzas por pedido | **2.32** |
| Día pico | **Viernes — 3,538 pedidos** (menor: domingo 2,624) |
| Mes pico | **Julio — 1,935 pedidos** (menor: octubre 1,646, +17.6%) |
| Horas pico | **12:00–13:00** (2,520 / 2,455 pedidos) y **17:00–19:00** (2,336 / 2,399 / 2,009) |
| Pizza top por ingresos | **The Thai Chicken Pizza — $43,434.25** |
| Concentración de ingresos | **22 de 32 pizzas = 80% de los ingresos**; top 5 = 24.5% |

> **Nota de calidad de datos:** la captura de Power BI y `Results.txt` muestran actualmente **$883,760.30** de ingresos y **$41.39** de AOV, y algunos porcentajes de categoría/tamaño que no cuadran con el CSV comprometido (**$817,860.05** / **$38.31**). El dashboard y la salida SQL deben actualizarse desde el CSV; las cifras verificadas de arriba vienen de `pizza_sales.csv`. Por ejemplo, Results.txt reporta Classic con 32.36% de los ingresos, mientras que el CSV da 26.91% (la *cantidad* de Classic, 14,888, sí coincide con el CSV).

### Mezcla del menú (verificada)

| Categoría | Ingresos | Participación | Pizzas | Precio unitario prom. |
|---|---:|---:|---:|---:|
| Classic | $220,053.10 | **26.91%** | 14,888 | $14.80 |
| Supreme | $208,197.00 | 25.46% | 11,987 | $17.36 |
| Chicken | $195,919.50 | 23.96% | 11,050 | **$17.71** |
| Veggie | $193,690.45 | 23.68% | 11,649 | $16.61 |

| Tamaño | Ingresos | Participación | Pizzas |
|---|---:|---:|---:|
| Large (L) | $375,318.70 | **45.89%** | 18,956 |
| Medium (M) | $249,382.25 | 30.49% | 15,635 |
| Small (S) | $178,076.50 | 21.77% | 14,403 |
| XL | $14,076.00 | 1.72% | 552 |
| XXL | $1,006.60 | 0.12% | 28 |

**Hallazgos:**

- **Los ingresos están balanceados entre categorías**, pero **Classic** lidera volumen a un precio promedio menor; **Chicken** y **Supreme** ganan más por pizza.
- **Los tamaños Large y Medium generan 76.4% de los ingresos**; XL y XXL juntos son menos de 2%.
- **Las 5 pizzas top** son todas variantes de Chicken/Classic/Supreme: Thai Chicken, Barbecue Chicken, California Chicken, Classic Deluxe y Spicy Italian. La **Brie Carre Pizza** es la de menores ingresos ($11,588.50).
- **Ingredientes más usados (por cantidad vendida):** Garlic (27,913), Tomatoes (27,052), Red Onions (19,834), Red Peppers (16,562), Mozzarella Cheese (10,569), Pepperoni (10,540).
- La demanda tiene picos en **almuerzo y cena**; la noche tardía está casi vacía (23:00 tiene 28 pedidos; 09:00 tiene 1).

---

## Recomendaciones

1. **Programar personal y preparación para los picos de almuerzo (12:00–13:00) y cena (17:00–19:00)**, especialmente los viernes; reducir personal el domingo para alinearse con la menor demanda.
2. **Mantener listos los ingredientes de alta rotación** (garlic, tomatoes, red onions, red peppers, mozzarella, pepperoni) y monitorear desperdicio; impulsan la mayoría de las pizzas vendidas.
3. **Destacar pizzas Large y Medium** (76% de los ingresos) y promover **Chicken/Supreme** para mayor ticket manteniendo **Classic** para volumen.
4. **Racionalizar la cola larga:** 22 de 32 pizzas generan 80% de los ingresos; revisar o agrupar las de menor desempeño (Brie Carre, Green Garden, Spinach Supreme, Mediterranean, Spinach Pesto).
5. **Suavizar las caídas estacionales** (octubre, septiembre, febrero) con promociones y **actualizar el modelo de Power BI** desde el CSV verificado para que las tarjetas KPI y las participaciones de categoría/tamaño cuadren.

---

## Análisis en SQL Server

[`PizzaDB-SQL+PowerBI+Excel/SQLQuery.sql`](PizzaDB-SQL+PowerBI+Excel/SQLQuery.sql) contiene más de 15 consultas en dos secciones:

- **Sección A — KPIs principales:** ingresos, AOV, pizzas vendidas, pedidos, pizzas por pedido, participación por categoría y tamaño, top/bottom 5 pizzas por ingresos, cantidad y pedidos.
- **Sección B — preguntas propias:**

| # | Pregunta | Técnica |
|---|---|---|
| B1 | Pedidos por día de semana (lunes–domingo) | `CHOOSE` para números de día independientes del idioma |
| B2 | Pedidos e ingresos mensuales | agrupación y orden correcto de meses |
| B3 | Pedidos por hora | `DATEPART` |
| B4 | Top 3 pizzas por ingresos en cada categoría | CTE + `RANK() OVER (PARTITION BY ...)` |
| B5 | Crecimiento mensual de ingresos | `LAG` |
| B6 | Ingresos acumulados del año (YTD) | `SUM() OVER` |
| B7 | ¿Cuántas pizzas hacen 80% de los ingresos? | Pareto con funciones de ventana |
| B8 | Hora pico por día de semana | `ROW_NUMBER() OVER (PARTITION BY ...)` |
| B9 | Distribución de pizzas por pedido | CTE y distribución porcentual |
| B10 | Ingredientes más frecuentes | `STRING_SPLIT` + `CROSS APPLY` |

---

## Estructura del repositorio

```text
pizza-sales-sql-server-powerbi/
├── Dashboard/
│   └── PizzaDB.pbix
├── PizzaDB-SQL+PowerBI+Excel/
│   ├── pizza_sales.csv
│   ├── SQLQuery.sql
│   └── Results.txt
├── image.png
└── README.md
```

## Cómo reproducir

1. Crear una base `PizzaDB` en SQL Server e importar `PizzaDB-SQL+PowerBI+Excel/pizza_sales.csv` como tabla `pizza_sales` (SSMS → clic derecho en la base → *Tasks → Import Flat File*). Asegurarse de que `order_date` se importe como fecha, no texto.
2. Ejecutar [`PizzaDB-SQL+PowerBI+Excel/SQLQuery.sql`](PizzaDB-SQL+PowerBI+Excel/SQLQuery.sql) en SSMS sección por sección.
3. Abrir [`Dashboard/PizzaDB.pbix`](Dashboard/PizzaDB.pbix) en Power BI Desktop; si es necesario, actualizar la ruta de la fuente de datos y refrescar.

## Limitaciones y siguientes pasos

- Solo **un año** de datos (2015), así que no se puede medir crecimiento interanual.
- **Sin IDs de cliente**, costos, gasto en marketing ni canal de pedido; no se puede analizar recompra ni ganancia real.
- El dashboard/Results.txt actual contiene cifras heredadas que difieren del CSV; **actualizar el PBIX y volver a ejecutar el SQL** desde el CSV verificado es el primer siguiente paso.
- Siguientes pasos: una segunda página con heatmap día × hora, curva Pareto, top 3 por categoría y análisis de ingredientes; un pronóstico de demanda; y análisis de margen cuando existan datos de costo.

## Autor

**Edwin Mejía** — [@EdwinMejiaMarin](https://github.com/EdwinMejiaMarin) · [LinkedIn](https://www.linkedin.com/in/edwin-andres-mejia-marin-6a3646368/) · edwinandresmejiamarin@gmail.com
