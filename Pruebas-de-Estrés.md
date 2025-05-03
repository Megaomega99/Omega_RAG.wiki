# Pruebas de Estrés

## Metodología

Las pruebas de carga se realizaron utilizando Apache Benchmark (ab) con los siguientes parámetros:

| Parámetro | Valor |
|---------|---------------|
| Número total de peticiones | 500 |
| Nivel de concurrencia | 50 |
| Timeout | 30s |
| Endpoints probados | /api/files, /api/status |

## Escenario 1: Pruebas con Escalabilidad en Capa Web

En el primer escenario, probamos la capacidad de la aplicación para escalar solo en la capa web:

| Métrica | Pre-escalado | Post-escalado |
|---------|---------------|-------------|
| Tiempo medio por petición | 74.6 ms | 32.3 ms |
| Requests por segundo | 670 req/s | 1550 req/s |
| Tasa de errores | 0% | 0% |
| Número de instancias | 1 | 3 |

## Escenario 2: Pruebas con Escalabilidad en Web y Backend

En el segundo escenario, evaluamos el comportamiento con escalado tanto en la capa web como en el procesamiento asíncrono:

| Métrica | Pre-escalado | Post-escalado |
|---------|---------------|-------------|
| Tiempo medio subida archivo | 125.2 ms | 85.7 ms |
| Tiempo medio procesamiento | 5.2 min | 1.8 min |
| Tasa de errores | 0% | 0% |
| Instancias web | 1→3 | 3 |
| Instancias worker | 1→3 | 3 |

## Análisis de los Resultados

- El sistema comenzó a escalar cuando la utilización de CPU superó el 60%
- El tiempo de respuesta mejoró significativamente en ambos escenarios
- La tasa de procesamiento de archivos aumentó en proporción al número de workers
- No se observaron errores durante las pruebas de carga
- El sistema se mantuvo estable incluso en condiciones de carga alta