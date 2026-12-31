---
area: platform
type: guide
status: current
related:
  - ../../specs/platform/email-provider/specs/requirements.md
  - ../../specs/platform/email-provider/specs/design.md
---

# Email Provider

O backend expõe `MailService` como fachada para envio de e-mails transacionais.

Essa infraestrutura não decide quando enviar, não cria filas e não monta parâmetros de negócio. Ela fornece uma porta estável de envio. O consumidor é o módulo [notifications](../../notifications/README.md): `MailModule` é carregado somente no worker, por `NotificationsWorkerModule`, e o envio parte do caso de uso `SendEmailMessageUseCase`. A API não carrega `MailModule`.

## Código

Arquivos principais:

```text
api/src/config/mail.config.ts
api/src/shared/mail/mail.module.ts
api/src/shared/mail/mail.service.ts
api/src/shared/mail/interfaces/mail-provider.interface.ts
api/src/shared/mail/adapters/brevo-mail.provider.ts
api/src/shared/mail/adapters/noop-mail.provider.ts
```

## Providers

Providers suportados:

- `noop`: não chama serviço externo; é usado quando `MAIL_ENABLED=false` ou `MAIL_PROVIDER=noop`;
- `brevo`: usa o SDK `@getbrevo/brevo`; é usado quando `MAIL_ENABLED=true` e `MAIL_PROVIDER=brevo`.

A troca de provider acontece por adapter ligado à porta `MailProvider`. Consumidores continuam chamando `MailService` com referência lógica de template.

## Configuração

```text
MAIL_ENABLED=false
MAIL_PROVIDER=noop
MAIL_DEFAULT_FROM_EMAIL=no-reply@example.com
MAIL_DEFAULT_FROM_NAME=Danfy
BREVO_API_KEY=<chave-da-api-brevo>
BREVO_API_BASE_URL=https://api.brevo.com/v3
BREVO_API_TIMEOUT_MS=10000
BREVO_API_MAX_RETRIES=2
BREVO_TEMPLATE_WELCOME_EMAIL_V1_ID=<id-do-template>
BREVO_TEMPLATE_EMAIL_VERIFICATION_V1_ID=<id-do-template>
BREVO_TEMPLATE_PASSWORD_CHANGED_V1_ID=<id-do-template>
BREVO_TEMPLATE_PASSWORD_CHANGE_BLOCKED_V1_ID=<id-do-template>
```

No worker com `MAIL_ENABLED=true`, `MAIL_DEFAULT_FROM_EMAIL` é obrigatório. Se
também `MAIL_PROVIDER=brevo`, a API key e os mappings das versões ativas são
obrigatórios. A API HTTP e o provider `noop` não exigem mappings Brevo. O
remetente padrão atende mensagens HTML/texto sem template; templates hospedados
mantêm seu próprio remetente.

`BREVO_API_TIMEOUT_MS` e `BREVO_API_MAX_RETRIES` são repassados ao cliente do
SDK; o timeout é arredondado para cima em segundos inteiros.

## Contrato De Template

Consumers enviam chave, versão e parâmetros; não enviam `templateId`:

```ts
await this.mailService.send({
  to: [{ email: userEmail }],
  template: { key: "welcome-email", version: 1 },
  params,
});
```

O `BrevoMailProvider` resolve a referência em `mail.config` imediatamente antes
de chamar o SDK. Quando existe `templateId` e o consumidor não definiu uma
sobrescrita explícita, o serviço omite `sender`; assim a Brevo usa o remetente e
o assunto configurados na versão hospedada. O provider `noop` valida a
referência sem exigir ID externo.

HTML/texto livre continuam disponíveis para mensagens que não usam template
hospedado e recebem `MAIL_DEFAULT_FROM_EMAIL` quando `from` não é informado.

## Segurança

- Não logar `BREVO_API_KEY`.
- Não expor SDK da Brevo fora do adapter.
- Não colocar tokens ou segredos em `params`.
- Resolver ownership/dados do usuário antes de solicitar envio.

## Erros

Falhas são traduzidas para `MailError`, com códigos estáveis:

```text
MAIL_INVALID_PAYLOAD
MAIL_PROVIDER_UNAVAILABLE
MAIL_PROVIDER_REJECTED
MAIL_PROVIDER_TIMEOUT
MAIL_PROVIDER_UNKNOWN
MAIL_TEMPLATE_MAPPING_MISSING
```

`MailError.retryable` indica se a falha é transitória. `MAIL_PROVIDER_UNAVAILABLE`,
`MAIL_PROVIDER_TIMEOUT` e `MAIL_PROVIDER_UNKNOWN` são transitórios: o
`SendEmailMessageUseCase` marca a intenção como `FAILED_RETRYABLE` e relança o
erro para a fila tentar de novo. `MAIL_INVALID_PAYLOAD`, `MAIL_PROVIDER_REJECTED`
e `MAIL_TEMPLATE_MAPPING_MISSING` são permanentes e marcam `FAILED_PERMANENT`,
sem retry automático.

## Fora Do Escopo

Esta infraestrutura não decide quando enviar e-mail. Intenções persistidas, fila
`notifications.email`, eventos, catálogo e templates pertencem ao módulo
[notifications](../../notifications/README.md).
