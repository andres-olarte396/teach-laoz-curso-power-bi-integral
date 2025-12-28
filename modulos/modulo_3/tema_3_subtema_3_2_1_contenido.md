# TEMA 3.2.1: TH: Cálculo de Rotación y Ausentismo

## Introducción

En Talento Humano, los números cuentan la historia de la cultura organizacional. Hoy aprenderás a calcular dos de los indicadores más solicitados por la gerencia utilizando fórmulas DAX de nivel profesional.

## 1. Tasa de Rotación de Personal

La rotación nos indica qué porcentaje de la fuerza laboral abandona la empresa en un periodo determinado.

### La Fórmula Lógica

`Tasa Rotación = (Nro. de Retiros / Promedio de Empleados) * 100`

### Implementación en DAX

Para esto crearemos tres medidas:

1. **Total Retiros**: `Retiros = COUNT(Nomina[Fecha_Retiro])`
2. **Promedio Empleados**: `Prom_Empleados = ( [Total_Inicio] + [Total_Fin] ) / 2`
3. **KPI Rotación**:
   ```dax
   Tasa Rotacion (%) =
   DIVIDE([Retiros], [Prom_Empleados], 0)
   ```
   _Nota: Usamos `DIVIDE` para evitar errores si el promedio es cero._

## 2. Índice de Ausentismo

Mide el porcentaje de tiempo perdido por incapacidades o permisos frente al tiempo total esperado.

### Implementación en DAX

1. **Días Laborales Esperados**: `Dias_Esperados = COUNTROWS(Calendario) * [Total_Empleados]`
2. **Días de Ausencia**: `Dias_Ausencia = SUM(Ausentismos[Dias_Duracion])`
3. **KPI Ausentismo**:
   ```dax
   Indice Ausentismo (%) =
   DIVIDE([Dias_Ausencia], [Dias_Esperados], 0)
   ```

## Análisis por Segmento

La verdadera magia ocurre cuando pones estos KPIs en un gráfico y filtros por:

- **Departamento**: ¿Dónde se están yendo más personas?
- **Rango de Edad**: ¿Los jóvenes rotan más que los seniors?
- **Motivo de Retiro**: ¿Es por salario o por clima laboral?

---

> [!IMPORTANT]
> Recuerda que para que estos cálculos funcionen, tu tabla de `Nomina` debe estar relacionada con una tabla de `Calendario`. Esto lo veremos a detalle en el siguiente tema de Inteligencia de Tiempo.
