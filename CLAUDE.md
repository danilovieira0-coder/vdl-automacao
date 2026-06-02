# VDL Automação — TOTVS Conferências

Repositório de automação para processamento de conferências comerciais TOTVS VDL.

## Skills disponíveis

| Comando | Descrição |
|---|---|
| `/processar-conferencias-vdl` | Fluxo completo: lê novos arquivos no Google Drive, pesquisa CNPJ + web, gera dossiê, one-page e resumo Telegram |
| `/dossie-comercial` | Gera dossiê comercial HTML (12 seções, paleta TOTVS) para uma empresa |
| `/one-page-reuniao-comercial` | Gera one-page A4 paisagem com SPIN Selling para reunião |

## Como executar

Basta invocar a skill principal em qualquer sessão conectada a este repositório:

```
/processar-conferencias-vdl
```

O fluxo roda de forma autônoma, sem pedir confirmações, e entrega um resumo ao final.

## Integrações necessárias (MCP Servers)

- **Google Drive** — leitura dos arquivos `.txt` e gravação dos HTMLs gerados
- **Apify** — consulta CNPJ (viralanalyzer/cnpj-enricher) e buscas web (apify/rag-web-browser)

## Pasta de trabalho no Google Drive

- **Pasta:** Dossies Telegram
- **parentId:** `1uDVP8CMkzmdpZQLFCUlB4lmTImaLAXcj`
