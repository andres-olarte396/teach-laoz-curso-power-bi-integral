# EJERCICIOS: Análisis Contable y Time Intelligence (3.2.3)

## Ejercicio 1: El Control de Presupuesto

**Objetivo**: Calcular desviaciones financieras.

1. Tienes dos tablas: `Contabilidad` (Gasto Real) y `Presupuesto` (Gasto Planeado).
2. Crea las medidas `Total Real` y `Total Presupuesto` usando `SUM`.
3. Crea la medida `% Desviación` usando la función `DIVIDE`.
4. Si el Real es $120,000 y el Presupuesto es $100,000, ¿cuál es el porcentaje de desviación?

## Ejercicio 2: Acumulado del Año (YTD)

**Objetivo**: Generar reportes de ejecución acumulada.

1. Asegúrate de tener una tabla `Calendario` relacionada con `Contabilidad`.
2. Crea la medida `Gasto Acumulado YTD` usando la función `TOTALYTD`.
3. Crea un gráfico de áreas donde el eje X sea el Mes y los valores sean el `Gasto Acumulado`. ¿Cómo se ve la curva de gasto a lo largo del año?

## Ejercicio 3: Comparativa Año tras Año (YoY)

**Objetivo**: Evaluar el crecimiento o ahorro frente al año anterior.

1. Crea la medida `Gasto Año Anterior` usando `CALCULATE` y `SAMEPERIODLASTYEAR`.
2. Crea una medida de variación: `Diferencia vs Año Anterior = [Total Real] - [Gasto Año Anterior]`.
3. Si en Noviembre 2024 gastaste menos que en Noviembre 2023, ¿el resultado de la resta es positivo o negativo? ¿Es esto una buena noticia para la empresa?

## Rúbrica de Evaluación

| Criterio                     | Excelente                                                                      | Necesita Mejora                                                                  |
| :--------------------------- | :----------------------------------------------------------------------------- | :------------------------------------------------------------------------------- |
| **Uso de Time Intelligence** | Aplica correctamente TOTALYTD y SAMEPERIODLASTYEAR sobre una tabla Calendario. | Intenta usar funciones de tiempo sin tener una relación con la tabla Calendario. |
| **Análisis de Variación**    | Interpreta correctamente si una variación es favorable o desfavorable.         | Se limita a calcular el número sin entender su impacto contable.                 |
