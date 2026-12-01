# Beacon

Plataforma de gestión de incidentes, una especie de mini PagerDuty. Detecta cuando algo
falla en un sistema, avisa a la persona correcta, la ayuda a diagnosticar el problema y,
con su aprobación, ejecuta acciones de recuperación.

> Este repositorio es el punto de entrada del proyecto: explica qué es Beacon, cómo está
> construido y enlaza a los repositorios de cada componente. El código vive en los
> repositorios listados en [Repositorios](#repositorios).

## Para qué sirve

Cuando un servicio se cae, suelen llegar decenas de alertas repetidas desde distintas
fuentes. Alguien tiene que decidir si es un problema real, avisar a quien está de guardia,
escalar si nadie responde, investigar la causa, ejecutar una acción de recuperación y, al
final, escribir el postmortem. Beacon automatiza ese ciclo completo.

## Cómo funciona

1. Una herramienta de monitoreo (por ejemplo, Alertmanager) envía una alerta por webhook.
2. Beacon la normaliza, elimina duplicados y la agrupa en un incidente por servicio.
3. Avisa a quien está de turno según el calendario de guardias y escala al siguiente nivel
   si nadie lo reconoce.
4. El dashboard se actualiza en vivo con el incidente, sus alertas y su timeline.
5. El MCP analiza el incidente, lee el estado del cluster (pods, eventos, logs) y propone
   la causa probable.
6. Una persona aprueba un runbook, que es una acción de una lista cerrada (reiniciar,
   escalar o hacer rollback), y el MCP lo ejecuta.
7. Al resolver el incidente, se genera un borrador de postmortem a partir del timeline.

## Arquitectura

Microservicios, donde cada uno tiene su propio lenguaje y su propia base de datos.

![Diagrama de arquitectura de Beacon: el frontend se comunica por GraphQL con el orquestador, que usa gRPC hacia Alertas e Incidentes, NATS hacia Notificaciones y REST hacia el servidor MCP, que accede a la API de Kubernetes.](docs/arquitectura.png)

| Componente | Tecnología | Función |
|---|---|---|
| Frontend | Next.js y Apollo | Dashboard, guardias y aprobaciones |
| Orquestador | NestJS con GraphQL | Punto único de entrada para el frontend |
| Alertas | Go y TimescaleDB | Recibe webhooks, deduplica y guarda el histórico |
| Incidentes | Java y PostgreSQL | Ciclo de vida, timeline y runbooks |
| Notificaciones | C# y MongoDB | Guardias, escalamiento y avisos |
| MCP | TypeScript | Diagnóstico, runbooks y postmortem |

**Comunicación:** gRPC para consultas entre servicios, NATS para eventos y comandos, y
REST para el MCP y para la API de Kubernetes.

**Despliegue:** el orquestador, los servicios y el MCP corren en un cluster de Kubernetes
(kind en local), desplegados con Helm. Los pipelines de CI/CD validan tests, una cobertura
mínima de 60% y la seguridad de las imágenes.

## Qué lo distingue

El MCP no es un chatbot: actúa sobre el sistema, y lo hace con límites estrictos.

- Tiene permisos mínimos, limitados a un único namespace.
- Solo ejecuta acciones de una lista cerrada (reiniciar, escalar o hacer rollback).
- Cada acción requiere la aprobación de una persona y queda registrada en el timeline.

## Repositorios

| Componente | Repositorio |
|---|---|
| Frontend | [beacon-frontend](https://github.com/Frobama/beacon-frontend) |
| Orquestador | [beacon-backend](https://github.com/Frobama/beacon-backend) |
| Alertas | [beacon-alerts](https://github.com/Frobama/beacon-alerts) |
| Incidentes | [beacon-incidents](https://github.com/Frobama/beacon-incidents) |
| Notificaciones | [beacon-notifications](https://github.com/Frobama/beacon-notifications) |
| MCP | [beacon-mcp](https://github.com/Frobama/beacon-mcp) |
| Contratos compartidos entre servicios | [beacon-contracts](https://github.com/Frobama/beacon-contracts) |
| Infraestructura y despliegue | [beacon-infra](https://github.com/Frobama/beacon-infra) |

## Autor

Benjamín Rojas — [@Frobama](https://github.com/Frobama)
