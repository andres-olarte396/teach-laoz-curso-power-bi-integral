# EJERCICIOS: Diseño de Dashboards (4.2.1)

## Ejercicio 1: El Poder del Fragmentador

**Objetivo**: Crear controles intuitivos para el usuario.

1. Agrega un visual de **Segmentador (Slicers)** a tu reporte.
2. Coloca en él la columna `Año` y `Mes`.
3. Experimenta con el formato: cámbialo de "Lista vertical" a "Mosaico" (botones).
4. ¿Cómo mejora esto la experiencia de un jefe de departamento que quiere ver solo el último mes?

## Ejercicio 2: Exploración Jerárquica (Drill-down)

**Objetivo**: Navegar de lo general a lo específico en una misma gráfica.

1. Crea un gráfico de Columnas.
2. En el eje X, coloca en este orden: `Categoría Contable`, `Subcategoría` y `Nombre de la Cuenta`.
3. Haz clic en el icono de la "flecha hacia abajo" (Habilitar profundizar).
4. Haz clic en la barra de "Gastos Operativos". ¿Qué sucede?
5. ¿Cómo te ayuda esto a encontrar un error contable específico?

## Ejercicio 3: Configuración de Filtros Cruzados

**Objetivo**: Controlar la interactividad entre gráficos.

1. Agrega un gráfico de torta con la "Sede" y un gráfico de líneas con el "Gasto".
2. Ve a la pestaña **Formato > Editar interacciones**.
3. Asegúrate de que al hacer clic en una sede en la torta, el gráfico de líneas se filtre correctamente.
4. ¿Cuándo preferirías que un gráfico ignore los filtros de los demás?

## Rúbrica de Evaluación

| Criterio           | Excelente                                                                | Necesita Mejora                                                          |
| :----------------- | :----------------------------------------------------------------------- | :----------------------------------------------------------------------- |
| **Interactividad** | Los filtros funcionan de forma lógica y facilitan la navegación.         | Los gráficos están desconectados o los filtros no tienen un orden claro. |
| **Navegación**     | Implementa correctamente el Drill-down para desglosar datos financieros. | Muestra todos los datos de una vez, saturando visualmente la pantalla.   |
