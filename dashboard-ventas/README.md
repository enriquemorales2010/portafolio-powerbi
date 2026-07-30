# 📊 Desempeño Comercial XYZ (proyecto personal)

> ⚠️ **Proyecto personal con datos ficticios.** No corresponde a una empresa real ni a un trabajo remunerado — es un caso de estudio que armé para practicar y mostrar mi forma de trabajar con Power BI: modelado de datos, DAX y diseño de dashboards ejecutivos.

🔗 **[Ver el dashboard interactivo](https://app.powerbi.com/view?r=eyJrIjoiM2JlMGFkODUtMjdmMC00M2ZhLTk0ODYtODg2YzEzYTkwODY4IiwidCI6IjIxNDZlNDI2LWY5ZjEtNDUwYi05OTk2LWNiOTcxZTU3MzZhNSIsImMiOjR9)**
*(publicado en Power BI Service con el nombre "Desempeño Comercial XYZ" — es este mismo proyecto)*

![Resumen ejecutivo](captura.jpg)

---

## El problema

Simulé el caso de una empresa con operación comercial en varios países y mercados, que necesita un **panel ejecutivo** para responder rápido:

- ¿Cuánto vendimos y cuánta utilidad/margen dejó eso?
- ¿Cuántas órdenes procesamos?
- ¿Estamos mejor o peor que el año anterior?
- ¿Cómo viene la tendencia mes a mes?
- ¿Cómo se distribuye el negocio por región, segmento y país?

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

**Medidas DAX** (las 4 que arman las tarjetas KPI de la página Home):

```dax
Ventas = SUM(ventas[Ventas])

Ventas CY =
    VAR UltimoAnio = MAX(CALENDARIO[AÑO])
    RETURN
    CALCULATE([Ventas]; REMOVEFILTERS(CALENDARIO); CALENDARIO[AÑO] = UltimoAnio)

Ventas PY =
    VAR UltimoAnio = MAX(CALENDARIO[AÑO])
    RETURN
    CALCULATE([Ventas]; REMOVEFILTERS(CALENDARIO); CALENDARIO[AÑO] = UltimoAnio - 1)

ventas CY Txt =
    VAR CY = [Ventas CY]
    VAR PY = [Ventas PY]
    VAR Flecha = IF(CY >= PY; UNICHAR(9650); UNICHAR(9660))
    VAR Txt =
        IF(
            ABS(CY) >= 1000000;
            "$" & FORMAT(CY / 1000000; "0.00") & " mill.";
            "$" & FORMAT(CY / 1000; "0.00") & " mil"
        )
    RETURN Txt & " " & Flecha
```

- `Ventas CY` / `Ventas PY` calculan el total del año más reciente y del año anterior. El `REMOVEFILTERS(CALENDARIO)` hace que siempre muestren el año completo, sin importar qué filtro de fecha tenga aplicado el resto del informe.
- `ventas CY Txt` es la que arma el texto que se ve debajo de cada tarjeta ("Ventas CY $2.19 mill. ▲"): es una medida de **texto**, no numérica. Compara `CY` contra `PY` para decidir la flecha con `UNICHAR(9650)`/`UNICHAR(9660)` (▲/▼), y aplica un formato que cambia solo entre "mill." y "mil" según el tamaño del número. Así evito tener un visual aparte para el número y otro para la flecha — es un solo string dinámico.

## Stack

- **Power BI Desktop** (`.pbix`)
- **DAX** para medidas y tabla de calendario
- **Power Query (M)** para la carga y transformación de datos

## Cómo verlo

- 🔴 **[Demo interactiva](https://app.powerbi.com/view?r=eyJrIjoiM2JlMGFkODUtMjdmMC00M2ZhLTk0ODYtODg2YzEzYTkwODY4IiwidCI6IjIxNDZlNDI2LWY5ZjEtNDUwYi05OTk2LWNiOTcxZTU3MzZhNSIsImMiOjR9)**

El archivo `.pbix` no está incluido en este repo — el modelo y los datos completos no son descargables, solo el informe interactivo publicado arriba.

---

📩 ¿Buscás algo similar para tu negocio? Contactame en [LinkedIn](https://www.linkedin.com/in/enriquemorales2010/).
