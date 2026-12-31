---
area: platform
type: reference
status: current
last_reviewed: 2026-12-31
related:
  - ./README.md
  - ../../api/docs/platform/email/email-provider.md
---

# Brevo

Provedor de e-mail transacional. Integração em `api/src/shared/mail/`, pelo SDK `@getbrevo/brevo` v5.

Antes de usar esta ficha, siga a [regra de verificação](./README.md#regra-para-pessoas-e-agentes). Todas as fontes foram lidas em 2026-12-31.

## Fatos

| ID | Nível | Fato | Efeito na Danfy | Fonte |
| --- | --- | --- | --- | --- |
| `BREVO-01` | oficial | Chave sem chamada bem-sucedida em 90 dias é desativada, mesmo sem data de expiração. Pode ser reativada no painel. | Precisa de uma chamada periódica. | [chaves](https://help.brevo.com/hc/en-us/articles/209467485-Create-and-manage-your-API-keys) |
| `BREVO-02` | oficial | Com bloqueio de IP ativo, chamada de IP não autorizado é recusada mesmo com chave válida. | Mudar o servidor exige autorizar o IP antes. | [IP](https://developers.brevo.com/docs/ip-security.md) |
| `BREVO-03` | observado | A recusa por IP chega como `401`, `code: unauthorized`, e a mensagem contém o IP. | `401` não significa só chave errada. Não registrar a mensagem bruta. | produção, 2026-12-31 |
| `BREVO-04` | oficial | `401` chave inválida ou ausente, `402` crédito ou ativação, `403` permissão, `429` limite de taxa. | São falhas do provedor, não da mensagem. | [conceitos](https://developers.brevo.com/docs/how-it-works.md) |
| `BREVO-05` | oficial | O corpo do erro traz `code`, como `unauthorized`, `not_enough_credits`, `permission_denied`, `account_under_validation`, `duplicate_parameter` e `invalid_parameter`. A referência do envio lista também textos, como `Insufficient credits` e `DMARC policy requires domain authentication`. | Classificar pelo status e pelo `code`. | [conceitos](https://developers.brevo.com/docs/how-it-works.md), [envio](https://developers.brevo.com/reference/send-transac-email.md) |
| `BREVO-06` | oficial | Sem `templateId`, `sender`, `subject` e `htmlContent` são obrigatórios. Nome de remetente e destinatário têm até 70 caracteres. | Limitar o nome antes do envio. | [envio](https://developers.brevo.com/reference/send-transac-email.md) |
| `BREVO-07` | oficial | `headers.idempotencyKey`, em UUID, evita processar o mesmo pedido de novo por 30 minutos. A repetição responde `duplicate_parameter`. | Usar o ID da mensagem como chave. | [idempotência](https://developers.brevo.com/docs/heterogenous-versions-batch-emails.md) |
| `BREVO-08` | não confirmado | Se uma chamada que falhou com `5xx` já consome a chave de idempotência. | Depois de `5xx`, usar uma chave nova. | não documentado |
| `BREVO-09` | oficial | Marcadores `{{params.x}}` dentro de `htmlContent` são substituídos pela Brevo. | Nenhum valor nosso pode levar chaves duplas sem escape. | [conteúdo dinâmico](https://developers.brevo.com/docs/send-a-transactional-email.md) |
| `BREVO-10` | oficial | O SDK repete sozinho `408`, `429` e `5xx`, 2 vezes por padrão, e respeita `Retry-After`. Erros HTTP expõem `statusCode`. | Sem `BREVO-07`, uma repetição do próprio SDK pode duplicar o envio. | [SDK Node](https://developers.brevo.com/guides/node-js.md) |
| `BREVO-11` | oficial | `GET /account` entra em "All other endpoints": 100 chamadas por hora. | A verificação periódica cabe com folga. | [limites](https://developers.brevo.com/docs/api-limits.md) |
| `BREVO-12` | oficial | No plano grátis são 300 envios por dia. O excedente, até 1.000, espera em uma fila da Brevo; além disso, não é entregue. | A API pode aceitar um e-mail que só chega no dia seguinte, com o link vencido. | [plano grátis](https://help.brevo.com/hc/en-us/articles/208580669-FAQs-What-are-the-limits-of-the-Free-plan) |
| `BREVO-13` | oficial | Links são trocados por um redirecionamento da Brevo para contar cliques. | O link de uso único pode passar por um domínio da Brevo. | [links](https://help.brevo.com/hc/en-us/articles/209421325-Why-is-the-URL-of-my-links-different-from-what-I-have-chosen) |
| `BREVO-14` | oficial | O painel permite anonimizar abertura e clique. Nas páginas lidas não há opção para desligar a troca de links, nem na API de envio. | Ativar a anonimização e não contar com o link intacto. | [anonimizar](https://help.brevo.com/hc/en-us/articles/11643306229906-Can-I-anonymize-the-tracking-of-opens-and-clicks-for-my-emails), [envio](https://developers.brevo.com/reference/send-transac-email.md) |
| `BREVO-15` | não confirmado | Se o fragmento `#token=` sobrevive ao redirecionamento. | Testar com e-mail real antes de publicar a #190. | não documentado |
| `BREVO-16` | oficial | Registros e prévias dos e-mails ficam guardados sem prazo por padrão. O prazo é configurável, e a exclusão manual leva até 72 horas. | O link aparece na prévia. Configurar guarda curta. | [registros](https://help.brevo.com/hc/en-us/articles/360021533839-Manage-your-transactional-logs-and-email-previews) |
| `BREVO-17` | oficial | Com `X-Sib-Sandbox: drop` em `headers`, a API valida o pedido e não envia. | Serve para teste de contrato. | [sandbox](https://developers.brevo.com/docs/using-sandbox-mode.md) |
| `BREVO-18` | oficial | Chave restrita precisa de `Transactional email: All` para enviar. Consultar a conta depende da permissão `Account`. | Conferir ao trocar a chave. | [permissões](https://help.brevo.com/hc/en-us/articles/40158277171474-About-API-key-permissions) |

## Configuração necessária no painel

- IP do servidor de produção autorizado (`BREVO-02`).
- Rastreamento anônimo de e-mails transacionais ativo (`BREVO-14`).
- Prazo curto de guarda para registros e prévias (`BREVO-16`).
- Domínio e remetentes autenticados.
