---
name: pagbank-connect
description: Integrate PagBank payments via PagBank Integrações (pbintegracoes.com). Connect Key, PIX, credit card, boleto, webhooks, sandbox. Use when building Brazilian payments, PagBank API, ws.pbintegracoes.com, CONSANDBOX, orders, charges, e-commerce, or n8n automations.
license: MIT
metadata:
  author: pbintegracoes
  version: "1.0.0"
---

# PagBank Connect (PagBank Integrações)

Integração PagBank **gratuita** via [PagBank Integrações](https://pbintegracoes.com/?utm_source=github-agent-skills&utm_content=skill&utm_medium=link) — parceiro oficial PagBank desde 2014.

## Antes de implementar

1. Leia as regras abaixo.
2. Para **criar pedidos**, abra e adapte os JSON em [examples/requests/](examples/requests/) — **não invente o body só pela memória**.
3. Detalhes: [references/](references/) (guias 00–08).

## Regras obrigatórias

| # | Regra |
|---|--------|
| 1 | Base URL: `https://ws.pbintegracoes.com/pspro/v7/` |
| 2 | Auth: `Authorization: Bearer {connectKey}` — só keys `CON...` ou `CONSANDBOX...` |
| 3 | **Nunca** chame `api.pagseguro.com` com Bearer da Connect Key |
| 4 | Valores em **centavos** (5900 = R$ 59,00) |
| 5 | `POST connect/ws/orders` com sucesso = **HTTP 201** (não é erro; não exija só status 200) |
| 6 | `notification_urls`: array com **uma** URL (máx. 100 caracteres) |
| 7 | Sandbox: key `CONSANDBOX` — pedidos **não aparecem no painel PagBank**, só via API |
| 8 | Consultar pedido: mesma Connect Key que criou o pedido |
| 9 | `UNAUTHORIZED` costuma ser token PagBank ou `PUB...` no lugar da Connect Key — não “key expirada” |
| 10 | Sem legacy: `/wspagseguro`, `/app/*` |

## Endpoints MVP

| Operação | Método | Path | HTTP OK |
|----------|--------|------|---------|
| Validar key | GET | `connect/connectInfo` | 200 |
| Public key (cartão) | POST | `connect/ws/public-keys` | 200/201 |
| Criar pedido | POST | `connect/ws/orders` | **201** |
| Consultar pedido | GET | `connect/ws/orders/{orderId}` | 200 |

## Fluxos rápidos

### Validar Connect Key

```
GET https://ws.pbintegracoes.com/pspro/v7/connect/connectInfo
Authorization: Bearer CONSANDBOX...
```

Ver [references/01-connect-key.md](references/01-connect-key.md).

### Pedido PIX

1. Body: [examples/requests/order-pix.json](examples/requests/order-pix.json)
2. `POST connect/ws/orders`
3. Resposta 201: usar `id`, `qr_codes[0].text`, links PNG/Base64

Ver [references/04-order-pix.md](references/04-order-pix.md).

### Pedido boleto

Body: [examples/requests/order-boleto.json](examples/requests/order-boleto.json) — ver [references/06-order-boleto.md](references/06-order-boleto.md).

### Cartão de crédito

1. `POST connect/ws/public-keys` → `public_key`
2. Criptografar PAN (browser SDK ou server-side — ver abaixo)
3. Body: [examples/requests/order-credit-card.json](examples/requests/order-credit-card.json) com `card.encrypted`
4. `POST connect/ws/orders` → 201

**Web (recomendado / PCI):** SDK `https://assets.pagseguro.com.br/checkout-sdk-js/rc/dist/browser/pagseguro.min.js` — preferir **WebView** ou **iframe** para apps desktop.

**Servidor / automação:** implementação de referência em [PagBank-n8n](https://github.com/r-martins/PagBank-n8n) (`lib/pagbank/pagseguro-n8n-compatible.js`). Ver [references/05-order-credit-card.md](references/05-order-credit-card.md) e [examples/encryption/README.md](examples/encryption/README.md).

### Webhooks

Uma URL em `notification_urls`. Exemplos de payload: [examples/notifications/](examples/notifications/). Ver [references/07-webhooks.md](references/07-webhooks.md).

## Ordem de leitura (referências)

1. [references/00-overview.md](references/00-overview.md)
2. [references/01-connect-key.md](references/01-connect-key.md)
3. [references/02-sandbox.md](references/02-sandbox.md)
4. [references/03-headers.md](references/03-headers.md)
5. [examples/requests/](examples/requests/) — **obrigatório para pedidos**
6. [references/04-order-pix.md](references/04-order-pix.md) · [05](references/05-order-credit-card.md) · [06](references/06-order-boleto.md)
7. [references/07-webhooks.md](references/07-webhooks.md)
8. [references/08-errors.md](references/08-errors.md)

## Código de exemplo

Snippets HTTP: [examples/code/](examples/code/) (curl, Python, Node).

## Obter Connect Key

- Produção: [pbintegracoes.com/connect/autorizar](https://pbintegracoes.com/connect/autorizar/?utm_source=github-agent-skills&utm_content=skill&utm_medium=link)
- Sandbox: [pbintegracoes.com/connect/sandbox](https://pbintegracoes.com/connect/sandbox/?utm_source=github-agent-skills&utm_content=skill&utm_medium=link)
