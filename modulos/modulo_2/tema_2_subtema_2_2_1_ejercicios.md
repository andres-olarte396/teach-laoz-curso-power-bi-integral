# EJERCICIOS: Transformaciones de Texto y Fecha (2.2.1)

## Ejercicio 1: Extracción de Códigos Contables

**Objetivo**: Desglosar una estructura de código compleja.

1. Tienes una columna de "Cuentas" con este formato: `ACT-1105-Caja`.
2. Divide la columna usando el guion como delimitador.
3. Renombra las columnas resultantes como: "Tipo", "Código" y "Descripción".
4. ¿Podrías ahora filtrar solo las cuentas de tipo "ACT" (Activo)?

## Ejercicio 2: Creación de Calendario Administrativo

**Objetivo**: Obtener reportes temporales sin fórmulas Excel.

1. Selecciona la columna "Fecha de Gasto".
2. Agrega una nueva columna que contenga solo el **Año**.
3. Agrega otra que contenga el **Nombre del Mes**.
4. Agrega una última que extraiga el **Nombre del Día**.
5. ¿Qué día de la semana se registran más incidentes de SST en tu empresa?

## Ejercicio 3: Cálculo de Antigüedad Laboral

**Objetivo**: Automatizar el seguimiento de aniversarios de empresa.

1. Selecciona la columna "Fecha de Contratación".
2. Usa la herramienta de **Antigüedad**.
3. Transforma el resultado de "Días" a **Total de Años**.
4. Redondea hacia abajo para tener los años cumplidos.
5. ¿Cuántos empleados tienen más de 5 años en la compañía?

## Rúbrica de Evaluación

| Criterio                | Excelente                                                                            | Necesita Mejora                                               |
| :---------------------- | :----------------------------------------------------------------------------------- | :------------------------------------------------------------ |
| **Manejo de Fechas**    | Convierte correctamente texto a fecha usando configuración regional si es necesario. | Deja fechas como texto, impidiendo el análisis temporal.      |
| **Extracción de Texto** | Usa delimitadores lógicos y renombra las columnas de salida.                         | Divide columnas pero deja nombres genéricos como "Columna 1". |
