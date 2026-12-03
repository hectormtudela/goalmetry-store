# Dashboard en Power BI Desktop

El informe ya está montado: `powerbi/goalmetry_store.pbix` (su código fuente en formato proyecto está en `powerbi/pbip/`). Para actualizar los datos hay que iniciar sesión con una cuenta con acceso al workspace. Los pasos siguientes describen cómo reproducirlo.

## 1. Conexión
1. **Obtener datos > Catálogo de OneLake > Lakehouses**, elige `lh_goalmetry_store` y conecta a su **punto de conexión de análisis SQL**.
2. Marca las 3 tablas `gold_dm_...` y usa el modo **Importar**.
3. Si no aparecen, actualiza el punto de conexión SQL en Fabric y repite.

📸 Captura: navegador con las 3 tablas Gold seleccionadas.

## 2. Modelo y medidas
1. No hace falta relacionar las tablas: cada página usa una.
2. **Vista > Temas > Buscar temas**: `powerbi/tema_goalmetry.json`.
3. Crea las medidas de `powerbi/medidas.dax`. Formatea las de `%` como porcentaje y los importes en euros.

📸 Captura: panel de datos con las medidas creadas.

## 3. Página 1: Comercial
| Visual | Campos |
|---|---|
| 4 tarjetas | Facturacion, Pedidos, Unidades, Ticket Medio |
| Líneas | Eje `year_month`, valor Facturacion |
| Barras | `club`, Facturacion |
| Matriz | Filas `city`, columnas `product_category`, valor Facturacion |
| Segmentadores | `segment`, `product_category` |

📸 Captura: página 1 completa.

## 4. Página 2: Operaciones y SLA
| Visual | Campos |
|---|---|
| 4 tarjetas | Envios, SLA Entregados %, Retraso Medio Dias, Coste Envio Medio |
| Columnas | `carrier`, SLA Entregados % |
| Barras apiladas | `carrier`, Envios, leyenda `delivery_status` |
| Tabla | `city`, `carrier`, SLA Entregados %, Retraso Medio Dias |
| Segmentadores | `delivery_status`, `city` |

📸 Captura: página 2 completa.

## 5. Página 3: Fidelización RFM
| Visual | Campos |
|---|---|
| 4 tarjetas | Clientes, LTV Total, LTV Medio, Clientes en Riesgo |
| Anillo | `rfm_tier`, Clientes |
| Barras | `rfm_tier`, LTV Total |
| Dispersión | X `recency_days`, Y `monetary_ltv` (ambos sin resumir), leyenda `rfm_tier`, detalle `customer_id` |
| Tabla | `full_name`, `city`, `rfm_tier`, `monetary_ltv`, `recency_days` |

📸 Captura: página 3 completa.

Guarda como `goalmetry_store.pbix`.
