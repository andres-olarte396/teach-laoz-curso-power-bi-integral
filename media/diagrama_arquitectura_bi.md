# DIAGRAMA: Flujo de Datos en Power BI (ETL)

Este diagrama representa el ciclo de vida de la información que aprenderás a gestionar en este curso.

```mermaid
graph LR
    subgraph "Orígenes de Datos"
        EX[Excel Nómina]
        CSV[Reportes SST/CSV]
        SQL[(Base de Datos Contable)]
    end

    subgraph "Power BI Desktop (Tu PC)"
        PQ{Power Query<br/>Transformación}
        MD[[Modelo de Datos<br/>Relaciones]]
        DAX(Cálculos DAX<br/>KPIs)
        VIS[Visualización<br/>Dashboards]
    end

    subgraph "Nube (Colaboración)"
        PBS[Power BI Service]
        APP[App del Curso]
    end

    EX --> PQ
    CSV --> PQ
    SQL --> PQ
    PQ --> MD
    MD --> DAX
    DAX --> VIS
    VIS -- Publicar --> PBS
    PBS -- Distribuir --> APP
```

---

**¿Cómo leer este diagrama?**

- **Orígenes**: De donde viene tu información actual.
- **Power BI Desktop**: Donde ocurre la "magia" técnica que aprenderás en los módulos 1 al 4.
- **Nube**: Donde compartes los resultados con tus jefes y colegas.
