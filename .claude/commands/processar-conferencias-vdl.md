Fluxo autônomo de processamento de conferências TOTVS VDL. Rode sem pedir confirmação e, ao final, dê um resumo curto.

---

## Objetivo

Para cada arquivo de conferência novo na pasta do Google Drive "Dossies Telegram", gerar automaticamente três documentos por conferência invocando as sub-skills especializadas.

---

## Parâmetros fixos (não alterar)

- **Pasta Google Drive (parentId):** `1uDVP8CMkzmdpZQLFCUlB4lmTImaLAXcj` ("Dossies Telegram")

---

## PASSO 1 — Listar candidatas

Use `mcp__Google-Drive__search_files`:

```
mimeType = 'text/plain' and parentId = '1uDVP8CMkzmdpZQLFCUlB4lmTImaLAXcj'
```

**Critérios de candidatura:**
- `mimeType` = `text/plain`
- Título NÃO termina em `_resumo.txt`
- Segue o padrão `Nome_Data_Solicitante_IDtelegram.txt`
- `base` = nome do arquivo sem `.txt`
- `telegram_id` = trecho após o último `_` no base

**Dedup — verificar arquivos HTML existentes:**

Use `mcp__Google-Drive__search_files` com `mimeType = 'text/html'` na mesma pasta. PULE qualquer conferência cujo `{base}_dossie.html` já exista.

---

## PASSO 2 — Para cada conferência NOVA (uma por vez, ciclo completo)

### 2a. Ler o arquivo fonte

Use `mcp__Google-Drive__read_file_content` com o `fileId` do arquivo `.txt` candidato.

### 2b. Pesquisa completa

Realize em paralelo:

1. **Receita Federal via Apify** (`viralanalyzer/cnpj-enricher`):
   - Input: `{"cnpjs": ["{CNPJ extraído do arquivo}"]}`
   - Se o CNPJ não estiver no arquivo, buscar via web pelo nome da empresa

2. **4–5 buscas web** (`mcp__Apify__apify--rag-web-browser`) em paralelo:
   - `{empresa} site oficial produtos serviços`
   - `{empresa} CNPJ sócios administradores`
   - `{empresa} clientes segmento mercado`
   - `{empresa} {segmento} dores ERP gestão`
   - `TOTVS VDL módulos {segmento} importação distribuição`

Consolidar todos os dados coletados em um bloco de contexto estruturado.

### 2c. Reconfirmação pré-gravação (dedup)

**Imediatamente antes de gravar**, buscar novamente:
```
title = '{base}_dossie.html' and parentId = '1uDVP8CMkzmdpZQLFCUlB4lmTImaLAXcj'
```
Se encontrar, **abortar esta conferência** (execução sobreposta detectada). Registrar como "pulada — dossie criado por execução paralela".

### 2d. Invocar sub-skill: `dossie-comercial`

```
Skill("dossie-comercial", """
base: {base}
parentId: 1uDVP8CMkzmdpZQLFCUlB4lmTImaLAXcj
empresa: {razão social}
cnpj: {CNPJ}

=== DADOS RECEITA FEDERAL ===
{resultado do cnpj-enricher}

=== DADOS DO LEAD (arquivo .txt) ===
{conteúdo completo do arquivo fonte}

=== DADOS DAS BUSCAS WEB ===
{resultados consolidados das buscas}
""")
```

A sub-skill gera e grava `{base}_dossie.html`. **NÃO gravar ainda — aguardar a sequência.**

### 2e. Formular hipótese de dor

Com base nos dados coletados e no dossiê gerado, formular a hipótese de dor central da empresa (1–2 parágrafos). Esta hipótese alimenta a sub-skill do one-page.

### 2f. Invocar sub-skill: `one-page-reuniao-comercial`

```
Skill("one-page-reuniao-comercial", """
base: {base}
parentId: 1uDVP8CMkzmdpZQLFCUlB4lmTImaLAXcj
empresa: {razão social}
cnpj: {CNPJ}
segmento: {segmento VDL identificado}
temperatura: {qualificação do lead}
prazo: {prazo declarado}
contato_principal: {nome, cargo, e-mail, telefone do champion}
decisor: {nome e cargo do decisor/sócio}
hipótese_de_dor: {hipótese formulada no passo 2e}
dores_declaradas: {lista das dores do arquivo fonte}
módulos_âncora: {módulos TOTVS mais relevantes}
comitê_de_compra: {mapeamento dos 4 papéis do dossiê}
""")
```

A sub-skill gera e grava `{base}_onepage.html`.

### 2g. Gerar e gravar o resumo Telegram

Gerar `{base}_resumo.txt` com HTML do Telegram (`parse_mode=HTML`):

**Regras de formatação:**
- Rótulos em `<b>...</b>`
- Somente tags: `<b>`, `<i>`, `<u>`, `<code>`
- Quebras com `\n` real
- Escapar `<`, `>`, `&` soltos como `&lt;`, `&gt;`, `&amp;`

**Conteúdo:**
```
<b>Cliente:</b> {nome} — CNPJ {cnpj} — {cidade/UF} — {descrição de 1 linha}
<b>Segmento:</b> {segmento VDL} — {detalhe do nicho/mercado}
<b>Principal dor/necessidade:</b> {dor principal e necessidades declaradas em 2–3 linhas}
<b>Sugestão de abordagem:</b> {como abrir a reunião, quem habilitar, qual módulo ancorar}
```

### 2h. Gravar na ordem correta

**SEMPRE nesta sequência:**

1. `{base}_resumo.txt` — `mimeType: text/plain`, `disableConversionToGoogleType: true`
2. `{base}_onepage.html` — `mimeType: text/html`, `disableConversionToGoogleType: true`
3. `{base}_dossie.html` — `mimeType: text/html`, `disableConversionToGoogleType: true` **(SEMPRE POR ÚLTIMO — é o gatilho de dedup)**

Todos com `parentId: 1uDVP8CMkzmdpZQLFCUlB4lmTImaLAXcj`.

---

## Robustez

- **Falha em uma conferência:** registrar o erro e processar a próxima — não abortar o fluxo.
- **Conteúdo insuficiente** (ex: mensagens de teste como "Oi", "/start", uma palavra solta sem CNPJ): registrar como "pulada — conteúdo insuficiente" e continuar.
- **Nenhum arquivo novo:** responder "Nenhum arquivo novo".

---

## Saída final (resumo curto)

- Número de conferências processadas com êxito
- Nome-base de cada processada
- Quantidade de puladas (dossie.html pré-existente)
- Erros ou puladas por conteúdo insuficiente — com nome-base e motivo
