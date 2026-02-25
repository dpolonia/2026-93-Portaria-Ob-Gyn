# 06 — Integração Gemini API e Vertex AI

## Visão Geral

O sistema utiliza a IA generativa do Google em dois modos:

1. **Gemini API (Google AI Studio)** — Para uso direto no frontend (artifact mode) ou em Cloud Functions. Acesso via API key simples.
2. **Vertex AI** — Para modelos de forecasting e pipelines de ML em produção. Acesso via service account GCP.

## Caso de Uso 1: Análise e Sumarização (Gemini API)

### Objetivo
- Gerar resumos executivos do estado das UOGs
- Interpretar tendências e anomalias nos dados
- Responder a perguntas em linguagem natural sobre os dados do dashboard

### Obtenção da API Key — Google AI Studio

1. Aceder a https://aistudio.google.com/apikey
2. Clicar "Create API Key"
3. Selecionar o projeto GCP `uog-dashboard-prod` (ou criar novo)
4. Copiar a key gerada (formato: `AIza...`)
5. Guardar em Secret Manager (ver `04-GCP-SETUP.md`) e/ou em `.env`

**Nota:** A API key do Google AI Studio é diferente da API key do Google Maps. São chaves distintas.

### Modelos Disponíveis

| Modelo | Uso Recomendado | Contexto |
|--------|----------------|---------|
| `gemini-2.0-flash` | Análises rápidas, sumarizações | Default para frontend |
| `gemini-2.5-pro-preview-06-05` | Análises complexas, raciocínio | Para relatórios detalhados |
| `gemini-2.5-flash-preview-05-20` | Equilíbrio custo/qualidade | Alternativa ao flash |

### Integração no Frontend (Artifact Mode)

```javascript
// src/api/gemini-service.js

const GEMINI_API_KEY = 'YOUR_GEMINI_API_KEY';
const GEMINI_MODEL = 'gemini-2.0-flash';
const BASE_URL = 'https://generativelanguage.googleapis.com/v1beta';

/**
 * Gera um resumo executivo do estado das UOGs
 */
export async function generateExecutiveSummary(dashboardData) {
  const prompt = `
Atua como analista de gestão hospitalar do SNS português. Com base nos seguintes dados 
operacionais das urgências de obstetrícia e ginecologia (UOG), gera um resumo executivo 
conciso (máximo 200 palavras) em português europeu, destacando:
1. Hospitais em situação de contingência (níveis 1A-3)
2. Tendências de ATD (atendimentos diários médios) preocupantes
3. Gaps de pessoal médico (OG) mais críticos
4. Recomendações prioritárias

DADOS:
${JSON.stringify(dashboardData, null, 2)}

Responde apenas com o resumo, sem preâmbulo.
  `;

  const response = await fetch(
    `${BASE_URL}/models/${GEMINI_MODEL}:generateContent?key=${GEMINI_API_KEY}`,
    {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        contents: [{ parts: [{ text: prompt }] }],
        generationConfig: {
          temperature: 0.3,
          maxOutputTokens: 1024,
          topP: 0.8,
        }
      })
    }
  );

  const data = await response.json();
  return data.candidates?.[0]?.content?.parts?.[0]?.text || 'Erro ao gerar resumo.';
}

/**
 * Análise de anomalias nos dados de atendimento
 */
export async function analyzeAnomalies(timeSeriesData) {
  const prompt = `
Analisa a seguinte série temporal de atendimentos diários médios (ATD) em urgências 
de obstetrícia e ginecologia do SNS. Identifica:
1. Anomalias estatísticas (valores fora do padrão)
2. Mudanças de tendência significativas
3. Padrões sazonais
4. Possíveis causas (e.g., encerramento de urgências vizinhas, sazonalidade)

Responde em JSON com a estrutura:
{
  "anomalies": [{ "hospital": "...", "month": "...", "type": "spike|drop", "magnitude": "..." }],
  "trends": [{ "hospital": "...", "direction": "up|down|stable", "since": "..." }],
  "seasonality": "...",
  "recommendations": ["..."]
}

DADOS:
${JSON.stringify(timeSeriesData)}
  `;

  const response = await fetch(
    `${BASE_URL}/models/${GEMINI_MODEL}:generateContent?key=${GEMINI_API_KEY}`,
    {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        contents: [{ parts: [{ text: prompt }] }],
        generationConfig: {
          temperature: 0.2,
          maxOutputTokens: 2048,
          responseMimeType: 'application/json',
        }
      })
    }
  );

  const data = await response.json();
  const text = data.candidates?.[0]?.content?.parts?.[0]?.text;
  return JSON.parse(text);
}

/**
 * Chatbot — Perguntas em linguagem natural sobre os dados
 */
export async function askDashboardQuestion(question, context) {
  const prompt = `
Atua como assistente de análise de dados para gestores hospitalares do SNS português. 
O utilizador está a consultar um dashboard sobre urgências de obstetrícia e ginecologia, 
no contexto da Portaria n.º 93/2026/1 que implementa a pré-triagem telefónica.

CONTEXTO DOS DADOS ATUAIS:
${JSON.stringify(context)}

PERGUNTA DO UTILIZADOR:
${question}

Responde de forma concisa e factual em português europeu. Se os dados não forem 
suficientes para responder, indica-o explicitamente.
  `;

  const response = await fetch(
    `${BASE_URL}/models/${GEMINI_MODEL}:generateContent?key=${GEMINI_API_KEY}`,
    {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        contents: [{ parts: [{ text: prompt }] }],
        generationConfig: {
          temperature: 0.4,
          maxOutputTokens: 512,
        }
      })
    }
  );

  const data = await response.json();
  return data.candidates?.[0]?.content?.parts?.[0]?.text;
}
```

### Rate Limits (Google AI Studio — Free Tier)

| Modelo | RPM (Requests/Min) | TPM (Tokens/Min) | RPD (Requests/Day) |
|--------|--------------------|--------------------|---------------------|
| gemini-2.0-flash | 15 | 1M | 1500 |
| gemini-2.5-pro | 5 | 250K | 50 |

---

## Caso de Uso 2: Forecasting com Vertex AI

### Objetivo
- Projeção de ATD e partos a 1-6 meses (Holt-Winters / AutoML)
- Detecção de anomalias em séries temporais
- Pipeline de ML para classificação de risco de contingência

### Setup do Vertex AI

```bash
# Verificar que a API está ativa
gcloud services list --enabled | grep aiplatform

# Definir localização
gcloud config set ai/region europe-west1
```

### Opção A: Vertex AI Gemini (API direta)

```javascript
// functions/vertex-forecast/index.js
const { VertexAI } = require('@google-cloud/vertexai');

const vertexAI = new VertexAI({
  project: 'uog-dashboard-prod',
  location: 'europe-west1',
});

const model = vertexAI.getGenerativeModel({
  model: 'gemini-2.0-flash-001',
});

async function forecastATD(historicalData) {
  const prompt = `
Dada a seguinte série temporal mensal de ATD (atendimentos diários médios) 
para uma urgência de obstetrícia e ginecologia, aplica um modelo Holt-Winters 
com sazonalidade multiplicativa (período=12 meses) e projeta os próximos 3 meses.

Dados históricos (formato: YYYY-MM, ATD):
${historicalData.map(d => `${d.month}: ${d.atd}`).join('\n')}

Responde APENAS em JSON:
{
  "forecast": [
    { "month": "YYYY-MM", "predicted_atd": N, "lower_bound": N, "upper_bound": N }
  ],
  "model_params": { "alpha": N, "beta": N, "gamma": N },
  "seasonality_indices": [N, N, ..., N]  // 12 valores
}
  `;

  const result = await model.generateContent({
    contents: [{ role: 'user', parts: [{ text: prompt }] }],
    generationConfig: {
      temperature: 0.1,
      maxOutputTokens: 1024,
      responseMimeType: 'application/json',
    }
  });

  return JSON.parse(result.response.candidates[0].content.parts[0].text);
}
```

### Opção B: Vertex AI AutoML Forecasting (Pipeline)

Para cenários de produção com datasets grandes:

```bash
# 1. Upload do dataset de treino para BigQuery ou Cloud Storage
bq load --source_format=CSV \
  uog_data.atd_historico \
  gs://uog-dashboard-data/atd_historico.csv \
  month:STRING,hospital:STRING,atd:FLOAT

# 2. Criar dataset no Vertex AI
gcloud ai datasets create \
  --display-name=atd-forecast \
  --metadata-schema-uri=gs://google-cloud-aiplatform/schema/dataset/metadata/time_series_1.0.0.yaml \
  --region=europe-west1

# 3. Treinar modelo AutoML Forecasting
gcloud ai models create \
  --display-name=atd-forecast-model \
  --dataset=DATASET_ID \
  --training-pipeline-display-name=atd-training \
  --target-column=atd \
  --time-column=month \
  --time-series-identifier-column=hospital \
  --forecast-horizon=3 \
  --region=europe-west1
```

**Nota:** O AutoML Forecasting requer um volume mínimo de dados (~1000 registos) e pode ter custos significativos. Para MVP, usar a Opção A (Gemini com prompting).

---

## Caso de Uso 3: Embeddings para Busca Semântica (Opcional)

Para permitir buscas em linguagem natural sobre a normativa (Portaria, Normas DGS):

```javascript
// Gerar embedding do texto da Portaria
const embeddingResponse = await fetch(
  `${BASE_URL}/models/text-embedding-004:embedContent?key=${GEMINI_API_KEY}`,
  {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      model: 'models/text-embedding-004',
      content: { parts: [{ text: 'Artigo 6.º - Acesso excecional à urgência...' }] }
    })
  }
);
```

---

## Segurança

1. **Frontend (artifact):** A API key do Gemini fica exposta no código client-side. Restringir a key no Google AI Studio a origens permitidas. Para dados não sensíveis (públicos do SNS) o risco é aceitável.

2. **Production:** Usar Vertex AI com service account (sem API key exposta). As chamadas ao Gemini são feitas via Cloud Functions (server-side).

3. **Dados pessoais:** Nunca enviar dados pessoais de utentes para a API do Gemini. Todos os dados utilizados são agregados e públicos.

## Custos Estimados

| Serviço | Free Tier | Custo Beyond |
|---------|-----------|-------------|
| Gemini API (AI Studio) | 1500 req/dia (flash) | $0.075/1M input tokens |
| Vertex AI Gemini | $0 (primeiros $300 crédito) | $0.075/1M input tokens |
| Vertex AI AutoML Forecast | — | ~$20/hora de treino |
| Text Embeddings | 1500 req/dia | $0.00025/1K chars |
