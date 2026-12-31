---
area: auth
type: decision
status: current
related:
  - ../redis-keys.md
  - ./atomic-lua-scripts.md
---

# Hash tags para compatibilidade com Redis Cluster

## Decisão

Todas as chaves da projeção por usuário incluem `{userId}` como hash tag.

## Motivos

- Scripts Lua multi-key exigem que todas as chaves estejam no mesmo slot em
  Redis Cluster.
- O formato das chaves já é compatível com Redis Cluster, mesmo que a topologia
  em uso não exija isso.

## Consequências

- As seis chaves operacionais de um usuário compartilham o mesmo slot.
- As chaves técnicas por IP e JTI não participam desses scripts. O script do
  limitador usa duas chaves sem hash tag em comum e, portanto, não possui essa
  compatibilidade.
- O formato das chaves passa a fazer parte do contrato de infraestrutura.
