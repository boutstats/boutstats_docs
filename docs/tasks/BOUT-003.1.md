# BOUT-003.1 — USA Wrestling Data Adapter

**Статус спецификации: PROPOSED.** Не утверждает D-005/D-012 и не изменяет
DATA_CONTRACT `0.1.0-proposed`. Владелец: Станислав. Направление Data Engineering.
Дата: 31.12.2026.

## Цель и исходные материалы

Получить технически проверенный изолированный адаптер каталога турниров
USA Wrestling и подготовить минимальный пилот неперсональных метаданных.
Это отдельная задача от BOUT-004; рейтинг не рассчитывается.

- Backend main `53226ad283b49edd3707b0042dba4c2e8d99507f`.
- Docs main `2339a15e1da9f08c01247ffa2baf6aafe258e669`.
- [BOUT-003, отчёт](https://github.com/boutstats/boutstats_docs/blob/5181a9723bc466af416c1181122185bc41ce2ee1/docs/reports/BOUT-003.md)
  — дополнительный контекст открытого [PR #5](https://github.com/boutstats/boutstats_docs/pull/5),
  не влит в main.
- [DATA_SOURCES](../DATA_SOURCES.md), [DATA_CONTRACT](../DATA_CONTRACT.md),
  [DATABASE](../DATABASE.md), [ARCHITECTURE](../ARCHITECTURE.md),
  [DECISIONS](../DECISIONS.md).
- Целевой repo: [boutstats_backend](https://github.com/boutstats/boutstats_backend);
  ветка обоих repo: `task/bout-003.1-usaw-data-adapter`.
  Issue: [backend #10](https://github.com/boutstats/boutstats_backend/issues/10).
  Отчёт: backend `docs/reports/BOUT-003.1.md`.

## Scope

1. Native Fetch + Cheerio без новых зависимостей; самостоятельный модуль,
   не подключённый к API, БД, расписанию и существующему synthetic pipeline.
2. Только HTTPS GET `https://www.usawmembership.com/usaw_results`.
   Колонки Event, Date, Actions; ссылки `/usaw_results/{id}/results` и
   `/usaw_results/{id}/placements`. Не открывать эти action URL.
3. Ограниченный пилот: максимум один запрос к первой странице и 25
   просматриваемых строк, без пагинации/архива/повторных запросов.
   Параметры не могут повысить эти потолки в BOUT-003.1.
4. Строгая проверка origin, путей и совпадения ID обеих ссылок,
   запрет redirect, timeout запроса и тела, ограничение размера тела,
   обработка HTTP/сетевых ошибок, CAPTCHA/login wall/restrictions;
   немедленная остановка без обхода, proxy и retries.
5. Не угадывать дисциплину, возраст, регион или отсутствующие поля.
   Невалидные строки — диагностика без raw HTML. Повтор кандидата с теми же
   метаданными — duplicate; противоречащие метаданные — конфликт,
   исключение кандидата из возвращаемого набора. Не merge по имени,
   не считать ID устойчивым до D-012.
6. Изолированный JSON/DTO; без публичного endpoint и frontend-изменений.

## PROPOSED DTO наблюдения (не подтверждённый турнир)

| Поле | Тип и смысл |
|---|---|
| dataKind | synthetic-test-data / source-observation; синтетика не выдаётся за реальные данные |
| source | usaw-results (предложенный код источника DATA_CONTRACT) |
| tournamentExternalId | digit string из обоих URL, кандидат идентичности |
| tournamentName | непустой текст Event |
| eventDate | YYYY-MM-DD, проверенный календарь MM/DD/YYYY |
| resultsUrl | разрешённый абсолютный HTTPS URL Results |
| placementsUrl | разрешённый абсолютный HTTPS URL Placements |
| catalogUrl | фиксированный URL происхождения |
| retrievedAt | ISO UTC datetime наблюдения |

Этот DTO не является утверждённым frontend/API-контрактом или Validated
bout-контрактом. Не хранить реальные турниры по нему до подтверждения
D-005/D-012 и дисциплины (в Prisma обязательный disciplineId).
Предложенный mapping и пробелы — в отчёте backend.

## Pilot gate

Поручение владельца допускает 1 контрольный запрос только при успешных
синтетических тестах и подтверждённой допустимости доступа.
BOUT-003 фиксирует отсутствие явного основания для использования источника
и статус BLOCKED. Пока это не изменилось, live-запуск не выполняется.
Явный параметр live-режима в коде не является юридическим разрешением.
Полный HTML, cookies, сведения о спортсменах не сохраняются и не публикуются.

## Acceptance criteria

- AC-01: отдельный адаптер подтверждённой структуры, DTO, обе action-ссылки
  валидируются, но не запрашиваются.
- AC-02: fixtures исключительно синтетические; даты, пропуски, дубли,
  повторный импорт, конфликт ID, лимиты, HTTP/HTML access block,
  timeout, редирект и сетевые ошибки проверены.
- AC-03: один GET / <=25 строк при пройденных тестах и подтверждённом
  разрешении либо документированный BLOCKED; без персональных результатов.
- AC-04: сопоставление с Tournament/ExternalTournamentIdentity; схема,
  production PostgreSQL, frontend, BOUT-004 и математика не затронуты.
- AC-05: npm test, npm run test:e2e, npm run typecheck, npm run lint,
  npm run build; отчёт с фактическими выходами и ограничениями.
- AC-06: Issue, локальный commit/push, PR backend и docs (если GitHub
  позволяет); никакого merge, deploy, закрытия Issue или принятия решений.

Статус реализации: READY_FOR_REVIEW либо BLOCKED с указанием причин.
После снятия блокеров владелец отдельно передаёт PR на независимый review.
