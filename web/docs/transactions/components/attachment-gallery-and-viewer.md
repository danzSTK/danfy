---
area: transactions
type: component
status: current
last_reviewed: 2026-12-31
related:
  - ../README.md
  - ../concepts/transaction-attachments-model.md
  - ../flows/manage-attachments.md
  - ../decisions/lazy-attachment-fetching-and-cache.md
  - ../decisions/dual-reordering-drag-and-accessible-menu.md
  - ./transaction-screen-components.md
  - ../reference/api-and-contracts.md
---

# Galeria de Anexos, Staging e Lightbox

Este documento detalha os componentes responsáveis pela sinalização, upload, staging local, reordenação e visualização em tela cheia de comprovantes em `src/features/transactions/components/`.

## Árvore de Componentes

```text
Listagem (TransactionRow / TransactionMobileItem)
└── TransactionAttachmentBadge (atoms/)

TransactionDetailsSheet / TransactionFormSheet (modo edit)
└── TransactionAttachmentsGallery (organisms/)
    ├── TransactionAttachmentThumbnail (molecules/) × N (0..3)
    │   └── Menu acessível ("...") [Mover para esquerda | Mover para direita | Excluir comprovante]
    ├── TransactionAttachmentUploadCard (molecules/)  [quando attachments.length < 3]
    └── TransactionAttachmentImageViewer (organisms/) [portal fullscreen]

TransactionFormSheet (modo create)
└── TransactionStagedAttachmentsField (organisms/)
    ├── TransactionAttachmentThumbnail (molecules/) × N (0..3)
    ├── TransactionAttachmentUploadCard (molecules/)  [quando staged.length < 3]
    └── TransactionAttachmentImageViewer (organisms/) [portal fullscreen]
```

## Inventário por Camada (Atomic Design)

### 1. `TransactionAttachmentBadge` (Atom)
- **Responsabilidade:** exibir na listagem (`TransactionRow` e `TransactionMobileItem`) a quantidade de anexos vinculados (`X anexo(s)`).
- **Semântica:** ícone `Paperclip` com texto conciso (`1 anexo` / `N anexos`, também em `title` e `aria-label`); variante `compact` nos cards mobile; retorna `null` quando `count <= 0`. A listagem só o renderiza quando `attachmentsCount` é positivo.

### 2. `TransactionAttachmentThumbnail` (Molecule)
- **Responsabilidade:** renderizar a miniatura retangular (`object-cover`) de um comprovante (persistido ou em staging), oferecer reordenação por arraste (HTML5 drag-and-drop, habilitado quando há mais de um anexo e nenhuma mutação em andamento), menu acessível (`...`) e clique principal para abrir o lightbox.
- **Estados:** normal, hover, foco dentro do cartão (`focus-within`) e em mutação (`opacity-60`, sem eventos de ponteiro).
- **Acessibilidade:** o menu `...` oferece explicitamente **"Mover para esquerda"**, **"Mover para direita"** (desabilitados no primeiro e no último item) e **"Excluir comprovante"** (ver [`DEC-TRX-004`](../decisions/dual-reordering-drag-and-accessible-menu.md)).

### 3. `TransactionAttachmentUploadCard` (Molecule)
- **Responsabilidade:** área interativa para adicionar novo comprovante; visível apenas enquanto o total for menor que `3`.
- **Interações:** suporta drag-and-drop de arquivo e clique para abrir o seletor nativo do sistema (`accept` com `.png`, `.jpg`, `.jpeg`, `.webp`), validando quantidade (o lote inteiro é recusado se exceder as vagas restantes), MIME (`image/jpeg`, `image/png`, `image/webp`) e tamanho máximo (`5 MB`) antes do envio, com toast destrutivo em caso de violação.

### 4. `TransactionAttachmentsGallery` (Organism)
- **Responsabilidade:** orquestrar `useTransactionAttachments`, `useAddTransactionAttachments`, `useReorderTransactionAttachments` e `useDeleteTransactionAttachment` para transações já persistidas (`TransactionDetailsSheet` e `TransactionFormSheet` em modo `edit`).
- **Responsividade:**
  - **Mobile:** faixa horizontal com rolagem suave por toque, `snap-x` e *peek* da próxima imagem.
  - **Desktop:** ocultação da barra de rolagem nativa, navegação por botões `<` e `>` combinados a degradês laterais de fade.
- **Gaps observados no código atual:**
  - A query usa `enabled: isEligible` sem restringir a `attachmentsCount > 0` em modo detalhes.
  - Falha na query de listagem ainda não renderiza `ApiErrorAlert` inline.
  - A ação **Excluir** no menu `...` executa a mutação imediatamente sem modal de confirmação.

### 5. `TransactionStagedAttachmentsField` (Organism)
- **Responsabilidade:** gerenciar em estado local (memória do formulário, via `URL.createObjectURL`) até 3 comprovantes durante a criação de uma nova receita ou despesa (`TransactionFormSheet` modo `create`) e na importação de NFC-e (slot `renderAttachmentsField` do `FiscalNoteReaderSheet`, em `TransactionsPage`). É exportado pelo barrel público do módulo.
- **Reutilização e ciclo de vida:** reutiliza `TransactionAttachmentThumbnail`, `TransactionAttachmentUploadCard` e `TransactionAttachmentImageViewer`, revoga `objectURL` ao remover/desmontar e entrega os arquivos para um único upload (`uploadTransactionAttachments`) logo após `POST /transactions` (ou a importação) concluir com sucesso.

### 6. `TransactionAttachmentImageViewer` (Organism)
- **Responsabilidade:** modal overlay em tela cheia (fundo escuro translúcido) para inspeção do comprovante em alta resolução.
- **Recursos:** zoom de `1x` a `3x` (botões de aumentar/diminuir em passos de `0.5x`, duplo clique alternando `1x` e `2.2x`, e botão de redefinir), pan com arraste (pointer capture) quando ampliado, contador `X de Y`, navegação entre anexos por botões ou setas (`ArrowLeft`, `ArrowRight`) e fechamento via `Esc` ou botão dedicado.
