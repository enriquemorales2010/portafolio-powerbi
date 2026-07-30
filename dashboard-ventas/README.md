# 📊 Dashboard Ejecutivo de Ventas — Beauty Inc. (proyecto personal)

> ⚠️ **Proyecto personal con datos ficticios.** No corresponde a una empresa real ni a un trabajo remunerado — es un caso de estudio que armé para practicar y mostrar mi forma de trabajar con Power BI: modelado de datos, DAX y diseño de dashboards ejecutivos.

🔗 **[Ver el dashboard interactivo](https://app.powerbi.com/view?r=eyJrIjoiM2JlMGFkODUtMjdmMC00M2ZhLTk0ODYtODg2YzEzYTkwODY4IiwidCI6IjIxNDZlNDI2LWY5ZjEtNDUwYi05OTk2LWNiOTcxZTU3MzZhNSIsImMiOjR9)**
*(publicado en Power BI Service con el nombre "Desempeño Comercial XYZ" — es este mismo proyecto)*

![Resumen ejecutivo](captura.jpg)

---

## El problema

Simulé el caso de una empresa de venta de productos de belleza con operación en varios países y canales de envío, que necesita un **panel ejecutivo** para responder rápido:

- ¿Cuánto vendimos (neto) y cuánto margen dejó eso?
- ¿Cuántos pedidos procesamos?
- ¿Estamos mejor o peor que el año anterior?
- ¿Cómo viene la tendencia mes a mes?
- ¿Quiénes son nuestros clientes más importantes?

Con la posibilidad de filtrar todo por fecha, país y canal de envío.

## Qué construí

**Página "Home"** con:
- 5 tarjetas KPI (Ventas, Utilidad, Margen, Cantidad, Órdenes), cada una con su valor actual, un mini-sparkline de tendencia y una comparación Año Actual (CY) vs. Año Anterior (PY) con flecha de color
- Dona de Ventas por Región (Asia-Pacífico, Europa, Norteamérica, Sudamérica, África)
- Barras de Ventas por Segmento (Consumidor, Corporativo, Oficina en Casa)
- Barras de Utilidad/Ventas por año, con selector para alternar entre las dos métricas
- Línea de Total Ventas, año actual vs. año anterior mes a mes, con selector Ventas / Margen / Utilidad
- Mapa mundial de Utilidad por País

**Página "Market"** con un corte adicional del negocio por mercado.

**Modelo de datos:**
- Tabla de hechos `ventas` (una fila por línea de pedido)
- Tabla `CALENDARIO` (tabla de fechas calculada con DAX, con jerarquía año/mes)
- Tabla `Medidas` separada, con todas las medidas DAX centralizadas y nombradas en español

> 📝 *Las dos secciones técnicas de abajo (medidas DAX y el bug resuelto) son de un ejercicio de práctica que hice sobre el mismo tipo de dataset — este dashboard lo armé yo por mi cuenta de principio a fin, así que todavía voy a revisar y actualizar esta parte para que refleje exactamente las medidas reales de este archivo.*

**Medidas DAX** (ejemplo del patrón que uso, formato de moneda consistente en todas):

```dax
Ventas Netas = SUM(ventas[Ventas]) / 100

Margen = SUM(ventas[Utilidad]) / 100

Cantidad de Pedidos = DISTINCTCOUNT(ventas[IDPedido])

Ventas Año Anterior =
    CALCULATE([Ventas Netas], SAMEPERIODLASTYEAR(CALENDARIO[Date]))

Variación Interanual % =
    DIVIDE([Ventas Netas] - [Ventas Año Anterior], [Ventas Año Anterior])

Ventas Netas Top 10 Clientes =
    VAR RankCliente = RANKX(ALL(ventas[Cliente]), [Ventas Netas], , DESC, DENSE)
    RETURN IF(RankCliente <= 10, [Ventas Netas])
```

La última medida es la que uso para el ranking: en vez de armar un filtro de "Top N" a mano en el visual, la medida devuelve `BLANK()` para cualquier cliente fuera del top 10. Power BI no dibuja categorías en blanco por defecto, así que el gráfico de barras se filtra solo — y sigue funcionando bien aunque el usuario cambie los segmentadores de país o canal.

## Un bug que encontré y resolví (en el ejercicio de práctica)

El modelo ya traía dos medidas (`CY Sales` / `PY Sales`) para comparar año actual vs. año anterior. Al armar la tarjeta con estos valores, **aparecían en blanco**.

Diagnostiqué la causa revisando directamente el CSV de origen: la tabla `CALENDARIO` se genera con `CALENDAR(fecha_inicio, MAX(ventas[FechaEnvio]))` — o sea, su límite superior lo marca la **fecha de envío** más tardía. Pero el último **pedido** real había sido varios días antes que el último envío. Resultado: la medida calculaba el "año actual" como el año del envío más tardío, un año en el que **no existía ni un solo pedido** — y `SUM` sobre cero filas devuelve `BLANK` en DAX, no `$0`.

La solución fue anclar el "año actual" a la fecha de pedido real en vez del rango del calendario:

```dax
CY Sales =
    VAR UltimaFechaPedido =
        CALCULATE(MAX(ventas[FechaPedido]), REMOVEFILTERS(ventas), REMOVEFILTERS(CALENDARIO))
    VAR UltimoAnio = YEAR(UltimaFechaPedido)
    RETURN
        CALCULATE([Ventas], REMOVEFILTERS(CALENDARIO), CALENDARIO[AÑO] = UltimoAnio)
```

## Stack

- **Power BI Desktop** (`.pbix`)
- **DAX** para medidas y tabla de calendario
- **Power Query (M)** para la carga y transformación de datos

## Cómo verlo

- 🔴 **[Demo interactiva](https://app.powerbi.com/view?r=eyJrIjoiM2JlMGFkODUtMjdmMC00M2ZhLTk0ODYtODg2YzEzYTkwODY4IiwidCI6IjIxNDZlNDI2LWY5ZjEtNDUwYi05OTk2LWNiOTcxZTU3MzZhNSIsImMiOjR9)**

El archivo `.pbix` no está incluido en este repo — el modelo y los datos completos no son descargables, solo el informe interactivo publicado arriba.

---

📩 ¿Buscás algo similar para tu negocio? Contactame en [LinkedIn](https://www.linkedin.com/in/enriquemorales2010/).
