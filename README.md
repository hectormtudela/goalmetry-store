# Goalmetry Store

Proyecto Final Práctico de Big Data: arquitectura **Medallion Polyglot** (PySpark + Scala) en **Microsoft Fabric** sobre una tienda ficticia de merchandising de clubes de LALIGA EA SPORTS 2026/27.

**Autor:** Héctor Miguel Tudela

## Arquitectura

```mermaid
flowchart LR
    A[JSON sucios<br/>Files/goalmetry_store] -->|PySpark| B[(Bronze<br/>2 tablas)]
    B -->|Scala Dataset T| S[(Silver<br/>2 tablas)]
    S -->|PySpark| G[(Gold<br/>3 datamarts)]
    G -->|SQL endpoint| P[Power BI<br/>3 páginas]
```

| Componente | Elección |
|---|---|
| Plataforma | Microsoft Fabric (Trial) |
| Workspace | `ws-goalmetry-store` |
| Lakehouse | `lh_goalmetry_store` |
| Runtime | 1.3 (Spark 3.5, Scala 2.12) |
| Pool | `pool_goalmetry`: Small, 3 nodos (1 driver + 2 executors) |

## Tablas

| Capa | Tabla | Contenido |
|---|---|---|
| Bronze | `bronze_customers`, `bronze_orders_shipments` | Datos tal cual llegan, con auditoría |
| Silver | `silver_customers`, `silver_orders_shipments` | Datos limpios y tipados |
| Gold | `gold_dm_sales_performance` | Ventas por mes, ciudad, segmento, club y categoría |
| Gold | `gold_dm_logistics_sla` | SLA por transportista, ciudad y estado |
| Gold | `gold_dm_customer_360_rfm` | Cliente 360 y segmentación RFM |

## Adaptaciones respecto a la plantilla (Azure Databricks)

| Plantilla | Este proyecto | Motivo |
|---|---|---|
| Azure Databricks, 1 driver + 2 workers | Fabric, pool de 3 nodos | Plataforma disponible |
| `hive_metastore` y base de datos propia | Lakehouse | Equivalente en Fabric |
| `dbfs:/tmp/...` | `Files/goalmetry_store/` | Almacenamiento OneLake |
| `dbutils` | `notebookutils` | Utilidades de Fabric |
| `%scala` / `%sql` | `%%spark` / `%%sql` | Sintaxis de Fabric |
| E-commerce y logística genéricos | Merchandising de LALIGA | Temática propia (columna `club` añadida) |

## Nota sobre Scala en Fabric

Las `case class` definidas en una celda son clases internas y Fabric no podía crear su encoder (`Unable to generate an encoder for inner class`). La celda del PASO 3.1 lo resuelve registrando el ámbito de cada clase con `registerScope` (`OuterScopes.addOuterScope`).

## Estructura

- `notebooks/goalmetry_store_medallion.ipynb`: pipeline completo
- `docs/01_fabric_paso_a_paso.md`: montaje y ejecución con capturas
- `docs/02_powerbi.md`: dashboard
- `docs/INFORME_EJECUTIVO.md`: informe ejecutivo
- `powerbi/`: informe `goalmetry_store.pbix`, proyecto `pbip/`, medidas DAX y tema
- `capturas/`: evidencias de Fabric, Spark UI y dashboard

## Aviso

Clientes, pedidos y transportistas son datos sintéticos. Los nombres de los clubes solo se usan como dimensión de análisis.
