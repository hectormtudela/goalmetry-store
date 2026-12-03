# Montaje en Microsoft Fabric

Tiempo estimado: 1 hora. Los nombres de los menús pueden variar según el idioma de tu portal.

## 1. Workspace
1. En https://app.fabric.microsoft.com: **Áreas de trabajo > Nueva área de trabajo**.
2. Nombre: `ws-goalmetry-store`.
3. En **Avanzado**, modo de licencia: **Evaluación / Trial**.

📸 Captura: el workspace creado, con el icono de capacidad de evaluación.

## 2. Pool Spark (1 driver + 2 executors)
1. **Configuración del área de trabajo > Ingeniería/Ciencia de datos > Configuración de Spark**.
2. En **Grupo predeterminado** elige **Nuevo grupo**.
3. Nombre `pool_goalmetry`, familia **Optimizado para memoria**, tamaño **Pequeño** (4 vCores, 32 GB).
4. **Escalado automático:** desactivado, **3 nodos**.
5. **Asignación dinámica de ejecutores:** desactivada (o mínimo 2 y máximo 2).
6. Crea el grupo, déjalo como predeterminado y **guarda**.

📸 Captura: la configuración del grupo con tamaño Pequeño y 3 nodos.

Si no te deja crear grupos: en el portal de administración, en la configuración de la capacidad de evaluación, activa **Grupos de áreas de trabajo personalizados**. Si no tienes permiso para ello, avísame antes de seguir.

## 3. Runtime
1. En la misma pantalla, pestaña **Entorno**: elige **Runtime 1.3** (Spark 3.5, Scala 2.12) y guarda.

El notebook se ha preparado para esta versión. No uses la 2.0 (Spark 4.1, Scala 2.13).

📸 Captura: Runtime 1.3 seleccionado.

## 4. Lakehouse
1. En el workspace: **Nuevo elemento > Lakehouse**, nombre `lh_goalmetry_store`.

📸 Captura: el lakehouse vacío.

## 5. Importar el notebook
1. En el workspace: **Importar > Notebook > Desde este equipo** y sube `goalmetry_store_medallion.ipynb`.
2. Ábrelo y en el explorador de la izquierda **añade el lakehouse** `lh_goalmetry_store` como **predeterminado**.

📸 Captura: notebook abierto con el lakehouse predeterminado visible.

## 6. Preparación y paralelismo
1. Ejecuta **PASO 0.1** y después **PASO 0.2**. La primera sesión de un pool propio tarda unos minutos en arrancar.

📸 Captura: salida de PASO 0.2 con `Paralelismo por defecto` (espero 8) y la tabla de particiones con 2 hosts distintos.

2. Sin cerrar la sesión, abre la **Spark UI** (desde el indicador del job bajo la celda, o desde **Supervisar > tu aplicación > Spark history server**) y entra en **Executors**.

📸 Captura (Evidencia 1, obligatoria): driver y 2 executors activos.

## 7. Bronze y auditoría
1. Ejecuta **PASO 1**.

📸 Captura: 167 filas de clientes y 853 de pedidos.

2. Ejecuta **EJERCICIO 1**.

📸 Captura: `bronze_customers: 167` y `bronze_orders_shipments: 853`.

3. Ejecuta **EJERCICIO 2**.

📸 Captura: la tabla de auditoría completa.

## 8. Silver (Scala)
1. Ejecuta **PASO 3.1**.

📸 Captura: `Case classes y SilverRules definidas.`

2. Ejecuta **EJERCICIO 3.2**.

📸 Captura: `Clientes en Silver: 134` y `Pedidos en Silver : 629`.

## 9. Gold
1. Ejecuta **EJERCICIO 4**.

📸 Captura: 514, 221 y 131 filas en los tres datamarts.

2. Actualiza el explorador del lakehouse.

📸 Captura: las 7 tablas en el lakehouse.

## 10. Preguntas de negocio y optimización
1. Ejecuta las 4 consultas y la extra.

📸 Captura: una por cada resultado (5 en total).

2. Ejecuta los 3 `OPTIMIZE`.

📸 Captura: las 3 celdas terminadas con sus métricas.

## 11. Cierre
1. Con todas las salidas visibles, descarga el notebook ejecutado (**Archivo / Descargar > .ipynb**).
2. Detén la sesión.

📸 Captura: sesión detenida.
