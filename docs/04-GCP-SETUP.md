# 04 — Configuração Google Cloud Platform (GCP)

## Pré-requisitos

- Conta Google Cloud com billing ativo
- Google Cloud SDK (`gcloud`) instalado localmente
- Node.js >= 18 LTS

## 1. Criação do Projeto GCP

```bash
# Criar projeto
gcloud projects create uog-dashboard-prod --name="UOG Dashboard"

# Definir como projeto ativo
gcloud config set project uog-dashboard-prod

# Ativar billing (substituir BILLING_ACCOUNT_ID)
gcloud billing projects link uog-dashboard-prod --billing-account=BILLING_ACCOUNT_ID
```

## 2. APIs a Ativar

```bash
# APIs necessárias
gcloud services enable \
  cloudfunctions.googleapis.com \
  firestore.googleapis.com \
  cloudscheduler.googleapis.com \
  cloudbuild.googleapis.com \
  maps-backend.googleapis.com \
  maps-embed-backend.googleapis.com \
  places-backend.googleapis.com \
  geocoding-backend.googleapis.com \
  aiplatform.googleapis.com \
  generativelanguage.googleapis.com \
  run.googleapis.com \
  secretmanager.googleapis.com \
  storage.googleapis.com
```

### Descrição das APIs

| API | Propósito |
|-----|-----------|
| `cloudfunctions` | Cloud Functions para proxy/cache de dados |
| `firestore` | Base de dados NoSQL para cache e configuração |
| `cloudscheduler` | Jobs programados de atualização de dados |
| `maps-backend` | Google Maps JavaScript API (mapas no frontend) |
| `places-backend` | Places API (geocodificação de hospitais) |
| `geocoding-backend` | Geocodificação de moradas |
| `aiplatform` | Vertex AI (modelos de ML/forecasting) |
| `generativelanguage` | Gemini API (análise de texto e assistente) |
| `secretmanager` | Gestão segura de API keys e credenciais |
| `storage` | Cloud Storage para datasets estáticos |

## 3. Service Account

```bash
# Criar service account para o backend
gcloud iam service-accounts create uog-backend \
  --display-name="UOG Dashboard Backend"

# Atribuir roles
gcloud projects add-iam-policy-binding uog-dashboard-prod \
  --member="serviceAccount:uog-backend@uog-dashboard-prod.iam.gserviceaccount.com" \
  --role="roles/datastore.user"

gcloud projects add-iam-policy-binding uog-dashboard-prod \
  --member="serviceAccount:uog-backend@uog-dashboard-prod.iam.gserviceaccount.com" \
  --role="roles/aiplatform.user"

gcloud projects add-iam-policy-binding uog-dashboard-prod \
  --member="serviceAccount:uog-backend@uog-dashboard-prod.iam.gserviceaccount.com" \
  --role="roles/cloudfunctions.invoker"

gcloud projects add-iam-policy-binding uog-dashboard-prod \
  --member="serviceAccount:uog-backend@uog-dashboard-prod.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"

# Gerar chave JSON (para desenvolvimento local)
gcloud iam service-accounts keys create ./config/gcp-key.json \
  --iam-account=uog-backend@uog-dashboard-prod.iam.gserviceaccount.com
```

**IMPORTANTE:** Nunca commitar `gcp-key.json` ao repositório. Adicionar ao `.gitignore`.

## 4. Firestore (Base de dados de Cache)

```bash
# Criar base de dados Firestore em modo nativo
gcloud firestore databases create --location=europe-west1
```

### Estrutura de Coleções

```
firestore/
├── cache/
│   ├── partos-e-cesarianas/
│   │   └── {YYYY-MM}/           # Documento por mês
│   │       ├── data: [...]      # Array de registos
│   │       ├── fetched_at: timestamp
│   │       └── ttl: 86400       # 24h em segundos
│   ├── atendimentos-urgencia/
│   │   └── {YYYY-MM}/
│   └── ...
├── config/
│   ├── hospitais/               # Mapeamento hospitais → nível, ULS, coordenadas
│   └── portaria/                # Versão das tabelas da Portaria (para updates)
└── projections/
    └── {hospital_id}/
        ├── atd_forecast: [...]  # Projeção ATD a 3 meses
        └── partos_forecast: [...] 
```

## 5. Cloud Functions

### Função: SNS Data Proxy

```bash
# Estrutura
functions/
├── sns-proxy/
│   ├── index.js
│   ├── package.json
│   └── .env.yaml
```

```javascript
// functions/sns-proxy/index.js (esboço)
const functions = require('@google-cloud/functions-framework');
const { Firestore } = require('@google-cloud/firestore');

const firestore = new Firestore();
const BASE_URL = 'https://transparencia.sns.gov.pt/api/explore/v2.1';

functions.http('snsProxy', async (req, res) => {
  // CORS
  res.set('Access-Control-Allow-Origin', '*');
  
  const { dataset, where, select, limit } = req.query;
  const cacheKey = `cache/${dataset}/${Buffer.from(where || '').toString('base64')}`;
  
  // Verificar cache
  const cacheDoc = await firestore.doc(cacheKey).get();
  if (cacheDoc.exists) {
    const cached = cacheDoc.data();
    const age = Date.now() - cached.fetched_at.toMillis();
    if (age < cached.ttl * 1000) {
      return res.json(cached.data);
    }
  }
  
  // Fetch da API SNS
  const url = `${BASE_URL}/catalog/datasets/${dataset}/records?` +
    new URLSearchParams({ limit: limit || 100, where, select }).toString();
  
  const response = await fetch(url);
  const data = await response.json();
  
  // Guardar em cache
  await firestore.doc(cacheKey).set({
    data: data,
    fetched_at: Firestore.Timestamp.now(),
    ttl: 86400 // 24h
  });
  
  return res.json(data);
});
```

**Deploy:**
```bash
gcloud functions deploy sns-proxy \
  --gen2 \
  --runtime=nodejs20 \
  --trigger-http \
  --allow-unauthenticated \
  --region=europe-west1 \
  --source=functions/sns-proxy \
  --entry-point=snsProxy
```

### Função: Data Refresh (Scheduler)

```bash
# Criar job de atualização diária às 06:00 UTC
gcloud scheduler jobs create http daily-data-refresh \
  --schedule="0 6 * * *" \
  --uri="https://europe-west1-uog-dashboard-prod.cloudfunctions.net/refresh-data" \
  --http-method=POST \
  --location=europe-west1
```

## 6. Cloud Storage (Datasets Estáticos)

```bash
# Criar bucket
gcloud storage buckets create gs://uog-dashboard-data \
  --location=europe-west1 \
  --uniform-bucket-level-access

# Upload de datasets INE (CSVs estáticos)
gcloud storage cp ./data/ine/*.csv gs://uog-dashboard-data/ine/
```

## 7. Secret Manager (API Keys)

```bash
# Guardar API keys de forma segura
echo -n "YOUR_GOOGLE_MAPS_API_KEY" | \
  gcloud secrets create google-maps-api-key --data-file=-

echo -n "YOUR_GEMINI_API_KEY" | \
  gcloud secrets create gemini-api-key --data-file=-

# Dar acesso à service account
gcloud secrets add-iam-policy-binding google-maps-api-key \
  --member="serviceAccount:uog-backend@uog-dashboard-prod.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"

gcloud secrets add-iam-policy-binding gemini-api-key \
  --member="serviceAccount:uog-backend@uog-dashboard-prod.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```

## 8. Variáveis de Ambiente — Ficheiro de Referência

Criar `config/.env.example`:

```env
# === GCP ===
GCP_PROJECT_ID=uog-dashboard-prod
GCP_REGION=europe-west1
GOOGLE_APPLICATION_CREDENTIALS=./config/gcp-key.json

# === Google Maps ===
REACT_APP_GOOGLE_MAPS_API_KEY=AIza...
GOOGLE_MAPS_MAP_ID=               # Opcional: custom map style ID

# === Gemini API (aistudio.google.com) ===
GEMINI_API_KEY=AIza...
GEMINI_MODEL=gemini-2.0-flash

# === Vertex AI ===
VERTEX_AI_LOCATION=europe-west1
VERTEX_AI_MODEL=gemini-2.0-flash-001

# === Portal Transparência SNS ===
SNS_API_BASE_URL=https://transparencia.sns.gov.pt/api/explore/v2.1
# Sem API key necessária

# === Cloud Functions ===
CLOUD_FUNCTION_BASE_URL=https://europe-west1-uog-dashboard-prod.cloudfunctions.net
```

## 9. Estimativa de Custos (Tier Gratuito)

| Serviço | Free Tier | Uso Estimado | Custo Mensal |
|---------|-----------|-------------|-------------|
| Cloud Functions | 2M invocações/mês | ~10K | $0 |
| Firestore | 50K leituras/dia | ~5K | $0 |
| Cloud Storage | 5 GB | ~100 MB | $0 |
| Maps JavaScript API | $200 crédito/mês | ~1K loads | $0 |
| Gemini API | Free tier (aistudio) | ~100 calls/dia | $0 |
| Cloud Scheduler | 3 jobs grátis | 1 job | $0 |
| **Total estimado** | | | **$0** (dentro do free tier) |

## 10. Checklist de Setup

- [ ] Projeto GCP criado
- [ ] APIs ativadas
- [ ] Service account criada com roles atribuídos
- [ ] Firestore criado (europe-west1)
- [ ] API Key do Google Maps gerada (restrita por HTTP referrer)
- [ ] API Key do Gemini gerada (aistudio.google.com)
- [ ] Secrets criados no Secret Manager
- [ ] `.env` configurado localmente
- [ ] Cloud Function sns-proxy deployed
- [ ] Cloud Scheduler job criado
