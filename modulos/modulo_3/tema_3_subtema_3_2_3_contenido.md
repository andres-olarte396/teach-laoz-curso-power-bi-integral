# TEMA 3.2.3: Contabilidad: Análisis de variaciones y presupuestos (Time Intelligence)

## Introducción

Para un contador o analista financiero, la pregunta más importante no es cuánto gastamos hoy, sino: **"¿Cómo vamos respecto al presupuesto?"** o **"¿Cómo cerramos este mes frente al mismo mes del año pasado?"**. Para responder esto, usaremos las funciones de **Inteligencia de Tiempo (Time Intelligence)** de DAX.

## 1. El Análisis de Variación (Variance)

Mide la diferencia absoluta y porcentual entre lo ejecutado y lo presupuestado.

### Implementación en DAX

1. **Ejecución Real**: `Total_Real = SUM(Contabilidad[Monto_Real])`
2. **Presupuesto**: `Total_Ppto = SUM(Presupuesto[Monto_Ppto])`
3. **Variación Absoluta**: `Variacion = [Total_Real] - [Total_Ppto]`
4. **Variación Porcentual**:
   ```dax
   % Variacion = DIVIDE([Variacion], [Total_Ppto], 0)
   ```

## 2. Inteligencia de Tiempo (Time Intelligence)

Estas funciones permiten comparar periodos de forma automática.

### Año a la Fecha (YTD - Year To Date)

Suma todos los valores desde el 1 de enero hasta la fecha actual.

```dax
Ventas YTD = TOTALYTD([Total_Real], 'Calendario'[Fecha])
```

### Mismo Periodo Año Anterior (SAMEPERIODLASTYEAR)

Permite comparar, por ejemplo, los gastos de Diciembre 2024 contra Diciembre 2023.

```dax
Gasto Año Anterior =
CALCULATE(
    [Total_Real],
    SAMEPERIODLASTYEAR('Calendario'[Fecha])
)
```

## Requisito Fundamental: Tabla de Calendario

Para que estas funciones funcionen, **DEBES** tener una tabla de Calendario marcada como tal en Power BI. Esto asegura que no haya saltos en los días y que los cálculos de tiempo sean precisos.

## Caso de Uso: P&L Dinámico

Al usar estas medidas, puedes crear una tabla donde al filtrar "Noviembre", veas automáticamente:

- El gasto real del mes.
- El presupuesto del mes.
- El % de cumplimiento.
- El acumulado de todo el año hasta noviembre.

---

> [!TIP]
> En contabilidad, una variación positiva en gastos suele ser "mala" (gastamos más de lo planeado). Usa el formato condicional de colores (Semáforo) para resaltar estos casos en rojo.
