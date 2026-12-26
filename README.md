# Continuidade IA — O Metaprojeto de Orquestração

Este repositório é o "Sistema Nervoso Central" da minha operação de produção de conteúdo e inteligência de dados. Ele não contém o produto final, mas sim as **regras, o contexto e a memória** que permitem que múltiplas IAs (Claude, ChatGPT, DeepHat) trabalhem em sintonia.

## 🧠 A Arquitetura de Orquestração

### 1. A Verdade Única (`CONTEXT.md`)
O arquivo `CONTEXT.md` é a constituição do projeto. Nenhuma decisão é válida se não for registrada aqui. Ele define o estado atual, as métricas críticas e as decisões que não devem ser reabertas sem evidência.

### 2. O Despacho Modular (`Ops/missions/`)
Cada missão para uma IA é uma "Ordem de Serviço" estruturada no padrão **CÂMERA + ALVO + MIRA**. Isso elimina a ambiguidade e garante que o output seja auditável.

### 3. O Portão de Qualidade
Nenhum ativo (seja um vídeo, um código ou uma estratégia) é "publicado" sem passar por um portão de validação técnica. No caso audiovisual, isso significa OCR + Áudio. No caso de código, isso significa testes de integração.

## 📂 Estrutura de Pastas
- `/snapshots`: Estados de restauração (`SNAPSHOT_ATIVO_*.md`).
- `/handoffs`: Resumos de transição entre sessões de IA.
- `/prompts`: Templates de prompts de alta performance.

## 🔄 Como Usar
1. Leia o `CONTEXT.md` para entender o estado.
2. Consulte o último `SNAPSHOT` em `/snapshots`.
3. Use o `dispatch.ps1` (no repositório principal) para injetar este contexto nas IAs especializadas.