# BOUT-003.3 — Tournaments UI

**Статус спецификации: PROPOSED.** Не утверждает публичную страницу Tournaments
в scope MVP (FR-011), не закрывает D-005/D-012 и не изменяет DATA_CONTRACT
`0.1.0-proposed`. Владелец: Станислав. Направление Frontend & UI/UX.
Дата: 31.12.2026.

## Цель и исходные материалы

Реализовать рабочую демонстрационную страницу каталога турниров, подключённую
к существующему NestJS API BOUT-003.2. Это техническая демонстрация чтения
синтетического каталога, а не продуктовая страница Tournaments.

- Frontend main `cec1bb576aeb4efbfec768dd4b5b18364d75d55a`.
- Backend main `1b6b7bd44f15fd085733f3a918cc83783630893f`.
- Docs main `8656a021c739f3c5e8f2f0ced83479784fbd3df4`.
- BOUT-003.2 прошёл независимый QA и влит в `main`:
  [backend PR #13](https://github.com/boutstats/boutstats_backend/pull/13),
  [docs PR #10](https://github.com/boutstats/boutstats_docs/pull/10).
- [REQUIREMENTS](../REQUIREMENTS.md), [ARCHITECTURE](../ARCHITECTURE.md),
  [QA](../QA.md), [GITHUB_WORKFLOW](../GITHUB_WORKFLOW.md),
  [DECISIONS](../DECISIONS.md).
- Контракт synthetic API: [TOURNAMENT_CATALOG_STORAGE](../TOURNAMENT_CATALOG_STORAGE.md)
  (PROPOSED) и [BOUT-003.2](BOUT-003.2.md).
- Целевые repo: [boutstats_frontend](https://github.com/boutstats/boutstats_frontend),
  [boutstats_docs](https://github.com/boutstats/boutstats_docs).
  Ветка обоих repo: `task/bout-003.3-tournaments-ui`.
  Issue: [frontend #5](https://github.com/boutstats/boutstats_frontend/issues/5),
  [docs #11](https://github.com/boutstats/boutstats_docs/issues/11).
  Отчёт: frontend `docs/reports/BOUT-003.3.md`.

## Scope

1. Сохранить Feature-Sliced Design: App Router, HTTP/DTO в `src/shared/api`,
   базовый URL в `src/shared/config`, страница в `src/_pages`, публичные API
   слайсов через `index.ts`.
2. Маршрут `/demo/tournaments`: заголовок Tournaments, маркировка Synthetic
   Test Data, поиск, фильтры дат, сортировка, направление, счётчик, пагинация,
   размер страницы, таблица, сброс фильтров.
3. Колонки только Tournament, Event Date, Event ID, Source. Не добавлять поля,
   которых нет в API. Не делать Results/Placements активными ссылками.
4. `GET /api/synthetic/tournaments` через текущий `getApiBaseUrl()` и
   `NEXT_PUBLIC_API_BASE_URL`. Серверные фильтрация, сортировка и пагинация.
   Сброс страницы при изменении фильтров. Защита от устаревших HTTP-ответов.
   Проверка DTO и `synthetic-test-data`. Ошибку API не подменять локальными данными.
5. English UI, light/dark, desktop/mobile, loading skeleton, empty, error с
   retry, отдельное состояние выключенного synthetic API при HTTP 404,
   клавиатура и доступность форм/таблицы.
6. Demo-флаг `NEXT_PUBLIC_BOUTSTATS_SYNTHETIC_CATALOG_UI`, выключенный по
   умолчанию. При выключенном флаге нет ссылки в навигации, маршрут недоступен,
   запросы к synthetic API не выполняются. При включённом флаге ссылка
   Tournaments в AppHeader. `NEXT_PUBLIC_*` применяется на этапе сборки Next.js.
7. Не переделывать главную, Database Dashboard и Synthetic Ingestion Dashboard.

## Acceptance criteria

- AC-01: страница получает восемь синтетических турниров из реального локального
  NestJS API BOUT-003.2.
- AC-02: поиск, фильтры, сортировка и пагинация работают через API.
- AC-03: loading, empty, error и disabled API состояния работают.
- AC-04: светлая и тёмная темы корректны; интерфейс адаптирован под mobile.
- AC-05: синтетические данные невозможно принять за реальные турниры.
- AC-06: при выключенном demo-флаге страница недоступна, ссылки нет, запросов нет.
- AC-07: существующие страницы работают без регрессий.
- AC-08: `npm run lint`, `npm run typecheck`, `npm run build`. Во frontend нет
  `npm test`; не заявлять прохождение отсутствующего test runner.
- AC-09: Issue, commit/push, PR frontend и docs; без merge, deploy и закрытия OPEN.

## Ограничения

- Backend-код и Prisma не изменять.
- Не обращаться к production PostgreSQL и USA Wrestling.
- Не создавать Railway-сервисы, не выполнять миграции, merge и deploy.
- Не реализовывать рейтинговые формулы и остальные продуктовые функции.
- Локальная проверка: backend с `BOUTSTATS_SYNTHETIC_CATALOG_API=1`,
  `BOUTSTATS_ISOLATE_DATABASE=1` и пустым или изолированным `DATABASE_URL`.
  Frontend обращается к локальному backend, не к Railway.
- D-005/D-012 остаются OPEN. FR-011 остаётся отложенной страницей MVP.

Статус реализации: READY_FOR_REVIEW либо BLOCKED с указанием причин.
READY_FOR_REVIEW не означает принятие владельцем.
