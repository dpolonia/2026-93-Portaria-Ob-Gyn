# 09 — Guia de Desenvolvimento para Claude Code

## Instruções Operacionais para o Agente de Desenvolvimento

Este documento é o guia principal para o Claude Code (ou qualquer agente de desenvolvimento IA) que vai implementar o sistema. Deve ser lido **antes** de iniciar qualquer tarefa de codificação.

---

## Sequência de Desenvolvimento (Fases)

### Fase 0: Descoberta de Dados (OBRIGATÓRIA antes de codificar)

Antes de escrever qualquer componente, o agente **deve**:

1. **Inspecionar os schemas reais** de cada dataset fazendo chamadas de teste:
```bash
curl -s "https://transparencia.sns.gov.pt/api/explore/v2.1/catalog/datasets/partos-e-cesarianas/records?limit=1" | jq '.results[0] | keys'
curl -s "https://transparencia.sns.gov.pt/api/explore/v2.1/catalog/datasets/atendimentos-por-tipo-de-urgencia-hospitalar-link/records?limit=1" | jq '.results[0] | keys'
curl -s "https://transparencia.sns.gov.pt/api/explore/v2.1/catalog/datasets/evolucao-mensal-linha-sns-gravida/records?limit=1" | jq '.results[0] | keys'
curl -s "https://transparencia.sns.gov.pt/api/explore/v2.1/catalog/datasets/atividade-operacional-do-sns-24/records?limit=1" | jq '.results[0] | keys'
curl -s "https://transparencia.sns.gov.pt/api/explore/v2.1/catalog/datasets/existencias-de-medicos-especialistas-e-previsao-de-aposentacoes/records?limit=1" | jq '.'
curl -s "https://transparencia.sns.gov.pt/api/explore/v2.1/catalog/datasets/caracterizacao-das-valencias-de-urgencia/records?limit=1" | jq '.'
```

2. **Registar os nomes exatos dos campos** — Os nomes no doc `02-DATA-SOURCES.md` são aproximados; os nomes reais podem diferir (e.g., `urgencia_obstetricia` vs `urgência_obstétrica` vs `urg_obstetricia`).

3. **Verificar a cobertura temporal** — Confirmar os meses mais recentes disponíveis em cada dataset.

4. **Identificar os nomes de hospitais** — Listar os nomes únicos de instituições que têm urgência obstétrica, para criar o mapeamento estático.

### Fase 1: Motor de Cálculo (Puro JavaScript, Sem UI)

Implementar e testar:
- `src/engine/portaria-tables.js` — Tabelas dos Anexos I e II codificadas como JSON
- `src/engine/atd-calculator.js` — Cálculo do ATD
- `src/engine/team-calculator.js` — Determinação da equipa base
- `src/engine/contingency-calculator.js` — Determinação do nível de contingência

**Testes:** Validar com os cenários da tabela em `03-PORTARIA-ENGINE.md`.

### Fase 2: Camada de Dados (API Clients)

Implementar:
- `src/api/transparencia-api.js` — Fetch genérico + funções específicas por dataset
- `src/api/data-processor.js` — Transformação e normalização de dados
- `src/hooks/useTransparenciaData.js` — Custom hook React com loading/error states

### Fase 3: Dashboard Base (Módulo 1 — Situação Atual)

Componentes React:
- Layout com tabs
- KPI cards
- Tabela de UOGs
- Gráfico de distribuição de triagens

### Fase 4: Mapa (Google Maps)

- Integração do componente de mapa
- Markers com contingência
- InfoWindows

### Fase 5: Motor da Portaria (Módulo 2 — UI)

- Seletor de hospital
- Painel de cálculo visual
- Simulador de contingência

### Fase 6: Tendências (Módulo 3)

- Séries temporais (Recharts)
- Sazonalidade
- Forecast

### Fase 7: Integração Gemini

- Resumo executivo automático
- Chatbot de dados

### Fase 8: Módulos restantes (RH, Demografia)

---

## Convenções de Código

### Estrutura de Ficheiros (Modo Artifact)

Quando o output final é um artifact `.jsx` para o Claude.ai:
- **Tudo num único ficheiro**
- Usar `// === SECTION: Nome ===` para separar secções lógicas
- Dados estáticos no topo do ficheiro
- Custom hooks antes dos componentes
- Componente principal com `export default` no final

### Estrutura de Ficheiros (Modo Standalone)

```
src/
├── api/
│   ├── transparencia-api.js    # Cliente API genérico
│   ├── gemini-service.js       # Cliente Gemini
│   └── data-processor.js       # Normalização de dados
├── engine/
│   ├── portaria-tables.js      # Tabelas Anexos I e II (JSON)
│   ├── atd-calculator.js       # Cálculo ATD
│   ├── team-calculator.js      # Equipa base (Anexo I)
│   └── contingency-calculator.js # Contingência (Anexo II)
├── components/
│   ├── Dashboard.jsx           # Layout principal com tabs
│   ├── SituacaoAtual.jsx       # Módulo 1
│   ├── DimensionamentoEquipas.jsx # Módulo 2
│   ├── Tendencias.jsx          # Módulo 3
│   ├── RecursosHumanos.jsx     # Módulo 4
│   ├── Demografico.jsx         # Módulo 5
│   ├── AiChat.jsx              # Módulo 6
│   ├── HospitalMap.jsx         # Componente Google Maps
│   ├── KpiCard.jsx             # Card de KPI reutilizável
│   └── DataTable.jsx           # Tabela reutilizável
├── hooks/
│   ├── useTransparenciaData.js # Hook de dados do SNS
│   ├── usePortariaEngine.js    # Hook do motor de cálculo
│   └── useGemini.js            # Hook do Gemini
├── data/
│   ├── hospitals.js            # Lista estática de hospitais com UOG
│   ├── portaria-constants.js   # Constantes da Portaria
│   └── nuts-mapping.js         # Mapeamento NUTS → ULS → Hospital
└── utils/
    ├── date-utils.js           # Utilitários de datas
    ├── stats.js                # Funções estatísticas (Holt-Winters, etc.)
    └── formatters.js           # Formatação de números, percentagens
```

### Estilo de Código

- **Linguagem:** Português europeu em comentários e variáveis de domínio; inglês em nomes técnicos
- **React:** Functional components com hooks; sem class components
- **State management:** React hooks (useState, useReducer); sem Redux
- **Styling:** Tailwind CSS utility classes (disponível no artifact runtime)
- **Gráficos:** Recharts (disponível no artifact runtime)
- **Importações artifact mode:** `import { useState, useEffect, useCallback } from 'react'`
- **Importações Recharts:** `import { LineChart, BarChart, PieChart, XAxis, YAxis, Tooltip, Legend, Line, Bar, Pie, Cell, ResponsiveContainer } from 'recharts'`

---

## Gestão de API Keys

### Para Desenvolvimento/Claude Code

As API keys devem ser passadas como constantes no topo do ficheiro durante o desenvolvimento. O utilizador fornecerá as keys quando solicitado.

```javascript
// === CONFIG ===
const CONFIG = {
  GOOGLE_MAPS_API_KEY: '', // Solicitar ao utilizador
  GEMINI_API_KEY: '',      // Solicitar ao utilizador
  SNS_API_BASE: 'https://transparencia.sns.gov.pt/api/explore/v2.1',
};
```

### Para Produção

Migrar para variáveis de ambiente:
```javascript
const CONFIG = {
  GOOGLE_MAPS_API_KEY: process.env.REACT_APP_GOOGLE_MAPS_API_KEY,
  GEMINI_API_KEY: process.env.REACT_APP_GEMINI_API_KEY,
  SNS_API_BASE: process.env.REACT_APP_SNS_API_URL || 'https://transparencia.sns.gov.pt/api/explore/v2.1',
};
```

---

## Tratamento de Erros

Todas as chamadas a APIs externas devem:
1. Ter timeout de 10 segundos
2. Capturar erros de rede com mensagem amigável em PT
3. Fallback para dados em cache (se disponível)
4. Mostrar estado de loading enquanto fetch em curso
5. Retry automático (1 vez) em caso de erro 5xx

```javascript
async function fetchWithRetry(url, options = {}, retries = 1) {
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), 10000);
  
  try {
    const response = await fetch(url, { ...options, signal: controller.signal });
    clearTimeout(timeout);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return await response.json();
  } catch (error) {
    clearTimeout(timeout);
    if (retries > 0) {
      await new Promise(r => setTimeout(r, 2000));
      return fetchWithRetry(url, options, retries - 1);
    }
    throw error;
  }
}
```

---

## Prioridades de Implementação

Se o tempo ou contexto for limitado, implementar nesta ordem:

1. **P0 (Crítico):** Motor de cálculo da Portaria (Anexos I e II) — este é o diferenciador
2. **P0 (Crítico):** Fetch de dados de ATD e partos do Transparência
3. **P1 (Alto):** Módulo 1 (Situação Atual) com KPIs e tabela
4. **P1 (Alto):** Módulo 2 (Dimensionamento) com seletor de hospital
5. **P2 (Médio):** Google Maps com markers de contingência
6. **P2 (Médio):** Módulo 3 (Tendências) com gráficos Recharts
7. **P3 (Baixo):** Integração Gemini (resumos, chatbot)
8. **P3 (Baixo):** Módulos 4-5 (RH, Demografia)

---

## Dados de Teste

Se a API do Transparência não estiver acessível durante o desenvolvimento, usar mock data:

```javascript
const MOCK_ATENDIMENTOS = [
  { tempo: '2025-12', instituicao: 'Hospital de Braga', urgencia_obstetricia: 950 },
  { tempo: '2026-01', instituicao: 'Hospital de Braga', urgencia_obstetricia: 1020 },
  { tempo: '2026-02', instituicao: 'Hospital de Braga', urgencia_obstetricia: 880 },
  // ATD = (950+1020+880) / (31+31+28) = 2850/90 ≈ 32
];

const MOCK_PARTOS = [
  { tempo: '2025-03', instituicao: 'Hospital de Braga', total_partos: 180 },
  { tempo: '2025-04', instituicao: 'Hospital de Braga', total_partos: 175 },
  // ... 12 meses → total ≈ 2100 partos/ano
];
```

---

## Referências Cruzadas

- Fontes de dados: `02-DATA-SOURCES.md`
- Motor de cálculo: `03-PORTARIA-ENGINE.md`
- Setup GCP: `04-GCP-SETUP.md`
- Google Maps: `05-GOOGLE-MAPS-API.md`
- Gemini/Vertex: `06-GEMINI-VERTEX-AI.md`
- Módulos UI: `07-DASHBOARD-MODULES.md`
- Deploy: `08-DEPLOYMENT.md`
- Portaria original: `/mnt/project/0002300032_1.pdf`
