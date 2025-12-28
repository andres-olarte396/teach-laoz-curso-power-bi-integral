# TEMA 3.1.1: Medidas vs. Columnas Calculadas en DAX

## Introducción

Hasta ahora has limpiado y organizado tus datos. Ahora es momento de hacer que "hablen". **DAX (Data Analysis Expressions)** es el lenguaje de fórmulas de Power BI. Aunque se parece a Excel, su lógica es distinta y mucho más potente para el análisis masivo de datos.

## Los dos pilares de DAX

### 1. Columnas Calculadas

- **¿Qué son?**: Columnas nuevas que se agregan físicamente a tu tabla.
- **¿Cuándo usarlas?**: Para categorizar datos fila por fila.
- **Ejemplo en TH**: Crear una columna que diga "Sueldo Alto" si el salario es mayor a $5.000, y "Sueldo Base" si es menor.
- **Fórmula**: `Categoria Salarial = IF(Nomina[Salario] > 5000, "Alto", "Base")`

### 2. Medidas (El estándar de oro)

- **¿Qué son?**: Cálculos que no se ven en la tabla, pero que "viven" en el modelo. Se calculan en tiempo real según lo que el usuario filtre.
- **¿Cuándo usarlas?**: Para el 95% de tus cálculos (Sumas, Promedios, KPIs).
- **Ejemplo en SST**: Calcular el total de accidentes del mes.
- **Fórmula**: `Total Accidentes = COUNT(SST[ID_Incidente])`

## Diferencia Crítica: El Consumo de Memoria

- Las **Columnas Calculadas** ocupan espacio en el archivo (como si escribieras en cada celda de Excel).
- Las **Medidas** no ocupan espacio; solo usan el procesador cuando alguien mira el gráfico. ¡Esto hace que tus reportes financieros sean ultra ligeros!

## Regla de Oro para Administrativos

> [!TIP]
> Si vas a usar el resultado para filtrar o agrupar (encabezado de fila o leyenda), usa una **Columna Calculada**.
> Si vas a usar el resultado para mostrar un número en una tarjeta o gráfico de barras (valores), usa una **Medida**.

---

**Recuerda**: En Power BI, ¡menos columnas calculadas es tener un reporte más rápido!
