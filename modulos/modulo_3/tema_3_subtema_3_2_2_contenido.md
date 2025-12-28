# TEMA 3.2.2: SST: Índice de Frecuencia y Severidad

## Introducción

En Seguridad y Salud en el Trabajo (SST), los indicadores nos permiten identificar si nuestras medidas preventivas están funcionando. Hoy aprenderás a calcular dos índices internacionales (ANSI/ILO) para medir la accidentabilidad en tu empresa.

## 1. Índice de Frecuencia (IF)

Representa el número de accidentes que ocurren por cada millón de horas hombre trabajadas.

### La Fórmula Lógica

`IF = (Nro. Accidentes / Horas Hombre Trabajadas) * 1.000.000`

### Implementación en DAX

1. **Total Accidentes**: `Total_Accidentes = COUNT(SST[ID_Accidente])`
2. **Horas Hombre**: `Total_Horas = SUM(SST[Horas_Laboradas])`
3. **KPI Frecuencia**:
   ```dax
   Indice Frecuencia =
   DIVIDE([Total_Accidentes], [Total_Horas], 0) * 1000000
   ```

## 2. Índice de Severidad (IS)

Representa el número de días perdidos o cargados por accidentes por cada millón de horas hombre trabajadas. Indica qué tan "graves" son los accidentes.

### La Fórmula Lógica

`IS = (Nro. Días Perdidos / Horas Hombre Trabajadas) * 1.000.000`

### Implementación en DAX

1. **Días Perdidos**: `Total_Dias_Perdidos = SUM(SST[Dias_Incapacidad])`
2. **KPI Severidad**:
   ```dax
   Indice Severidad =
   DIVIDE([Total_Dias_Perdidos], [Total_Horas], 0) * 1000000
   ```

## Análisis Proactivo

Con estos indicadores en Power BI, puedes detectar:

- **Áreas con IF alto pero IS bajo**: Hay muchos accidentes, pero son leves.
- **Áreas con IF bajo pero IS alto**: Hay pocos accidentes, pero son muy graves.
- **Días de la semana**: ¿Ocurren más accidentes los lunes o los viernes?

---

> [!TIP]
> Si tu empresa usa una base de 200.000 o 240.000 horas hombre (norma OSHA), simplemente cambia el multiplicador en la fórmula DAX.
