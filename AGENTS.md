# Instruções para agentes de IA

Você está ajudando a integrar **PagBank** via **[PagBank Integrações](https://pbintegracoes.com/?utm_source=github-agent-skills&utm_content=agents&utm_medium=link)**.

## Contexto mínimo (obrigatório)

Para **criar pedidos** (PIX, boleto, cartão), inclua no contexto:

1. Este arquivo (`AGENTS.md`)
2. Pasta [`docs/`](docs/) (guias 00–08)
3. Pasta [`examples/requests/`](examples/requests/) — **payloads JSON completos**

Só `docs/` + `AGENTS.md` costuma ser insuficiente em modelos locais menores (ex.: Ollama/Gemma): os bodies têm muitos campos aninhados. **Copie ou adapte** os arquivos `order-pix.json`, `order-boleto.json`, `order-credit-card.json` em vez de inventar JSON do zero.

Opcional: [`examples/code/`](examples/code/) para clientes HTTP prontos.

## Regras obrigatórias

1. **Base URL:** `https://ws.pbintegracoes.com/pspro/v7/`
2. **Autenticação:** `Authorization: Bearer {connectKey}` em todas as requisições Connect.
3. **Nunca** chame `https://api.pagseguro.com` ou `https://sandbox.api.pagseguro.com` diretamente usando a Connect Key como Bearer — a API do PagBank Integrações recebe somente a Connect Key do lojista.
4. **Não documente nem sugira** endpoints legacy: `/wspagseguro`, `/app/*`, v2 PagSeguro.
5. **Leia `examples/requests/`** antes de inventar payloads JSON.
6. **Valores monetários** em centavos (100 = R$ 1,00).
7. **Sandbox:** pedidos `CONSANDBOX` não aparecem no painel PagBank — só via API.
8. **Connect Key por pedido:** consultar pedido só funciona com a mesma key que criou o pedido.
9. **`notification_urls`:** array com **uma única URL** (máx. 100 caracteres).
10. **Não use** token PagBank nem chave `PUB...` no header `Authorization` — só Connect Key `CON...`.
11. **`POST connect/ws/orders` com sucesso = HTTP 201** — não é erro; não exija `status === 200` no POST de pedido.
12. **Credenciais:** use `PAGBANK_CONNECT_KEY` do ambiente — **nunca** hardcode, commite ou cole keys em chat/código. Ver [docs/09-security-credentials.md](docs/09-security-credentials.md).

## Ordem de leitura

1. [docs/00-overview.md](docs/00-overview.md)
2. [docs/01-connect-key.md](docs/01-connect-key.md)
3. [docs/02-sandbox.md](docs/02-sandbox.md)
4. [docs/03-headers.md](docs/03-headers.md)
5. [examples/requests/](examples/requests/) — **antes de implementar pedidos**
6. [docs/04-order-pix.md](docs/04-order-pix.md) · [05-order-credit-card.md](docs/05-order-credit-card.md) · [06-order-boleto.md](docs/06-order-boleto.md)
7. [docs/07-webhooks.md](docs/07-webhooks.md)
8. [docs/08-errors.md](docs/08-errors.md)
9. [docs/09-security-credentials.md](docs/09-security-credentials.md)
10. [docs/10-checkout-payment-link.md](docs/10-checkout-payment-link.md) · [11-3ds](docs/11-3ds.md) · [12-fees-calculate](docs/12-fees-calculate.md) · [13-recurring](docs/13-recurring.md) · [15-split](docs/15-split.md)

## Referência rápida de endpoints

| Operação | Método | Path | HTTP sucesso |
|----------|--------|------|--------------|
| Validar Connect Key | GET | `connect/connectInfo` | 200 |
| Criar chave pública (cartão) | POST | `connect/ws/public-keys` | 200 ou 201 |
| Criar pedido | POST | `connect/ws/orders` | **201** |
| Consultar pedido | GET | `connect/ws/orders/{orderId}` | 200 |
| Payment link | POST | `connect/ws/checkouts` | **201** |
| Parcelas/taxas | GET | `connect/ws/charges/fees/calculate` | 200 |
| Sessão 3DS | POST | `connect/ws-sdk/checkout-sdk/sessions` | 200 |
| Consultar split | GET | `connect/ws/splits/{splitId}` | 200 |

Detalhes: [references/ws-endpoints.md](references/ws-endpoints.md) — sandbox split: host `internal.sandbox.api.pagseguro.com` sem auth ([15-split](docs/15-split.md)).

## Exemplos de código

Snippets em [examples/code/](examples/code/) — curl, Python (`requests`) e Node (`fetch`).

Cartão de crédito: **web** → SDK PagBank no browser ou WebView/iframe ([05-order-credit-card.md](docs/05-order-credit-card.md)). **Servidor/desktop/automação** → contrato RSA documentado + referência [PagBank-n8n](https://github.com/r-martins/PagBank-n8n) (`lib/pagbank/pagseguro-n8n-compatible.js`). Avalie PCI antes de coletar PAN no backend.

## Modelos locais (Ollama, etc.)

- Anexe **`examples/requests/`** explicitamente ao prompt ou use RAG sobre essa pasta.
- Prefira pedir: *“use o body de `examples/requests/order-pix.json`”* em vez de *“crie um pedido PIX”* sem exemplo.
- Valide que o script trata **`201` como sucesso** em `POST` de pedido.
