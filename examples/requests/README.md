# Exemplos de requisição

Estes JSON são a **fonte de verdade** para montar bodies de pedido. Agentes de IA devem copiar/adaptar estes arquivos (não inventar payload só a partir de `docs/`).

Base URL: `https://ws.pbintegracoes.com/pspro/v7/`

`POST connect/ws/orders` retorna **HTTP 201** em sucesso.

## Sandbox

Quando a Connect Key começa com `CONSANDBOX`, a API usa automaticamente o ambiente sandbox do PagBank. Pedidos sandbox só existem na API — não aparecem no painel PagBank.

## Arquivos

| Arquivo | Operação |
|---------|----------|
| `connect-info.json` | Resposta exemplo de validação (referência) |
| `order-pix.json` | Body para pedido PIX |
| `order-credit-card.json` | Body para pedido cartão (após `encryptCard`) |
| `public-keys.json` | Body para criar chave pública |
| `order-boleto.json` | Body para pedido boleto |

Substitua `CONSANDBOX_YOUR_KEY_HERE` pela sua Connect Key. Não commite chaves reais.
