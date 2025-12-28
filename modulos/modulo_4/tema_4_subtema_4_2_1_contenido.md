# TEMA 4.2.1: Diseño de Dashboards: Interactividad y Drill-through

## Introducción

Un Dashboard no es una colección de fotos estáticas; es una herramienta viva. En esta lección aprenderás a conectar tus gráficos para que el usuario pueda "bucear" en los datos (Drill-down) y filtrar la información con solo un clic.

## 1. Filtros y Segmentadores (Slicers)

Los segmentadores son botones visuales que permiten al usuario elegir qué quiere ver.

- **Caso TH**: Un segmentador de "Estado Civil" o "Tipo de Contrato".
- **Caso Contable**: Un segmentador de "Año" y "Trimestre".

## 2. El Filtro Cruzado (Cross-filtering)

En Power BI, al hacer clic en un departamento en un gráfico de barras, todos los demás gráficos de la página se filtrarán automáticamente para mostrar solo la información de ese departamento.

- **Uso Crítico**: Haz clic en la barra de "Sede Norte" y verás automáticamente el ausentismo y el gasto de personal solo de esa sede.

## 3. Drill-down y Drill-through

- **Drill-down (Bucear)**: Permite ir de niveles generales a específicos en el mismo gráfico. Ej: De "Año" a "Mes" a "Día".
- **Drill-through (Navegación)**: Permite hacer clic derecho en un dato y "viajar" a otra página del reporte con más detalle.
  - _Ejemplo_: Haz clic derecho en el nombre de un empleado y ve a una página dedicada a su "Ficha de Desempeño" detallada.

## 4. Mejores Prácticas de Diseño Administrativo

- **Lado Izquierdo/Superior**: Pon siempre los filtros (Slicers) aquí. El ojo humano lee en forma de "F".
- **Limpieza Visual**: Evita los fondos con muchas imágenes. El dato es el protagonista.
- **Títulos Claros**: No digas "Gráfico 1"; di "Evolución de la Rotación 2024".

---

> [!TIP]
> Usa el **Panel de Formato** para redondear las esquinas de tus gráficos y agregar sombras suaves. Esto le da un aspecto moderno y profesional "Premium" a tu reporte.
