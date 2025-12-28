# TEMA 1.2.2: Conexión a Bases de Datos Contables

## Introducción

Para las empresas de mayor tamaño, los datos no están en un Excel, sino en bases de datos (como SQL Server, Oracle o SAP). Conectarse directamente a estas fuentes elimina el paso manual de exportar reportes, permitiendo un análisis en tiempo real.

## Conceptos Clave de Bases de Datos

### 1. Servidor y Base de Datos

Para conectarte, tu departamento de TI debe proporcionarte:

- **Nombre del Servidor**: La dirección del computador donde están los datos.
- **Nombre de la Base de Datos**: El contenedor específico dentro del servidor.

### 2. Autenticación

Es tu "llave de entrada". Puede ser:

- **Windows**: Usa tu usuario de la oficina.
- **Bases de Datos**: Usuario y contraseña específicos del software contable.

## Modos de Almacenamiento

### Importar (Import)

- **Cómo funciona**: Trae una copia de los datos a Power BI.
- **Ventaja**: El reporte es extremadamente rápido.
- **Uso**: Ideal para análisis históricos y reportes que no cambian cada minuto.

### DirectQuery

- **Cómo funciona**: Power BI no guarda datos; le pregunta a la base de datos cada vez que haces clic en un filtro.
- **Ventaja**: Datos 100% al minuto.
- **Uso**: Dashboards de monitoreo de incidentes críticos o balances en tiempo real.

## Paso a Paso de Conexión

1. Haz clic en **Obtener datos > SQL Server** (o el motor que use tu empresa).
2. Ingresa las credenciales.
3. En el **Navegador**, verás tablas con nombres como `dbo.Fact_Ventas` o `dbo.Dim_Proveedores`.
4. Selecciona las tablas necesarias y haz clic en **Transformar Datos**.

---

> [!IMPORTANT]
> Al conectarte a bases de datos de producción, consulta siempre con el equipo de TI para evitar sobrecargar el sistema durante las horas pico de operación.
