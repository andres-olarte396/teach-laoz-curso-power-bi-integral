# TEMA 2.1.1: Quitar duplicados y corregir errores en registros de empleados

## Introducción

En la gestión de Talento Humano y SST, es común recibir archivos donde un mismo empleado aparece varias veces o sus datos tienen errores de escritura (Ej: "Juan Pérez" vs "Juan Perez"). El editor de **Power Query** es tu mejor aliado para normalizar esta información de forma automatizada.

## Limpieza de Registros

### 1. Eliminación de Duplicados

Es vital asegurar que cada empleado tenga un registro único (generalmente basado en su Cédula o ID).

1. En Power Query, selecciona la columna de identificación (ID Empleado).
2. Haz clic derecho y selecciona **Quitar duplicados**.
3. **Punto Maestro**: Haz esto al inicio de tu flujo de trabajo para evitar inflar métricas de presupuesto o rotación.

### 2. Corrección de Formato (Mayúsculas/Minúsculas)

Tener nombres mezclados ("ANDRES", "andres", "Andres") afecta los filtros de tus reportes.

1. Haz clic derecho en la columna de nombres.
2. Ve a **Transformar > Poner en mayúscula cada palabra**. Esto le da un aspecto profesional instantáneo a tu base de datos.

### 3. Recortar (Trim) y Limpiar (Clean)

A veces los archivos de Excel traen espacios invisibles al final de los nombres que rompen las búsquedas.

- **Recortar**: Elimina espacios al inicio y al final.
- **Limpiar**: Elimina caracteres no imprimibles que suelen venir de sistemas antiguos (SAP/ERP).

## Reemplazo de Valores

Si tu reporte de SST tiene errores comunes (Ej: accidentalmente se escribió "Cede Central" en lugar de "Sede Central"):

1. Selecciona la columna.
2. Ve a **Transformar > Reemplazar los valores**.
3. Indica el valor a buscar y el valor nuevo.

## Beneficio Administrativo

Imagina una nómina de 1,000 personas. Con estos pasos, aseguras que los cálculos de beneficios y pagos se realicen sobre datos únicos y correctamente escritos, eliminando errores humanos en el reporte final.
