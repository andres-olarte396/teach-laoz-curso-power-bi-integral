# EJERCICIOS: Dinamización (Unpivot) (2.1.2)

## Ejercicio 1: De Horizontal a Vertical

**Objetivo**: Transformar un reporte de presupuesto por mes en una tabla apta para Power BI.

1. Abre el archivo "Presupuesto_Anual_Horizontal.xlsx". Notarás que tiene columnas de "Enero" hasta "Diciembre".
2. Carga los datos en Power Query.
3. Selecciona las columnas "Categoría" y "Centro de Costo".
4. Selecciona **Anular dinamización de otras columnas**.
5. Cambia el nombre de "Atributo" a "Mes" y de "Valor" a "Monto Presupuestado".
6. ¿Cuántas filas tenía el archivo original y cuántas tiene ahora?

## Ejercicio 2: Reporte de SST por Tipo de Riesgo

**Objetivo**: Agrupar incidentes por categoría horizontal.

1. Tienes un archivo donde cada columna es un tipo de riesgo: "Químico", "Ergonómico", "Físico". Las filas son las fechas.
2. Aplica **Unpivot** para que todos los riesgos queden en una sola columna llamada "Tipo de Riesgo".
3. Crea un gráfico de barras simple usando la nueva estructura. ¿Es más fácil de hacer que con la estructura anterior?

## Ejercicio 3: Invertir el Proceso (Pivot)

**Objetivo**: Resumir datos transaccionales.

1. Tienes una lista de transacciones individuales.
2. Usa la función **Columna Dinamizada** para que los nombres de los conceptos de nómina se conviertan en encabezados de columna.
3. Observa cómo cambia la estructura y cuándo crees que esto sería útil.

## Rúbrica de Evaluación

| Criterio           | Excelente                                                              | Necesita Mejora                                              |
| :----------------- | :--------------------------------------------------------------------- | :----------------------------------------------------------- |
| **Uso de Unpivot** | Selecciona las columnas estáticas y anula las dinámicas correctamente. | Intenta anular la dinamización columna por columna.          |
| **Organización**   | Renombra los campos Atributo/Valor con nombres lógicos.                | Deja los nombres por defecto, confundiendo al usuario final. |
