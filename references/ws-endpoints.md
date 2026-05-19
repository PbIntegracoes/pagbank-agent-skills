# Índice de endpoints (MVP Connect)

Base: `https://ws.pbintegracoes.com/pspro/v7/`

Autenticação: `Authorization: Bearer {connectKey}`

## Endpoints documentados

| Operação | Método | Path | Documentação |
|----------|--------|------|--------------|
| Validar Connect Key | GET | `connect/connectInfo` | [docs/01-connect-key.md](../docs/01-connect-key.md) |
| Criar chave pública (cartão) | POST | `connect/ws/public-keys` | [docs/05-order-credit-card.md](../docs/05-order-credit-card.md) |
| Criar pedido | POST | `connect/ws/orders` | [docs/04-order-pix.md](../docs/04-order-pix.md), [06](../docs/06-order-boleto.md) |
| Consultar pedido | GET | `connect/ws/orders/{orderId}` | [docs/07-webhooks.md](../docs/07-webhooks.md) |

## Outros paths da API Orders

Paths adicionais do PagBank podem ser chamados via `/connect/ws/{suffix}` (ex.: `charges/fees/calculate`, `checkouts`). Fora do escopo deste MVP — veja [developer.pagbank.com.br](https://developer.pagbank.com.br).

## Sandbox

Ambiente definido pelo prefixo da Connect Key (`CONSANDBOX` → sandbox). Sem parâmetros extras na URL.

## Notificações (inbound)

PagBank envia `POST` para a única URL informada em `notification_urls` ao criar o pedido. Ver [docs/07-webhooks.md](../docs/07-webhooks.md).

## Fora do escopo

| Path | Motivo |
|------|--------|
| `/wspagseguro/*` | Legacy v2 |
| `/app/*` | Autorização app antiga |
| `/ef/*` | Envio Fácil |
| `/config/*` | Portal de configuração PB |
| `/connect/newApplication` | OAuth onboarding |
