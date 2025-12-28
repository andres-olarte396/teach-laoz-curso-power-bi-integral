# EJERCICIOS: Importar Nómina y SST (1.2.1)

## Ejercicio 1: Conexión Dinámica a Excel

**Objetivo**: Conectarse a un archivo de nómina de forma que soporte nuevas filas de empleados.

1. Abre el archivo Excel de ejemplo "Nomina_2025.xlsx" (o usa uno propio).
2. Convierte los datos en **Tabla** (Atajo: Ctrl + T). Ponle el nombre "TablaNomina".
3. En Power BI, usa **Obtener datos > Excel** y selecciona "TablaNomina".
4. Agrega un nuevo empleado al Excel, guarda el archivo y haz clic en **Actualizar** en Power BI. ¿Aparece el nuevo empleado?

## Ejercicio 2: Tratamiento de Origen CSV

**Objetivo**: Cargar un reporte de accidentes sin errores de codificación.

1. Exporta un reporte simple a CSV desde cualquier sistema o usa un bloc de notas para crear uno con acentos (Ej: "Caída, Resbalón").
2. Importa el archivo en Power BI Desktop.
3. Si los acentos se ven mal, cambia el **Origen del archivo** a **65001: Unicode (UTF-8)** en la vista previa de importación.

## Ejercicio 3: Decisión Estratégica

**Objetivo**: Identificar cuándo transformar datos.

- Tienes un Excel contable donde las fechas están en formato texto: "Enero-2025".
- ¿Qué botón deberías presionar en la ventana de importación?
  - A) Cargar.
  - B) Transformar Datos.
- Justifica tu respuesta basada en la capacidad de Power BI para hacer cálculos de tiempo.

## Rúbrica de Evaluación

| Criterio                  | Excelente                                            | Necesita Mejora                                   |
| :------------------------ | :--------------------------------------------------- | :------------------------------------------------ |
| **Importación de Tabla**  | Logra conectar la tabla y registra la actualización. | Conecta solo la hoja, rompiendo la escalabilidad. |
| **Corrección de Acentos** | Identifica y corrige el origen UTF-8.                | Carga los datos con caracteres extraños.          |
