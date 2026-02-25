# 01 — Arquitetura do Sistema

## Visão Geral

O sistema segue uma arquitetura de três camadas com um frontend React renderizado como artifact no Claude.ai (ou deployable standalone), uma camada de serviços cloud (GCP Cloud Functions) para orquestração e cache de dados, e múltiplas fontes de dados externas.

```
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND (React)                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │ Situação │ │ Equipas  │ │Tendências│ │   RH &   │   │
│  │  Atual   │ │(Portaria)│ │Projeções │ │Demografi │   │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘   │
│       └─────────────┴────────────┴─────────────┘        │
│                         │                                │
│              ┌──────────┴──────────┐                     │
│              │   API Service Layer │                     │
│              │  (React hooks/fetch)│                     │
│              └──────────┬──────────┘                     │
└─────────────────────────┼───────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────────┐
│  GCP Cloud  │ │ Transparên- │ │  Google APIs     │
│  Functions  │ │ cia SNS API │ │  (Maps, Gemini)  │
│  (proxy +   │ │   (v2.1)    │ │                  │
│   cache)    │ │             │ │                  │
└──────┬──────┘ └─────────────┘ └─────────────────┘
       │
       ▼
┌─────────────┐
│  Firestore  │
│  (cache +   │
│  config)    │
└─────────────┘
```

## Fluxo de Dados

### Modo Artifact (Claude.ai)
Quando executado como artifact React no Claude.ai:
- O frontend faz chamadas diretas às APIs públicas (Transparência SNS, dados.gov.pt)
- As chamadas à Google Maps API e Gemini requerem API keys injetadas no código
- Não há backend; toda a lógica reside no cliente
- Dados estáticos (tabelas da Portaria, coordenadas de hospitais) são embebidos no código

### Modo Standalone (GCP Deploy)
Quando deployado como aplicação standalone:
- Cloud Functions atuam como proxy/cache para as APIs do SNS
- Firestore armazena cache com TTL (time-to-live) de 24h para dados mensais
- Cloud Scheduler dispara atualização diária dos datasets
- Vertex AI processa projeções de séries temporais via endpoints dedicados

## Componentes Principais

### 1. Data Fetcher Service (`src/api/`)
- `transparencia-api.js` — Cliente para a API v2.1 do Portal da Transparência
- `dados-gov-api.js` — Cliente para downloads de datasets do dados.gov.pt
- `google-maps-service.js` — Wrapper para Google Maps JavaScript API
- `gemini-service.js` — Cliente para Gemini API (análise e projeções)

### 2. Portaria Engine (`src/engine/`)
- `hospital-classifier.js` — Classificação de hospitais por nível (I, II, III)
- `team-calculator.js` — Cálculo da equipa médica recomendada (Anexo I)
- `contingency-calculator.js` — Determinação do nível de contingência (Anexo II)
- `atd-calculator.js` — Cálculo do ATD (média 3 meses) a partir dos dados brutos

### 3. Analytics Engine (`src/engine/`)
- `seasonality-analyzer.js` — Decomposição sazonal de séries temporais
- `holt-winters.js` — Projeção Holt-Winters para forecasting
- `gap-analyzer.js` — Análise de gaps entre equipa recomendada e efetivos

### 4. Presentation Layer (`src/components/`)
- Dashboards modulares com tabs/routing
- Componentes de visualização (Recharts para gráficos, Google Maps para mapas)
- Tabelas interativas com filtros por hospital/ULS/região

## Segurança e API Keys

| Serviço | Variável de Ambiente | Scope |
|---------|---------------------|-------|
| Google Maps JS API | `REACT_APP_GOOGLE_MAPS_API_KEY` | Frontend (restrita por HTTP referrer) |
| Gemini API | `GEMINI_API_KEY` | Backend (Cloud Functions) ou frontend (artifact mode) |
| Vertex AI | `GOOGLE_APPLICATION_CREDENTIALS` | Backend apenas (service account) |
| Transparência SNS | Nenhuma | API pública, sem autenticação |

**Nota para Claude Code:** Em modo artifact, as API keys são embebidas no código JSX. Em modo production, devem ser injetadas via variáveis de ambiente e nunca committed ao repositório.

## Decisões Arquiteturais

1. **API-first com fallback estático:** Se a API do Transparência estiver indisponível, o sistema usa os CSVs mais recentes armazenados em cache/Firestore.
2. **Cálculos client-side:** O motor da Portaria é 100% client-side (JavaScript puro), sem dependência de backend, para maximizar portabilidade.
3. **Progressive enhancement:** O artifact base funciona sem Google Maps e sem Gemini; estas funcionalidades são ativadas condicionalmente quando as API keys estão presentes.
4. **Dados imutáveis por mês:** Os dados do SNS são mensais e não mudam retroativamente (exceto revisões n-2), pelo que o cache pode ser agressivo.
