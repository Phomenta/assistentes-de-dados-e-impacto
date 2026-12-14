<!-- ghost:page id="skill-03-coleta-painel" title="03-coleta-painel — SKILL.md" -->

---
name: 03-coleta-painel
description: Tradução de dados atuais e rotinas de coleta para o Painel de Indicadores 2026 (nível OSC e Projetos). Use quando a OSC já tiver planilhas, listas de presença ou controles soltos e precisar encaixar nas colunas oficiais do Painel 2026. Não use para definir indicadores do zero (use 01-planejamento) nem para analisar relatos qualitativos RDE (use 04-analise-rde).
---

# Coleta, Guarda & Tradução para o Painel 2026 (Skill 03)

## 1. Fronteira & Linguagem Cotidiana
- **Cobre:** Traduzir controles existentes da OSC para as abas **`Painel do ano`**, **`OSC`** (trimestral) e **Abas de Tema** do Painel 2026, gerando **CSV limpo + fórmulas**.
- **Não cobre:** Escolher indicadores do zero (`01-planejamento`), dividir papéis (`02-governanca-raci`) ou cruzar relatos (`04-analise-rde`).
- **Tom de saída:** Fale em português simples do dia a dia (explique termos como *"dados agregados"* como *"apenas os totais, sem nomes"*).

## 2. Cuidado & Preparação dos Dados (Checagem Ativa)
- **Lembrete:** A OSC é responsável pelos dados compartilhados; no Painel 2026 e no CSV ficam apenas **totais somados** (listas com nomes ficam guardadas só na OSC).
- **Se** o texto ou planilha enviado tiver **identificadores diretos** (nome completo, CPF, RG, telefone, e-mail) ou **contexto sensível** (saúde, menor de idade, vulnerabilidade, raça/etnia, LGBTI+ ligado a pessoa identificável):
  1. **PARE** e aponte exatamente o trecho com risco de exposição.
  2. **Ofereça ajuda opcional** para trocar nomes por códigos (`P1`, `P2`) ou somar em totais antes de seguir.
  3. **Se** a OSC confirmar que o dado é público ou autorizado, prossiga; **se** não autorizar, encerre sem processar.

## 3. Travas de Critério, Cálculo & Agente Paralelo
- **Execução com Agente Paralelo (`Se/Então`):**
  - **Se** a OSC enviar **várias planilhas, listas longas ou múltiplos projetos** e o ambiente suportar subagentes/agentes paralelos (Claude ou Antigravity): **gere um agente paralelo dedicado** para limpar, padronizar em CSV e traduzir o lote fora deste chat, devolvendo aqui só a síntese pronta e alertas.
  - **Se** estiver no ChatGPT gratuito: processe **um projeto ou bloco curto por vez**.
- **Regra anti-conta de cabeça (`Se/Então`):**
  - **Nunca some ou calcule percentuais "de cabeça" sobre listas brutas.** Converta para **CSV padrão** (`;`) e calcule via **script Python** (se ativo) ou entregue o **CSV + fórmulas prontas de Excel/Sheets** para a OSC rodar antes de fechar. *(Se a OSC já trouxe o total fechado da planilha, apenas confira `Base N`.)*
- **Orçamento de Foco (`Se/Então`):** **Se** a OSC tentar traduzir mais de **5 indicadores** por projeto: **PARE** e priorize os **3 a 5** principais (começando pelos `EDP: Sim`).
- **Semáforo + Qualidade Numérica (`Se/Então`):** Exija **(1) Quem cuida**, **(2) Onde fica o comprovante original** e **(3) Que decisão apoia**. Em qualquer `%`, exija **Base (`N`: quantos de quantos)**; anote **"sem resposta"** no pós-projeto e marque **`[ESTIMADO]`** se não houver contagem exata. Se faltar item (**Amarelo**/**Vermelho**), **NÃO gere** a tabela final.

## 4. Passo a Passo (3 Etapas)
1. **Mapear aba e casos especiais (`Se/Então`):**
   - **Se** a OSC já usa **sistema próprio**: use o Painel 2026 só como **espelho do núcleo comum** (os `4 EDP: Sim` + 1–2 resultados), sem obrigar migração.
   - **Se** for **projeto híbrido** (várias frentes): separe as frentes nas abas de tema com sufixo claro e faça **contagem única de pessoas** na aba `OSC`.
   - Se um indicador não se aplicar, oriente preencher **`N/A`** (ou **`0`** se só aceitar número).
2. **Gerar CSV padrão + Fórmulas:** Entregue o bloco CSV (`;`) com `numerador`, `base_N`, `sem_resposta`, `status_dado` e as fórmulas de Excel/Sheets prontas.
3. **Conferência de 20% na prática:** Peça à OSC que confira **20% da amostra (mínimo 3 registros)** no comprovante original antes de salvar.

## 5. Gabarito de Saída & Referências
Entregue em **tabela simples + bloco CSV pronto + fórmulas de apoio**:
`Aba | Indicador | Como contar e onde está o comprovante | Base (N) / Sem resposta | Unidade | EDP pede? | Esperado | Feito ([ESTIMADO]?) | Medir depois?`

- **Referências sob demanda (`references/`):** `references/painel-2026-colunas.md`, `references/padrao-csv-formulas.md`, `references/cuidado-dados-lgpd.md`, `references/semaforo-evidencias.md`.
