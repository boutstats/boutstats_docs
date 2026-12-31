# TOURNAMENT_CATALOG_STORAGE — наблюдения каталога и синтетический API

Статус: **PROPOSED**. Документ подготовлен в BOUT-003.2 и не является ACCEPTED-решением.
D-005 и D-012 остаются OPEN. Действующая Prisma-схема не изменяется, миграции не создаются.

## Зачем отдельный слой наблюдений

Каталог USA Wrestling даёт неперсональные метаданные турнира: кандидат Event ID,
название, дату и ссылки Results/Placements. Это наблюдение источника, а не
подтверждённый `Tournament`.

Два рассмотренных подхода:

| Подход | Суть | Почему недостаточен сейчас |
|---|---|---|
| Писать сразу в `Tournament` и `ExternalTournamentIdentity` | Каждая строка каталога становится подтверждённым турниром | `Tournament.disciplineId` обязателен, каталог дисциплину не даёт. Устойчивость Event ID не подтверждена. `ExternalTournamentIdentity.tournamentId` обязателен и тянет создание `Tournament`. Нет колонок для `placementsUrl`, `catalogUrl`, `retrievedAt`, `dataKind` и конфликта метаданных. Синтетику нельзя смешивать с production-фактами |
| Отдельный слой наблюдений в той же PostgreSQL | Сначала хранить provenance каталога, позже отдельно подтверждать `Tournament` | Сохраняет обязательную дисциплину, неподтверждённый ID, изменения и разделение synthetic/source. Не требует второй БД |

Предпочтительный вариант для согласования — **отдельный слой наблюдений внутри
существующей архитектуры PostgreSQL**. BOUT-003.2 реализует только интерфейс
репозитория и in-memory хранилище. Физические таблицы остаются предложением.

## Предлагаемые Prisma-модели (не внедрять)

Имена и поля — предложение для review. Уникальность кандидата
`(dataKind, source, tournamentExternalId)` — технический ключ текущего
наблюдения, не принятое правило идентичности турнира.

```prisma
model CatalogObservationRun {
  id               String   @id
  source           String
  dataKind         String
  startedAt        DateTime
  finishedAt       DateTime?
  status           String
  insertedCount    Int
  duplicateCount   Int
  conflictCount    Int
  notes            String?
  observations     CatalogObservation[]
  conflicts        CatalogObservationConflict[]
}

model CatalogObservation {
  id                    String   @id
  dataKind              String
  source                String
  tournamentExternalId  String
  tournamentName        String
  eventDate             DateTime
  resultsUrl            String
  placementsUrl         String
  catalogUrl            String
  retrievedAt           DateTime
  firstSeenAt           DateTime
  lastSeenAt            DateTime
  importRunId           String
  tournamentId          String?
  importRun             CatalogObservationRun @relation(...)
  conflicts             CatalogObservationConflict[]
}

model CatalogObservationConflict {
  id                    String   @id
  observationId         String
  importRunId           String
  incomingName          String
  incomingEventDate     DateTime
  incomingResultsUrl    String
  incomingPlacementsUrl String
  incomingCatalogUrl    String
  incomingRetrievedAt   DateTime
  reason                String
  status                String
  detectedAt            DateTime
}
```

Связь `tournamentId` остаётся nullable и заполняется только после отдельного
подтверждения дисциплины и идентичности. Автоматическое создание `Tournament`
из наблюдения запрещено. Синтетические `dataKind=synthetic-test-data` не
записываются в production.

Любая будущая миграция требует отдельного согласования, backup/rollback и
запрета тестовых записей в production.

## Правила in-memory репозитория (технические, не ACCEPTED)

- Повтор того же кандидата с теми же метаданными — `duplicate`, новая запись не создаётся.
- Тот же кандидат и другие метаданные — `metadata-changed`: предыдущее наблюдение сохраняется, входящее пишется в конфликт.
- Одинаковое название при разных candidate ID — две записи; merge по имени запрещён.
- `synthetic-test-data` и `source-observation` хранятся раздельно даже при совпадении candidate ID.
- Наблюдение не преобразуется в подтверждённый `Tournament`.
- `retrievedAt` не входит в сравнение метаданных.
- До записи проверяется, что все записи импорта принадлежат `source` и `dataKind` запуска.
- Изменения текущего набора применяются только после успешного завершения импорта. При `failed` предыдущие наблюдения, timestamps и конфликты сохраняются; частично обработанные записи API не отдаёт. PostgreSQL-транзакции в BOUT-003.2 не внедряются.
- Диагностика адаптера BOUT-003.1 хранится на уровне импорта отдельно от счётчиков репозитория: `issues`, дубли HTML-адаптера, `identity-conflict`, `invalid-row`, `truncated` и `rowsScanned`. Счётчики адаптера и репозитория не складываются. Отсутствующий ID не восстанавливается из номера строки; raw HTML не сохраняется.

Эти правила нужны для синтетических проверок. Они не закрывают D-012.

## PROPOSED API чтения синтетики

Маршрут: `GET /api/synthetic/tournaments`

Маршрут выключен по умолчанию. Он доступен при `NODE_ENV=test` или явном
`BOUTSTATS_SYNTHETIC_CATALOG_API=1`. Это не публичный production-каталог.
HTTP-запрос не запускает скрейпинг: сервис один раз загружает синтетический
HTML через существующий адаптер Native Fetch + Cheerio с injected mock Fetch.

### Query

| Параметр | Правило |
|---|---|
| `q` | поиск по названию, без учёта регистра, до 100 символов |
| `dateFrom`, `dateTo` | `YYYY-MM-DD`, включительно; несуществующая дата → 400 |
| `sort` | `eventDate` (по умолчанию) или `tournamentName` |
| `order` | `asc` (по умолчанию) или `desc` |
| `page` | безопасное целое ≥ 1 (`Number.isSafeInteger`), по умолчанию 1 |
| `pageSize` | безопасное целое 1..25, по умолчанию 10 |

Tie-break после основного поля — `tournamentExternalId` по возрастанию.
Это техническая стабильность выдачи, не политика идентичности.

### Ответ 200

```json
{
  "dataKind": "synthetic-test-data",
  "label": "Synthetic Test Data",
  "items": [
    {
      "dataKind": "synthetic-test-data",
      "source": "usaw-results",
      "tournamentExternalId": "910000001",
      "tournamentName": "Synthetic Harbor Open",
      "eventDate": "2026-01-10",
      "resultsUrl": "https://www.usawmembership.com/usaw_results/910000001/results",
      "placementsUrl": "https://www.usawmembership.com/usaw_results/910000001/placements",
      "catalogUrl": "https://www.usawmembership.com/usaw_results",
      "retrievedAt": "ISO UTC datetime наблюдения"
    }
  ],
  "page": 1,
  "pageSize": 10,
  "total": 8,
  "sort": "eventDate",
  "order": "asc"
}
```

Пустой поиск возвращает `items: []` и `total: 0`. Обычная страница за пределами
существующего набора может вернуть пустой `items` при 200. Некорректные
параметры, включая переполнение, `Infinity`, небезопасные целые и значения с
небезопасным offset `(page - 1) * pageSize`, дают 400. Выключенный маршрут — 404.
Сервис synthetic API читает только `synthetic-test-data` и не возвращает
`source-observation` под меткой Synthetic Test Data даже при прямом вызове.

Контракт предназначен для будущего frontend и остаётся PROPOSED до согласования
с владельцем. Frontend в BOUT-003.2 не изменяется.

## Открытые решения

- D-005: допустимость источника, хранения и публикации.
- D-012: устойчивость Event ID и порог идентичности турнира.
- Нужна ли дисциплина до любого durable-хранения реальных наблюдений.
- Когда и кем наблюдение может стать `Tournament`.
- Retention конфликтов и предыдущих наблюдений.
- Публичный production API каталога после разрешений; текущий маршрут только synthetic demo/test.
