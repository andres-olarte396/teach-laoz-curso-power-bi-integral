# TEMA 2.2.1: Transformaciones básicas de texto y fecha

## Introducción

En las áreas administrativas, los datos útiles suelen venir "escondidos" dentro de otras celdas (Ej: Un número de factura que incluye el año, o una fecha que viene en formato texto). En esta lección aprenderás a extraer ese valor real de forma eficiente.

## Transformaciones de Texto

### 1. Dividir Columna (Split)

Imagina que recibes un reporte donde el nombre del empleado y su cargo vienen separados por un guion: `Juan Pérez - Analista Contable`.

1. Selecciona la columna.
2. Ve a **Dividir columna > Por delimitador**.
3. Elige el guion (`-`) y Power BI creará dos columnas limpias.

### 2. Extraer (Extract)

A veces solo necesitas una parte fija. Por ejemplo, los primeros 2 dígitos de un centro de costo indican la Sede.

- Selecciona la columna > **Extraer > Primeros caracteres** (Ingresa 2).

## El Poder de las Fechas

Las fechas son la pesadilla de Excel pero la gloria de Power BI si se configuran bien.

### 1. Transformar Texto a Fecha

Si Power BI lee tu columna de fechas como un calendario con un icono `ABC`, los cálculos de tiempo NO funcionarán.

1. Haz clic en el icono a la izquierda del encabezado.
2. Selecciona **Fecha**.
3. Si sale error, usa **Usar configuración regional** para indicarle si el archivo viene de EE.UU. (MM/DD) o Latam (DD/MM).

### 2. Extraer partes de la Fecha

¿Quieres saber cuántos accidentes hubo por mes sin crear fórmulas complejas?

1. Selecciona tu columna de Fecha.
2. Ve a la pestaña **Agregar columna > Fecha**.
3. Elige **Mes > Nombre del mes**. ¡Power BI escribirá "Enero", "Febrero"... por ti!

## Caso Práctico: Antigüedad de Empleados

Para Talento Humano, calcular la antigüedad es vital:

1. Selecciona la columna "Fecha de Ingreso".
2. Ve a **Agregar columna > Fecha > Antigüedad**.
3. Verás la duración en días. Puedes transformarla a "Años totales" con un solo clic.

---

**Nota**: Siempre prefiere hacer estas transformaciones en la pestaña **Agregar columna** si quieres conservar el dato original para otros análisis.
