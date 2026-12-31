---
area: platform
type: index
status: current
last_reviewed: 2026-12-31
related:
  - ./brevo.md
  - ./turnstile.md
  - ../../api/docs/platform/email/email-provider.md
  - ../../api/docs/platform/observability/reference/tooling.md
---

# Serviços Externos

Lista única do que a Danfy consome de fora e de onde está a documentação oficial de cada serviço.

A nossa documentação só é fonte da verdade sobre o **nosso** sistema. Sobre um serviço externo, vale a documentação oficial dele, que muda sem nos avisar.

## Regra para pessoas e agentes

Antes de planejar, alterar ou revisar código que consome um serviço desta lista:

1. Abra a linha do serviço e, se existir, a ficha dele.
2. Leia **na fonte oficial** as páginas do que você vai usar. Não responda de memória nem use só a ficha.
3. Compare com a ficha. Se a fonte mudou, corrija a ficha na mesma entrega e avalie o impacto no código.
4. Cite na spec o identificador do fato, como `BREVO-07`. Fato novo entra na ficha antes de entrar na spec.
5. Se a fonte não responder, registre como `não confirmado` e diga como testar.
6. Se a fonte contradiz o código ou a spec, pare e avise antes de continuar.

Blog, fórum e resposta de busca ajudam a achar a página oficial, mas não valem como fonte.

### Níveis de confiança

| Nível | Significa |
| --- | --- |
| `oficial` | está na documentação do serviço, com link e data de leitura |
| `observado` | vimos acontecer em teste ou produção, com data; pode mudar sem aviso |
| `não confirmado` | ninguém provou; precisa de teste antes de o código depender disso |

### Quando criar uma ficha

Crie `<serviço>.md` na primeira mudança que dependa de comportamento do serviço. Cada fato tem identificador, nível, fonte e efeito na Danfy. Identificadores não são reaproveitados.

## Serviços

| Serviço | Para que usamos | Onde no código | Documentação oficial | Ficha |
| --- | --- | --- | --- | --- |
| Brevo | envio de e-mail transacional | `api/src/shared/mail/` | [índice para agentes](https://developers.brevo.com/llms.txt), [envio](https://developers.brevo.com/reference/send-transac-email.md), [ajuda](https://help.brevo.com/hc/en-us) | [brevo.md](./brevo.md) |
| Cloudflare Turnstile | verificação de navegador em rota pública; previsto na #190 | ainda não existe | [índice para agentes](https://developers.cloudflare.com/turnstile/llms.txt) | [turnstile.md](./turnstile.md) |
| Google OAuth 2.0 | login e vínculo com Google | `api/src/modules/auth/infrastructure/strategies/` | [servidor web](https://developers.google.com/identity/protocols/oauth2/web-server), [OpenID Connect](https://developers.google.com/identity/openid-connect/openid-connect), [políticas](https://developers.google.com/identity/protocols/oauth2/policies) | sem ficha |
| Cloudflare R2 | armazenamento de arquivos | `api/src/modules/assets/` | [índice para agentes](https://developers.cloudflare.com/r2/llms.txt), [API S3](https://developers.cloudflare.com/r2/api/s3/api/index.md), [URLs assinadas](https://developers.cloudflare.com/r2/api/s3/presigned-urls/index.md), [limites](https://developers.cloudflare.com/r2/platform/limits/index.md) | sem ficha |
| Telegram Bot API | alertas operacionais | `api/src/shared/observability/alerts/` | [API](https://core.telegram.org/bots/api), [limites](https://core.telegram.org/bots/faq) | sem ficha |
| SEFAZ (CE e PI) | leitura de NFC-e | `api/src/modules/fiscal-notes/`, `sefaz-relay/` | não temos documentação do que consumimos | [matriz por UF](../../api/docs/fiscal-notes/reference/uf-support-matrix.md) |
| Vercel | hospeda o relay da SEFAZ | `sefaz-relay/` | [funções](https://vercel.com/docs/functions) | [contrato do relay](../../api/docs/fiscal-notes/reference/sefaz-relay-contract-and-operations.md) |
| BrasilAPI | catálogo de bancos, no comando de curadoria | `api/src/modules/accounts/` | [documentação](https://brasilapi.com.br/docs) | sem ficha |
| jsDelivr | logos de bancos, no comando de curadoria | `api/src/modules/accounts/` | [documentação](https://www.jsdelivr.com/documentation) | sem ficha |
| Cloudflare Pages | hospeda o frontend | `.github/workflows/` | [índice para agentes](https://developers.cloudflare.com/pages/llms.txt) | [entrega contínua](../ci-cd/continuous-delivery.md) |

Ferramentas de operação, como Healthchecks.io e Bitwarden, ficam no [inventário de observabilidade](../../api/docs/platform/observability/reference/tooling.md).

**SEFAZ:** todo fato sobre ela é `observado`. A prova é a amostra capturada e a data, registradas na matriz por UF.

"Sem ficha" não significa verificado: a próxima mudança que tocar o serviço lê a fonte e cria a ficha.
