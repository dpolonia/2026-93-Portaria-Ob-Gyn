# 03 — Motor de Cálculo da Portaria n.º 93/2026/1 (Anexos I e II)

## Conceitos-Chave

### Variáveis de Entrada

| Variável | Definição | Fonte |
|----------|-----------|-------|
| **Nível Hospitalar** | I, II ou III | Dataset `caracterizacao-das-valencias-de-urgencia` |
| **Partos/Ano** | Total de partos nos últimos 12 meses | Dataset `partos-e-cesarianas` |
| **ATD** | Média de atendimentos diários na UOG nos últimos 3 meses | Dataset `atendimentos-por-tipo-de-urgencia-hospitalar-link` (campo `urgencia_obstetricia`) |

### Abreviaturas (conforme Portaria)

| Sigla | Significado |
|-------|-------------|
| **OG** | Especialista de Obstetrícia e Ginecologia |
| **INT** | Interno de Obstetrícia e Ginecologia |
| **INT 4-6.ºA** | Interno dos anos 4 a 6 de formação |
| **INT 0,5-6.ºA** | Interno a partir do 2.º semestre até ao 6.º ano |
| **INT 0,5-3.ºA** | Interno a partir do 2.º semestre até ao 3.º ano |
| **Prev** | Prevenção (contactável por telefone, ≤30 min para chegar ao bloco) |

### Regra de Segurança
> "A presença de um único OG em presença física na UOG/bloco de partos implica assegurar a disponibilidade de um médico de uma especialidade cirúrgica em presença física no hospital."

---

## Algoritmo de Cálculo — Anexo I (Equipa Base)

### Passo 1: Determinar Escalão de Partos/Ano

```javascript
function getPartosEscalao(nivel, partosAno) {
  if (nivel === 'I') {
    if (partosAno < 1200) return 'LOW';       // < 3,4/dia
    if (partosAno <= 2200) return 'MEDIUM';    // 3,4-6,2/dia
    return 'HIGH';                              // > 6,2/dia
  }
  if (nivel === 'II' || nivel === 'III') {
    if (partosAno < 1500) return 'LOW';        // < 4,2/dia
    if (partosAno <= 2500) return 'MEDIUM';    // 4,2-7,0/dia
    return 'HIGH';                              // > 7,0/dia (2500-3500)
  }
}
```

### Passo 2: Determinar Equipa Base por ATD

A tabela seguinte deve ser implementada como um mapa de lookup. Cada entrada retorna a composição mínima e alternativas.

#### Hospitais de Nível I

```javascript
const ANEXO_I_NIVEL_I = {
  LOW: { // < 1200 partos/ano
    thresholds: [
      { atd_max: 19, team: { og: 1, og_prev: 1, int: 0 } },
      { atd_min: 20, team: { og: 2, og_prev: 0, int: 0 },
        alternatives: [{ og: 1, int_4_6: 1 }] }
    ]
  },
  MEDIUM: { // 1200-2200 partos/ano
    thresholds: [
      { atd_max: 34, team: { og: 2, og_prev: 0 },
        alternatives: [{ og: 1, int_4_6: 1 }] },
      { atd_min: 35, atd_max: 41, team: { og: 2, og_prev: 1 },
        alternatives: [{ og: 1, int_4_6: 1, og_prev: 1 }] },
      { atd_min: 42, team: { og: 3 },
        alternatives: [
          { og: 2, int_half_6: 1 },
          { og: 1, int_4_6: 1, int_half_6: 1 }
        ] }
    ]
  },
  HIGH: { // > 2200 partos/ano
    thresholds: [
      { atd_max: 37, team: { og: 2, og_prev: 1 },
        alternatives: [{ og: 1, int_4_6: 1, og_prev: 1 }] },
      { atd_min: 38, atd_max: 47, team: { og: 3 },
        alternatives: [
          { og: 2, int_half_6: 1 },
          { og: 1, int_4_6: 1, int_half_6: 1 }
        ] },
      { atd_min: 48, team: { og: 4 },
        alternatives: [
          { og: 3, int_half_6: 1 },
          { og: 2, int_4_6: 1, int_half_6: 1 }
        ] }
    ]
  }
};
```

#### Hospitais de Nível II e III

```javascript
const ANEXO_I_NIVEL_II_III = {
  LOW: { // < 1500 partos/ano
    thresholds: [
      { atd_max: 34, team: { og: 2 },
        alternatives: [{ og: 1, int_4_6: 1 }] },
      { atd_min: 35, team: { og: 2, og_prev: 1 },
        alternatives: [{ og: 1, int_4_6: 1, og_prev: 1 }] }
    ]
  },
  MEDIUM: { // 1500-2500 partos/ano
    thresholds: [
      { atd_max: 37, team: { og: 2, og_prev: 1 },
        alternatives: [{ og: 1, int_4_6: 1, og_prev: 1 }] },
      { atd_min: 38, atd_max: 47, team: { og: 3 },
        alternatives: [
          { og: 2, int_half_6: 1 },
          { og: 1, int_4_6: 1, int_half_6: 1 }
        ] },
      { atd_min: 48, team: { og: 4 },
        alternatives: [
          { og: 3, int_half_6: 1 },
          { og: 2, int_4_6: 1, int_half_6: 1 }
        ] }
    ]
  },
  HIGH: { // 2500-3500 partos/ano
    thresholds: [
      { atd_max: 40, team: { og: 3 },
        alternatives: [
          { og: 2, int_half_6: 1 },
          { og: 1, int_4_6: 1, int_half_6: 1 }
        ] },
      { atd_min: 41, atd_max: 58, team: { og: 4 },
        alternatives: [
          { og: 3, int_half_6: 1 },
          { og: 2, int_4_6: 1, int_half_6: 1 }
        ] },
      { atd_min: 59, team: { og: 5 },
        alternatives: [
          { og: 4, int_half_6: 1 },
          { og: 3, int_half_6: 2 },
          { og: 2, int_4_6: 1, int_half_6: 2 }
        ] }
    ]
  }
};
```

---

## Algoritmo de Cálculo — Anexo II (Níveis de Contingência)

Os níveis de contingência são acionados quando a equipa disponível é inferior à equipa base do Anexo I. Cada nível tem implicações operacionais:

```javascript
const CONTINGENCY_LEVELS = {
  '1A': {
    label: 'Urgência aberta, bloco com lotação reduzida a 50%',
    urgencia: 'ABERTA',
    bloco: 'LOTACAO_50',
    color: '#FFA500' // orange
  },
  '1B': {
    label: 'Urgência aberta, bloco muito condicionado (apenas CODU + chefe equipa)',
    urgencia: 'ABERTA',
    bloco: 'MUITO_CONDICIONADO',
    color: '#FF6347' // tomato
  },
  '1C': {
    label: 'Urgência aberta, bloco encerrado para exterior (transferência parturientes)',
    urgencia: 'ABERTA',
    bloco: 'ENCERRADO_EXTERIOR',
    color: '#DC143C' // crimson
  },
  '2': {
    label: 'Urgência encerrada (apenas 1 OG disponível)',
    urgencia: 'ENCERRADA',
    bloco: 'ENCERRADO',
    color: '#8B0000' // darkred
  },
  '3': {
    label: 'Urgência encerrada (0 OG disponíveis)',
    urgencia: 'ENCERRADA',
    bloco: 'ENCERRADO',
    color: '#000000' // black
  }
};
```

O Anexo II especifica, para cada nível de contingência, qual a equipa mínima em função do ATD. A tabela é substancialmente mais detalhada que o Anexo I. A implementação deve seguir a mesma estrutura de thresholds mas com escalas ATD deslocadas para cima (refletindo menor capacidade).

### Lógica de Determinação do Nível

```javascript
function determineContingencyLevel(nivel, partosEscalao, atd, availableTeam) {
  const baseTeam = getBaseTeam(nivel, partosEscalao, atd); // Anexo I
  
  if (meetsRequirement(availableTeam, baseTeam)) {
    return 'NORMAL'; // Sem contingência
  }
  
  // Testar cada nível de contingência (do menos ao mais grave)
  for (const level of ['1A', '1B', '1C', '2', '3']) {
    const contingencyTeam = getContingencyTeam(nivel, partosEscalao, atd, level);
    if (meetsRequirement(availableTeam, contingencyTeam)) {
      return level;
    }
  }
  
  return '3'; // Pior cenário
}
```

---

## Cálculo do ATD — Implementação

```javascript
/**
 * Calcula o ATD (Média de Atendimentos Diários) nos últimos 3 meses.
 * Conforme Anexo II: "ATD = Média de atendimentos diários na urgência
 * de obstetrícia e ginecologia nos 3 meses anteriores."
 * 
 * @param {Array} monthlyData - Array de { tempo: 'YYYY-MM', urgencia_obstetricia: Number }
 * @returns {number} ATD arredondado à unidade
 */
function calculateATD(monthlyData) {
  // Obter os 3 meses mais recentes
  const sorted = monthlyData.sort((a, b) => b.tempo.localeCompare(a.tempo));
  const last3 = sorted.slice(0, 3);
  
  let totalAtendimentos = 0;
  let totalDias = 0;
  
  for (const month of last3) {
    const [year, mon] = month.tempo.split('-').map(Number);
    const daysInMonth = new Date(year, mon, 0).getDate();
    totalAtendimentos += month.urgencia_obstetricia;
    totalDias += daysInMonth;
  }
  
  return Math.round(totalAtendimentos / totalDias);
}
```

---

## Regras de Negócio Adicionais (Art. 6.º)

1. **Exceções à pré-triagem:** Perda de consciência, convulsões, dificuldade respiratória, hemorragia abundante, traumatismo grave, dor muito intensa → acesso direto.
2. **Triagem verde/azul sem avaliação médica:** Utente orientada para consulta aberta hospitalar, CSP ou autocuidados. EEESMO encerra episódio.
3. **Agendamento máximo 1 dia útil** para consultas abertas (Art. 6.º, n.º 5).
4. **Cascata de fallback** (Art. 9.º, n.º 2): Se CSP sem capacidade → consulta aberta hospitalar; se consulta aberta sem capacidade → urgência de OG.

---

## Validação

O motor de cálculo deve ser testável com cenários conhecidos. Exemplos:

| Hospital | Nível | Partos/Ano | ATD | Equipa Esperada (Anexo I) |
|----------|-------|-----------|-----|--------------------------|
| Hospital A | I | 800 | 15 | 1 OG + 1 OG Prev |
| Hospital B | I | 1500 | 38 | 2 OG + 1 OG Prev |
| Hospital C | II | 2000 | 45 | 3 OG |
| Hospital D | III | 3000 | 55 | 4 OG |
| Hospital E | III | 3200 | 62 | 5 OG |
