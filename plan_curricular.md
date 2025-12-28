# ARQUITECTURA CURRICULAR: Power BI para Talento Humano, SST, HSCQ y Contabilidad

## METADATA

- **Complejidad**: Media
- **Duración estimada**: 32 Horas
- **Audiencia objetivo**: Personal de Talento Humano, SST, HSCQ y Contadores
- **Prerrequisitos obligatorios**:
  1. Manejo básico de Microsoft Excel (Tablas, fórmulas simples).
  2. Conceptos básicos de gestión administrativa (KPIs, reportes).
  3. Acceso a Power BI Desktop.
- **Fecha de diseño**: 2025-12-28

## MAPA CONCEPTUAL

```mermaid
graph TD
    A[Módulo 0: Nivelación] --> B[Módulo 1: Conexión de Datos]
    B --> C[Módulo 2: Modelado y Power Query]
    C --> D[Módulo 3: DAX y KPIs de Negocio]
    D --> E[Módulo 4: Visualización y Storytelling]
    E --> F[Módulo 5: Power BI Service]

    subgraph "Casose Especializados"
        D --> D1[KPIs Talento Humano]
        D --> D2[Reportes SST/HSCQ]
        D --> D3[Análisis Contable/P&L]
    end
```

## OBJETIVOS GENERALES DEL CURSO

1. **Conectar y transformar** datos provenientes de múltiples fuentes (Excel, CSV, SQL) utilizando Power Query para asegurar la integridad de la información técnica.
2. **Modelar relaciones** complejas entre tablas de nómina, registros de seguridad industrial y libros contables para crear un ecosistema de datos integrado.
3. **Desarrollar cálculos avanzados** mediante lenguaje DAX para medir indicadores críticos como tasa de rotación, índice de accidentalidad y variaciones presupuestales.
4. **Diseñar tableros de control** interactivos y visualmente impactantes que faciliten la toma de decisiones estratégicas en las áreas administrativas.

## ESTRUCTURA MODULAR

### MÓDULO 0: Diagnóstico y Nivelación

**Duración**: 2 horas
**Objetivo**: Nivelar conocimientos básicos sobre datos y el entorno de Power BI.

- **Tema 0.1: Glosario de Datos**
  - Subtema 0.1.1: Diferencia entre métrica y KPI.
  - Subtema 0.1.2: Tipos de datos y formatos comunes.

---

### MÓDULO 1: Fundamentos y Extracción (ETL)

**Duración**: 6 horas
**Objetivo**: Extraer datos de diversas fuentes administrativas de forma eficiente.

- **Tema 1.1: Power BI Desktop e Interfaz**
  - Subtema 1.1.1: Instalación y configuración inicial.
- **Tema 1.2: Conexión a Orígenes de Datos**
  - Subtema 1.2.1: Importar archivos de Nómina y SST (Excel/CSV).
  - Subtema 1.2.2: Conexión a bases de datos contables.

---

### MÓDULO 2: Transformación de Datos con Power Query

**Duración**: 8 horas
**Objetivo**: Limpiar y normalizar datos para análisis profesional.

- **Tema 2.1: Limpieza de Datos Administrativos**
  - Subtema 2.1.1: Quitar duplicados y corregir errores en registros de empleados.
  - Subtema 2.1.2: Dinamizar y anular dinamización de tablas (Unpivot).
- **Tema 2.2: Columnas y Medidas Calculadas**
  - Subtema 2.2.1: Transformaciones básicas de texto y fecha.

---

### MÓDULO 3: El Corazón del Análisis: DAX y KPIs

**Duración**: 10 horas
**Objetivo**: Crear lógica de negocio aplicada a las áreas objetivo.

- **Tema 3.1: Introducción a DAX**
  - Subtema 3.1.1: Medidas vs Columnas calculadas.
- **Tema 3.2: KPIs por Área**
  - Subtema 3.2.1: TH: Cálculo de Rotación y Ausentismo.
  - Subtema 3.2.2: SST: Índice de Frecuencia y Severidad.
  - Subtema 3.2.3: Contabilidad: Análisis de variaciones y presupuestos (Time Intelligence).

---

### MÓDULO 4: Visualización y Storytelling

**Duración**: 4 horas
**Objetivo**: Comunicar hallazgos de forma visual y efectiva.

- **Tema 4.1: Gráficos y Objetos Visuales**
  - Subtema 4.1.1: Selección del gráfico adecuado para cada área.
- **Tema 4.2: Diseño de Dashboards**
  - Subtema 4.2.1: Interactividad (Filtros, Slicers, Drill-through).

---

### MÓDULO 5: Publicación y Colaboración

**Duración**: 2 horas
**Objetivo**: Compartir y gestionar reportes en la nube.

- **Tema 5.1: Power BI Service**
  - Subtema 5.1.1: Espacios de trabajo y permisos.

---

## ESTRUCTURA JSON PARA PROCESAMIENTO

```json
[
  {
    "modulo_id": 0,
    "titulo": "Diagnóstico y Nivelación",
    "temas": [
      {
        "tema_id": "0.1",
        "titulo": "Glosario de Datos",
        "subtemas": [
          { "subtema_id": "0.1.1", "titulo": "Diferencia entre métrica y KPI" },
          {
            "subtema_id": "0.1.2",
            "titulo": "Tipos de datos y formatos comunes"
          }
        ]
      }
    ]
  },
  {
    "modulo_id": 1,
    "titulo": "Fundamentos y Extracción (ETL)",
    "temas": [
      {
        "tema_id": "1.1",
        "titulo": "Power BI Desktop e Interfaz",
        "subtemas": [
          {
            "subtema_id": "1.1.1",
            "titulo": "Instalación y configuración inicial"
          }
        ]
      },
      {
        "tema_id": "1.2",
        "titulo": "Conexión a Orígenes de Datos",
        "subtemas": [
          {
            "subtema_id": "1.2.1",
            "titulo": "Importar archivos de Nómina y SST"
          },
          {
            "subtema_id": "1.2.2",
            "titulo": "Conexión a bases de datos contables"
          }
        ]
      }
    ]
  },
  {
    "modulo_id": 2,
    "titulo": "Transformación de Datos con Power Query",
    "temas": [
      {
        "tema_id": "2.1",
        "titulo": "Limpieza de Datos Administrativos",
        "subtemas": [
          {
            "subtema_id": "2.1.1",
            "titulo": "Limpieza de registros de empleados"
          },
          {
            "subtema_id": "2.1.2",
            "titulo": "Dinamizar y anular dinamización (Unpivot)"
          }
        ]
      },
      {
        "tema_id": "2.2",
        "titulo": "Columnas y Medidas Calculadas",
        "subtemas": [
          {
            "subtema_id": "2.2.1",
            "titulo": "Transformaciones de texto y fecha"
          }
        ]
      }
    ]
  },
  {
    "modulo_id": 3,
    "titulo": "El Corazón del Análisis: DAX y KPIs",
    "temas": [
      {
        "tema_id": "3.1",
        "titulo": "Introducción a DAX",
        "subtemas": [
          { "subtema_id": "3.1.1", "titulo": "Medidas vs Columnas calculadas" }
        ]
      },
      {
        "tema_id": "3.2",
        "titulo": "KPIs por Área",
        "subtemas": [
          { "subtema_id": "3.2.1", "titulo": "TH: Rotación y Ausentismo" },
          { "subtema_id": "3.2.2", "titulo": "SST: Índices de Severidad" },
          { "subtema_id": "3.2.3", "titulo": "Contabilidad: Time Intelligence" }
        ]
      }
    ]
  },
  {
    "modulo_id": 4,
    "titulo": "Visualización y Storytelling",
    "temas": [
      {
        "tema_id": "4.1",
        "titulo": "Gráficos y Objetos Visuales",
        "subtemas": [
          { "subtema_id": "4.1.1", "titulo": "Selección del gráfico adecuado" }
        ]
      },
      {
        "tema_id": "4.2",
        "titulo": "Diseño de Dashboards",
        "subtemas": [
          { "subtema_id": "4.2.1", "titulo": "Interactividad y Drill-through" }
        ]
      }
    ]
  },
  {
    "modulo_id": 5,
    "titulo": "Publicación y Colaboración",
    "temas": [
      {
        "tema_id": "5.1",
        "titulo": "Power BI Service",
        "subtemas": [
          { "subtema_id": "5.1.1", "titulo": "Espacios de trabajo y permisos" }
        ]
      }
    ]
  }
]
```
