# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-treasury-manager.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-treasury-manager.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-treasury-manager.state.mcp.create` - Criação de novo MCP
- `mcp-treasury-manager.state.mcp.update` - Atualização de MCP existente
- `mcp-treasury-manager.state.mcp.delete` - Exclusão de MCP
- `mcp-treasury-manager.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-treasury-manager.state.events.>` - Todos os eventos de estado
- `mcp-treasury-manager.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-treasury-manager.state.events.template` - Eventos relacionados a templates
- `mcp-treasury-manager.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-treasury-manager.state.cache.invalidate` - Invalidação de cache
- `mcp-treasury-manager.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-treasury-manager.mcp.generate` - Geração de projeto MCP
- `mcp-treasury-manager.mcp.validate` - Validação de projeto MCP
- `mcp-treasury-manager.mcp.deploy` - Deploy de projeto MCP
- `mcp-treasury-manager.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-treasury-manager.mcp.handlers.>` - Todos os handlers MCP
- `mcp-treasury-manager.mcp.handlers.tools` - Handlers de tools
- `mcp-treasury-manager.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-treasury-manager.ai.chat` - Requisições de chat
- `mcp-treasury-manager.ai.rag` - Operações de RAG
- `mcp-treasury-manager.ai.memory` - Operações de memória
- `mcp-treasury-manager.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-treasury-manager.ai.models.>` - Operações com modelos
- `mcp-treasury-manager.ai.models.load` - Carregamento de modelo
- `mcp-treasury-manager.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-treasury-manager.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-treasury-manager.infrastructure.storage.>` - Operações de storage
- `mcp-treasury-manager.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-treasury-manager.services.orchestration.>` - Operações de orquestração
- `mcp-treasury-manager.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-treasury-manager.monitoring.metrics.>` - Publicação de métricas
- `mcp-treasury-manager.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-treasury-manager.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-treasury-manager.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-treasury-manager.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-treasury-manager.<componente>.<evento>` ou `mcp-treasury-manager.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-treasury-manager-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-treasury-manager.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-treasury-manager.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-treasury-manager.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-treasury-manager.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

