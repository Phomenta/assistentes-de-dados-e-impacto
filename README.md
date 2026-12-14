<!-- ghost:page id="main" title="README.md" -->

# Skills de M&A e Dados — Reforça 5.0

Kit aberto, gratuito, portável e universal de Monitoramento e Avaliação (M&A) e Dados para Organizações da Sociedade Civil (OSCs), desenvolvido no âmbito do **Reforça 5.0** (Instituto Phomenta / Instituto EDP) e ancorado no **Painel de Indicadores 2026**.

## Como usar (1 ação por ferramenta)

- **ChatGPT gratuito:** acesse o portal publicado (`index.html`), clique em **Copiar Skill pronta** no módulo desejado e cole (`Ctrl+V`) no chat — zero download ou anexo.
- **Claude ou Antigravity:** cole a URL do `llms.txt` na conversa ou baixe o pacote completo (`pacote-skills-reforca-5.0.zip`).

Consulte o guia completo para equipes em [manual-osc.md](./manual-osc.md).

## Estrutura do Pacote

```text
/
├── index.html                          # Portal 1-clique para OSCs (GitHub Pages)
├── llms.txt                            # Índice de leitura para Claude e Antigravity
├── manual-osc.md                       # Manual prático da OSC
├── references/                         # Regras compartilhadas (Painel 2026, LGPD, Semáforo)
├── skills/                             # Roteador (00) + 6 pilares de M&A (01 a 06)
└── .github/workflows/deploy-pages.yml  # Publicação automática + geração do .zip
```

## Pilares Cobertos

- **00 · Roteador de Entrada:** triagem de ambiente e direcionamento entre os 6 módulos.
- **01 · Planejamento & Foco:** corte de 3–5 indicadores (priorizando os 4 `EDP: Sim`) e resultado vs. impacto.
- **02 · Governança & RACI:** papéis claros de coleta, conferência e continuidade.
- **03 · Coleta & Painel 2026:** tradução de planilhas para as abas `Painel do ano`, `OSC` e `Tema`.
- **04 · Análise & RDE:** cruzamento quantitativo + qualitativo (Dominante, Residual, Emergente) e triangulação.
- **05 · Decisão & Gráficos:** Estrela do Mar, Quadro de Decisão e gráficos opcionais (`Mermaid` / `QuickChart`).
- **06 · Comunicação:** devolutivas para equipe, financiador (EDP) e comunidade.

## Publicação no GitHub Pages (Custo Zero)

1. Crie um repositório público no GitHub e suba todo o conteúdo desta pasta (incluindo `.github/`).
2. Em **Settings → Pages → Source**, selecione **GitHub Actions**.
3. Após o deploy gerar a URL pública, substitua `[URL_DO_PORTAL_GITHUB_PAGES]` em `manual-osc.md` pelo link final.
