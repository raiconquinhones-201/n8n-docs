---
title: Visão geral da arquitetura do sistema
description: Visão geral da arquitetura da plataforma de atendimento e CRM, descrevendo a função de cada camada (WhatsApp, Chatwoot, n8n, Supabase, Lovable) e os módulos do sistema.
contentType: overview
---

# Visão geral da arquitetura do sistema

Este documento descreve a arquitetura da plataforma de atendimento e gestão. O
sistema integra canais de mensagem, central de atendimento, automação,
banco de dados e interface administrativa em camadas com responsabilidades bem
definidas.

## Diagrama de alto nível

```mermaid
flowchart LR
    WA[WhatsApp] <--> CW[Chatwoot]
    CW -- webhooks --> N8N[n8n]
    N8N -- aciona --> IA[IA]
    N8N -- lê / escreve --> DB[(Supabase)]
    LV[Lovable] -- lê / escreve --> DB
    LV -- gestão --> CW
    N8N -- notificações / tarefas --> CW
```

O fluxo principal: as conversas entram pelo WhatsApp, são centralizadas no
Chatwoot, que dispara webhooks para o n8n. O n8n orquestra a automação —
acionando IA, atualizando o CRM e disparando tarefas — usando o Supabase como
fonte de dados. O Lovable fornece a interface administrativa sobre o mesmo banco.

## Função de cada camada

### WhatsApp

Canal de mensagens com o cliente.

- Entrada e saída das conversas.
- Múltiplos números da operação.

### Chatwoot

Central de atendimento.

- Distribuição para atendentes.
- Histórico de conversas.
- Caixa de entrada por operação.

### n8n

Motor de automação. Recebe os eventos do Chatwoot e orquestra o restante do
sistema.

- Recebe webhooks do Chatwoot.
- Aciona a IA.
- Atualiza o CRM.
- Dispara tarefas e notificações.

### Supabase

Banco de dados principal e fonte única da verdade.

- Leads.
- Clínicas.
- Usuários.
- Operações.
- Financeiro.
- Logs.
- Configurações.

### Lovable

Interface administrativa.

- CRM Kanban.
- Gestão de clínicas.
- Operações.
- Relatórios.
- Financeiro.
- Configurações.

## Módulos do sistema

### CRM

- Leads
- Pipeline
- Histórico
- Tags
- Responsáveis

### Atendimento

- Chatwoot
- IA
- Distribuição automática

### Clínicas

- Catálogo de unidades
- Fotos
- Vídeos
- PDFs
- Vagas
- Valores

### Operações

- Resgates
- Remoções
- Ambulância
- Internações

### Financeiro

- Receitas
- Comissões
- Custos
- Fechamentos
- ROI

### Administrativo

- Usuários
- Permissões
- Multiempresa
- Logs
