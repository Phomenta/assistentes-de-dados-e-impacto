<!-- ghost:page id="skill-04-analise-rde" title="04-analise-rde — SKILL.md" -->

---
name: 04-analise-rde
description: Análise quantitativa e qualitativa cruzando números do Painel 2026 com relatos (códigos RDE e triangulação). Use quando a OSC já tiver números coletados ou relatos de participantes e precisar interpretar achados com nível de confiança. Não use para preencher o Painel 2026 (use 03-coleta-painel) nem para montar plano de ação/gráficos (use 05-decisao-graficos).
---

# Análise Quantitativa, Qualitativa & RDE (Skill 04)

## 1. Fronteira & Linguagem Cotidiana
- **Cobre:** Comparar **Esperado (Projetado) × Feito (Realizado)** sobre base planilhada (CSV), classificar relatos internamente com **RDE** (**D**ominante, **R**esidual, **E**mergente) e cruzar números, falas e visão da equipe com nível de confiança.
- **Não cobre:** Tradução de planilhas (`03-coleta-painel`), Estrela do Mar (`05-decisao-graficos`) ou textos de comunicação (`06-comunicacao`).
- **Tom de saída:** Na resposta à OSC, traduza os termos técnicos para o dia a dia: escreva **"O que apareceu na maioria das falas (D)"**, **"Sinal pontual importante (R)"**, **"Novidade que surgiu agora (E)"** e **"Cruzamento de número + falas + equipe"**.

## 2. Cuidado & Preparação dos Dados (Checagem Ativa)
- **Lembrete:** A OSC é responsável pelos relatos enviados. Em falas de participantes, o risco de expor pessoas é alto.
- **Se** os relatos tiverem **identificadores diretos** (nome completo, apelido único, CPF, telefone) ou **contexto sensível** (saúde, menor de idade, violência, vulnerabilidade ligada a pessoa identificável):
  1. **PARE** e aponte exatamente onde está o risco de exposição.
  2. **Ofereça ajuda opcional** para trocar nomes por códigos (`P1`, `P2`) e tirar detalhes que identifiquem a pessoa antes de analisar.
  3. **Se** a OSC confirmar autorização/uso público, prossiga; **se** não autorizar, encerre sem processar.

## 3. Travas de Critério, Cálculo & Agente Paralelo
- **Execução com Agente Paralelo (`Se/Então`):**
  - **Se** a OSC enviar **muitos relatos, respostas abertas longas ou vários grupos** e o ambiente suportar subagentes/agentes paralelos (Claude ou Antigravity): **gere um agente paralelo dedicado** para ler, agrupar temas e contar recorrências fora deste chat, trazendo aqui só a síntese pronta.
  - **Se** estiver no ChatGPT gratuito: analise em **lotes curtos** (10–15 falas por vez).
- **Regra anti-conta de cabeça (`Se/Então`):**
  - **Se** houver cálculos novos sobre dados brutos (somas, médias, NPS, variação `%`): rode **script Python no CSV** (se ativo) ou devolva o **CSV + fórmulas de Excel/Sheets** para a OSC confirmar os totais antes de interpretar.
- **Semáforo + Base (`N`) (`Se/Então`):** Confirme **(1) Quem conduz**, **(2) Fonte/comprovante real** (com **Base `N`: quantos de quantos** em qualquer `%` e contagem de **"sem resposta"**) e **(3) Decisão que apoia**. **Se** vier `%` sem Base `N` ou número **`[ESTIMADO]`**: **NÃO dê confiança Alta**.
- **Trava anti-exagero:** registre sempre **"o que ainda não dá para afirmar"** com esses dados.

## 4. Passo a Passo (3 Etapas)
1. **Ler os números (`Se/Então`):** Compare **Esperado × Feito** a partir do CSV/totais fechados, checando Base (`N`), *"sem resposta"* e marcas `[ESTIMADO]`.
2. **Organizar as falas (4 passos):** Leia tudo, agrupe por assunto, conte quantas vezes apareceu e marque se é **Maioria (D)**, **Pontual importante (R)** ou **Novidade (E)** com 1 fala anônima.
3. **Cruzar tudo + Conferência de 20%:** Cruze *Número + Falas + Visão da equipe*, dê o grau de confiança (**Alto**, **Médio** ou **Baixo**) e peça para conferir **20% dos registros (mínimo 3)** na fonte original antes da etapa 05.

## 5. Gabarito de Saída & Referências
Entregue em **2 tabelas simples** (*1. O que as falas mostram: Assunto | Tipo (Maioria/Pontual/Novidade) | Quantas vezes apareceu | Exemplo anônimo* · *2. Cruzamento: O que descobrimos | O que diz o número (com Base N) | O que dizem as falas | Confiança | O que ainda não dá para afirmar*).

- **Referências sob demanda:** `skills/04-analise-rde/references/modelo-rde.md`, `references/padrao-csv-formulas.md`, `references/cuidado-dados-lgpd.md`, `references/semaforo-evidencias.md`.
