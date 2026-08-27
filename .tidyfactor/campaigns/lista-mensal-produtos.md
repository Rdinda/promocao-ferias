# Campanha: Lista Mensal de Produtos — Novo Império do Óleo

- **Cadência**: mensal, publicada no 5º dia útil de cada mês
- **Canais**: WhatsApp (status/broadcast) + Instagram/Facebook (post + stories)
- **Formato base**: carrossel/lista única com 1 bloco por produto
- **Fonte da lista de produtos**: a definir (por enquanto, informada manualmente a cada edição)

---

## Estrutura de cada edição

**Nome da edição**: `Seleção do Mês — [Mês/Ano]`
**Data de publicação**: 5º dia útil do mês
**Gancho de abertura** (primeiros 3s / primeira linha): dor ou oportunidade concreta, nunca genérica.
Ex. banido: *"Confira nossas ofertas incríveis!"* → Ex. aprovado: *"5 produtos que saem da prateleira essa semana com até X% off."*

### Bloco por produto (repetir para cada item da lista)

| Campo | Conteúdo |
|---|---|
| **Nome do produto** | |
| **Oferta/desconto** | % ou valor — checar margem antes de fechar (ver abaixo) |
| **Motivo de estar na lista** | giro de estoque / sazonalidade / lançamento / margem alta |
| **Ângulo de venda** | 1 frase, direta, sem clichê |
| **CTA** | Link direto pro WhatsApp com o produto/código já preenchido (mesmo padrão do `buildWhatsAppLink` do site) |

### Checklist de margem (antes de fechar o desconto de cada produto)
1. Qual a margem bruta do produto? (preço venda − custo) / preço venda
2. Desconto proposto está dentro da margem? Ver tabela de erosão:
   - Margem 50%: desconto de 10% exige +25% em vendas pra manter o lucro
   - Margem 30%: desconto de 10% exige +50% em vendas pra manter o lucro
3. Se margem < 40%, preferir **bundle por valor mínimo** ("Leve 2, ganhe X") em vez de desconto percentual direto no produto.

### Fechamento
- Urgência real (a oferta vale só até a próxima edição/data X — nunca prazo falso)
- Sem frases proibidas (lista completa em `.agents/skills/tidyfactor-marketing/references/memory/quality-bar.md`)

---

## Pendências para a primeira edição real
1. Lista de produtos + preço/custo de cada um (pra calcular desconto seguro)
2. Confirmar se automatizamos o lembrete mensal (5º dia útil) ou se você vai me acionar manualmente
