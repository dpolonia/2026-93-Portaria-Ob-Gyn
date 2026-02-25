# 07 — Especificação dos Módulos do Dashboard

## Layout Geral

O dashboard é composto por 5 módulos acessíveis via tabs/navegação lateral. Cada módulo é um componente React independente que consome dados via custom hooks.

```
┌──────────────────────────────────────────────────────┐
│  UOG Dashboard     [Situação] [Equipas] [Tendências] │
│                    [RH]       [Demog]   [AI Chat]    │
├──────────────────────────────────────────────────────┤
│                                                      │
│             ÁREA DE CONTEÚDO DO MÓDULO                │
│                                                      │
│                                                      │
│                                                      │
├──────────────────────────────────────────────────────┤
│  Fonte: Portal Transparência SNS | Última atualiz... │
└──────────────────────────────────────────────────────┘
```

## Filtros Globais (Persistentes entre módulos)

| Filtro | Tipo | Opções |
|--------|------|--------|
| Região (NUTS II) | Multi-select | Norte, Centro, LVT, Alentejo, Algarve |
| ULS | Dropdown (filtrado por região) | Lista de ULS |
| Hospital | Dropdown (filtrado por ULS) | Lista de hospitais com UOG |
| Período | Date range | Mês/Ano início — Mês/Ano fim |
| Nível Hospitalar | Multi-select | I, II, III |

---

## Módulo 1: Situação Atual

### Componentes

#### 1.1 KPI Cards (Topo)
- **ATD Nacional** — Média ponderada dos ATDs de todas as UOGs
- **UOGs em Contingência** — Contagem e percentagem
- **Triagens SNS Grávida (mês atual)** — Total e % derivadas para urgência
- **Taxa de Atendimento SNS 24** — % chamadas atendidas

#### 1.2 Mapa de Portugal (Centro)
- Google Maps com markers por hospital
- Cor do marker = nível de contingência (verde/amarelo/laranja/vermelho/preto)
- Tamanho do marker = volume de ATD (proporcional)
- InfoWindow: nome, nível, ATD, equipa, contingência

#### 1.3 Tabela de UOGs (Baixo)
Tabela ordenável e filtrável com colunas:
| Hospital | Nível | Partos/Ano | ATD (3m) | Equipa Base | Contingência | Triagens SNS Grávida |

#### 1.4 Distribuição de Triagens SNS Grávida (Lateral)
Gráfico de donut/pie:
- Autocuidados (%)
- CSP (%)
- Consulta Aberta Hospitalar (%)
- Serviço de Urgência (%)
- INEM (%)

### Dados Necessários
- `atendimentos-por-tipo-de-urgencia-hospitalar-link` (últimos 3 meses)
- `evolucao-mensal-linha-sns-gravida` (mês mais recente)
- `atividade-operacional-do-sns-24` (mês mais recente)
- `partos-e-cesarianas` (últimos 12 meses)
- `caracterizacao-das-valencias-de-urgencia` (estático)

---

## Módulo 2: Dimensionamento de Equipas (Motor da Portaria)

### Componentes

#### 2.1 Seletor de Hospital
Dropdown com todos os hospitais com UOG. Ao selecionar, preenche automaticamente:
- Nível hospitalar
- Partos/ano (calculado dos últimos 12 meses)
- ATD (calculado dos últimos 3 meses)

#### 2.2 Painel de Cálculo (Anexo I)
Exibição visual da equipa recomendada:
```
┌────────────────────────────────────────────┐
│  Hospital de Braga — Nível II              │
│  Partos/Ano: 2100 (escalão 1500-2500)     │
│  ATD (3 meses): 42                        │
│                                            │
│  EQUIPA RECOMENDADA (Anexo I):             │
│  ┌─────┐ ┌─────┐ ┌─────┐                  │
│  │ OG  │ │ OG  │ │ OG  │  = 3 OG          │
│  └─────┘ └─────┘ └─────┘                  │
│  Alternativa: 2 OG + 1 INT (0,5-6.ºA)     │
│  Alternativa: 1 OG + 1 INT (4-6.ºA) +     │
│               1 INT (0,5-6.ºA)             │
└────────────────────────────────────────────┘
```

#### 2.3 Simulador de Contingência (Anexo II)
Permite ao utilizador inserir o número de OGs/INTs efetivamente disponíveis e o sistema calcula:
- Nível de contingência resultante
- Implicações operacionais (bloco aberto/condicionado/encerrado)
- Alerta visual com código de cores

#### 2.4 Modo Comparativo
Tabela comparando todos os hospitais:
| Hospital | Equipa Recomendada | Efetivos OG | Gap | Contingência Estimada |

### Dados Necessários
- Motor de cálculo da Portaria (ver `03-PORTARIA-ENGINE.md`)
- `existencias-de-medicos-especialistas-e-previsao-de-aposentacoes` (OGs por hospital)
- Inputs manuais do utilizador (equipa disponível para simulação)

---

## Módulo 3: Análise de Tendências e Projeções

### Componentes

#### 3.1 Série Temporal de ATD
Gráfico de linhas (Recharts) com:
- Eixo X: meses (12–60 meses)
- Eixo Y: ATD
- Linha por hospital selecionado (multi-select)
- Banda de confiança (±1σ)
- Linha de forecast (3 meses, tracejada)
- Linhas horizontais nos thresholds da Portaria (e.g., ATD=35, 41, 47...)

#### 3.2 Sazonalidade
Gráfico polar/radar com índice de sazonalidade por mês (Jan-Dez), mostrando picos e vales de procura.

#### 3.3 Impacto da Pré-Triagem
Gráfico before/after:
- ATD antes da implementação do projeto-piloto (Portaria 325/2024)
- ATD após implementação
- % de redução
- Comparação hospitais piloto vs. não-piloto

#### 3.4 Projeção Holt-Winters
- Parâmetros ajustáveis (α, β, γ) ou auto-otimizados via Gemini/Vertex
- Intervalo de confiança a 80% e 95%
- Projeção do nível de contingência futuro baseado no ATD projetado

### Dados Necessários
- `atendimentos-por-tipo-de-urgencia-hospitalar-link` (série completa desde 2013)
- `evolucao-mensal-linha-sns-gravida` (desde dez 2024)
- Gemini API para forecasting (ver `06-GEMINI-VERTEX-AI.md`)

---

## Módulo 4: Recursos Humanos e Sustentabilidade

### Componentes

#### 4.1 Efetivos de OG por Hospital
Gráfico de barras horizontais: efetivos vs. necessidades da Portaria por hospital.

#### 4.2 Pirâmide Etária / Previsão de Aposentações
Timeline: número de OGs que atingirão 66 anos por ano (2026-2040), por hospital.

#### 4.3 Horas Extraordinárias
Série temporal de horas suplementares por hospital:
- Evolução mensal (últimos 24 meses)
- Comparação antes/depois da Portaria
- Projeção de poupança esperada

#### 4.4 Indicador Financeiro
% de gastos com TE+suplementos no total de gastos com pessoal, por hospital. Semáforo: verde (<15%), amarelo (15-25%), vermelho (>25%).

### Dados Necessários
- `existencias-de-medicos-especialistas-e-previsao-de-aposentacoes`
- `contagem-das-horas-de-trabalho-nocturno-normal-e-extraordinario`
- `percentagem-de-gastos-com-te-e-suplementos-no-total-gastos-com-pessoal`

---

## Módulo 5: Contexto Demográfico

### Componentes

#### 5.1 Mapa Coroplético de Natalidade
Google Maps com overlay de natalidade por NUTS III (cores por intensidade de taxa bruta de natalidade).

#### 5.2 Evolução da Natalidade
Gráfico de linhas: nados-vivos por ano (2010-2025) por NUTS II, com ISF sobreposto.

#### 5.3 População Feminina em Idade Fértil
Gráfico de barras empilhadas por grupo etário (15-19, 20-24, ..., 45-49) e NUTS II.

### Dados Necessários
- Datasets INE (estáticos): natalidade, fecundidade, população

---

## Módulo 6: Assistente AI (Opcional)

### Componente
Chat interface (estilo conversacional) que permite perguntar:
- "Quais hospitais estão em contingência este mês?"
- "Qual o ATD médio da região Norte?"
- "Quantos OGs vão aposentar-se nos próximos 5 anos no Hospital de Braga?"
- "Qual o impacto esperado da pré-triagem no Hospital de São João?"

### Implementação
- Input de texto + botão "Enviar"
- Chamada ao Gemini API com contexto dos dados atuais do dashboard
- Resposta renderizada como texto + eventuais gráficos inline

---

## Bibliotecas de Visualização

| Biblioteca | Uso |
|-----------|-----|
| Recharts | Gráficos de linhas, barras, donut, area |
| Google Maps JS API | Mapas, markers, coropléticos |
| Tailwind CSS | Styling e layout responsivo |
| lucide-react | Ícones |
| shadcn/ui | Componentes UI (tabs, cards, selects, alerts) |
