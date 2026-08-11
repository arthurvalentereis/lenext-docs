---
title: Diagrams Index
tags: [index, diagrams]
aliases: [Diagrams Index, Diagramas Index]
last_reviewed: 2026-06-28
---

# Diagramas

Diagramas Mermaid embutidos nos docs de arquitetura. Arquivos reutilizáveis nesta pasta.

| Arquivo | Descrição |
|---------|-----------|
| **[Mapa Lenext](Mapa%20Lenext.md)** | **Mapa completo** — todos os projetos, filas, producers, consumers |
| [messaging-ecosystem-map.md](messaging-ecosystem-map.md) | Redirect → [[Mapa Lenext]] |
| [event-flows.mmd](event-flows.mmd) | Fluxo geral RabbitMQ (producers → filas → consumers) |
| [deployment-topology.mmd](deployment-topology.mmd) | Topologia deploy |
| [backup-sql-server-flow.mmd](backup-sql-server-flow.mmd) | Fluxo de backup do SQL Server — agendadores, scripts, destinos e lacunas |

C4 completo em:

- [context.md](../architecture/context.md)
- [containers.md](../architecture/containers.md)
- [components.md](../architecture/components.md)

## Structurizr

Diagramas complexos (>15 nós): [structurizr/workspace.dsl](structurizr/workspace.dsl)
