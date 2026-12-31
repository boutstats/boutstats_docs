# BOUT-004 — Rating Engine Integration Contract

Статус: READY_FOR_REVIEW · Тип: contract + synthetic backend implementation · Предыдущие задачи: BOUT-002, BOUT-003.

Предложенные правила этого документа имеют статус **PROPOSED**. Они не становятся ACCEPTED без явного решения владельца и согласования с отдельным математическим разработчиком. D-001, D-002, D-006, D-007, D-008, D-009, D-010 и D-011 остаются OPEN.

## Цель

Подготовить предварительный технический контракт взаимодействия NestJS backend с внешним математическим ядром рейтинга, разрабатываемым отдельным специалистом. Математическое ядро не разрабатывается (D-017).

## Контекст

- Документация: `2339a15e1da9f08c01247ffa2baf6aafe258e669` (`origin/main` boutstats_docs).
- Backend: `53226ad283b49edd3707b0042dba4c2e8d99507f` (`origin/main` boutstats_backend).
- Дополнительный контекст BOUT-003: [PR #5](https://github.com/boutstats/boutstats_docs/pull/5), SHA `5181a9723bc466af416c1181122185bc41ce2ee1`. BOUT-003 не влит в `main` на момент старта; реальный импорт остаётся BLOCKED.
- Связанные спецификации: [BOUT-002](BOUT-002.md), [BOUT-003](BOUT-003.md).
- Справочник ядра: [RATING_MODEL.md](../RATING_MODEL.md).
- Канонический контракт схватки: [DATA_CONTRACT.md](../DATA_CONTRACT.md) (`0.1.0-proposed`).
- Концептуальная схема: [DATABASE.md](../DATABASE.md).
- Issue docs: https://github.com/boutstats/boutstats_docs/issues/6
- Issue backend: https://github.com/boutstats/boutstats_backend/issues/8

## Границы

- Не разрабатывать, не проектировать и не проверять математическое ядро, формулы, Elo/WHR/MWHR, RD, вероятности и backtest (D-017).
- Не выбирать язык ядра, transport, HTTP/gRPC, CLI, отдельный сервис или способ размещения (D-009 OPEN).
- Не изменять Prisma-схему, не создавать и не применять миграции, не обращаться к production PostgreSQL.
- Не использовать реальные данные USA Wrestling.
- Не менять frontend.
- Не реализовывать production-публикацию, worker, очередь и Railway Scheduler.
- Не выполнять merge и deploy.
- Не закрывать OPEN-решения и не считать контракт ACCEPTED.

## Требуемый результат

1. Транспортонезависимый предварительный входной и выходной контракт: [RATING_ENGINE_CONTRACT.md](../RATING_ENGINE_CONTRACT.md).
2. Этапы: Validated matches → Versioned data snapshot → Rating Engine Input → External Rating Engine → Rating Engine Output → Technical Validation → Storage / Publication.
3. Техническая проверка обязательных полей, идентичностей, повторяющихся схваток и принадлежности победителя к участникам.
4. Правила включения особых исходов и eligibility остаются предметом согласования.
5. Минимальный backend-модуль: TypeScript interfaces, проверка схем, сериализация синтетических данных, интерфейс адаптера, статические mock-ответы, unit-тесты.
6. Mock-ответы содержат явно вымышленные заранее заданные значения без расчёта рейтинга.
7. Таблица соответствия выходного контракта сущностям RatingRun, RatingHistory, CurrentRating, PublishedRatingVersion и PublishedRatingSnapshot. Недостатки схемы — предложения, без изменения Prisma.
8. Перечень вопросов для отдельного математического разработчика.
9. Открытые решения явно обозначены.

## Критерии приёмки

- Подготовлены предварительные входной и выходной контракты.
- Реализованы статические mock-ответы.
- Проверены технические сценарии корректных и некорректных данных.
- Подготовлено сопоставление с Prisma.
- Сформирован перечень вопросов для отдельного математического разработчика.
- Открытые решения явно обозначены.
- Контракт остаётся PROPOSED.
- Статус отчёта READY_FOR_REVIEW, не ACCEPTED.

## Проверки

Backend: `npm test`, `npm run test:e2e`, `npm run typecheck`, `npm run lint`, `npm run build`.

Docs: наличие спецификации и контракта, согласованность статусов PROPOSED/OPEN, отсутствие математических формул как реализованного решения, отсутствие реальных персональных данных.
