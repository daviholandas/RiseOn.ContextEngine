# Product Requirements Document (PRD)
## Projeto: RiseOn.ContextEngine

### 1. Visão Geral
**RiseOn.ContextEngine** é um *Dynamic Context Provider* (Provedor de Contexto Dinâmico) construído via Model Context Protocol (MCP). Seu objetivo é atuar como um "Cérebro Externo" ou "Motor de Especialização" para ferramentas e plataformas de AI Coding (Cursor, Opencode, Cline, etc.). 
Em vez de tentar assumir o papel de executor ou orquestrar sub-agentes complexos em janelas separadas, o RiseOn.ContextEngine foca 100% na **Engenharia de Contexto Profunda**, injetando frameworks, limites (guardrails) e conhecimento especializado sob demanda diretamente na janela de contexto de modelos generalistas (GPT-4, Claude 3.5, Gemini 1.5).

### 2. O Problema
- **Alucinação Generalista:** Sem contextos rígidos, LLMs tentam adivinhar padrões arquiteturais e usar bibliotecas incompatíveis, resultando em códigos obsoletos ou arquiteturas inconsistentes.
- **Poluição do Context Window:** Arquiteturas baseadas em mega-prompts carregam regras desnecessárias (exemplo: carregar conhecimentos avançados de React enquanto o modelo está escrevendo Terraform). Isso satura a janela de atenção do modelo e engessa os custos de API.
- **Lossy Context Transitions:** Tentar passar o bastão entre múltiplos agentes com resumos gerados por LLM ("telefone sem fio") inevitavelmente perde métricas e detalhes vitais de negócio.

### 3. A Solução (Proposta de Valor Core)
Uma engine rápida que injeta **"Pílulas de Conhecimento" (*Context Packs*)** exatas e desenhadas sob medida, baseando-se no escopo da tarefa atual do desenvolvedor.
- Transforma um modelo generalista em um "Especialista Sênior em DevOps" milissegundos antes de precisar da skill. Em seguida, descarta o contexto obsoleto quando a intenção muda do usuário.
- Reduz dramaticamente a latência e o custo de tokens associados a sub-tasks.
- Unifica o vasto conhecimento global de engenharia com as preferências e lições estritas desenvolvidas pelo projeto local.

### 4. Público-Alvo
Desenvolvedores de Software Individuais (Solo/Indie devs), Engenheiros e Arquitetos utilizando agentes autônomos/copilotos em seu fluxo nativo e de forma ágil que não desejam pagar o alto custo financeiro de APIs, visando máximo output.

### 5. Funcionalidades Core (Features)

#### 5.1. RAG Cirúrgico (Pruning Semântico)
- Implementar recuperação inteligente do *Knowledge Vault* focado no cenário específico focado. (Ex: Trazer apenas regras arquiteturais exclusivas do `AWS SQS` ao invés de enviar o `devops-playbook` de 50 páginas sobre AWS).

#### 5.2. Injeção de "Few-Shot Examples" baseados no Workspace
- Varredura e uso de *Local References*, para adicionar fragmentos e convenções de código que habitam a base de códigos exata em que o dev opera sem assumir padrões forasteiros aos LLMs.

#### 5.3. Hierarquia de Contexto Estruturada por Tokens (XML/Schemas)
- O output injetado do MCP precisa englobar os retornos via XML estritos (como `<identity>`, `<strict_guardrails>`, `<patterns>`). A delimitação clara força empiricamente a aderência do LLM e corta alucinações pela raiz.

#### 5.4. Master Memória e Self-Correction
- Rastreio de preferências do projeto através da função nativa do MCP que aprende continuamente como customizar a stack (Exemplo: "Nesse projeto, nunca injetamos o Prisma global, injetamos via contexto"). Uma engine evolutiva e não puramente estática.

#### 5.5. Injeção de Chain-of-Thought (CoT) Templates
- Fazer a injeção do contexto enviar um molde/template (exemplo: blocos obrigatórios de `<thought>`) para o Output Parser do LLM de antemão forçando análise de Requisitos e Restrições antes de ele jogar os metadados.

### 6. Arquitetura Técnica Base

- **Comunicação Core**: Model Context Protocol Server padrão (via Stdio).
- **Armazenamento de Estado (Session/Local State)**: Uso direto do "File System Local" em subdiretórios temporários ou ocultos do próprio repositório `.riseon/` como a memória verdadeira, acabando com a dependência onerosa em banco de dados de terceiros.
- **Interfaces MCP (Tools Expostas)**:
  - `load_specialization(domain: string, target_focus?: string[])`: Faz RAG dos dados e resgata as premissas formatadas.
  - `register_lesson(domain: string, new_lesson: string)`: Registra hard-constraints recém descobertas ou definidas para a posteridade local do repositório de códigos.

### 7. Non-Goals (O que NÃO é escopo agora)
- **Não** construiremos frameworks GUI de renderização.
- **Não** iremos orquestrar instâncias assíncronas de Multi-agentes com concorrências em message-broker pesados na nuvem.
- **Não** desenharemos integrações acopladas a UI de editores (Vendor Lock-in). Seremos 100% integrados no standard de comunicação universal (MCP).
