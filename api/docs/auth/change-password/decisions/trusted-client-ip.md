---
area: auth
type: decision
status: current
related:
  - ./technical-cost-limiter.md
  - ./sanitized-security-context.md
---

# IP derivado da cadeia de proxies confiáveis

## Decisão

Resolver o IP por `request.ip`, com fallback do socket, e configurar
`trust proxy` conforme a topologia. A aplicação não interpreta diretamente os
headers encaminhados.

## Motivos

- `X-Forwarded-For`, `CF-Connecting-IP` e similares podem ser forjados quando o
  proxy confiável não os sobrescreve.
- O framework já aplica a política configurada de proxies ao produzir
  `request.ip`.

## Consequências

- Em produção, `trust proxy` vale `1` (um proxy confiável à frente da API);
  fora dela, fica desativado e o IP vem do socket.
- A configuração de produção pressupõe exatamente essa cadeia de proxies.
- Mudança de topologia exige revisão de `trust proxy`.
- IP continua sendo apenas um sinal técnico, não uma identidade do usuário.
