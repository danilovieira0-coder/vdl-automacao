Gera o dossiê comercial completo em HTML para uma conferência TOTVS VDL. Recebe como argumento o contexto da empresa (conteúdo do arquivo .txt da conferência + dados já pesquisados). Rode sem pedir confirmação.

---

## Entrada esperada (via $ARGUMENTS)

O argumento deve conter, em texto livre ou estruturado:
- Razão social e CNPJ
- Dados da Receita Federal já coletados (situação, QSA, CNAEs, endereço, capital social, regime tributário)
- Dados do lead (Exact Spotter ou similar): contatos, mercado, dores declaradas, qualificação, prazo
- Resultados das buscas web (site, clientes, posicionamento, parceiros)
- Nome-base do arquivo de destino (`base`)
- parentId da pasta Google Drive de destino

Se qualquer dado estiver faltando, prossiga com o que houver — nunca invente números sem fonte.

---

## Output: `{base}_dossie.html`

HTML com paleta TOTVS:
- Navy: `#0D1B2A` (fundo header, seções, tabelas)
- Cyan: `#0077B6` (accent, botões, bordas de destaque)
- Fundo geral: `#F5F7FA`
- Texto principal: `#0D1B2A`

### 12 seções obrigatórias

**Seção 1 — Identificação & Resumo Executivo**
Cards com: Razão Social, Nome Fantasia, CNPJ, Situação RF, Data de Abertura, Natureza Jurídica, Endereço, Telefone/WhatsApp, Site/E-mail. KPIs rápidos (anos no mercado, colaboradores, faturamento estimado, capital social, nº sócios). Parágrafo de resumo executivo da empresa.

**Seção 2 — Perfil de Negócio**
Modelo de operação, segmento de atuação, tabela de CNAEs (principal + secundários), posicionamento no mercado.

**Seção 3 — Situação Cadastral e Fiscal**
Cards: situação RF, regime tributário, capital social, porte. Tabela de sanções (CEIS/CNEP/CEPIM). Relação com Governo Federal (contratos, valores recebidos se disponível). Alert de risco fiscal relevante ao segmento.

**Seção 4 — Quadro Societário e Governança**
Tabela com nome, qualificação, data de entrada e observação estratégica de cada sócio. Alert identificando o contato operacional conhecido.

**Seção 5 — Mercado e Posicionamento Competitivo**
Diferenciais competitivos, barreiras de entrada, posição no mercado, tendências do segmento que criam urgência para ERP.

**Seção 6 — Base de Clientes e Relacionamentos Estratégicos**
Tabela de perfis de clientes identificados com tipo, exemplos e implicação para o ERP. Alerts sobre características do ciclo comercial (ticket médio, prazo, processo de compra).

**Seção 7 — Portfólio de Produtos/Serviços e Parceiros**
Lista de produtos/serviços principais. Tags de parceiros/fabricantes. Implicações de cada linha de produto para módulos do ERP.

**Seção 8 — Processos e Tecnologia Atual (AS-IS)**
Alert vermelho de cenário (greenfield / sistema legado / múltiplos sistemas). Tabela: Área | Processo Atual | Risco (Alto/Médio/Baixo). Lista de riscos operacionais do modelo atual com severidade.

**Seção 9 — Dores e Necessidades Declaradas**
Grid de módulos solicitados explicitamente. Hierarquia de dores (Nível 1 = financeira/fiscal, Nível 2 = operacional, Nível 3 = estratégica). Grid de objetivos declarados ao pré-vendedor. Card de prazo desejado.

**Seção 10 — Comitê de Compra — 4 Papéis**
Grid 2×2 com cards coloridos por papel:
- 👑 **Patrocinador/Decisor Final** (navy `#0D1B2A`): quem tem o budget, como alcançar, gatilho de urgência
- ⭐ **Champion/Promotor Interno** (cyan `#0077B6`): quem iniciou o processo, motivação, como nutrir
- 🔒 **Guardião/Avaliador Técnico** (cinza `#5A6A7A`): quem pode bloquear, como tratar, risco de objeção
- 👤 **Usuário Final/Operacional** (verde `#00897B`): quem vai usar, motivação de adoção, como engajar

Cada card: Nome (ou "A identificar"), Cargo, Poder, Motivação, Gatilho, Como abordar. Tags de classificação.

**Seção 11 — Mapeamento: Dores × Arquitetura TOTVS VDL**
Para cada dor identificada, uma linha visual:
`[🔴 Dor] → [🔵 Módulo TOTVS VDL + descrição de como resolve]`

Cobrir pelo menos 5–6 dores mapeadas para módulos específicos (Importação, Financeiro, Estoque, Faturamento, Fiscal/SPED, Compras, Contratos, Orçamentos — conforme relevância).

**Seção 12 — Análise de Oportunidade e Próximos Passos**
Grid 2 colunas: Pontos favoráveis à venda (check verde) + Riscos e mitigações (tabela). Lista numerada de próximos passos concretos e sequenciados. Alert com temperatura do lead e ação prioritária.

---

## Rodapé

```
Dossiê gerado em {data} · TOTVS VDL — Uso interno — Não compartilhar com o cliente
```

---

## Regras de conteúdo

- Nunca citar ferramentas de coleta (Apify, Google Drive, etc.)
- Não inventar números sem fonte — usar "estimado" ou "declarado pelo contato" quando apropriado
- Manter tom analítico e comercial, voltado para o consultor de vendas
- HTML deve ser auto-contido (CSS inline/interno, sem dependências externas)

---

## Gravação

Use `mcp__Google-Drive__create_file` com:
- `title`: `{base}_dossie.html`
- `contentMimeType`: `text/html`
- `disableConversionToGoogleType`: `true`
- `parentId`: conforme recebido nos argumentos
