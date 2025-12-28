# EJERCICIOS: KPIs de SST (3.2.2)

## Ejercicio 1: Cálculo del Índice de Frecuencia (IF)

**Objetivo**: Medir la recurrencia de accidentes.

1. Tienes una tabla `SST` con 15 registros de accidentes en el mes.
2. La suma de `Horas_Trabajadas_Totales` es de 250,000.
3. Crea la medida DAX `IF_Mensual` usando el multiplicador de 1,000,000.
4. ¿Cuál es el resultado? Si el estándar de la industria es menor a 10, ¿cómo calificarías este desempeño?

## Ejercicio 2: El Impacto de la Severidad (IS)

**Objetivo**: Evaluar la gravedad de las lesiones.

1. En los mismos 15 accidentes, se sumaron un total de 180 días de incapacidad.
2. Crea la medida `IS_Mensual`.
3. Notaste que aunque hubo pocos accidentes en "Bodega", el IS es el más alto de toda la empresa. ¿Qué decisión de prevención recomendarías?

## Ejercicio 3: Ajuste de Normativa OSHA

**Objetivo**: Adaptar fórmulas a diferentes estándares.

- Tu cliente principal te pide el reporte bajo la norma OSHA (multiplicador de 200,000 horas).

1. Crea una nueva medida llamada `IF_OSHA`.
2. ¿Por qué es importante tener medidas separadas en lugar de editar la fórmula original?

## Rúbrica de Evaluación

| Criterio                 | Excelente                                                                    | Necesita Mejora                                        |
| :----------------------- | :--------------------------------------------------------------------------- | :----------------------------------------------------- |
| **Precisión de Fórmula** | Aplica correctamente los multiplicadores y la función DIVIDE.                | Olvida el multiplicador o divide directamente con `/`. |
| **Análisis de Datos**    | Identifica la diferencia entre frecuencia (cantidad) y severidad (gravedad). | Confunde ambos términos al interpretar los resultados. |
