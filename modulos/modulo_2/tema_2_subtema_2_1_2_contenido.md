# TEMA 2.1.2: Dinamizar y anular dinamización de tablas (Unpivot)

## El Problema: Tablas Horizontales

En Contabilidad y SST, es muy común trabajar con Excels que tienen los meses o las categorías en las columnas (Ej: Columna A: Empleados, Columna B: Enero, Columna C: Febrero...). Esto es cómodo para leer, pero **es pésimo para Power BI**.

Para que Power BI pueda crear gráficos dinámicos y sumas anuales, los datos deben estar en formato **Vertical**.

## La Solución: Anulando la Dinamización (Unpivot)

### ¿Qué hace el Unpivot?

Toma las columnas (Enero, Febrero, Marzo...) y las convierte en filas.

- Lo que antes era una fila larga con 12 columnas de meses, se convierte en 12 filas individuales para ese mismo empleado o cuenta contable.

### Paso a Paso para TH/SST

1. En Power Query, selecciona las columnas que **NO** quieres cambiar (Ej: ID y Nombre del Empleado).
2. Haz clic derecho y selecciona **Anular dinamización de otras columnas**.
3. Verás que aparecen dos nuevas columnas: `Atributo` (Donde estarán los nombres de los meses) y `Valor` (Donde estarán los montos pagados o incidentes reportados).

## Dinamizar Columna (Pivot)

Es el proceso opuesto. Úsalo cuando tus datos están demasiado "desglosados" y necesitas agruparlos para una vista resumida antes de cargar el modelo.

1. Selecciona la columna que tiene los nombres de las categorías.
2. Ve a **Transformar > Columna dinamizada**.
3. Selecciona qué columna de valores debe ser sumada o promediada.

## Caso de Uso Contable: El P&L (Estado de Resultados)

Si tu software contable exporta el presupuesto con una columna por cada centro de costo, aplica **Unpivot** a las columnas de centros de costo. Así podrás crear un filtro de "Sede" o "Departamento" en tu reporte final de forma instantánea.

---

> [!TIP]
> Al aplicar Unpivot, recuerda renombrar las columnas `Atributo` y `Valor` inmediatamente (Ej: "Mes" y "Presupuesto") para mantener el orden.
