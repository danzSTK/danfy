# Módulo Notifications — Instruções Locais

Este módulo é responsável pela composição, agendamento e envio de notificações da plataforma (e-mails transacionais via provedor Brevo e enfileiramento BullMQ).

## Documentação Obrigatória
Antes de planejar ou alterar código neste módulo, leia:
- `api/docs/notifications/README.md` — Índice e modelo de templates.
- `api/docs/notifications/email-templates/` — Modelos de e-mail e design system Danfy.
- `api/docs/platform/email/` — Configuração e contratos do provedor de e-mail (Brevo).
- `api/docs/platform/workers/` — Infraestrutura de filas BullMQ e operação de workers.

## Regras de Fronteira e Invariantes
- **Envio Assíncrono:** E-mails transacionais devem ser sempre despachados via filas BullMQ (`NotificationsQueues.EMAIL`) e processados no Worker, nunca bloqueando requisições síncronas da API.
- **Isolamento de Templates:** Templates de e-mail seguem o design system documentado em `api/docs/notifications/email-templates/design-system.md`.
- **Reconciliação:** O reconciliador periódico `EmailMessageEnqueueReconciler`, exclusivo do worker, reenfileira intenções antigas em `PENDING` ou `FAILED_RETRYABLE` (o `jobId` determinístico torna a repetição segura). Estados terminais nunca são reconciliados.
- **Idempotência e contrato:** Toda intenção tem `idempotency_key` única; o use case de criação valida chave, versão e parâmetros no catálogo (`EmailTemplateContractRegistry`) antes do `INSERT`, e o worker valida de novo antes do provider. `first_name` só aceita nome válido; dado legado vira a saudação `cliente`.
- **Templates versionados:** Mudar um template publicado exige nova versão. Ao alterar catálogo ou HTML, rode `npm run email-templates:validate` (em `api/`) e use a skill `email-template-constructor`.
- **Gatilhos fora do módulo:** O e-mail de verificação é criado pelo módulo de auth (handler de `user.created` e caso de uso de reenvio), que usa `CreateEmailVerificationMessageUseCase`. Os demais e-mails nascem de handlers deste módulo (`user.created`, `user.email.verified`, `auth.password-change.changed`, `auth.password-change.block-started`).
- **Parâmetros Sensíveis:** Parâmetros de template que carregam credenciais (hoje `email-verification` v1 `verification_url`, lista em `SensitiveEmailTemplateParams`) são cifrados em repouso (AES-256-GCM via port `EmailTemplateParamsCipher`, sempre ativo; `EMAIL_TEMPLATE_PARAMS_ENCRYPTION_KEY` é obrigatória em API e worker) e removidos por `EmailMessage` ao entrar em estado terminal. O worker decifra só em memória (dual-read com legado em claro). Nunca logar valor nem envelope; falha de decifragem é `FAILED_PERMANENT` com `EMAIL_TEMPLATE_PARAMS_DECRYPTION_FAILED`.
