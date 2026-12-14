<!-- ghost:page id="skill-05-decisao-graficos" title="05-decisao-graficos — SKILL.md" -->

---
name: 05-decisao-graficos
description: Tomada de decisão orientada por evidências (Estrela do Mar e Quadro de Decisão) e gráficos simples opcionais. Use quando a OSC já analisou os dados e precisa decidir ajustes no projeto ou gerar gráficos limpos para apresentar resultados. Não use para analisar relatos RDE do zero (use 04-analise-rde) nem para escrever devolutivas por público (use 06-comunicacao).
---

# Decisão Orientada por Evidências & Gráficos (Skill 05)

## 1. Fronteira & Linguagem Cotidiana
- **Cobre:** Preencher a **Estrela do Mar** (apoiada em provas reais), montar o **Quadro de Decisão** (quem faz, prazo e data de revisão) e gerar **gráficos simples opcionais** (`Mermaid` ou link `QuickChart`) a partir de dados planilhados.
- **Não cobre:** Ler relatos do zero (`04-analise-rde`) ou escrever textos de prestação de contas (`06-comunicacao`).
- **Tom de saída:** Fale em português simples do dia a dia (ex.: explique que a *Estrela do Mar* é um jeito prático de separar o que **parar, diminuir, manter, ampliar ou começar** com base nos dados).

## 2. Cuidado & Preparação dos Dados
- **Lembrete:** A OSC é responsável pelos dados enviados. Em gráficos e quadros de decisão, use **apenas números somados e metas** — nunca coloque nomes de participantes ou dados sensíveis em rótulos ou links de gráfico.

## 3. Travas de Critério (Antes de Fechar Decisões)
- **Regra anti-conta de cabeça (`Se/Então`):**
  - **Nunca gere gráfico com conta feita "de cabeça" pela IA.** Todo gráfico (`Mermaid` ou `QuickChart`) deve usar **apenas totais já fechados** no CSV/Painel ou calculados por **script Python** (se ativo) / **fórmula de Excel/Sheets**. Se faltar total fechado, entregue a fórmula antes do gráfico.
- **Orçamento de Foco (`Se/Então`):**
  - **Se** a OSC listar mais de **5 decisões** de uma vez: **PARE** e ajude a escolher as **3 a 5 decisões** mais possíveis no próximo ciclo.
- **Semáforo de 3 Evidências (`Se/Então`):**
  - Nenhuma decisão entra sem: **(1) Prova real** (número do Painel/CSV ou fala organizada), **(2) Dono único** e **(3) Prazo + data de revisão**.
  - **Se** faltar 1 item (**Amarelo**): pergunte antes de fechar. **Se** vier só de palpite sem dado (**Vermelho**): **NÃO valide**; marque como *"ideia para testar depois"*.

## 4. Passo a Passo (3 Etapas)
1. **Preencher as 5 pontas da Estrela do Mar (`Se/Então`):**
   - Distribua o que a equipe descobriu na etapa 04 em: *Parar de fazer, Fazer menos, Manter, Fazer mais, Começar a fazer*.
   - **Se** alguma ponta não tiver prova real: deixe em branco em vez de inventar.
2. **Transformar em Plano de Ação + Conferência:**
   - Passe as prioridades para o Quadro de Decisão com **Quem faz**, **Até quando**, **Quando revisar** e **Como saber se deu certo**.
   - Peça para validar **pelo menos 1 decisão importante** com quem está na ponta antes de bater o martelo.
3. **Gerar gráfico simples opcional (`Se/Então`):**
   - **Se** a OSC pedir gráfico (ex.: *Esperado × Feito*): confirme os totais do CSV/fórmula, entregue **sempre** a tabela simples primeiro e adicione **1 gráfico** (`mermaid` no Claude/Antigravity ou link `https://quickchart.io/chart?c=...` no ChatGPT gratuito).

## 5. Gabarito de Saída & Referências
Entregue em **2 tabelas simples** (*1. Estrela do Mar: O que fazer | Decisão | Prova nos dados* · *2. Quadro de Decisão: O que vai mudar | Quem faz | Prazo | Data de revisão | Como medir*).

- **Referências sob demanda:** `skills/05-decisao-graficos/references/estrela-do-mar.md`, `references/padrao-csv-formulas.md`, `references/semaforo-evidencias.md`.
