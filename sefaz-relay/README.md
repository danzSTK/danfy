# @danfy/sefaz-relay

Micro-serviço HTTP regional no Brasil (Vercel `gru1`, pronto para adaptador AWS Lambda `sa-east-1`) que atua como relay autenticado entre a Danfy API e os endpoints das SEFAZs estaduais.

## Contrato HTTP (`v1`)

### `GET /api/v1/health`

Endpoint leve de saúde (sem autenticação e sem chamadas externas). Aceita `GET` e `HEAD`; outros métodos retornam `405`:

```json
{
  "ok": true,
  "service": "sefaz-relay",
  "protocolVersion": "v1",
  "region": "gru1",
  "supportedUfs": ["22", "23"]
}
```

### `POST /api/v1/sefaz-relay`

Headers:
- `Content-Type: application/json`
- `X-Relay-Secret: <FISCAL_NOTES_BR_RELAY_SECRET>` (obrigatório; mínimo 32 caracteres)
- `X-Request-Id: <correlation-id>` (opcional; aceito se casar `^[A-Za-z0-9._-]{1,128}$`, senão o relay gera um UUID; propagado no header de resposta e nos logs estruturados Zero-PII)

Operações suportadas (allowlist fechada — sem URL/host livre do cliente):
- `uf: "23"`, `operation: "qrcode_v2"` → `POST http://nfce.sefaz.ce.gov.br/nfce/api/notasFiscal/qrcodev2/`
- `uf: "23"`, `operation: "qrcode_v3"` → `POST http://nfce.sefaz.ce.gov.br/nfce/api/notasFiscal/qrcodev3/`
- `uf: "22"`, `operation: "key_lookup"` → `GET https://www.sefaz.pi.gov.br/nfce/api/consultaInfoChave?chave=<accessKey>&data=&total=`

Respostas:
- **HTTP `200` (`ok: true`)**: resposta recebida da SEFAZ dentro de 1 MiB (`upstreamStatus`, `upstreamContentType`, `body`, `durationMs`, `region`).
- **HTTP `200` (`ok: false`, `failureOrigin: "sefaz"`)**: falha de transporte na SEFAZ (`UPSTREAM_TIMEOUT`, `UPSTREAM_RESPONSE_TOO_LARGE`, `UPSTREAM_NETWORK_ERROR`).
- **HTTP `400` / `401` / `405` / `413` / `500` (`ok: false`, `failureOrigin: "relay"`)**: falha de contrato (`RELAY_INVALID_REQUEST`), autenticação (`RELAY_UNAUTHORIZED`), método (`RELAY_METHOD_NOT_ALLOWED`), payload > 4 KiB (`RELAY_PAYLOAD_TOO_LARGE`) ou configuração (`RELAY_NOT_CONFIGURED`).

Contrato completo, segredos, timeouts, observabilidade e runbook em [SEFAZ Relay: Contrato e Operação](../api/docs/fiscal-notes/reference/sefaz-relay-contract-and-operations.md).

## Variáveis de Ambiente

| Variável | Obrigatória | Padrão | Descrição |
| --- | --- | --- | --- |
| `FISCAL_NOTES_BR_RELAY_SECRET` | Sim | — | Segredo compartilhado com a Danfy API (mínimo 32 caracteres). Sem ele o relay falha fechado (`500 RELAY_NOT_CONFIGURED`). |
| `RELAY_UPSTREAM_TIMEOUT_MS` | Não | `6000` | Timeout interno para chamadas às SEFAZs (clamp `1000..8000` ms). |
| `VERCEL_REGION` | Não | `local` | Região reportada no health/envelopes/logs (injetada pela Vercel como `gru1`). |

## Execução Local e Validações (Node 24)

```bash
cd sefaz-relay
npm ci
npm run format:check # `npm run format` aplica a formatação
npm run lint:check
npm run typecheck
npm run build
npm test
```

## Deploy Controlado (Release)

- `vercel.json` trava a execução em `regions: ["gru1"]`, `framework: null`, `buildCommand: ""` e `outputDirectory: "."`.
- O auto-deploy por push na Vercel deve permanecer **desabilitado** (ou bloqueado via Ignored Build Step).
- O deploy de produção ocorre exclusivamente via `.github/workflows/backend-cd.yml` (job `deploy-sefaz-relay`, disparado em `release: published` não-prerelease quando `sefaz-relay/` mudou desde o último deploy do relay, antes do `deploy-production` da API na VPS).
- Quando o deploy ocorre via CLI dentro de `working-directory: sefaz-relay`, o `Root Directory` do projeto na Vercel deve permanecer vazio (`.`).
