# Limitaciones del Desarrollo Actual

El presente desarrollo, si bien funcional, presenta algunas limitaciones que deben considerarse:

- **Configuración de instancias**: Las instancias F1 Micro (1 vCPU, 614 MiB) son limitadas para procesamiento intensivo - suficientes para demostración pero insuficientes para producción real
- **Persistencia de sesiones**: La implementación actual no gestiona correctamente la persistencia de sesiones entre instancias
- **Monitoreo limitado**: El monitoreo implementado se centra en métricas básicas (CPU, memoria) pero carece de observabilidad profunda (logs centralizados, trazas distribuidas)
- **Seguridad**: No se implementaron todas las mejores prácticas de seguridad (cifrado end-to-end, WAF, análisis de vulnerabilidades)
- **Pruebas**: Las pruebas de carga no simularon patrones de tráfico reales ni incluyeron pruebas de resistencia extendidas

## Trabajo Futuro

Para mejorar la aplicación, consideramos las siguientes líneas de trabajo:

1. **Mejoras de Infraestructura**:
   - Migración a instancias con más recursos para cargas de producción
   - Implementación de un sistema de gestión de sesiones distribuido
   - Ampliación a despliegue multi-regional

2. **Observabilidad y Monitoreo**:
   - Implementación de logging centralizado
   - Configuración de alertas basadas en patrones de comportamiento
   - Dashboards de monitoreo comprehensivos

3. **Seguridad**:
   - Implementación de cifrado end-to-end
   - Despliegue de Web Application Firewall
   - Análisis automático de vulnerabilidades

4. **Optimización de Rendimiento**:
   - Implementación de caché en múltiples niveles
   - Optimización de consultas a base de datos
   - Procesamiento de archivos en paralelo

5. **Automatización**:
   - Implementación de CI/CD para despliegue automático
   - Pruebas automatizadas de carga y resistencia
   - Gestión automática de backups y recuperación