---
area: notifications
type: index
status: current
last_reviewed: 2026-12-31
---

# Notifications

Documentação do contexto de notificações.

O módulo de notifications é responsável por persistir a intenção idempotente de cada mensagem transacional, enfileirar o envio e delegar o envio real ao `MailService`. Quem decide quando a mensagem existe é o evento de domínio que a origina.

Templates são identificados por chave lógica e versão. O catálogo TypeScript,
os schemas Zod e os HTMLs versionados pertencem ao backend; IDs externos são
resolvidos somente pelo adapter do provider.

## Infraestrutura Atual

- Intenções persistidas em `email_messages`.
- Fila BullMQ `notifications.email`.
- Job `send-email-message`, com `jobId` `email-message-<id da intenção>`.
- Worker `EmailMessageProcessor`, exclusivo de `WorkerModule`.
- Envio por `MailService`, com provider real definido pela configuração de mail (`MAIL_ENABLED` e `MAIL_PROVIDER`; sem envio habilitado, o provider `noop` não chama serviço externo).

## Mensagens E Gatilhos

| Template                                                                 | Tipo (`email_messages.type`) | Gatilho                                                                                              |
| ------------------------------------------------------------------------ | ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| [`welcome-email`](./email-templates/welcome-email.md)                    | `WELCOME`                    | `user.created` de conta que não está pendente de verificação, ou `user.email.verified`               |
| [`email-verification`](./email-templates/email-verification.md)          | `EMAIL_VERIFICATION`         | `user.created` de conta pendente de verificação, ou reenvio autenticado (ambos orquestrados por auth) |
| [`password-changed`](./email-templates/password-changed.md)              | `PASSWORD_CHANGED`           | `auth.password-change.changed`                                                                       |
| [`password-change-blocked`](./email-templates/password-change-blocked.md) | `PASSWORD_CHANGE_BLOCKED`    | `auth.password-change.block-started`                                                                 |

A redefinição de senha por e-mail ("esqueci minha senha") não existe e não tem template.

## Separação De Processos

| Módulo                             | Processo     | Responsabilidade                              |
| ---------------------------------- | ------------ | --------------------------------------------- |
| `NotificationsPersistenceModule`   | API e worker | repository de `email_messages`                |
| `NotificationsProducerModule`      | API e worker | cria intenções e adiciona jobs                |
| `NotificationsEventHandlersModule` | worker       | reage aos eventos de domínio                  |
| `NotificationsWorkerModule`        | worker       | provider de e-mail, processor e reconciliação |

A API não carrega `MailModule` nem `EmailMessageProcessor`. Ela pode persistir uma intenção e produzir um job, mas o envio ocorre somente no worker.

## Fluxo Confiável

1. Um caso de uso ou handler persiste uma intenção idempotente em `email_messages`.
2. O producer adiciona `send-email-message` em `notifications.email` com `jobId` derivado do id da intenção.
3. O worker carrega a intenção sob lock, marca-a `PROCESSING` e, quando existe `deliver_before`, lê o
   relógio depois do lock e revalida o prazo sob um novo lock imediatamente antes
   do provider. Uma leitura final antes de `MailService.send` fecha a janela do
   commit sem manter transação aberta durante I/O externo.
4. Intenção cujo prazo foi atingido vira `CANCELED` e encerra as tentativas do
   BullMQ sem chamar o provider.
5. O worker revalida chave, versão e parâmetros e o `MailService` delega ao
   provider, que resolve seu identificador externo.
6. O worker atualiza o estado e registra o provider que aceitou o envio.
7. Se o commit no PostgreSQL ocorrer e `Queue.add` falhar, o reconciliador
   seleciona intenções `PENDING`/`FAILED_RETRYABLE` criadas há mais de
   `EMAIL_ENQUEUE_STALE_AFTER_MS`, das mais antigas para as mais novas, em lotes
   de `EMAIL_ENQUEUE_RECONCILE_BATCH_SIZE`, e repete o enqueue a cada
   `EMAIL_ENQUEUE_RECONCILE_INTERVAL_MS`.

Falha temporária do provider marca a intenção como `FAILED_RETRYABLE` e relança o
erro para a política de tentativas do BullMQ (`BULLMQ_DEFAULT_ATTEMPTS` e
`BULLMQ_BACKOFF_*`). Falha de contrato (chave, versão ou parâmetros), mapping de
template ausente e falha de decifragem são permanentes: a intenção vira
`FAILED_PERMANENT` e o job termina sem retry.

Estados terminais (`SENT`, `FAILED_PERMANENT`, `CANCELED`) não são reconciliados.
O prazo genérico `email_messages.deliver_before` é nullable: templates sem prazo
continuam com `null`. Repetições do reconciliador são seguras porque o `jobId` é
determinístico e a intenção possui chave de idempotência.

### Parâmetros sensíveis

Templates podem declarar parâmetros sensíveis (hoje, `verification_url` de
`email-verification:v1`, que carrega o token de uso único). A API sempre
persiste esses valores em `email_messages.template_params` como
envelope AES-256-GCM, e somente o worker os decifra imediatamente antes do envio.
Ao entrar em estado terminal, a mensagem remove os parâmetros sensíveis na mesma
escrita da transição. Falha ao decifrar encerra a intenção como
`FAILED_PERMANENT` com `EMAIL_TEMPLATE_PARAMS_DECRYPTION_FAILED`, sem retry
infinito. Contrato, rollout e variáveis: spec
[`email-params-encryption`](../specs/notifications/email-params-encryption/specs/requirements.md),
[Email Verification](./email-templates/email-verification.md) e
[Configuração](../configuration.md#parâmetros-sensíveis-de-e-mail-cifragem-em-repouso).

## Eventos de alteração de senha

O worker transforma os eventos `auth.password-change.changed` e
`auth.password-change.block-started` nas intenções `PASSWORD_CHANGED` e
`PASSWORD_CHANGE_BLOCKED`. Os handlers usam o usuário persistido como fonte do
destinatário e propagam falhas para que a outbox aplique retry.

Detalhes do fluxo e dos fallbacks estão em
[Notificações da alteração de senha](../auth/change-password/notifications.md).

Os eventos de boas-vindas são tratados em
[Welcome Email](./email-templates/welcome-email.md). A intenção `WELCOME` é única
por usuário, então `user.created` e `user.email.verified` nunca geram dois e-mails.

## Configuração Operacional

| Variável                              | Default  | Uso                                                       |
| ------------------------------------- | -------- | --------------------------------------------------------- |
| `BULLMQ_DEFAULT_CONCURRENCY`          | `5`      | concorrência do `EmailMessageProcessor`                   |
| `EMAIL_ENQUEUE_RECONCILE_INTERVAL_MS` | `30000`  | intervalo do reconciliador                                |
| `EMAIL_ENQUEUE_RECONCILE_BATCH_SIZE`  | `100`    | intenções reenfileiradas por ciclo                        |
| `EMAIL_ENQUEUE_STALE_AFTER_MS`        | `30000`  | idade mínima da intenção para o reconciliador reenfileirá-la |

Variáveis de mail, Brevo, links dos templates e cifragem de parâmetros estão em
[Configuração](../configuration.md) e em [Email Provider](../platform/email/email-provider.md).
Detalhes de health, backlog e recuperação: [Workers e Filas](../platform/workers/README.md).

## Mapa

- [Templates de e-mail](./email-templates/README.md)
  - [Welcome Email](./email-templates/welcome-email.md)
  - [Email Verification](./email-templates/email-verification.md)
  - [Password Changed](./email-templates/password-changed.md)
  - [Password Change Blocked](./email-templates/password-change-blocked.md)
- [Modelo e versionamento](./email-templates/template-model.md)
- [Design system dos e-mails](./email-templates/design-system.md)
