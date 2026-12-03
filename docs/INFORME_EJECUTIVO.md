# Informe ejecutivo: Goalmetry Store

**Autor:** Héctor Miguel Tudela · **Fecha:** diciembre de 2026

> Cifras de la ejecución en Fabric del 3-12-2026.

## 1. Contexto y objetivo
Goalmetry Store es una tienda online ficticia de merchandising de clubes de LALIGA EA SPORTS. Sus datos llegan en JSON con errores. El objetivo es un pipeline Medallion en Microsoft Fabric que los limpie y responda a las preguntas de dirección.

## 2. Arquitectura
Bronze (PySpark), Silver (Scala `Dataset[T]`), Gold (3 datamarts Delta) y Power BI. Clúster de 1 driver y 2 executors (nodos Small), Runtime 1.3.

El proyecto se ha adaptado de Azure Databricks a Microsoft Fabric: Lakehouse en lugar de `hive_metastore`, OneLake en lugar de DBFS y `notebookutils` en lugar de `dbutils`.

## 3. Evidencia 1: paralelismo
![Spark UI: pestaña Executors](../capturas/16_spark_ui_executors.png)

El clúster tiene 3 máquinas distintas: el `driver` (0 núcleos de tarea) y los executors `1` y `2`, con 4 núcleos cada uno. Las 4 tareas fallidas del executor 2 son los 4 reintentos de un intento anterior de la capa Silver, antes de corregir las `case class`; la ejecución posterior terminó correctamente.

`sc.defaultParallelism` devolvió **8**: es el número de tareas que Spark reparte por defecto y que los executors pueden ejecutar a la vez (2 executors × 4 núcleos). El driver no ejecuta tareas. La prueba de 8 particiones se repartió entre 2 máquinas distintas, 1.250 registros por partición.

![Reparto entre los 2 workers](../capturas/07b_paralelismo_2_workers.jpg)

![Núcleos asignados a la aplicación](../capturas/15_recursos_8_nucleos.jpg)

## 4. Calidad de datos

| Tabla | Problema en Bronze | Filas | Tratamiento en Silver |
|---|---|---|---|
| Clientes | `customer_id` nulo | 5 | Descartado |
| Clientes | Edad fuera de 18-100 | 18 | Descartado |
| Clientes | Duplicados | 12 | Deduplicado |
| Clientes | Email sin `@` | 12 | `SIN_EMAIL` |
| Clientes | Segmento nulo | 20 | `ESTANDAR` |
| Pedidos | `customer_id` nulo | 52 | Descartado |
| Pedidos | Cantidad <= 0 | 53 | Descartado |
| Pedidos | Precio <= 0 | 42 | Descartado |
| Pedidos | Duplicados | 53 | Deduplicado |
| Pedidos | Cliente inexistente | 47 | Descartado (`joinWith`) |
| Pedidos | Días reales nulos | 26 | Imputado con los prometidos |

Una fila puede incumplir varias reglas y los duplicados cuentan en cada una, así que las cifras no se suman.

| | Bronze | Silver |
|---|---|---|
| Clientes | 167 | 134 |
| Pedidos | 853 | 629 |

## 5. Preguntas de negocio

### P1. Ciudad y categoría con más facturación
| Ciudad | Categoría | Facturación (€) | Ticket medio (€) |
|---|---|---|---|
| San Sebastián | Botas | 7.031,81 | 585,98 |
| Santander | Botas | 5.091,78 | 391,68 |
| Vigo | Botas | 4.710,52 | 523,39 |
| Pamplona | Botas | 4.664,52 | 777,42 |
| Valencia | Botas | 4.558,63 | 506,51 |

Las botas ocupan las 5 primeras posiciones y suman 60.311 € de 141.458 € (43 %).

![Resultado en Fabric](../capturas/11_pregunta1_top5.jpg)

### P2. Transportista con peor SLA (envíos `DELIVERED`)
| Transportista | Envíos | A tiempo | Retraso medio (días) |
|---|---|---|---|
| EcoLogix | 74 | 36,49 % | 1,27 |
| TransNorte | 69 | 57,97 % | 0,83 |
| RápidoSur | 58 | 70,69 % | 0,28 |
| ExpressIberia | 67 | 89,55 % | -0,01 |

![Resultado en Fabric](../capturas/12_pregunta2_sla.jpg)

### P3. Segmentos RFM
| Segmento | Clientes | LTV (€) | % LTV |
|---|---|---|---|
| Loyal High-Value | 42 | 60.742,95 | 42,94 |
| At Risk / Churn | 41 | 33.966,56 | 24,01 |
| Champion | 12 | 28.606,56 | 20,22 |
| Regular | 36 | 18.142,29 | 12,83 |

Criterio: At Risk si lleva más de 90 días sin comprar; Champion si tiene 6 o más pedidos y LTV en el cuartil superior; Loyal si supera la mediana de LTV; el resto, Regular.

![Resultado en Fabric](../capturas/13_pregunta3_rfm.jpg)

### P4. Pedidos descartados
224 de 853 (**26,26 %**).

![Resultado en Fabric](../capturas/14_pregunta4_descartados.jpg)

## 6. Recomendaciones
1. Revisar el contrato con EcoLogix y desviar volumen a ExpressIberia, comparando antes el coste de envío.
2. Campaña de recuperación para los 41 clientes en riesgo, que concentran el 24 % del LTV.
3. Programa de fidelidad para los 12 Champion (20 % del LTV).
4. Asegurar el stock de botas, la categoría que más factura.
5. Validar en origen cantidades, precios, edades y emails.

## 7. Limitaciones
- Los datos son sintéticos: las conclusiones ilustran el método, no un mercado real.
- Imputar los días reales nulos con los prometidos cuenta esos envíos como puntuales y puede inflar el SLA.
- Con 514 filas en el datamart de ventas, cada combinación tiene pocos pedidos.
- `OPTIMIZE ... ZORDER` apenas mejora el rendimiento con este volumen.

## 8. Dashboard
Informe en `powerbi/goalmetry_store.pbix`, en modo Importar sobre las 3 tablas Gold.

### Comercial
![Página Comercial](../capturas/19_dashboard_comercial.png)

141.458,36 € de facturación en 521 pedidos y 1.578 unidades, con un ticket medio de 271,51 €. Sevilla FC, Getafe CF, Real Betis y Athletic Club encabezan la facturación por club. La caída de octubre de 2026 se debe a que el mes está incompleto.

### Operaciones y SLA
![Página Operaciones y SLA](../capturas/20_dashboard_operaciones.png)

De 629 envíos, el SLA de los entregados es del 62,69 %. EcoLogix es el peor transportista y ExpressIberia el mejor, igual que en la pregunta 2. El retraso medio (0,58 días) y el coste medio (9,32 €) incluyen todos los estados. En el detalle por ciudad hay combinaciones con muy pocos envíos, por lo que sus porcentajes extremos (0 % o 100 %) no son representativos.

### Fidelización RFM
![Página Fidelización RFM](../capturas/21_dashboard_fidelizacion.png)

131 clientes con un LTV medio de 1.079,83 €. Hay 41 en riesgo, y el segmento Loyal High-Value es el que más LTV aporta.
