---
area: platform
type: reference
status: current
last_reviewed: 2026-12-31
related:
  - ./README.md
---

# Cloudflare Turnstile

Verificação de navegador para rota pública. Previsto na #190; ainda não há código.

Antes de usar esta ficha, siga a [regra de verificação](./README.md#regra-para-pessoas-e-agentes). Todas as fontes foram lidas em 2026-12-31.

## Fatos

| ID | Nível | Fato | Efeito na Danfy | Fonte |
| --- | --- | --- | --- | --- |
| `TURNSTILE-01` | oficial | Conferir o token no servidor é obrigatório. O componente sozinho não protege. | A API recusa pedido sem conferência. | [validação](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/index.md) |
| `TURNSTILE-02` | oficial | O token tem até 2.048 caracteres, vale 300 segundos e serve para uma validação. | Limite do campo no DTO; token novo a cada envio. | [validação](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/index.md) |
| `TURNSTILE-03` | oficial | A detecção de repetição é eventual: a meta é recusar 99% das repetições feitas 5 segundos ou mais depois. | O mesmo token pode passar mais de uma vez; os nossos limites continuam necessários. | [validação](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/index.md) |
| `TURNSTILE-04` | oficial | A resposta traz `success`, `hostname`, `action` e `error-codes`. | Conferir site e ação, não só `success`. | [validação](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/index.md) |
| `TURNSTILE-05` | oficial | `invalid-input-response` e `timeout-or-duplicate` são do token. `missing-input-secret` e `invalid-input-secret` são da nossa configuração. `internal-error` permite repetir. | Erro de configuração vira indisponibilidade com alerta, não culpa da pessoa. | [validação](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/index.md) |
| `TURNSTILE-06` | oficial | `action` aceita até 32 caracteres: letras, números, `_` e `-`. | `password-forgot` é válido. | [configuração](https://developers.cloudflare.com/turnstile/get-started/client-side-rendering/widget-configurations/index.md) |
| `TURNSTILE-07` | oficial | Um hostname cadastrado libera também os subdomínios dele. | Cadastrar `app.danfy.app`, não `danfy.app`. | [hostnames](https://developers.cloudflare.com/turnstile/additional-configuration/hostname-management/index.md) |
| `TURNSTILE-08` | oficial | Há chaves de teste que sempre passam ou falham. Com elas, `hostname` vem `example.com` e não há `action`. A chave de produção recusa o token de teste. | Com chave de teste, não conferir site e ação. Em produção, proibir chaves de teste. | [testes](https://developers.cloudflare.com/turnstile/troubleshooting/testing/index.md) |
| `TURNSTILE-09` | oficial | Ao trocar a chave secreta pelo painel, a antiga e a nova valem por duas horas. | Dá para trocar sem parar o serviço. | [rotação](https://developers.cloudflare.com/turnstile/troubleshooting/rotate-secret-key/index.md) |
| `TURNSTILE-10` | oficial | No plano grátis: 20 widgets, 10 hostnames por widget e verificações sem limite. | Atende. | [planos](https://developers.cloudflare.com/turnstile/plans/index.md) |
| `TURNSTILE-11` | oficial | O arquivo deve vir de `challenges.cloudflare.com/turnstile/v0/api.js`, sem cópia nem cache próprio. | Regra para o frontend. | [componente](https://developers.cloudflare.com/turnstile/get-started/client-side-rendering/index.md) |

## Configuração no painel

Widget em modo Managed, hostname `app.danfy.app`, sem *pre-clearance*.
