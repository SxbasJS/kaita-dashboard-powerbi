# 📊 Dashboard Financiero KAITA

**Impacto de la implementación de un Dashboard de Indicadores en la eficiencia del análisis financiero de la MYPE peruana KAITA

Proyecto final del curso **Inteligencia de Negocios** Dashboard en Power BI que centraliza ventas, costos y márgenes de KAITA, una MYPE peruana de alimentos orgánicos.

> ⚠️ Los datos son una **simulación** de los registros financieros de la empresa.

## 🎯 Objetivo

Reemplazar los reportes manuales en Excel por un dashboard interactivo para analizar ventas, costos, gastos logísticos y márgenes de utilidad.

## 🖼️ Vista del dashboard

| Portada | Tiempo / Tendencia |
|---|---|
| ![Portada](<img width="825" height="340" alt="image" src="https://github.com/user-attachments/assets/03b2fbc8-04fc-4dda-8988-b14b26774320" />
) | ![Tiempo](<img width="806" height="455" alt="image" src="https://github.com/user-attachments/assets/c7b8b9ba-12a9-4a71-b65b-7f2310e670d1" />
) |
| Productos | Clientes |
|---|---|
| ![Productos](<img width="839" height="478" alt="image" src="https://github.com/user-attachments/assets/352dd87d-3dc4-48cc-b293-3fb279ae3676" />
) | ![Clientes](<img width="761" height="469" alt="image" src="https://github.com/user-attachments/assets/ecb7f700-bbfe-4e45-b3da-f45bfb4b6af8" />
) |
| Proveedores/Costos | Detalles |
|---|---|
| ![Proveedores/Costos](<img width="845" height="485" alt="image" src="https://github.com/user-attachments/assets/721dbc23-fe1d-41f6-bbc0-27cd93a6a90f" />
) | ![Detalles](<img width="847" height="477" alt="image" src="https://github.com/user-attachments/assets/3af7e602-cccb-47bf-a368-945c9a6c23c3" />
) |

## 📑 Páginas del dashboard

| Página | Qué muestra |
|---|---|
| Portada | KPIs principales (ventas, costo total, margen neto y bruto) y filtro por año |
| Tiempo / Tendencia | Ventas vs. año anterior y crecimiento |
| Productos | Top 10 de productos y tabla con márgenes |
| Clientes | Ventas, márgenes y compras por cliente |
| Proveedores / Costos | Costo total por proveedor |
| Detalles | Vista granular filtrando por cliente y producto |

## 🗂️ Modelo de datos (esquema estrella)

```mermaid
erDiagram
    Dim_Producto ||--o{ Fact_Financiero : id_producto
    Dim_Tiempo ||--o{ Fact_Financiero : id_tiempo
    Dim_Cliente ||--o{ Fact_Financiero : id_cliente
    Dim_Proveedor ||--o{ Fact_Financiero : id_proveedor
    Fact_Financiero {
        int id
        decimal monto_total_ventas
        int cantidad_unidades
        decimal costo_produccion
        decimal gasto_logistico
        decimal margen_bruto
        decimal margen_neto
    }
```

## 🧮 Medidas DAX principales

| Medida | Cálculo |
|---|---|
| `TotalVentas` | Suma de `monto_total_ventas` |
| `CostoTotal` | Costo de producción + gasto logístico |
| `MargenBrutoTotal` / `MargenNetoTotal` | Suma de cada margen |
| `MargenBrutoPct` / `MargenNetoPct` | Margen ÷ ventas |
| `CostoUnitarioPromedio` | Costo de producción ÷ unidades |
| `IngresoPromedioPorCliente` | Ventas ÷ clientes distintos |
| `VentasLY` | Ventas del año anterior |
| `CrecimientoAnualPct` | (Ventas − VentasLY) ÷ VentasLY |
| `VentasUltimoMes` | Ventas del último mes con datos |

## 📈 Resultados clave (2023–2025)

| Indicador | Valor |
|---|---|
| Ventas totales | S/ 161,099.44 |
| Costo total | S/ 66,879.53 |
| Margen bruto | S/ 96,205.23 |
| Margen neto | S/ 94,219.90 |

## ▶️ Cómo abrirlo

- Instala **Power BI Desktop**.
- Descarga `KAITA_Dashboard.pbix` de este repositorio.
- Ábrelo con Power BI Desktop.

## 📁 Estructura

```
├── KAITA_Dashboard.pbix      # dashboard de Power BI
├── data/KAITA_DATASET.xlsx   # dataset simulado
└── README.md
```

## 🛠️ Tecnologías

Power BI Desktop · DAX · Power Query · Power Pivot · Excel

