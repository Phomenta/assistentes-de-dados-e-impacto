<!-- ghost:page id="cuidado-dados-lgpd" title="Cuidado & Preparação dos Dados (LGPD)" -->

# Guia de Cuidado & Preparação dos Dados (LGPD para OSCs)

> **Regra de ouro:** A organização é responsável pelos dados que compartilha. A IA apoia na identificação de riscos e na anonimização **quando você pedir**, sem bloqueios arbitrários.

---

## 1. Sensibilização Rápida (Antes de Colar Dados)

- **Prefira números consolidados:** totais do mês, percentuais e contagens por turma/projeto em vez de listas nominais.
- **Nunca cole sem necessidade:** planilhas com CPF, RG, telefone, e-mail ou endereço de beneficiários.
- **Em relatos qualitativos (RDE):** troque nomes reais por códigos simples (ex.: `Participante A`, `Família 03`) antes de enviar.

---

## 2. Os 2 Níveis de Alerta na Conversa (Skills 03 e 04)

Sempre que você enviar textos, planilhas ou relatos, a IA verifica dois níveis de exposição:

| Nível | O que é | Exemplos práticos | O que a IA faz |
| :--- | :--- | :--- | :--- |
| **1. Identificador Direto** | Dado que aponta diretamente quem é a pessoa. | Nome completo, CPF, RG, telefone, e-mail, endereço, matrícula nominal. | Aponta exatamente o trecho encontrado e pergunta se você quer anonimizar antes de analisar. |
| **2. Contexto Sensível** | Dado protegido pela LGPD ou de alta vulnerabilidade. | Saúde/diagnóstico, menor de idade, violência, raça/etnia, religião, situação socioeconômica ligada a pessoa identificável. | Alerta sobre o risco de exposição e sugere mascarar o vínculo com a pessoa. |

---

## 3. Fluxo de Decisão da OSC (Sem Bloqueio Arbitrário)

1. **IA alerta:** *"Identifiquei [tipo de dado] no trecho X. Quer que eu substitua por códigos (`P1`, `P2`...) antes de analisar, ou você confirma que o dado já é público/autorizado?"*
2. **Você decide:**
   - **Opção A — Anonimizar com apoio da IA:** A IA gera a versão mascarada e segue a análise só sobre a versão segura.
   - **Opção B — Confirmar autorização / dado público:** A IA registra sua confirmação e segue normalmente.
   - **Opção C — Não autorizar / encerrar:** A IA interrompe o processamento sem gerar saída com aqueles dados.

---

## 4. Boas Práticas de Guarda na OSC (Fora da IA)

- **Painel de Indicadores 2026:** guarde apenas os **números agregados** (Projetado vs. Realizado). Listas de presença e fichas nominais ficam na pasta restrita da OSC, nunca no painel compartilhado.
- **Consentimento:** em pesquisas e relatos de impacto, registre em 1 frase no formulário se a pessoa autorizou o uso anônimo do depoimento para prestação de contas.
- **Histórico da IA:** se colou dado sensível por engano no ChatGPT/Claude gratuito, apague a conversa após concluir ou desative o treinamento de modelo nas configurações da conta.
