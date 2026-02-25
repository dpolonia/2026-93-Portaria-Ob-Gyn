# 10 — Setup do Claude Code e Comando Inicial de Desenvolvimento

## Objetivo

Este documento descreve, passo a passo, como instalar e configurar o Claude Code, preparar o repositório GitHub `dpolonia/2026-93-Portaria-Ob-Gyn`, e lançar o comando inicial que desencadeia o desenvolvimento completo do UOG Dashboard.

---

## 1. Pré-requisitos

Antes de instalar o Claude Code, é necessário garantir que o ambiente local cumpre os seguintes requisitos:

| Requisito | Versão mínima | Verificação |
|-----------|--------------|-------------|
| Sistema operativo | macOS, Linux, ou Windows (com Git Bash ou WSL) | — |
| Git | 2.x | `git --version` |
| Node.js (opcional, apenas para método npm) | 18+ | `node --version` |
| Conta Anthropic | Claude Pro, Max, ou API com billing activo | console.anthropic.com |
| Conta GitHub | Com acesso ao repositório | `gh auth status` |

**Nota:** O método de instalação nativo (recomendado) **não requer Node.js**. Apenas o método npm legado requer Node.js 18+.

---

## 2. Instalação do Claude Code

### Método Recomendado: Instalador Nativo (sem dependências)

O instalador nativo é o método oficialmente recomendado pela Anthropic. Produz um executável auto-contido, sem dependências externas, com atualizações automáticas integradas.

**macOS / Linux:**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Após a instalação, recarregar o shell:

```bash
source ~/.bashrc    # Linux (bash)
source ~/.zshrc     # macOS (zsh)
```

**Windows (PowerShell):**

```powershell
irm https://claude.ai/install.ps1 | iex
```

Requer Git for Windows instalado. Alternativamente, usar WSL:

```bash
# PowerShell como Administrador (apenas uma vez)
wsl --install -d Ubuntu

# Dentro do terminal Ubuntu
curl -fsSL https://claude.ai/install.sh | bash
```

**macOS (Homebrew):**

```bash
brew install claude-code
```

**Verificação:**

```bash
claude --version
claude doctor        # Diagnóstico automático de problemas
```

### Método Alternativo: npm (legado, mantido para compatibilidade)

```bash
# NUNCA usar sudo
npm install -g @anthropic-ai/claude-code
claude --version
```

Se houver erros de permissão:

```bash
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
npm install -g @anthropic-ai/claude-code
```

**Referência oficial:** https://docs.claude.com/en/docs/claude-code/overview

---

## 3. Autenticação

Na primeira execução, o Claude Code solicita autenticação. Existem duas vias:

### Via A: Subscrição Claude Pro/Max (recomendada para uso individual)

Ao correr `claude` pela primeira vez, selecionar "Log in with Claude.ai account". O browser abrirá automaticamente para completar o OAuth. A subscrição Pro/Max já inclui acesso ao Claude Code sem custos adicionais de API.

### Via B: API Key (para uso programático ou empresarial)

1. Aceder a https://console.anthropic.com
2. Criar API Key em "API Keys"
3. Configurar:

```bash
# Opção 1: Variável de ambiente
export ANTHROPIC_API_KEY="sk-ant-..."

# Opção 2: Ficheiro de configuração permanente
# Editar ~/.claude/settings.json
{
  "env": {
    "ANTHROPIC_API_KEY": "sk-ant-..."
  }
}
```

**Verificação:**

```bash
cd /tmp && claude --print "Olá, confirma que estás funcional."
```

---

## 4. Configuração do GitHub

### 4.1 Instalar o GitHub CLI (se ainda não instalado)

```bash
# macOS
brew install gh

# Linux (Ubuntu/Debian)
sudo apt install gh

# Windows
winget install GitHub.cli
```

### 4.2 Autenticar

```bash
gh auth login
# Selecionar: GitHub.com → HTTPS → Login with a web browser
```

### 4.3 Clonar o repositório

```bash
cd ~/projects    # ou o diretório de preferência
git clone https://github.com/dpolonia/2026-93-Portaria-Ob-Gyn.git
cd 2026-93-Portaria-Ob-Gyn
```

---

## 5. Preparação do Repositório

### 5.1 Estrutura de diretórios

Após clonar o repositório (que está vazio), criar a estrutura base:

```bash
mkdir -p docs src/{api,engine,components,hooks,data,utils} functions config tests
```

### 5.2 Copiar a documentação

Os 10 ficheiros `.md` gerados neste projeto Claude.ai devem ser colocados no repositório. Após os descarregar:

```bash
# Copiar README.md para a raiz
cp ~/Downloads/uog-dashboard/README.md .

# Copiar os 9 docs para docs/
cp ~/Downloads/uog-dashboard/docs/*.md docs/

# Copiar este ficheiro também
cp ~/Downloads/10-CLAUDE-CODE-SETUP.md docs/
```

### 5.3 Criar o ficheiro `.gitignore`

```bash
cat > .gitignore << 'EOF'
node_modules/
.env
.env.local
.env.production
build/
dist/
*.log
.DS_Store
.claude/
*.api_key
EOF
```

### 5.4 Criar o ficheiro `CLAUDE.md` (instrução persistente para o Claude Code)

O ficheiro `CLAUDE.md` na raiz do repositório é lido automaticamente pelo Claude Code no início de cada sessão. Deve conter as instruções operacionais essenciais e apontar para a documentação completa.

```bash
cat > CLAUDE.md << 'CLAUDEMD'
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
CLAUDEMD
```

### 5.5 Primeiro commit

```bash
git add .
git commit -m "docs: add system architecture and development guides for UOG Dashboard"
git push origin main
```

---

## 6. Lançar o Claude Code

### 6.1 Iniciar sessão

```bash
cd ~/projects/2026-93-Portaria-Ob-Gyn
claude
```

O Claude Code irá:
1. Detetar e ler automaticamente o `CLAUDE.md` na raiz
2. Reconhecer o repositório Git
3. Ter acesso a todos os ficheiros em `docs/`

### 6.2 Configuração opcional de modelo

Para garantir que o Claude Code utiliza o modelo mais avançado:

```bash
# Dentro de uma sessão Claude Code
/config
# Selecionar o modelo preferido (e.g., claude-sonnet-4-5-20250929)
```

Ou via ficheiro de configuração:

```bash
# ~/.claude/settings.json
{
  "model": "claude-sonnet-4-5-20250929",
  "autoUpdatesChannel": "latest"
}
```

---

## 7. Comando Inicial de Desenvolvimento

Após iniciar o Claude Code dentro do diretório do repositório, colar o seguinte prompt que desencadeia todo o pipeline de desenvolvimento:

---

### PROMPT INICIAL (copiar integralmente)

```
Lê o ficheiro CLAUDE.md na raiz do projeto e todos os ficheiros .md na pasta docs/,
pela ordem indicada no CLAUDE.md. Estes documentos contêm a especificação completa
do sistema que vais implementar: um dashboard React para análise e planeamento de
pessoal das urgências de obstetrícia e ginecologia (UOG) do SNS português, baseado
na Portaria n.º 93/2026/1.

Começa pela FASE 0 (Descoberta de Dados):

1. Faz chamadas curl à API do Portal da Transparência do SNS para inspecionar os
   schemas reais destes datasets:
   - partos-e-cesarianas
   - atendimentos-por-tipo-de-urgencia-hospitalar-link
   - evolucao-mensal-linha-sns-gravida
   - atividade-operacional-do-sns-24
   - existencias-de-medicos-especialistas-e-previsao-de-aposentacoes
   - caracterizacao-das-valencias-de-urgencia

2. Regista os nomes exatos dos campos retornados, os meses mais recentes disponíveis,
   e os nomes únicos de instituições que têm urgência obstétrica.

3. Cria um ficheiro src/data/api-schema-discovery.json com os resultados desta
   descoberta.

4. Após completar a Fase 0, avança para a FASE 1: implementa o motor de cálculo
   da Portaria (Anexos I e II) em src/engine/, seguindo a especificação em
   docs/03-PORTARIA-ENGINE.md. Cria testes unitários em tests/ para validar os
   cenários documentados.

5. Faz commit de cada fase concluída com mensagens descritivas.

Confirma que leste toda a documentação e apresenta um resumo do plano antes de
começar a executar.
```

---

## 8. Fluxo de Trabalho Subsequente

Após o prompt inicial, o desenvolvimento prossegue fase a fase. Em sessões seguintes do Claude Code, pode retomar-se o trabalho com prompts como:

**Retomar onde parou:**
```
Lê o CLAUDE.md e o estado atual do repositório. Em que fase estamos?
Identifica o que já foi implementado e o que falta, e continua o desenvolvimento.
```

**Avançar para fase específica:**
```
A Fase 1 (motor de cálculo) e a Fase 2 (API clients) estão completas.
Avança para a Fase 3: implementa o dashboard base (Módulo 1 — Situação Atual)
conforme docs/07-DASHBOARD-MODULES.md.
```

**Integrar API key:**
```
Aqui está a minha Google Maps API Key: [KEY].
Integra-a no componente HospitalMap.jsx conforme docs/05-GOOGLE-MAPS-API.md.
```

**Fazer deploy:**
```
O dashboard está funcional. Prepara o deploy para Firebase Hosting
conforme docs/08-DEPLOYMENT.md, opção B.
```

---

## 9. Comandos Úteis do Claude Code

| Comando | Descrição |
|---------|-----------|
| `/help` | Lista de comandos disponíveis |
| `/clear` | Limpar conversa (manter contexto do CLAUDE.md) |
| `/config` | Configurações (modelo, auto-update, etc.) |
| `/bug` | Reportar bug à Anthropic |
| `/exit` | Sair da sessão |
| `claude --print "prompt"` | Execução one-shot sem sessão interativa |
| `claude doctor` | Diagnóstico automático de problemas |
| `claude update` | Atualizar para a versão mais recente |

---

## 10. Resolução de Problemas Comuns

**"command not found" após instalação:**
```bash
# Recarregar o shell
source ~/.bashrc  # ou ~/.zshrc
# Verificar PATH
which claude
```

**Erros de permissão (npm):**
```bash
# Nunca usar sudo com npm install -g
# Reconfigurar diretório npm
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

**Autenticação expirada:**
```bash
# Re-autenticar
claude
# Selecionar "Log in" novamente
```

**Claude Code não lê o CLAUDE.md:**
```bash
# Confirmar que está na raiz do projeto
pwd
ls CLAUDE.md
# O ficheiro deve estar exatamente na raiz, com o nome CLAUDE.md (case-sensitive)
```

**API do Transparência não responde:**
```bash
# Testar manualmente
curl -s "https://transparencia.sns.gov.pt/api/explore/v2.1/catalog/datasets?limit=1" | head -c 200
# Se falhar, usar mock data conforme docs/09-DEVELOPMENT-GUIDE.md
```

---

## Referências

- Claude Code — Documentação oficial: https://docs.claude.com/en/docs/claude-code/overview
- Claude Code — Setup avançado: https://code.claude.com/docs/en/setup
- Claude Code — npm: https://www.npmjs.com/package/@anthropic-ai/claude-code
- Claude Code — GitHub: https://github.com/anthropics/claude-code
- Repositório do projeto: https://github.com/dpolonia/2026-93-Portaria-Ob-Gyn
