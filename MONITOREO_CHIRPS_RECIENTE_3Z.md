# OAF-Lambayeque | Fase 3Z: primera extracción de CHIRPS v3 reciente

**No es un pronóstico meteorológico ni alerta.** CHIRPS combina información satelital y datos pluviométricos.
Cada valor corresponde a **precipitación mensual estimada de una celda de 0,05°**, consultada en las coordenadas OAF históricas provisionales, NO a medición de estación.

## Periodo y disponibilidad verificada

- Fecha de consulta UTC: 2026-12-08T04:21:15+00:00
- Ventana de 12 meses calendarios CERRADOS: 2025-12 a 2026-11.
- Meses con raster descargado y cinco valores revisados: **0**.
- Meses con raster no disponible/fallido: **12**.
- Último mes CHIRPS realmente accesible: **ninguno**.
- Estado de actualización: sin_datos.
- La clasificación final/preliminar exacta del archivo no se afirma hasta consultar su metadato oficial; puede revisarse posteriormente.

## Muestras de cinco puntos por mes

| Mes | Jayanca | Cayaltí | Reque | Lambayeque | Cueva Blanca |
|---|---:|---:|---:|---:|---:|

## Meses no disponibles

- **2025-12**: ConnectTimeout: HTTPSConnectionPool(host='data.chc.ucsb.edu', port=443): Max retries exceeded with url: /products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2025.12.tif (Caused by ConnectTimeoutEr (https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2025.12.tif)
- **2026-01**: ConnectTimeout: HTTPSConnectionPool(host='data.chc.ucsb.edu', port=443): Max retries exceeded with url: /products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.01.tif (Caused by ConnectTimeoutEr (https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.01.tif)
- **2026-02**: ConnectTimeout: HTTPSConnectionPool(host='data.chc.ucsb.edu', port=443): Max retries exceeded with url: /products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.02.tif (Caused by ConnectTimeoutEr (https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.02.tif)
- **2026-03**: ConnectTimeout: HTTPSConnectionPool(host='data.chc.ucsb.edu', port=443): Max retries exceeded with url: /products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.03.tif (Caused by ConnectTimeoutEr (https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.03.tif)
- **2026-04**: ConnectTimeout: HTTPSConnectionPool(host='data.chc.ucsb.edu', port=443): Max retries exceeded with url: /products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.04.tif (Caused by ConnectTimeoutEr (https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.04.tif)
- **2026-05**: ConnectTimeout: HTTPSConnectionPool(host='data.chc.ucsb.edu', port=443): Max retries exceeded with url: /products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.05.tif (Caused by ConnectTimeoutEr (https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.05.tif)
- **2026-06**: ConnectTimeout: HTTPSConnectionPool(host='data.chc.ucsb.edu', port=443): Max retries exceeded with url: /products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.06.tif (Caused by ConnectTimeoutEr (https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.06.tif)
- **2026-07**: ConnectTimeout: HTTPSConnectionPool(host='data.chc.ucsb.edu', port=443): Max retries exceeded with url: /products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.07.tif (Caused by ConnectTimeoutEr (https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.07.tif)
- **2026-08**: ConnectTimeout: HTTPSConnectionPool(host='data.chc.ucsb.edu', port=443): Max retries exceeded with url: /products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.08.tif (Caused by ConnectTimeoutEr (https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.08.tif)
- **2026-09**: ConnectTimeout: HTTPSConnectionPool(host='data.chc.ucsb.edu', port=443): Max retries exceeded with url: /products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.09.tif (Caused by ConnectTimeoutEr (https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.09.tif)
- **2026-10**: ConnectTimeout: HTTPSConnectionPool(host='data.chc.ucsb.edu', port=443): Max retries exceeded with url: /products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.10.tif (Caused by ConnectTimeoutEr (https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.10.tif)
- **2026-11**: ConnectTimeout: HTTPSConnectionPool(host='data.chc.ucsb.edu', port=443): Max retries exceeded with url: /products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.11.tif (Caused by ConnectTimeoutEr (https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/chirps-v3.0.2026.11.tif)

## Condiciones científicas

- No se sustituyeron archivos no disponibles por cero ni por productos alternativos.
- Los cinco puntos son referenciales y pueden no coincidir con el emplazamiento instrumental histórico.
- La disponibilidad de un GeoTIFF no implica independencia respecto a pluviómetros SENAMHI.
- Estos valores no certifican años 2016–2025 de lluvia instrumental ni permiten por sí solos pronosticar El Niño Costero.
- El intervalo termina en el último mes calendario cerrado. No aparece un valor de mes en curso incompleto.
- Verificar la condición preliminar/final mediante metadatos de publicación; no inferirla del nombre del fichero.
- Un fichero puede sufrir revisiones; se registra SHA256, fecha y HTTP Last-Modified cuando exista.
- La agenda semanal automática actualiza datos, pero no garantiza puntualidad de publicación de la fuente.
- El estado oficial de El Niño Costero se obtiene de ENFEN, no se infiere de estos cinco píxeles.

## Fuentes y artefactos

- Proveedor: https://www.chc.ucsb.edu/data/chirps3
- Servidor oficial de GeoTIFF: https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/latam/tifs/
- Serie CSV: datos/chirps_v3_reciente_3z.csv
- Auditoría de ficheros: datos/auditoria_rasters_chirps_3z.json
- Estado público: datos/estado_monitoreo_3z.json
- Script: scripts/monitoreo_chirps_reciente_3z.py

