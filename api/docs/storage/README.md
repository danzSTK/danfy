---
area: storage
type: architecture
status: current
last_reviewed: 2026-12-31
related:
  - ../assets/README.md
  - ./Dados%20iniciais%20%28manuais%29.md
---

# Object Storage

Object Storage é uma capacidade técnica compartilhada para armazenar e remover objetos binários fora do PostgreSQL. A implementação atual usa o SDK S3 da AWS contra a API compatível com S3 da Cloudflare R2.

Esta camada não é um domínio de negócio. Ela não sabe o que é usuário, avatar, comprovante ou anexo. Esses significados pertencem aos módulos consumidores e ao [módulo Assets](../assets/README.md).

## Documentos desta pasta

- [Object Storage](./README.md) — este documento: contrato, adapter R2, buckets, URLs e configuração.
- [Estudo inicial de Object Storage](./Dados%20iniciais%20%28manuais%29.md) — rascunho histórico (`status: historical`), substituído por este documento e pelo [módulo Assets](../assets/README.md); não descreve o estado atual.

## Responsabilidade

Object Storage deve:

- esconder SDK, endpoint, credenciais e detalhes específicos do R2;
- oferecer um contrato pequeno para operações sobre bucket e key;
- receber bucket e key já definidos pela aplicação;
- enviar e remover bytes;
- consultar a existência e a metadata técnica do objeto (`headObject`);
- construir a URL pública usando configuração do ambiente;
- traduzir falhas do SDK para erros técnicos conhecidos pela aplicação;
- permitir substituir o provider sem contaminar módulos consumidores.

Object Storage não deve:

- persistir linhas em `assets`;
- escolher `userId`, `purpose` ou status;
- gerar regras específicas de key para cada domínio;
- validar ownership;
- processar imagens com Sharp;
- validar tipos de arquivo com `file-type`;
- decidir o ciclo de troca de avatar;
- publicar eventos de domínio.

## Estrutura atual

```text
api/src/shared/object-storage/
├── index.ts
├── object-storage.module.ts
├── object-storage.tokens.ts
├── adapters/
│   └── s3-object-storage.adapter.ts
├── contracts/
│   ├── index.ts
│   ├── object-storage.interface.ts
│   └── object-storage.types.ts
├── errors/
│   ├── index.ts
│   ├── object-storage-error.mapper.ts
│   └── object-storage.error.ts
└── providers/
    └── s3-client.provider.ts
```

`ObjectStorageModule` é infraestrutura compartilhada porque vários módulos podem armazenar objetos, mas somente o adapter conhece `@aws-sdk/client-s3`.

## Contrato atual

O port trabalha com conceitos técnicos e não com entidades de domínio:

- colocar um objeto em `bucket + key` (`putObject`) com `Cache-Control` condicional por bucket;
- remover um objeto de forma idempotente (`deleteObject`);
- verificar se um objeto existe e obter sua metadata técnica (`headObject`, que devolve `null` quando o objeto não existe);
- baixar bytes do objeto (`getObject`) para processamento e otimização assíncrona;
- montar URL pública sem persistir essa URL (`buildPublicUrl`);
- gerar URLs assinadas temporárias (`buildSignedReadUrl`) para leitura de objetos em bucket privado.

O contrato não deve receber `Asset`, `User` ou DTO HTTP.

## Cloudflare R2

Decisões:

- usar compatibilidade S3 por meio do SDK oficial da AWS;
- configurar endpoint, account id, access key, secret e buckets fora do código;
- operar com topologia de duplo bucket (Bucket Público e Bucket Privado);
- manter o bucket público para objetos abertos (avatares e logos institucionais do catálogo de contas) e o bucket privado para dados sensíveis (anexos de transações);
- não usar presigned upload direto: os bytes transitam pela API, que valida magic bytes e limites antes de enviar ao R2;
- não persistir endpoint nem URLs completas no banco;
- não colocar o nome do bucket dentro da storage key.

## Configuração

O R2 é configurado por variáveis de ambiente, lidas em `api/src/config/object-storage.config.ts` e validadas no boot (`api/src/config/config.module.ts`). Todas são obrigatórias:

| Variável                 | Uso                                                                  |
| ------------------------ | -------------------------------------------------------------------- |
| `R2_ENDPOINT`            | endpoint S3 compatível usado pelo `S3Client` (região `auto`)         |
| `R2_ACCOUNT_ID`          | identificador da conta Cloudflare                                    |
| `R2_ACCESS_KEY_ID`       | credencial de acesso aos buckets                                     |
| `R2_SECRET_ACCESS_KEY`   | segredo da credencial                                                |
| `R2_PUBLIC_BUCKET_NAME`  | bucket público (`publicBucketName`)                                  |
| `R2_PRIVATE_BUCKET_NAME` | bucket privado (`privateBucketName`)                                 |
| `R2_PUBLIC_BASE_URL`     | URL base (URI válida) do domínio público conectado ao bucket público |

Descrição detalhada de cada variável em [`../configuration.md`](../configuration.md).

## URL Pública

O R2 guarda o objeto em `bucket + key`. A URL é derivada em tempo de resposta:

```text
{publicBaseUrl}/{storageKey}
```

`publicBaseUrl` é o domínio público conectado ao bucket público e, por isso, o nome do bucket não aparece novamente no path. O adapter remove barras finais de `publicBaseUrl`, codifica cada segmento da key e rejeita a construção de URL pública para qualquer bucket diferente do `publicBucketName` configurado (`OBJECT_STORAGE_PUBLIC_URL_UNAVAILABLE`).

Separar `publicBaseUrl` da key permite trocar domínio público, CDN ou configuração do ambiente sem atualizar todas as linhas de `assets`.


## Bucket Privado e Presigned URLs

Comprovantes de despesas e receitas contêm dados pessoais sensíveis (CPFs, nomes, chaves PIX e valores). Por isso, ficam confinados ao bucket privado (`R2_PRIVATE_BUCKET_NAME`).

O acesso aos objetos privados ocorre através de **Presigned URLs** geradas pelo `@aws-sdk/s3-request-presigner`:

- **Expiração no R2:** 300 segundos (5 minutos), valor padrão de `expiresInSeconds`;
- **Cache Orientado ao Cliente (`cacheMaxAgeSeconds`):** 240 segundos (4 minutos) para sincronização e reuso seguro de cache no TanStack Query com margem de segurança de 60 segundos;
- **Isolamento de Segurança:** O método `buildSignedReadUrl` rejeita qualquer tentativa de emissão de URL assinada para buckets diferentes do bucket privado configurado (`PRIVATE_URL_UNAVAILABLE`).

## Políticas de Cache por Bucket

No envio (`putObject`), o adapter aplica headers `Cache-Control` distintos:

- **Bucket Público:** `Cache-Control: public, max-age=31536000, immutable` (assets imutáveis com cache longo de 1 ano em CDN e navegador);
- **Bucket Privado:** `Cache-Control: private, max-age=300` (impede cache compartilhado em proxies ou CDNs públicas e alinha à janela máxima de 5 minutos da URL assinada).

## Checksum

A plataforma mantém SHA-256 em hexadecimal minúsculo no domínio e no PostgreSQL. O header S3 `ChecksumSHA256` exige Base64, então o adapter valida o hexadecimal e converte somente na fronteira antes do `PutObjectCommand`.

## Falhas E Observabilidade

Erros brutos do SDK não atravessam o contrato. O adapter os traduz para `ObjectStorageError`, incluindo operação, código técnico, retry, status HTTP do provider, request id e quantidade de tentativas quando disponíveis.

Casos esperados não são tratados como falha:

- `HEAD` de objeto ausente retorna `null`;
- `DELETE` de objeto ausente retorna sucesso idempotente.

Falhas de acesso, configuração, rate limit, indisponibilidade, timeout e rede recebem códigos técnicos diferentes. A camada de aplicação decidirá como convertê-los em estado do asset ou `ApplicationError`.

Logs podem conter operação, bucket, key, request id e código técnico. Nunca devem conter credenciais, corpo completo do objeto ou segredo retornado pelo provider.

## Consumidores

Cada consumidor define seus próprios limites e processamento antes de chamar Object Storage. Essas regras não pertencem ao adapter R2.

- `users`: o fluxo de [Update user avatar](../users/flows/update-user-avatar.md) limita imagens a 5 MB, usa Sharp e `file-type` e grava no bucket público.
- `transactions`: os anexos ficam no bucket privado e são lidos por URL assinada ([decisão](../transactions/decisions/private-bucket-and-presigned-urls.md), [fluxo de adição](../transactions/flows/add-transaction-attachment.md)).
- `accounts`: os logos institucionais do catálogo de templates ficam no bucket público, sem registro em `assets` ([decisão](../accounts/decisions/institutional-template-assets-use-controlled-storage.md)).
- `assets`: remove fisicamente os objetos descartados (ver [Assets](../assets/README.md)).

## Estado Atual

Já existem:

- contrato `IObjectStorage`;
- adapter `S3ObjectStorageAdapter`;
- provider configurado do `S3Client`;
- configuração validada do R2;
- upload, head, delete, download (`getObject`), construção de URL pública e URL assinada de leitura para o bucket privado;
- política de `Cache-Control` por bucket;
- tradução tipada de falhas S3 e de rede;
- testes unitários do adapter e do mapper de erros;
- casos de uso de avatar e de anexos de transação que coordenam Assets e Object Storage;
- limpeza assíncrona do asset substituído ou removido.
