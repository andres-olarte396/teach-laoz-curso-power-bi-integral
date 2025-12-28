# EJERCICIOS: KPIs de Talento Humano (3.2.1)

## Ejercicio 1: El Tablero de Rotación

**Objetivo**: Implementar la tasa de rotación anual.

1. Tienes una tabla `Nomina` con las columnas `Fecha_Ingreso` y `Fecha_Retiro`.
2. Crea una medida llamada `Total Retiros 2024` usando la función `COUNT` sobre la columna de retiros.
3. Crea la medida `Promedio Empleados` (Usa el valor estático de 500 para este ejercicio).
4. Aplica la función `DIVIDE` para obtener el porcentaje de rotación.
5. ¿Qué sucede con el KPI si filtras por el departamento de "Ventas"?

## Ejercicio 2: Monitoreo de Ausentismo

**Objetivo**: Calcular el impacto de las incapacidades.

1. Tu empresa espera que cada uno de los 100 empleados trabaje 20 días al mes (Total esperado: 2,000 días).
2. Tienes una tabla `Incapacidades` con la columna `Dias_Incapacidad`.
3. Crea la medida `Total Dias Perdidos` usando `SUM`.
4. Calcula el `% de Ausentismo`.
5. Si el límite permitido es 3%, ¿en qué estado se encuentra tu indicador?

## Ejercicio 3: Análisis de Fuga de Talento (Opcional - Reto)

**Objetivo**: Usar filtros DAX básicos.

_Fórmula_: `Retiros Renuncia = CALCULATE([Total Retiros], Nomina[Motivo] = "Renuncia Voluntaria")`

1. Crea la medida anterior.
2. Compara la rotación por "Renuncia Voluntaria" vs "Despido".
3. ¿Cuál de las dos afecta más el presupuesto de reclutamiento?

## Rúbrica de Evaluación

| Criterio          | Excelente                                                      | Necesita Mejora                                                |
| :---------------- | :------------------------------------------------------------- | :------------------------------------------------------------- |
| **Uso de DIVIDE** | Emplea la función DIVIDE para prevenir errores matemáticos.    | Usa el operador `/`, arriesgando errores de división por cero. |
| **Lógica de KPI** | El resultado se muestra como porcentaje (%) con dos decimales. | El resultado es un número entero sin formato.                  |
