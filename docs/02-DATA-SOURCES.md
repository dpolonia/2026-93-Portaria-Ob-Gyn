# 02 — Catálogo de Fontes de Dados e Endpoints API

## A. Portal da Transparência do SNS — API v2.1 (OpenDataSoft)

**Base URL:** `https://transparencia.sns.gov.pt/api/explore/v2.1`

**Documentação:** https://transparencia.sns.gov.pt/api/explore/v2.1/console

### Padrão de Consulta

```
GET /catalog/datasets/{dataset_id}/records
    ?limit=100
    &offset=0
    &where={filtro ODS}
    &select={campos}
    &group_by={agrupamento}
    &order_by={ordenação}
```

**Sem autenticação requerida.** Rate limit estimado: ~60 req/min (não documentado oficialmente).

### Formato de Resposta

```json
{
  "total_count": 1234,
  "results": [
    {
      "field1": "value1",
      "field2": 123,
      ...
    }
  ]
}
```

---

### Dataset 1: Partos e Cesarianas

| Propriedade | Valor |
|-------------|-------|
| **dataset_id** | `partos-e-cesarianas` |
| **Descrição** | Monitorização mensal do número total de partos e cesarianas por instituição hospitalar |
| **Atualização** | Mensal (dados n-2, provisórios) |
| **Campos principais** | `tempo` (YYYY-MM), `instituicao`, `total_partos`, `total_cesarianas`, `percentagem_cesarianas` |
| **Uso no dashboard** | Cálculo de partos/ano por hospital → Escalão do Anexo I |

**Exemplo de chamada:**
```
GET /catalog/datasets/partos-e-cesarianas/records
    ?limit=100
    &where=tempo >= '2025-01' AND tempo <= '2025-12'
    &select=tempo, instituicao, total_partos, total_cesarianas
    &order_by=tempo DESC
```

**Agregação — Total de partos por hospital nos últimos 12 meses:**
```
GET /catalog/datasets/partos-e-cesarianas/records
    ?select=instituicao, SUM(total_partos) as partos_ano
    &where=tempo >= '2025-03' AND tempo <= '2026-02'
    &group_by=instituicao
    &order_by=partos_ano DESC
```

---

### Dataset 2: Atendimentos por Tipo de Urgência Hospitalar

| Propriedade | Valor |
|-------------|-------|
| **dataset_id** | `atendimentos-por-tipo-de-urgencia-hospitalar-link` |
| **Descrição** | Evolução mensal dos atendimentos em urgência: Geral, Pediátrica, Obstétrica e Psiquiátrica |
| **Atualização** | Mensal (dados n-2, provisórios) |
| **Campos principais** | `tempo` (YYYY-MM), `instituicao`, `urgencia_geral`, `urgencia_pediatrica`, `urgencia_obstetricia`, `urgencia_psiquiatrica` |
| **Uso no dashboard** | **Campo crítico: `urgencia_obstetricia`** → Cálculo do ATD |

**Cálculo do ATD (Média de Atendimentos Diários, últimos 3 meses):**
```javascript
// Pseudocódigo
const meses = await fetch(`...records?where=tempo >= '2025-12' AND tempo <= '2026-02'&select=tempo, instituicao, urgencia_obstetricia`);
// ATD = soma(urgencia_obstetricia dos 3 meses) / soma(dias_no_mês dos 3 meses)
// Nota: usar dias reais por mês (28/29/30/31)
```

**Exemplo de chamada:**
```
GET /catalog/datasets/atendimentos-por-tipo-de-urgencia-hospitalar-link/records
    ?limit=100
    &where=tempo >= '2025-12'
    &select=tempo, instituicao, urgencia_obstetricia
    &order_by=tempo DESC
```

---

### Dataset 3: Evolução Mensal Linha SNS Grávida

| Propriedade | Valor |
|-------------|-------|
| **dataset_id** | `evolucao-mensal-linha-sns-gravida` |
| **Descrição** | Monitorização da atividade da Linha SNS Grávida por ULS |
| **Atualização** | Mensal (desde dez 2024) |
| **Campos principais** | `tempo`, `uls`, `n_total_triagens_sns_gravida`, `n_triagens_sns_gravida_autocuidados`, `n_triagens_sns_gravida_csp`, `n_triagens_sns_gravida_consulta_aberta_hospitalar`, `n_triagens_sns_gravida_servico_urgencia`, `n_triagens_sns_gravida_inem` |
| **Uso no dashboard** | Impacto da pré-triagem: proporção derivada para UOG vs. outros destinos |

**Nota:** Os nomes exatos dos campos podem variar. Inspecionar com:
```
GET /catalog/datasets/evolucao-mensal-linha-sns-gravida/records?limit=1
```

---

### Dataset 4: Atividade Operacional Mensal do SNS 24

| Propriedade | Valor |
|-------------|-------|
| **dataset_id** | `atividade-operacional-do-sns-24` |
| **Descrição** | Chamadas recebidas, atendidas, taxa de atendimento, tempo médio de espera |
| **Atualização** | Mensal |
| **Campos principais** | `tempo`, `chamadas_recebidas`, `chamadas_atendidas`, `taxa_atendimento_mensal`, `tempo_medio_espera_mensal` |
| **Uso no dashboard** | Capacidade operacional da linha (bottleneck analysis) |

---

### Dataset 5: Atendimentos em Urgência — Triagem de Manchester

| Propriedade | Valor |
|-------------|-------|
| **dataset_id** | `atendimentos-em-urgencia-triagem-manchester` |
| **Descrição** | Atendimentos por grau de prioridade (vermelho, laranja, amarelo, verde, azul) |
| **Atualização** | Mensal |
| **Campos principais** | `tempo`, `instituicao`, `vermelho`, `laranja`, `amarelo`, `verde`, `azul`, `branco`, `total` |
| **Uso no dashboard** | Proporção verde+azul na urgência obstétrica = potencial de derivação |

**Nota:** Verificar se há filtro por tipo de urgência (obstétrica) ou se os dados são apenas para urgência geral.

---

### Dataset 6: Notícias Nascimento Digital

| Propriedade | Valor |
|-------------|-------|
| **dataset_id** | `noticias-de-nascimento-digital-e-registo-de-nascer-de-utentes` |
| **Descrição** | Registos de nascimento digital por instituição |
| **Atualização** | Mensal |
| **Campos principais** | `tempo`, `instituicao`, `noticias_nascimento`, `nascer_utente` |
| **Uso no dashboard** | Proxy de atividade do bloco de partos em tempo quase-real |

---

### Dataset 7: Existências de Médicos Especialistas

| Propriedade | Valor |
|-------------|-------|
| **dataset_id** | `existencias-de-medicos-especialistas-e-previsao-de-aposentacoes` |
| **Descrição** | Médicos especialistas por entidade, especialidade, com previsão de aposentação |
| **Atualização** | Mensal |
| **Campos principais** | `tempo`, `instituicao`, `especialidade`, `grupo_profissional`, `n_profissionais`, `ano_previsao_aposentacao` |
| **Uso no dashboard** | Filtrar por `especialidade = 'Ginecologia e Obstetrícia'` → efetivos disponíveis por hospital |

**Exemplo:**
```
GET /catalog/datasets/existencias-de-medicos-especialistas-e-previsao-de-aposentacoes/records
    ?where=especialidade = 'Ginecologia e Obstetrícia'
    &select=instituicao, n_profissionais, ano_previsao_aposentacao
    &order_by=instituicao
```

---

### Dataset 8: Trabalho Noturno, Normal e Suplementar

| Propriedade | Valor |
|-------------|-------|
| **dataset_id** | `contagem-das-horas-de-trabalho-nocturno-normal-e-extraordinario` |
| **Descrição** | Horas de trabalho suplementar por entidade e tipo |
| **Atualização** | Mensal |
| **Campos principais** | `tempo`, `instituicao`, `trabalho_suplementar_diurno`, `trabalho_suplementar_noturno`, `trabalho_dias_descanso`, `trabalho_feriados` |
| **Uso no dashboard** | Indicador de pressão sobre equipas |

---

### Dataset 9: Gastos com Trabalho Extraordinário

| Propriedade | Valor |
|-------------|-------|
| **dataset_id** | `percentagem-de-gastos-com-te-e-suplementos-no-total-gastos-com-pessoal` |
| **Descrição** | Peso relativo dos gastos com TE e suplementos nos gastos com pessoal |
| **Atualização** | Mensal |
| **Uso no dashboard** | Indicador financeiro de sustentabilidade |

---

### Dataset 10: Caracterização das Valências de Urgência

| Propriedade | Valor |
|-------------|-------|
| **dataset_id** | `caracterizacao-das-valencias-de-urgencia` |
| **Descrição** | Valências disponíveis por estabelecimento de saúde |
| **Atualização** | Periódica |
| **Uso no dashboard** | Identificação dos hospitais com UOG ativa e respetivo nível |

---

### Dataset 11: Chamadas CODU-INEM

| Propriedade | Valor |
|-------------|-------|
| **dataset_id** | `atividade-gripe-inem` |
| **Descrição** | Evolução diária das chamadas de emergência atendidas no CODU |
| **Atualização** | Diária |
| **Uso no dashboard** | Volume de referenciações via CODU (Art. 5.º, al. a) |

---

## B. dados.gov.pt — Datasets INE

**Base URL para metadados:** `https://dados.gov.pt/api/1/datasets/{slug}/`

Os datasets do INE estão tipicamente disponíveis em formato JSON via a API do INE:
`https://www.ine.pt/xurl/indx/{indx_id}/PT`

### Dataset 12: Taxa Bruta de Natalidade

| Propriedade | Valor |
|-------------|-------|
| **URL dados.gov** | `https://dados.gov.pt/pt/datasets/taxa-bruta-de-natalidade-0/` |
| **INE indx** | `0008264` (NUTS 2013) / `0013044` (NUTS 2024) |
| **Granularidade** | NUTS II/III, Anual |
| **Uso** | Contextualização demográfica regional |

### Dataset 13: Partos por Local de Residência

| Propriedade | Valor |
|-------------|-------|
| **URL dados.gov** | `https://dados.gov.pt/pt/datasets/partos-n-o-1/` |
| **INE indx** | `0000911` |
| **Granularidade** | NUTS III, Anual, por natureza do parto |
| **Uso** | Projeções de procura por região |

### Dataset 14: Nados-vivos por Mês de Nascimento

| Propriedade | Valor |
|-------------|-------|
| **INE** | Disponível via base de dados INE (Natalidade e Fecundidade) |
| **Granularidade** | Nacional, Mensal |
| **Uso** | Sazonalidade dos nascimentos (padrão mensal) |

### Dataset 15: População Feminina em Idade Fértil

| Propriedade | Valor |
|-------------|-------|
| **INE** | Estimativas anuais de população residente por sexo e grupo etário |
| **Granularidade** | NUTS II/III, Anual |
| **Uso** | Denominador para taxas de fecundidade e projeções |

---

## C. Dados Estáticos (Embebidos no Código)

### Tabelas da Portaria

As tabelas dos Anexos I e II da Portaria n.º 93/2026/1 devem ser codificadas como estruturas de dados JavaScript estáticas em `src/data/portaria-tables.js`. Ver `03-PORTARIA-ENGINE.md` para a especificação completa.

### Coordenadas de Hospitais com UOG

Tabela de lookup com coordenadas GPS de todos os hospitais do SNS com urgência de obstetrícia e ginecologia, para exibição no Google Maps. Fonte: Portal do SNS + geocodificação.

### Mapeamento Hospital → ULS → NUTS

Tabela de correspondência entre nomes de hospitais (conforme aparecem nos datasets), Unidades Locais de Saúde, e regiões NUTS II/III.

---

## D. Notas sobre Qualidade dos Dados

1. **Desfasamento temporal:** Dados do Transparência são publicados com atraso de n-2 meses; o "tempo real" refere-se ao dado mais recente disponível.
2. **Dados provisórios:** Os dados do mês mais recente podem ser revistos.
3. **Nomes de instituições:** Os nomes de hospitais podem diferir entre datasets (e.g., "Centro Hospitalar de Lisboa Central" vs. "CHLC"). É necessário um mapeamento de normalização.
4. **Campos variáveis:** Os nomes exatos dos campos nos datasets devem ser verificados via chamada `?limit=1` antes de codificar. O Portal por vezes altera nomes de campos entre versões.
5. **Limites de paginação:** A API retorna no máximo 100 registos por chamada. Usar `offset` para paginação quando `total_count > 100`.
