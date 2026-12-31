# BOUT-003.2 — Tournament Persistence & API

**Статус спецификации: PROPOSED.** Не утверждает D-005/D-012 и не изменяет
DATA_CONTRACT `0.1.0-proposed`. Владелец: Станислав. Направление Backend & Architecture.
Дата: 31.12.2026.

## Цель и исходные материалы

Подготовить технический слой хранения наблюдений каталога USA Wrestling и
изолированный синтетический API чтения для будущего frontend. Использовать
адаптер Native Fetch + Cheerio из BOUT-003.1. Реальный источник остаётся
BLOCKED до согласования D-005/D-012.

- Backend main `2ef34a8fe0a989fb8c48e8a6848a1a6afdbf4527`.
- Docs main `8f3c3a5ce92567adf8034a23d320314e5bbe4880`.
- Предыдущие задачи BOUT-003, BOUT-003.1 и BOUT-004 влиты в `main`.
- [DATA_SOURCES](../DATA_SOURCES.md), [DATA_CONTRACT](../DATA_CONTRACT.md),
  [DATABASE](../DATABASE.md), [ARCHITECTURE](../ARCHITECTURE.md),
  [DECISIONS](../DECISIONS.md), [QA](../QA.md).
- Предложение хранения и API: [TOURNAMENT_CATALOG_STORAGE](../TOURNAMENT_CATALOG_STORAGE.md).
- Целевые repo: [boutstats_backend](https://github.com/boutstats/boutstats_backend),
  [boutstats_docs](https://github.com/boutstats/boutstats_docs).
  Ветка обоих repo: `task/bout-003.2-tournament-persistence-api`.
  Issue: [backend #12](https://github.com/boutstats/boutstats_backend/issues/12),
  [docs #9](https://github.com/boutstats/boutstats_docs/issues/9).
  Отчёт: backend `docs/reports/BOUT-003.2.md`.

## Scope

1. Сравнить запись каталога сразу в `Tournament`/`ExternalTournamentIdentity`
   и отдельный слой наблюдений. Предпочтительный вариант для рассмотрения —
   наблюдения внутри существующей PostgreSQL, без второй БД.
2. Подготовить PROPOSED Prisma-модели. Не менять действующую схему и не
   создавать миграции до решения владельца.
3. Реализовать интерфейс репозитория наблюдений и in-memory реализацию.
   Хранить поля DTO BOUT-003.1 и технические сведения импорта/конфликта.
4. Повтор без дублей одинаковых наблюдений; обнаружение изменения метаданных;
   сохранение предыдущего наблюдения при конфликте; разделение synthetic/source;
   без merge по названию; без автопреобразования в `Tournament`.
5. Изолированный `GET /api/synthetic/tournaments`: список, поиск, даты,
   сортировка, ограниченная пагинация, `total`, метка Synthetic Test Data.
   API не скрейпит источник на каждый запрос. Маршрут выключен вне demo/test.
6. Не внедрять неподтверждённые правила идентичности как ACCEPTED.
7. QA review: безопасная пагинация, атомарность неуспешного in-memory импорта,
   сохранение диагностики адаптера отдельно от счётчиков репозитория и изоляция
   synthetic-сервиса от `source-observation`.

## Acceptance criteria

- AC-01: сравнение подходов хранения и PROPOSED структура без изменения Prisma.
- AC-02: in-memory репозиторий покрывает DTO, повтор, конфликт и разделение dataKind.
- AC-03: synthetic HTML → Fetch + Cheerio → DTO → repository → API.
- AC-04: поиск, фильтр дат, сортировка, пагинация, пустой результат, некорректные параметры, включая небезопасные целые и offset.
- AC-04a: неуспешный импорт не меняет текущие наблюдения частично; диагностика адаптера сохраняется отдельно; synthetic-сервис не отдаёт `source-observation`.
- AC-05: нет production PostgreSQL, нет обращений к USA Wrestling, нет регрессий
  BOUT-003.1, BOUT-004 и synthetic demo.
- AC-06: npm test, npm run test:e2e, npm run typecheck, npm run lint, npm run build.
- AC-07: Issue, commit/push, PR backend и docs; без merge, deploy и закрытия OPEN.

Статус реализации: READY_FOR_REVIEW либо BLOCKED с указанием причин.
READY_FOR_REVIEW не означает принятие владельцем.
