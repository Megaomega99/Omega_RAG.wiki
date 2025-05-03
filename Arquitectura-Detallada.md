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

```mermaid
graph TD
    Client([Usuario]) -->|HTTP Request| LB[Load Balancer HTTP]
    
    subgraph "Web Servers (Auto-scaling 1-3)"
        WS1[Web Server us-central1-a]
        WS2[Web Server us-central1-b]
    end
    
    subgraph "Workers (Auto-scaling 1-3)"
        W1[Worker 1]
        W2[Worker 2]
        W3[Worker 3]
    end
    
    LB --> WS1
    LB --> WS2
    
    WS1 -->|Store/Retrieve Files| CS[(Cloud Storage)]
    WS2 -->|Store/Retrieve Files| CS
    
    WS1 -->|Query/Update| DB[(Cloud SQL PostgreSQL)]
    WS2 -->|Query/Update| DB[(Cloud SQL PostgreSQL)]
    
    WS1 -->|Publish Task| PS[Cloud Pub/Sub]
    WS2 -->|Publish Task| PS
    
    PS -->|Consume Message| W1
    PS -->|Consume Message| W2
    PS -->|Consume Message| W3
    
    W1 -->|Process Files| CS
    W2 -->|Process Files| CS
    W3 -->|Process Files| CS
    
    W1 -->|Update Status| DB
    W2 -->|Update Status| DB
    W3 -->|Update Status| DB
    
    W1 -->|Send Notification| EM[Email Service]
    W2 -->|Send Notification| EM
    W3 -->|Send Notification| EM
    
    EM -->|Notify| Client
    
    subgraph "Monitoring & Auto-scaling"
        CM[Cloud Monitoring]
    end
    
    CM -->|Monitor| WS1
    CM -->|Monitor| WS2
    CM -->|Monitor| W1
    CM -->|Monitor| W2
    CM -->|Monitor| W3
    CM -->|Monitor| PS
    
    style Client fill:#f9f,stroke:#333,stroke-width:2px
    style LB fill:#bbf,stroke:#333,stroke-width:2px
    style WS1 fill:#bfb,stroke:#333,stroke-width:2px
    style WS2 fill:#bfb,stroke:#333,stroke-width:2px
    style W1 fill:#fbf,stroke:#333,stroke-width:2px
    style W2 fill:#fbf,stroke:#333,stroke-width:2px
    style W3 fill:#fbf,stroke:#333,stroke-width:2px
    style PS fill:#ff9,stroke:#333,stroke-width:2px
    style CS fill:#fbb,stroke:#333,stroke-width:2px
    style DB fill:#bbf,stroke:#333,stroke-width:2px
    style EM fill:#bff,stroke:#333,stroke-width:2px
    style CM fill:#fdb,stroke:#333,stroke-width:2px
```
El diagrama muestra la arquitectura completa del sistema, incluyendo los componentes de escalado automático, almacenamiento, procesamiento y comunicación entre servicios.

## Flujo de Procesamiento
```mermaid
sequenceDiagram
    participant U as Usuario
    participant LB as Load Balancer
    participant WS as Web Server
    participant DB as Cloud SQL
    participant CS as Cloud Storage
    participant PS as Cloud Pub/Sub
    participant W as Worker
    participant E as Email Service
    
    U->>LB: Subir Documento
    LB->>WS: Enrutar Petición
    WS->>DB: Crear Registro
    WS->>CS: Almacenar Documento Original
    WS->>PS: Publicar Tarea de Procesamiento
    WS->>U: Confirmar Recepción
    
    PS->>W: Consumir Mensaje
    W->>CS: Obtener Documento Original
    W->>W: Procesar Texto y Generar Embeddings
    W->>CS: Almacenar Documento Procesado
    W->>DB: Actualizar Estado y Guardar Embeddings
    W->>E: Solicitar Notificación
    
    E->>U: Enviar Email de Finalización
    
    U->>LB: Consultar Documento
    LB->>WS: Enrutar Petición
    WS->>DB: Buscar Embeddings Relevantes
    WS->>CS: Obtener Chunks Relevantes
    WS->>WS: Generar Respuesta RAG
    WS->>U: Enviar Respuesta
```

Este diagrama muestra la secuencia de operaciones que ocurren cuando un usuario sube un documento y posteriormente realiza consultas sobre él.

## Mecanismos de Autoscaling
```mermaid
graph TD
    subgraph "Autoscaling de Web Servers"
        CM1[Cloud Monitoring] -->|Monitorea CPU| MT1[Métrica: CPU > 60%]
        MT1 -->|Activar| AS1[Autoscaling]
        AS1 -->|Aumentar| WI[Instancias Web]
        AS1 -->|Disminuir| WI
        
        WI -->|Min: 1, Max: 3| ZA[Zona us-central1-a]
        WI -->|Min: 1, Max: 3| ZB[Zona us-central1-b]
    end
    
    subgraph "Autoscaling de Workers"
        CM2[Cloud Monitoring] -->|Monitorea Cola| MT2[Métrica: >10 msg/inst]
        MT2 -->|Activar| AS2[Autoscaling]
        AS2 -->|Aumentar| WINST[Instancias Worker]
        AS2 -->|Disminuir| WINST
        
        WINST -->|Min: 1, Max: 3| W1[Worker 1]
        WINST -->|Min: 1, Max: 3| W2[Worker 2]
        WINST -->|Min: 1, Max: 3| W3[Worker 3]
    end
    
    subgraph "Métricas y Parámetros"
        P1["Período de estabilización Web: 60s"]
        P2["Período de estabilización Worker: 90s"]
        P3["Incremento por paso: 1 instancia"]
        P4["Tiempo de monitoreo: continuo"]
    end
    
    style CM1 fill:#fdb,stroke:#333,stroke-width:2px
    style CM2 fill:#fdb,stroke:#333,stroke-width:2px
    style MT1 fill:#bbf,stroke:#333,stroke-width:2px
    style MT2 fill:#bbf,stroke:#333,stroke-width:2px
    style AS1 fill:#bfb,stroke:#333,stroke-width:2px
    style AS2 fill:#bfb,stroke:#333,stroke-width:2px
    style WI fill:#f9f,stroke:#333,stroke-width:2px
    style WINST fill:#f9f,stroke:#333,stroke-width:2px
    style ZA fill:#bff,stroke:#333,stroke-width:2px
    style ZB fill:#bff,stroke:#333,stroke-width:2px
    style W1 fill:#fbb,stroke:#333,stroke-width:2px
    style W2 fill:#fbb,stroke:#333,stroke-width:2px
    style W3 fill:#fbb,stroke:#333,stroke-width:2px
    style P1 fill:#ffe,stroke:#333,stroke-width:1px
    style P2 fill:#ffe,stroke:#333,stroke-width:1px
    style P3 fill:#ffe,stroke:#333,stroke-width:1px
    style P4 fill:#ffe,stroke:#333,stroke-width:1px
```
Aquí se visualizan las políticas y parámetros de escalado automático tanto para servidores web como para workers.