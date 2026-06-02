Gera o one-page de reunião comercial em HTML para uma conferência TOTVS VDL. Recebe como argumento o contexto da empresa e a hipótese de dor central já formulada. Rode sem pedir confirmação.

---

## Entrada esperada (via $ARGUMENTS)

O argumento deve conter:
- Razão social, segmento e CNPJ da empresa
- Hipótese de dor central (formulada a partir da pesquisa do dossiê)
- Comitê de compra identificado (champion, decisor, guardião, usuário)
- Dores declaradas e módulos TOTVS VDL mais relevantes
- Qualificação do lead (temperatura, prazo, origem)
- Nome-base do arquivo de destino (`base`)
- parentId da pasta Google Drive de destino

---

## Output: `{base}_onepage.html`

### Layout

- **Formato:** A4 paisagem (`297mm × 210mm`), renderizável em browser
- **Paleta:** Navy `#0D1B2A` / Cyan `#0077B6` (TOTVS)
- **Tarja obrigatória:** Faixa vermelha no topo — `⚠ USO INTERNO — NÃO COMPARTILHAR COM O CLIENTE`
- **Fontes:** Segoe UI / Arial, tamanhos compactos para caber em uma página
- **CSS:** Auto-contido (sem dependências externas)

### Estrutura do conteúdo (tudo em uma página)

**Cabeçalho**
- Nome da empresa + CNPJ + cidade/UF
- Segmento VDL | Temperatura do lead | Data da conferência
- Contato principal (champion): nome, cargo, e-mail, telefone

**Bloco 1 — SPIN Selling**
Quatro quadrantes compactos:

| S — Situação | P — Problema |
|---|---|
| Fatos sobre o negócio atual do cliente (porte, modelo, sistema atual, tempo de mercado) | Problemas e dores confirmadas ou prováveis (baseado na pesquisa e no lead) |

| I — Implicação | N — Necessidade |
|---|---|
| Consequências de não resolver: fiscal, operacional, financeiro, risco de pessoa-chave | O que o cliente precisa declarar para avançar — frases que ele deve dizer |

**Bloco 2 — Ganchos de Abertura**
3–4 perguntas de abertura para instalar a dor e confirmar urgência. Formato: pergunta direta + objetivo da pergunta (em itálico menor).

Exemplos de estrutura:
- `"Como vocês calculam hoje o custo real de [processo crítico]?"` → *confirmar dor de rateio/margem*
- `"Quem na empresa detém esse conhecimento hoje?"` → *instalar risco de pessoa-chave*
- `"Qual seria o impacto se [cenário de risco] acontecesse?"` → *ampliar implicação*

**Bloco 3 — Cenários de Abordagem + Pivot**

| Cenário | Abordagem | Pivot |
|---|---|---|
| Cliente focado em preço | Ancorar em custo de não ter (multa, retrabalho, oportunidade perdida) | ROI em 12 meses vs. custo da solução |
| Cliente sem urgência | Instalar risco fiscal ou operacional com dado concreto | Prazo declarado de 1–3 meses como âncora |
| Cliente com sistema atual | Não atacar o sistema; mostrar o que ele deixa de ter | Gap analysis: o que falta vs. o que o TOTVS entrega |
| Decisor ausente na reunião | Equipar o champion com business case executivo | Pedir reunião de apresentação com sócios |
| Objeção de escopo (muito grande) | Proposta modular — fase 1 essencial, fase 2 complementar | Escopo mínimo viável com ROI imediato |

Adaptar os cenários ao contexto específico da empresa.

**Bloco 4 — Proposta de Valor em 1 Frase**
Frase de impacto para usar na abertura ou fechamento:
> *"A [empresa] pode [benefício concreto] eliminando [dor principal] com [módulo âncora] do TOTVS VDL — em [prazo declarado]."*

**Rodapé**
Data de geração · TOTVS VDL · Uso interno

---

## Regras de conteúdo

- Linguagem direta, orientada a ação — é uma ferramenta de campo para o consultor
- Evitar jargões técnicos de TI — focar em linguagem de negócio e resultado
- Não citar ferramentas de coleta
- Não inventar dados — se não há informação suficiente para um campo, deixar em branco com `[a confirmar na reunião]`
- Todo o conteúdo deve caber visualmente em uma página A4 paisagem

---

## Gravação

Use `mcp__Google-Drive__create_file` com:
- `title`: `{base}_onepage.html`
- `contentMimeType`: `text/html`
- `disableConversionToGoogleType`: `true`
- `parentId`: conforme recebido nos argumentos
