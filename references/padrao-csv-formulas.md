<!-- ghost:page id="padrao-csv-formulas" title="Padrão de Dados Planilhados (CSV), Fórmulas & Scripts" -->

# Padrão de Dados Planilhados (CSV), Fórmulas & Scripts (Reforça 5.0)

> **Regra de ouro:** **IA não faz conta de cabeça.** Todo número, gráfico e apresentação precisa sair de **dados planilhados (CSV)** + **fórmula de planilha** ou **script de cálculo**.

---

## 1. Formato Padrão do CSV Limpo (Entrada & Saída — Skill 03)

Sempre que a OSC enviar textos soltos, listas ou tabelas bagunçadas (já anonimizadas), converta primeiro para este **CSV padrão** (separador `;`, 1 linha por indicador/período):

```csv
projeto;aba_painel;indicador;periodo;projetado;numerador;base_N;sem_resposta;realizado;status_dado;fonte_comprovante
Oficina Solar;Energia;Taxa de frequencia;1_tri;80%;160;200;0;80%;REAL;Lista presenca pasta Drive
Oficina Solar;Energia;Trabalho ou emprego;pos_6m;15;8;20;4;8;REAL;Planilha egressos link X
```

- **Colunas obrigatórias:** `numerador`, `base_N` (quantos de quantos), `sem_resposta` e `status_dado` (`REAL` ou `[ESTIMADO]`).
- **Regra de guarda:** nunca coloque nomes, CPFs ou telefones dentro do CSV compartilhado com a IA.

---

## 2. Fórmulas Universais (Excel e Planilhas Google)

Para que **informações extras e comparações** sejam calculadas pela planilha (nunca pela IA), entregue a fórmula pronta junto ao CSV:

| Cálculo | Fórmula Universal (Excel / Google Sheets) |
| :--- | :--- |
| **Percentual com Base `N`** | `=SE(Base_N>0; Numerador/Base_N; "N/A")` *(formatar como `%`)* |
| **Taxa de alcance (Realizado vs. Projetado)** | `=SE(Projetado>0; Realizado/Projetado; "N/A")` |
| **Soma por projeto/aba** | `=SOMASES(Coluna_Valor; Coluna_Projeto; "Nome do Projeto")` |
| **Contagem de relatos RDE (`D`, `R`, `E`)** | `=CONT.SE(Coluna_Codigo; "D")` |
| **NPS (Satisfação)** | `=(CONT.SE(Notas;">=9")-CONT.SE(Notas;"<=6"))/CONT.NUM(Notas)*100` |

*(No Google Sheets/Excel em inglês, use `IF`, `SUMIFS`, `COUNTIF`, `COUNT`.)*

---

## 3. Regra `Se / Então` de Cálculo & Apresentação (Skills 04, 05 e 06)

1. **Se o ambiente tiver Python / Análise de Dados ativo** (Claude, Antigravity ou ChatGPT com interpretador):
   - Carregue o CSV, execute **script Python determinístico** para somas, percentuais, `Base_N` e variações, e mostre os totais calculados antes de interpretar.
2. **Se o ambiente NÃO tiver Python ativo** (ex.: ChatGPT gratuito sem execução de código):
   - **Proibido estimar ou somar "de cabeça".** Entregue o **CSV + tabela com as fórmulas** para a OSC rodar no Excel/Sheets e peça os valores resultantes antes de avançar.
3. **Para gráficos (Skill 05) e apresentações/relatórios (Skill 06):**
   - Só gere gráfico (`Mermaid` / `QuickChart`) ou roteiro de apresentação/slides **depois** que os números estiverem fechados no CSV/fórmula — citando explicitamente a coluna/célula de origem.
