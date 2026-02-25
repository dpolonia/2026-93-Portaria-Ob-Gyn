# UOG Dashboard — Sistema de Análise e Planificação de Pessoal para Urgências de Obstetrícia e Ginecologia

## Contexto Normativo

Este sistema implementa um dashboard de apoio à decisão para a operacionalização da **Portaria n.º 93/2026/1, de 25 de fevereiro**, que estabelece a obrigatoriedade de contacto telefónico prévio com a Linha SNS 24 antes do acesso às urgências de obstetrícia e ginecologia (UOG) do Serviço Nacional de Saúde (SNS) de Portugal continental.

A Portaria define:
- Modelo de pré-triagem telefónica via Linha SNS 24 Grávida/Ginecologia (Art. 3.º)
- Critérios de acesso e acesso excecional à UOG (Arts. 5.º e 6.º)
- Princípios de constituição de equipas médicas de urgência (Anexo I)
- Níveis de contingência operacional (Anexo II: 1A, 1B, 1C, 2, 3)
- Implementação faseada em 90 dias (Art. 10.º)

## Objetivo do Sistema

Fornecer uma plataforma web que:
1. **Consulta dados em tempo quasi-real** via APIs públicas do Portal da Transparência do SNS
2. **Calcula automaticamente** a composição de equipas médicas e níveis de contingência segundo as tabelas da Portaria
3. **Projeta necessidades futuras** de pessoal com base em séries temporais e dados demográficos
4. **Visualiza geograficamente** a distribuição de recursos e atividade via Google Maps

## Stack Tecnológica

| Camada | Tecnologia | Justificação |
|--------|-----------|-------------|
| Frontend | React (JSX) + Tailwind CSS | Rendering no Claude.ai artifacts |
| Mapas | Google Maps JavaScript API | Visualização geográfica de hospitais/UOGs |
| Dados SNS | Portal Transparência API v2.1 (OpenDataSoft) | Acesso público, sem autenticação |
| AI/ML | Google Gemini API / Vertex AI | Projeções, análise de texto, anomaly detection |
| Cloud | Google Cloud Platform (GCP) | Hosting, Cloud Functions, BigQuery |
| Cache | Firestore / Cloud Storage | Cache de dados para reduzir latência |

## Estrutura do Projeto

```
uog-dashboard/
├── README.md                          # Este ficheiro
├── docs/
│   ├── 01-ARCHITECTURE.md             # Arquitetura do sistema
│   ├── 02-DATA-SOURCES.md             # Catálogo de fontes de dados e endpoints API
│   ├── 03-PORTARIA-ENGINE.md          # Motor de cálculo da Portaria (Anexos I e II)
│   ├── 04-GCP-SETUP.md               # Configuração Google Cloud Platform
│   ├── 05-GOOGLE-MAPS-API.md         # Integração Google Maps
│   ├── 06-GEMINI-VERTEX-AI.md        # Integração Gemini e Vertex AI
│   ├── 07-DASHBOARD-MODULES.md       # Especificação dos módulos do dashboard
│   ├── 08-DEPLOYMENT.md              # Guia de deployment e CI/CD
│   └── 09-DEVELOPMENT-GUIDE.md       # Guia de desenvolvimento para Claude Code
├── src/
│   ├── api/                           # Serviços de acesso a APIs externas
│   ├── engine/                        # Motor de cálculo da Portaria
│   ├── components/                    # Componentes React
│   ├── hooks/                         # Custom hooks
│   ├── utils/                         # Utilitários
│   └── data/                          # Dados estáticos (tabelas da Portaria, etc.)
├── functions/                         # Cloud Functions (GCP)
├── config/                            # Configuração e variáveis de ambiente
└── tests/                             # Testes unitários e de integração
```

## Documentação

Leia os ficheiros na pasta `docs/` pela ordem numérica indicada. Cada ficheiro é auto-contido mas referencia os demais quando necessário.

## Licença

Projeto de investigação académica. Dados do SNS sob licença Creative Commons Attribution 4.0 (CC BY 4.0).
