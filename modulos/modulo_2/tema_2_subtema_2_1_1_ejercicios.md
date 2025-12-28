# EJERCICIOS: Limpieza de Registros (2.1.1)

## Ejercicio 1: El Caso de la Nómina Duplicada

**Objetivo**: Identificar y eliminar registros erróneos.

1. Abre un nuevo archivo de Power BI y conéctate al archivo de ejemplo "Nomina_Sucia.xlsx".
2. Identifica la columna "CÉDULA".
3. Aplica la función **Quitar duplicados**. ¿Cuántas filas se eliminaron?
4. Observa el panel de "Pasos aplicados" a la derecha. ¿Qué sucede si eliminas ese paso?

## Ejercicio 2: Estandarización de Nombres

**Objetivo**: Crear uniformidad visual en el reporte de TH.

1. Selecciona la columna "Nombre Completo".
2. Aplica la transformación **Formatear > Poner en mayúscula cada palabra**.
3. Aplica **Recortar (Trim)** para eliminar posibles espacios fantasma.
4. ¿Cómo cambió la apariencia de tu tabla en comparación con el archivo original de Excel?

## Ejercicio 3: Corrección de Sedes

**Objetivo**: Normalizar categorías de ubicación.

- En tu columna "SEDE" tienes: "Antioquia", "antioquia", "ANTIOQUIA" y "ANT".

1. Usa **Reemplazar los valores** para que todos se llamen "Antioquia".
2. ¿Por qué es mejor hacer esto en Power Query en lugar de cambiarlo celda por celda en Excel?

## Rúbrica de Evaluación

| Criterio                | Excelente                                                  | Necesita Mejora                                                 |
| :---------------------- | :--------------------------------------------------------- | :-------------------------------------------------------------- |
| **Normalización de ID** | Elimina duplicados basándose en la columna clave (Cédula). | Elimina duplicados de toda la tabla, arriesgando datos válidos. |
| **Limpieza de Texto**   | Aplica Trim y Capitalización correctamente.                | Deja espacios al final o nombres inconsistentes.                |
