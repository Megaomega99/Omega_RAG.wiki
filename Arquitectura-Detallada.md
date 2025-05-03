# Arquitectura Detallada

## Visión General

La arquitectura implementada se basa en un modelo distribuido con capacidades de escalado automático, diseñado para soportar cargas variables y mantener una alta disponibilidad.

## Componentes Principales

### 1. Capa Web (Frontend y API REST)

- **Tecnología**: FastAPI sobre Uvicorn
- **Instancias**: Serie N1 - F1 Micro con 1 vCPU, 614 MiB RAM y 10 GiB almacenamiento
- **Balanceador de Carga**: HTTP global para distribuir solicitudes
- **Auto-scaling**:
  - Basado en utilización de CPU (umbral 60%)
  - Período de estabilización: 60 segundos
  - Capacidad mínima: 1 instancia
  - Capacidad máxima: 3 instancias
- **Alta Disponibilidad**: Desplegado en dos zonas (us-central1-a y us-central1-b)

### 2. Capa de Procesamiento Asíncrono (Workers)

- **Instancias**: Serie N1 - F1 Micro (misma configuración que servidores web)
- **Auto-scaling**:
  - Basado en número de mensajes no procesados en Pub/Sub
  - Umbral: 10 mensajes pendientes por instancia
  - Período de estabilización: 90 segundos
  - Capacidad mínima: 1 instancia
  - Capacidad máxima: 3 instancias

### 3. Almacenamiento y Datos

- **Cloud SQL**: Base de datos relacional para metadatos y estado de la aplicación
- **Cloud Storage**: Buckets para archivos originales y procesados
- **Cloud Pub/Sub**: Sistema de mensajería para comunicación asíncrona

## Flujo de Procesamiento

1. El usuario envía una solicitud a través de la interfaz web
2. El balanceador de carga dirige la solicitud a uno de los servidores web disponibles
3. El servidor web procesa la solicitud:
   - Si es una operación simple (consulta), responde directamente
   - Si requiere procesamiento pesado (archivos), almacena el archivo en Cloud Storage y envía un mensaje a Pub/Sub
4. Los workers consumen mensajes de Pub/Sub, procesan los archivos y actualizan el estado en la base de datos
5. Una vez completado, se envía una notificación por email al usuario

## Diagrama de Arquitectura

┌─────────────────┐     ┌──────────────┐     ┌─────────────────┐
│  Load Balancer  │────▶│  Web Server  │────▶│  Cloud Storage  │
└─────────────────┘     │  (1-3 nodos) │     └─────────────────┘
                        └──────┬───────┘              ▲
        │                     │
        ▼                    │
┌──────────────┐             │
│   Pub/Sub    │             │
└──────┬───────┘             │
       │                     │
       ▼                     │
┌──────────────┐             │
│   Workers    │─────────────┘
│  (1-3 nodos) │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Cloud SQL   │
└──────────────┘