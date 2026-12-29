# Payment Saga Ledger

Pipeline de pagamentos e transferências com idempotência, ledger de partidas dobradas e Saga com compensação automática.

## Objetivo

Processar transferências com consistência, impedir cobrança duplicada e reverter etapas concluídas quando uma etapa posterior falhar.

## Stack prevista

- Backend: .NET 10 LTS
- Frontend: Angular 22
- PostgreSQL (transações ACID e ledger imutável)
- Redis (chave de idempotência)
- AWS: RDS, ElastiCache, SQS, CloudWatch

## Status

não iniciado

## Ordem de implementação

1. `distributed-rate-limiter`
2. `notification-engine`
3. `payment-saga-ledger` (este projeto)
4. `reconciliation-system`
