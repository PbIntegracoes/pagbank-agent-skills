# Exemplos de código

Substitua `CONSANDBOX_YOUR_KEY_HERE` ou defina:

```bash
export PAGBANK_CONNECT_KEY="CONSANDBOX..."
```

## Python

Requer `requests`:

```bash
pip install requests
python examples/code/connect-info/request.py
python examples/code/order-pix/request.py
```

## Node

Node 18+ (`fetch` nativo):

```bash
node examples/code/connect-info/request.mjs
node examples/code/order-pix/request.mjs
```

## curl

```bash
chmod +x examples/code/*/curl.sh
CONNECT_KEY="CONSANDBOX..." ./examples/code/connect-info/curl.sh
```

## Cartão de crédito

Ver [order-credit-card/README.md](order-credit-card/README.md) — encrypt no browser, pedido no servidor.
