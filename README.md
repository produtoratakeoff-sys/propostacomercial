# Planos Take Off

Página de planos da Take Off (Start, Essencial e Pro) para enviar aos clientes.

É um site estático de um arquivo só: `index.html`. Não tem build nem dependências; as fontes vêm do Google Fonts.

## Planos

| Plano | Vídeos | Valor mensal |
|---|---|---|
| Start | 4 | R$ 1.250 |
| Essencial | 6 | R$ 1.790 |
| Pro | 12 | R$ 2.990 |

Os planos ficam no início do `<script>` do `index.html`, na lista `PLANS` (preço, quantidades, itens de estratégia e conteúdo). O número de WhatsApp está na variável `WA` e nos links `wa.me` do HTML.

## Links diretos para um plano

- `/#start`
- `/#essencial`
- `/#pro`

## Publicar na Vercel

1. Suba esta pasta para um repositório no GitHub.
2. Na Vercel: Add New > Project > importe o repositório.
3. Framework Preset: **Other**. Deixe Build Command e Output Directory vazios.
4. Deploy. A cada push no GitHub, a Vercel publica de novo sozinha.
