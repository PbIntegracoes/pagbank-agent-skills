# Índice de endpoints (Connect)

Base: `https://ws.pbintegracoes.com/pspro/v7/`

Autenticação: `Authorization: Bearer $PAGBANK_CONNECT_KEY` (variável de ambiente — ver [docs/09-security-credentials.md](../docs/09-security-credentials.md)).

## Endpoints documentados

| Operação | Método | Path | HTTP OK | Documentação |
|----------|--------|------|---------|--------------|
| Validar Connect Key | GET | `connect/connectInfo` | 200 | [01-connect-key](../docs/01-connect-key.md) |
| Criar chave pública (cartão) | POST | `connect/ws/public-keys` | 200/201 | [05-order-credit-card](../docs/05-order-credit-card.md) |
| Criar pedido | POST | `connect/ws/orders` | **201** | [04](../docs/04-order-pix.md), [05](../docs/05-order-credit-card.md), [06](../docs/06-order-boleto.md), [13](../docs/13-recurring.md) |
| Consultar pedido | GET | `connect/ws/orders/{orderId}` | 200 | [07-webhooks](../docs/07-webhooks.md) |
| Criar payment link | POST | `connect/ws/checkouts` | **201** | [10-checkout](../docs/10-checkout-payment-link.md) |
| Consultar checkout | GET | `connect/ws/checkouts/{checkoutId}` | 200 | [10-checkout](../docs/10-checkout-payment-link.md) |
| Inativar checkout | POST | `connect/ws/checkouts/{id}/inactivate` | 200 | [10-checkout](../docs/10-checkout-payment-link.md) |
| Calcular parcelas/taxas | GET | `connect/ws/charges/fees/calculate` | 200 | [12-fees-calculate](../docs/12-fees-calculate.md) |
| Sessão 3DS | POST | `connect/ws-sdk/checkout-sdk/sessions` | 200 | [11-3ds](../docs/11-3ds.md) |
| Consultar split | GET | `connect/ws/splits/{splitId}` | 200 | [15-split](../docs/15-split.md) |
| Liberar custódia do split | POST | `connect/ws/splits/{splitId}/custody/release` | 200 | [15-split](../docs/15-split.md) |
| Account ID por e-mail | GET | `connect/accountId?email=` | 200 | [15-split](../docs/15-split.md) |

## Sandbox

Ambiente definido pelo **prefixo** da Connect Key (sandbox começa com `CONSANDBOX`). Sem `?isSandbox` na URL.

Consulta de split em sandbox: host `internal.sandbox.api.pagseguro.com`, sem Bearer — ver [15-split](../docs/15-split.md).

## Notificações (inbound)

PagBank envia `POST` para a URL em `notification_urls`. Ver [07-webhooks.md](../docs/07-webhooks.md).
