# TEMA 1.2.1: Importar archivos de Nómina y SST (Excel/CSV)

## Introducción

En el mundo administrativo, la mayoría de nuestros datos viven en Excel. Hoy aprenderás la diferencia entre importar un archivo estático y crear una conexión dinámica que se actualice cada vez que tu archivo de nómina cambie.

## El Proceso de Importación

### 1. Conexión a Excel (Nómina)

La nómina suele ser un archivo estructurado pero "sucio". Para conectarlo:

1. Haz clic en **Obtener datos > Excel**.
2. Selecciona tu archivo de "Nómina_Diciembre.xlsx".
3. **Punto Crítico**: Selecciona la **Tabla** (con el icono azul) en lugar de la hoja, esto garantiza que Power BI detecte automáticamente nuevas filas de empleados.

### 2. Conexión a CSV (Reportes SST)

Los reportes de accidentalidad o incidentes suelen exportarse de softwares especializados en formato CSV (Valores separados por comas).

1. Haz clic en **Obtener datos > Texto o CSV**.
2. Verifica el **Origen del archivo** (UTF-8 es el estándar para acentos).
3. Revisa el delmitador (coma o punto y coma).

## Transformar vs. Cargar

Al importar, verás dos botones: **Cargar** y **Transformar Datos**.

- **Cargar**: Envía los datos directamente al reporte. Úsalo solo si tus archivos contables están 100% limpios.
- **Transformar Datos**: Abre el editor de **Power Query**. Esta es la opción recomendada para el 99% de los casos en TH y SST.

## Ejemplo de Caso Real

Imagina un reporte de SST donde la fecha está escrita como "28 de Dic". Al hacer clic en "Transformar Datos", podremos convertir esto en una fecha real que Power BI pueda sumar y restar.

---

**Tip Pro**: Mantén tus archivos de origen en una carpeta dedicada para que las conexiones no se rompan por mover archivos de lugar.
