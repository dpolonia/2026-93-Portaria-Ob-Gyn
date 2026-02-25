# 08 — Guia de Deployment e CI/CD

## Opções de Deploy

### Opção A: Claude.ai Artifact (Prototipagem Rápida)

O dashboard pode ser desenvolvido e executado como um **React artifact** diretamente no Claude.ai. Neste modo:

- Todo o código vive num único ficheiro `.jsx`
- Sem build step; React é fornecido pelo runtime do artifact
- API keys embebidas diretamente no código (aceitável para dados públicos)
- Limitação: ficheiro único, sem routing nativo, sem Node.js

**Instruções:**
1. Desenvolver iterativamente no Claude.ai/Claude Code
2. Gerar o `.jsx` final com todos os módulos como componentes internos
3. Testar via artifact preview

### Opção B: Firebase Hosting (Produção Leve)

```bash
# Instalar Firebase CLI
npm install -g firebase-tools

# Inicializar projeto
firebase init hosting
# Selecionar: uog-dashboard-prod
# Build directory: build/
# SPA: yes

# Build React
npm run build

# Deploy
firebase deploy --only hosting
```

**URL:** `https://uog-dashboard-prod.web.app`

### Opção C: Cloud Run (Full Backend)

Para cenários com Cloud Functions + frontend servido pelo mesmo domínio:

```bash
# Criar Dockerfile
cat > Dockerfile << 'EOF'
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
EOF

# Build e deploy
gcloud run deploy uog-dashboard \
  --source=. \
  --region=europe-west1 \
  --allow-unauthenticated \
  --port=8080
```

## CI/CD com Cloud Build

```yaml
# cloudbuild.yaml
steps:
  # Instalar dependências
  - name: 'node:20'
    entrypoint: 'npm'
    args: ['ci']

  # Testes
  - name: 'node:20'
    entrypoint: 'npm'
    args: ['test', '--', '--watchAll=false']

  # Build
  - name: 'node:20'
    entrypoint: 'npm'
    args: ['run', 'build']
    env:
      - 'REACT_APP_GOOGLE_MAPS_API_KEY=$_GOOGLE_MAPS_API_KEY'

  # Deploy to Firebase
  - name: 'gcr.io/firebase-community/firebase'
    args: ['deploy', '--only', 'hosting', '--project', '$PROJECT_ID']

substitutions:
  _GOOGLE_MAPS_API_KEY: ''  # Definir no trigger

timeout: '600s'
```

```bash
# Criar trigger
gcloud builds triggers create github \
  --repo-name=uog-dashboard \
  --branch-pattern='^main$' \
  --build-config=cloudbuild.yaml \
  --substitutions=_GOOGLE_MAPS_API_KEY=$(gcloud secrets versions access latest --secret=google-maps-api-key)
```

## Variáveis de Ambiente por Ambiente

| Variável | Desenvolvimento | Produção |
|----------|----------------|----------|
| `REACT_APP_API_MODE` | `direct` | `proxy` |
| `REACT_APP_SNS_API_URL` | `https://transparencia.sns.gov.pt/api/explore/v2.1` | Cloud Function URL |
| `REACT_APP_GOOGLE_MAPS_API_KEY` | Key de dev (restrita a localhost) | Key de prod (restrita ao domínio) |
| `REACT_APP_GEMINI_API_KEY` | Key de teste | Secret Manager |

## Monitorização

```bash
# Logs das Cloud Functions
gcloud functions logs read sns-proxy --region=europe-west1 --limit=50

# Métricas
gcloud monitoring dashboards create --config-from-file=monitoring-dashboard.json
```

## Checklist de Deploy

- [ ] Build sem erros (`npm run build`)
- [ ] Testes passam (`npm test`)
- [ ] API keys de produção configuradas (restritas por domínio)
- [ ] CORS configurado nas Cloud Functions
- [ ] Firebase Hosting configurado com redirects SPA
- [ ] SSL ativo (automático no Firebase/Cloud Run)
- [ ] Monitoring/alerting configurado
