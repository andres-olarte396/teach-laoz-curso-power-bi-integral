# EJERCICIOS: Medidas vs. Columnas Calculadas (3.1.1)

## Ejercicio 1: Clasificación de Datos de Nómina

**Objetivo**: Identificar cuándo usar cada tipo de cálculo.

Tienes una tabla llamada `Nomina` con las columnas `Salario` y `Bono`. Completa la tabla indicando qué usarías para obtener:

| Requerimiento                                     | ¿Medida o Columna Calculada? | Justificación |
| :------------------------------------------------ | :--------------------------- | :------------ |
| Suma total de salarios de la empresa.             |                              |               |
| Etiqueta "Junior" o "Senior" según la antigüedad. |                              |               |
| Promedio de bonos pagados por departamento.       |                              |               |
| Clasificar por rango de edad (20-30, 31-40...).   |                              |               |

## Ejercicio 2: Mi primer Columna Calculada

**Objetivo**: Implementar lógica condicional básica.

1. En Power BI Desktop, ve a la vista de tabla.
2. Haz clic en **Nueva columna**.
3. Escribe la siguiente fórmula para categorizar el riesgo en SST:
   `Nivel Riesgo = IF(SST[Dias_Incapacidad] > 15, "Crítico", "Leve")`
4. Observa cómo Power BI llena cada celda de la columna.

## Ejercicio 3: Mi primera Medida

**Objetivo**: Crear un cálculo dinámico global.

1. Haz clic derecho en la tabla y selecciona **Nueva medida**.
2. Escribe la fórmula:
   `Monto Total Pagado = SUM(Nomina[Salario]) + SUM(Nomina[Bono])`
3. Arrastra esta medida a una **Tarjeta (Visual)**.
4. Aplica un filtro por "Sede". ¿Qué sucede con el número de la tarjeta?

## Rúbrica de Evaluación

| Criterio           | Excelente                                                                      | Necesita Mejora                                           |
| :----------------- | :----------------------------------------------------------------------------- | :-------------------------------------------------------- |
| **Identificación** | Diferencia correctamente cálculos agregados (Medidas) de atributos (Columnas). | Intenta usar medidas para crear filtros o segmentaciones. |
| **Sintaxis DAX**   | Escribe las fórmulas respetando el nombre de tabla y columna.                  | Olvida los corchetes `[]` o el nombre de la tabla.        |
