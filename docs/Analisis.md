# Análisis y dashboard — MyShelf

## Propósito

La vista **Análisis** resume las compras, el gasto y las alertas de caducidad del grupo activo. Su objetivo es ayudar a entender los datos registrados; no genera pronósticos ni recomendaciones automáticas.

El frontend consulta `GET /grupos/{grupo_id}/analisis`. Todas las métricas se calculan para ese grupo. La especificación del endpoint está disponible en `http://127.0.0.1:8000/docs`.

## Qué muestra el dashboard

- **Tarjetas de resumen:** gasto total, gasto de los últimos 30 días, estimado del mandado pendiente, cantidad de productos en inventario y cantidad comprada pendiente de guardar.
- **Gasto por categoría:** importe y porcentaje respecto al gasto total, presentados con barras de progreso.
- **Lo que más compran:** hasta cinco nombres de producto frecuentes, número de registros de compra e importe pagado asociado.
- **Alertas de caducidad:** productos caducados y productos en inventario que caducarán dentro del período configurado.

La vista se actualiza periódicamente cada 15 segundos. Si todavía no hay compras, muestra un estado vacío en lugar del desglose por categoría y productos frecuentes.

## Definición de las métricas

| Métrica | Cálculo y alcance |
|---|---|
| `total_gastado` | Suma de `precio_pagado` para ítems en estado `comprado` o `en_inventario` del grupo. El gasto de productos consumidos se conserva en el análisis. |
| `gasto_ultimos_30_dias` | Suma de `precio_pagado` para ítems comprados durante los últimos 30 días (`comprado_en`). También conserva el gasto de ítems consumidos en ese período. |
| `total_estimado_pendiente` | Suma de `precio_estimado` de ítems `pendiente` que no han sido consumidos. |
| `conteo_por_estado` | Cantidad de ítems no consumidos en cada estado: `pendiente`, `comprado` y `en_inventario`. |
| `por_categoria` | Importe pagado, número de registros y porcentaje del gasto total agrupados por categoría. Incluye el gasto de productos consumidos. |
| `mas_comprados` | Hasta cinco nombres con más registros en estado `comprado` o `en_inventario`, junto con su gasto. Los nombres se agrupan ignorando mayúsculas y espacios al inicio o al final; el conteo corresponde a registros, no a unidades. |
| `por_caducar` | Ítems no consumidos en inventario con fecha de caducidad desde hoy hasta el límite de alerta, inclusive. |
| `caducados` | Ítems no consumidos en inventario cuya fecha de caducidad ya pasó. |

Los precios representan el **total del renglón**, no el precio por unidad. Si se registra una compra sin precio pagado, el backend usa el precio estimado como pagado.

## Configuración de alertas

El backend usa `DIAS_ALERTA_CADUCIDAD` de `backend/.env`; el valor predeterminado es `7` días. El endpoint también admite el parámetro opcional `dias_alerta`, con valores entre `0` y `60`.

## Respuesta de la API

El objeto `ResumenAnalisis` contiene:

- `grupo_id`
- `total_gastado`, `total_estimado_pendiente` y `gasto_ultimos_30_dias`
- `conteo_por_estado`
- `por_categoria`
- `mas_comprados`
- `por_caducar` y `caducados`

Los importes se manejan con `Decimal` en el backend para conservar la precisión monetaria. En el frontend se reciben como cadenas para evitar conversiones a números binarios imprecisos.

## Verificación manual

1. Inicia el backend y abre `http://127.0.0.1:8000/docs`.
2. Ejecuta `GET /grupos/{grupo_id}/analisis` usando un grupo con datos de prueba y revisa que la respuesta incluya las propiedades descritas arriba.
3. En el frontend, agrega un producto al mandado, márcalo como comprado con un precio pagado y revisa el gasto total y la categoría.
4. Agrega al inventario un producto con fecha de caducidad próxima y verifica que aparezca en las alertas.
5. Cambia de grupo y confirma que el análisis corresponda solo al grupo seleccionado.
