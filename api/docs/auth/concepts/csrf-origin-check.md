---
area: auth
type: concept
status: current
related:
  - ./cookie-based-auth.md
  - ../reference/cookies.md
---

# CSRF e Origin Check

Como a autenticação usa cookies, métodos mutáveis precisam de proteção contra origens indevidas.

O `OriginGuard` global valida `Origin` ou `Referer` para métodos não seguros.

Regras:

- `GET`, `HEAD` e `OPTIONS` são métodos seguros.
- Requisições CLI sem `Origin` e sem `Referer` são aceitas.
- Browsers precisam usar origem permitida: basta `Origin` ou `Referer` estar na lista; caso contrário a resposta é `403`.
- `CSRF_ALLOWED_ORIGINS` (lista separada por vírgulas) é obrigatória na API e deve conter as origens do frontend; sem nenhuma origem a aplicação não sobe.
- Se usar Swagger em `/docs`, inclua também a origem da API (`APP_URL`).
