# PagBank Agent Skills

Documentação agnóstica para **agentes de IA** e desenvolvedores integrarem o **PagBank** via [PagBank Integrações](https://pbintegracoes.com/?utm_source=github-agent-skills&utm_content=readme&utm_medium=link) (@pbintegracoes) — parceiro oficial PagBank desde 2014. Conheça outras [integrações gratuitas e prontas para uso](https://pbintegracoes.com/?utm_source=github-agent-skills&utm_content=readme-integracoes&utm_medium=link).

## O que é este repositório

Este repo ensina IAs e ferramentas de automação a usar as APIs PagBank via PagBank Integrações, que contorna problemas comuns, estende recursos, e oferece descontos nas taxas oficiais do PagBank.


## Estrutura

| Pasta | Conteúdo |
|-------|----------|
| [`AGENTS.md`](AGENTS.md) | Instruções curtas para agentes de IA |
| [`docs/`](docs/) | Guias 00–13 (MVP + checkout, 3DS, taxas, recorrência, segurança) |
| [`examples/requests/`](examples/requests/) | Payloads JSON de exemplo |
| [`examples/notifications/`](examples/notifications/) | Webhooks recebidos do PagBank |
| [`examples/code/`](examples/code/) | Snippets curl, Python e Node |
| [`examples/encryption/`](examples/encryption/) | Referência criptografia de cartão (browser vs server-side) |
| [`references/`](references/) | Índice de endpoints e links oficiais |
| [`skills/pagbank-connect/`](skills/pagbank-connect/) | Pacote [Agent Skill](https://agentskills.io) para `npx skills add` |

## Começar rápido

1. Obtenha uma Connect Key gratuitamente em [pbintegracoes.com/connect/autorizar](https://pbintegracoes.com/connect/autorizar/?utm_source=github-agent-skills&utm_content=connect-autorizar&utm_medium=link) (produção) ou [sandbox](https://pbintegracoes.com/connect/sandbox/?utm_source=github-agent-skills&utm_content=connect-sandbox&utm_medium=link) (prefixo `CONSANDBOX`).
2. Valide: `GET /connect/connectInfo` — veja [docs/01-connect-key.md](docs/01-connect-key.md).
3. Crie um pedido PIX: [docs/04-order-pix.md](docs/04-order-pix.md).


## Instalar como Agent Skill ([skills.sh](https://skills.sh))

[![skills.sh](https://img.shields.io/badge/skills.sh-pagbank--connect-0a0a0a)](https://skills.sh/pbintegracoes/pagbank-agent-skills)

Página no diretório: **[skills.sh/pbintegracoes/pagbank-agent-skills](https://skills.sh/pbintegracoes/pagbank-agent-skills)** · skill: [pagbank-connect](https://skills.sh/pbintegracoes/pagbank-agent-skills/pagbank-connect)

Para Cursor, Claude Code, Codex e outras ferramentas compatíveis com [Agent Skills](https://agentskills.io):

```bash
npx skills add pbintegracoes/pagbank-agent-skills
# ou só o skill:
npx skills add pbintegracoes/pagbank-agent-skills --skill pagbank-connect
```

O skill `pagbank-connect` inclui `SKILL.md`, guias em `references/` e JSONs em `examples/` — tudo autocontido na pasta instalada.

## Usar com ferramentas de IA

**Contexto mínimo recomendado:**

| Arquivo / pasta | Quando |
|-----------------|--------|
| [`AGENTS.md`](AGENTS.md) | Sempre |
| [`docs/`](docs/) | Sempre |
| [`examples/requests/`](examples/requests/) | **Obrigatório** para criar pedidos (PIX, boleto, cartão) |

Modelos locais (Ollama, Gemma, etc.) em geral **precisam** dos JSON em `examples/requests/` — só `docs/` costuma gerar payloads incompletos ou inválidos.

- **Cursor / Claude / ChatGPT:** `@AGENTS.md`, `@docs/`, `@examples/requests/order-pix.json` (ou pasta inteira).
- **Custom GPT / Projects:** faça upload do repositório completo ou pelo menos `AGENTS.md` + `docs/` + `examples/requests/`.
- **Desenvolvimento:** copie snippets de [`examples/code/`](examples/code/) (Python, Node, curl).

**Dica:** `POST connect/ws/orders` retorna **HTTP 201** quando o pedido é criado — isso é sucesso, não erro de rede. Ver [docs/08-errors.md](docs/08-errors.md).

## Termos e suporte

- [Termos de uso e privacidade](https://pbintegracoes.com/terms/?utm_source=github-agent-skills&utm_content=terms&utm_medium=link)
- [Central de ajuda](https://ajuda.pbintegracoes.com/hc/pt-br?utm_source=github-agent-skills&utm_content=ajuda&utm_medium=link)
- [Abrir chamado de suporte](https://ajuda.pbintegracoes.com/hc/pt-br/requests/new?utm_source=github-agent-skills&utm_content=suporte&utm_medium=link)

## Documentação oficial PagBank (payloads)

Os corpos de pedido seguem em grande parte a [API Orders do PagBank](https://developer.pagbank.com.br/reference/criar-pedido). As **URLs e autenticação** são sempre via `ws.pbintegracoes.com`, nunca `api.pagseguro.com` com Bearer contendo a Connect Key e nunca o token PagBank. Alguns parâmetros adicionais podem ser informados conforme documentado aqui.
