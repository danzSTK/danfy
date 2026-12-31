---
area: users
type: reference
status: current
---

# Invariantes de Users

## `firstName`

O primeiro nome é exibido na saudação (`first_name`) de e-mails transacionais enviados
a qualquer endereço informado no cadastro público. Por isso não pode ser texto livre
(issue #180).

- Aceita `null` (sem nome).
- Após `trim`, tem de 2 a 50 caracteres (`USER_FIRST_NAME_MIN_LENGTH` /
  `USER_FIRST_NAME_MAX_LENGTH`).
- Contém apenas letras Unicode e marcas combinantes (`\p{L}`, `\p{M}`), separadas por um
  único espaço, hífen ou apóstrofo (`'` ou `’`) — `USER_FIRST_NAME_REGEX`.
- As palavras `http`, `https` e `www` são rejeitadas.
- Aplicada de forma idêntica no DTO de cadastro (`RegisterDto`), no DTO de atualização
  de perfil (`UpdateUserProfileDto`), na entidade (`User.create` e
  `User.changerFirstName`, que lançam `InvalidUserError` / `INVALID_USER`) e no schema do
  contrato de parâmetros de todos os templates de e-mail (`first_name`).
- `User.reconstitute` **não** valida: contas anteriores à regra mantêm o valor
  persistido. Mudar o nome exige um valor válido (ou `null`).
- Dados legados fora da regra nunca chegam ao e-mail: a montagem dos parâmetros usa a
  saudação neutra `cliente` (`EMAIL_GREETING_FALLBACK_NAME`) e não define nome de
  destinatário. Sem `firstName`, usa a parte local do e-mail somente se ela também
  respeitar a regra; caso contrário, `cliente`.
- Login Google: o primeiro token do `displayName` só vira `firstName` se respeitar a
  regra; caso contrário a conta é criada sem `firstName` em vez de rejeitar o login.

## `lastName`

Apenas tamanho (2 a 255 caracteres). Não é usado em e-mails.

## `username`

- Normalizado com `trim` e lowercase antes de validar e persistir (`UserName.create`).
- De 3 a 50 caracteres (`USER_NAME_MIN_LENGTH` / `USER_NAME_MAX_LENGTH`), apenas letras, números, `_` e `-` (`USER_NAME_REGEX`). Violação do formato lança `INVALID_USERNAME_FORMAT`.
- Único globalmente (constraint `UQ_user_name`); conflito vira `USERNAME_ALREADY_EXISTS`.
- Pode ser `null` (conta ainda sem username).

## Avatar

- `avatar_asset_id` é único (`UQ_users_avatar_asset_id`): um asset é avatar atual de no máximo um usuário.
- Entrada de até 5 MB (`USER_AVATAR_MAX_INPUT_BYTES`) e 25 milhões de pixels (`USER_AVATAR_MAX_INPUT_PIXELS`); JPEG, PNG ou WebP detectados pelos bytes. A saída é sempre WebP 512x512, qualidade 82.
- O usuário só referencia asset `READY`; a referência muda na mesma transação que torna o asset `READY`.
