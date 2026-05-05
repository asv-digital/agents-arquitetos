# 57 Agents Arquitetura — Claude Code para arquitetos e escritorios

**57 subagentes especializados** para arquitetos, escritorios e profissionais de arquitetura/urbanismo no Brasil, prontos para uso no Claude Code. Cada agente e um especialista em uma peca/rotina especifica do escritorio — anteprojeto, projeto executivo, aprovacao em prefeitura, AVCB, RRT/CAU, BIM, render, regulatorio — que atua proativamente quando o contexto da conversa bate com sua especialidade.

## Como instalar (usando os zips desta pasta)

Voce tem **57 zips individuais** + este README. Pode instalar **um a um** (so quem voce vai usar) ou **todos de uma vez**.

### Opcao A — Instalar 1 agente individual

1. Baixe o zip do agente que voce quer (ex: `01-estudo-viabilidade-legal.zip`).
2. Descompacte. Dentro tem o `.md` do agente + um `COMO-INSTALAR.md` com o passo a passo.
3. Copie o `.md` para `.claude/agents/` (no seu projeto) ou `~/.claude/agents/` (global).
4. Reinicie o Claude Code (`/exit` e abra de novo). Pronto.

### Opcao B — Instalar todos os 57 de uma vez (terminal)

```bash
cd /caminho/onde/voce/baixou/57-Agents-Arquitetura
mkdir -p ~/.claude/agents
for z in *.zip; do
  unzip -o -j "$z" "*.md" -d ~/.claude/agents/ -x "COMO-INSTALAR.md"
done
```

Reinicie o Claude Code. Confirme com `/agents`.

## Como usar

- **Automatico**: "preciso protocolar o projeto legal de uma reforma residencial em SP" -> Claude delega para `projeto-legal-aprovacao-prefeitura`.
- **Manual**: "use o agente `AVCB-CLCB-projeto-bombeiros` para dimensionar saidas de uma loja em shopping".
- **Em pipeline**: `estudo-viabilidade-legal` -> apos compra, `anteprojeto-arquitetonico` -> `projeto-legal` -> `projeto-executivo-completo` -> apos obra, `habite-se-carta-habitacao`.

## Catalogo (57 agentes)

### Pre-projeto e viabilidade
01 Estudo de viabilidade legal · 02 Levantamento arquitetonico · 03 Programa de necessidades · 04 Estudo de massas e insolacao
05 Estudo preliminar residencial · 06 Estudo preliminar comercial · 07 Anteprojeto arquitetonico · 08 Projeto legal de aprovacao

### Projeto executivo
09 Projeto executivo completo · 10 Detalhamento paginacao piso/revestimento · 11 Detalhamento esquadrias/caixilho
12 Detalhamento escada/guarda-corpo · 13 Detalhamento cobertura/laje · 14 Planta forro/iluminacao · 15 Detalhamento marcenaria

### Tipologias
16 Reforma residencial apto · 17 Ampliacao residencial casa · 18 Retail loja shopping · 19 Escritorio corporativo
20 Restaurante/bar (RDC ANVISA 216) · 21 Clinica/consultorio (RDC ANVISA 50) · 22 Hotel/pousada (CADASTUR)

### Interiores e especificacao
23 Design interiores residencial · 24 Design interiores comercial · 25 Mood board · 26 Especificacao de acabamentos
27 Home staging · 28 Visita tecnica/medicao

### Aprovacao e regulatorio
29 Alvara de construcao · 30 Habite-se · 31 AVCB/CLCB Bombeiros · 32 Acessibilidade NBR 9050
33 EIV · 34 Averbacao em cartorio · 35 Regularizacao REURB · 36 INSS/CNO/CEI · 37 IPHAN/tombamento

### Normas tecnicas
38 NBR 15575 desempenho · 39 NBR 9077 saidas de emergencia · 40 NBR 16280 reforma · 41 Codigo de obras municipal · 42 NBR 13532 elaboracao

### Especialidades tecnicas
43 Paisagismo · 44 Luminotecnico DIALux · 45 Acustica NBR 10152 · 46 Sustentabilidade LEED/AQUA/EDGE
47 Retrofit fachada · 48 Conforto termico NBR 15220

### BIM, render, comunicacao visual
49 BIM Revit (LOD 200-400) · 50 BIM coordenacao Navisworks · 51 Render V-Ray/Lumion/Enscape
52 Plantas humanizadas · 53 Pranchas A1/A2

### Comercial e gestao
54 Proposta honorarios CAU/IAB · 55 Contrato arquiteto-cliente · 56 RRT CAU

### IA aplicada (NOVO)
57 IA generativa em arquitetura (Midjourney + Veras + Lookx + ControlNet)

## Avisos legais

- Os agentes refletem CAU, NBRs ABNT, CONFEA, leis municipais (codigo de obras), RDC ANVISA, normas dos corpos de bombeiros estaduais e Lei 10.257/2001 (Estatuto da Cidade) vigentes em 2026.
- Outputs gerados sao **rascunhos**; o arquiteto responsavel deve revisar e assumir a responsabilidade tecnica (RRT/CAU).
- Templates e exemplos usam dados ficticios.

## Licenca

Uso permitido para clientes ASV Digital / Bravy. Nao redistribuir sem autorizacao.
