# UOG Dashboard — Instruções para o Agente de Desenvolvimento

## Contexto
Este projeto implementa um dashboard de apoio à decisão para a operacionalização da
Portaria n.º 93/2026/1 (25 de fevereiro de 2026), que regula o acesso às urgências de
obstetrícia e ginecologia (UOG) do SNS português via pré-triagem telefónica (SNS 24).

## Documentação Obrigatória
ANTES de iniciar qualquer tarefa de codificação, lê os seguintes ficheiros por esta ordem:
1. `docs/09-DEVELOPMENT-GUIDE.md` — Guia operacional com fases, prioridades e convenções
2. `docs/03-PORTARIA-ENGINE.md` — Motor de cálculo dos Anexos I e II (core do sistema)
3. `docs/02-DATA-SOURCES.md` — Catálogo de datasets e endpoints API
4. `docs/01-ARCHITECTURE.md` — Arquitetura de três camadas
5. `docs/07-DASHBOARD-MODULES.md` — Especificação dos 6 módulos do dashboard

Consulta os restantes docs/ conforme necessário:
- `docs/04-GCP-SETUP.md` — Configuração GCP
- `docs/05-GOOGLE-MAPS-API.md` — Integração Google Maps
- `docs/06-GEMINI-VERTEX-AI.md` — Integração Gemini/Vertex AI
- `docs/08-DEPLOYMENT.md` — Opções de deployment

## Regras Fundamentais
- **Fase 0 é obrigatória**: Antes de codificar, inspeciona os schemas reais das APIs
  com curl para confirmar os nomes exatos dos campos.
- **Motor da Portaria é P0**: O cálculo de equipas (Anexo I) e contingência (Anexo II)
  é o diferenciador do sistema. Implementar e testar primeiro.
- **Linguagem**: Comentários e variáveis de domínio em português europeu; nomes técnicos
  em inglês.
- **Stack**: React (functional components + hooks), Tailwind CSS, Recharts.
- **Sem Redux**: Usar useState/useReducer para gestão de estado.
- **API pública**: A API do Transparência SNS não requer autenticação.
- **Git commits**: Mensagens em inglês, prefixadas com tipo
  (feat:, fix:, docs:, refactor:, test:).
