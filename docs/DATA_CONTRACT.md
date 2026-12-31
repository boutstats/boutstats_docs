# DATA_CONTRACT — канонический контракт схватки

Статус: **PROPOSED**, версия `0.1.0-proposed`. Документ подготовлен в BOUT-002 и не является ACCEPTED-решением. D-005, D-006 и D-012 остаются OPEN.

Исходный отчёт исследования BOUT-001 недоступен. Поля реального источника https://www.usawmembership.com/usaw_results **не подтверждены** и помечены UNKNOWN. Синтетические HTML-fixtures BOUT-001.1 подтверждают только локальный демонстрационный формат, а не структуру USA Wrestling.

## Назначение

Контракт задаёт общий механизм нормализации, валидации и дедупликации. Позже разрешённый источник может заменить синтетические страницы, если его RAW-адаптер заполнит те же канонические поля. Неизвестные значения не подменяются догадками. Изменяемый результат схватки не входит в стабильную идентичность.

Планируемая частота MVP — примерно раз в неделю (SOURCE/ТЗ; точный cutoff и механизм обновления OPEN, D-010). Контракт рассчитан на повторный импорт, обнаружение исправлений, новые записи, версии, происхождение и безопасный повтор после ошибки. Cron, worker и Scheduler в этой задаче не реализуются.

## Слои записи

| Слой | Смысл | Что сохраняется |
|---|---|---|
| RAW | Исходное наблюдение источника плюс provenance запуска | Все полученные значения, включая пустые; исходный payload |
| Normalized | Обрезанные строки, разобранные даты/вес, словарные alias без догадок | Raw-значения рядом с нормализованными; неизвестный alias остаётся `null` в каноническом поле |
| Validated | Запись, допустимая для дальнейшего сохранения | Только записи с устойчивой идентичностью схватки и спортсменов и согласованным результатом |
| Quarantine | Ручная проверка | Причины, RAW и Normalized; запись не становится фактом Match |

Недостаточная уверенность всегда ведёт в Quarantine. Спортсмены не объединяются только по имени.

## Поля контракта `0.1.0-proposed`

Обязательность ниже относится к слою Validated. RAW допускает `null`, чтобы не выдумывать отсутствующие данные.

| Поле | Тип | Validated | Nullable в RAW | Правило | Prisma | Источник USAW |
|---|---|---|---|---|---|---|
| contractVersion | string | обязательно | нет | `0.1.0-proposed` | ImportRun.contractVersion | н/п, поле контракта |
| source | string | обязательно | да | непустой код источника | MatchRevision.source, ImportRun.source | PROPOSED label `usaw-results`; фактический код UNKNOWN |
| externalBoutId | string | обязательно | да | без ID нет стабильной идентичности | MatchRevision.externalKey | UNKNOWN |
| tournamentName | string | обязательно | да | непустая строка | Tournament.name | UNKNOWN |
| tournamentExternalId | string | опционально | да | если нет — не строить ложный уникальный ключ по имени | ExternalTournamentIdentity.sourceKey | UNKNOWN |
| eventDate | ISO date `YYYY-MM-DD` | обязательно | да | отсутствие, иной формат или календарно несуществующая дата → карантин; дата не исправляется скрыто | Match.eventDate | UNKNOWN |
| discipline | string | обязательно | да | только собственный ключ предложенного словаря alias; унаследованные свойства Object и неизвестный alias → карантин | Discipline.code | UNKNOWN |
| ageDivision | string | обязательно | да | отсутствие категории → карантин | Division.code | UNKNOWN |
| weightClass | object `{raw,value,unit}` | обязательно | да | единица должна быть явной `lb`/`kg`; голое число не получает единицу догадкой; `value` должен быть конечным числом `> 0`. Спортивные диапазоны веса не вводятся | WeightClass.code | UNKNOWN |
| athleteA/B displayName | string | обязательно | да | непустая строка; не ключ идентичности | Athlete.givenName/familyName | UNKNOWN |
| athleteA/B externalId | string | обязательно в `0.1.0-proposed` | да | без ID запись в карантине; имя не используется для merge | ExternalAthleteIdentity.sourceKey | UNKNOWN |
| athleteA/B club | string | опционально | да | наблюдение клуба, не идентичность спортсмена | Club.name, AthleteClub | UNKNOWN |
| winnerName | string | обязательно, если нет `winnerExternalId` | да | имя допускается только если оно однозначно совпадает ровно с одним участником | Match.winnerAthleteId | UNKNOWN |
| winnerExternalId | string | обязательно в Validated после разрешения победителя | да | если ID доступен, победитель определяется по устойчивому ID участника; иначе см. правило имени | ExternalAthleteIdentity.sourceKey → Match.winnerAthleteId | UNKNOWN |
| winnerIdentityKey | string | обязательно | н/п | `source::athlete::winnerExternalId` после однозначного разрешения | нет отдельной колонки; соответствует Match.winnerAthleteId | поле контракта |
| outcome | string | опционально | да | неизвестный ярлык → карантин; словарь OPEN (D-006) | Match.outcome | UNKNOWN |
| method | string | обязательно в `0.1.0-proposed` | да | неизвестный способ → карантин, значение не переписывается | Match.method | UNKNOWN |
| sourceUrl | string | обязательно | да | абсолютный `http`/`https` URL; иначе карантин | Tournament.sourceUrl / MatchRevision.provenance | UNKNOWN |
| resultAvailableAt | ISO datetime | опционально | да | если неизвестно — `null`; календарно несуществующая дата/время → карантин, без скрытого сдвига; дату события молча не копировать | MatchRevision.availableAt | UNKNOWN |
| retrievedAt | ISO datetime | обязательно | да | время получения наблюдения; календарно несуществующее значение недопустимо | нет отдельной колонки; близко ImportRun.startedAt | поле ingestion |
| recordVersion | integer | после сохранения | н/п | 1 при первой вставке, +1 при исправлении результата | MatchRevision.version | поле хранения |
| importRunId | string | обязательно | да | принятая запись импортируется только в существующий активный ImportRun того же `source` | ImportRun.id | поле ingestion |
| rawPayload | object | обязательно | нет | исходные значения без нормализации | нет | зависит от адаптера |
| contentHash | sha256 | после нормализации | н/п | канонические значения результата; RAW-представление, URL, клубы, `retrievedAt` и `importRunId` не входят | нет | поле контроля исправлений |
| identityKey | string | обязательно | н/п | `source::bout::externalBoutId` | нет устойчивого уникального ключа Match | зависит от externalBoutId |

Текущий синтетический extractor BOUT-001.1 подтверждает только локальные HTML-поля: `data-bout-id`, tournament, event date, athlete names, clubs, `data-athlete-*-id`, winner, method, weight. В этих fixtures нет discipline, age division, tournament external ID, outcome, единиц веса и resultAvailableAt. Поэтому текущая строка Synthetic demo не проходит Validated-слой нового контракта и должна быть явно дополнена либо отправлена в карантин. Demo при этом не переписывается.

Отдельные HTML-fixtures канонического pipeline явно синтетические и добавляют только демонстрационные атрибуты `data-tournament-id`, `data-discipline`, `data-age-division`, `data-winner-id`, `data-outcome` и единицу веса. Эти атрибуты не описывают структуру USA Wrestling.

## Идентичность и качество

| Сценарий | Правило `0.1.0-proposed` |
|---|---|
| Повтор той же схватки | Тот же `identityKey` и тот же `contentHash` → duplicate, новая схватка не создаётся |
| Исправлен победитель или способ | Тот же `identityKey`, те же ID участников, другой hash → revision, version + 1 |
| Тот же `externalBoutId`, другие ID участников | Конфликт идентичности схватки → Quarantine; принятая запись сохраняется |
| Два спортсмена с одним именем и разными source ID | Две идентичности |
| Победитель указан через `winnerExternalId` | Сопоставление только с участником того же ID |
| Победитель указан только именем | Принимается, только если имя совпадает ровно с одним участником; иначе Quarantine |
| Одно имя без source ID | Карантин; merge по имени запрещён |
| Тот же athlete source ID и новый клуб | Та же идентичность; клуб — новое наблюдение AthleteClub и не создаёт версию результата |
| Нет externalBoutId | Карантин; ложная уникальность не создаётся |
| Нет даты, победителя или категории | Карантин |
| Победитель не участник | Карантин |
| Неизвестная дисциплина или способ | Карантин, исходный ярлык сохраняется |
| `106`, `106 lb`, `48 kg` | Единица не угадывается; голое число → карантин до решения о единицах |
| `106 lb` и `106 lbs` | Эквивалентные канонические значения; RAW сохраняется отдельно и не создаёт новую версию |
| `0 lb` или бесконечное числовое значение веса | Карантин; спортивный диапазон веса не вводится |
| Некорректный `sourceUrl` | Карантин |
| Календарно несуществующая дата | Карантин; значение не сдвигается на существующую дату |
| Неизвестная дата доступности | `resultAvailableAt = null` |

Словари дисциплин, возрастов, способов и исходов в реализации — технические alias для синтетики. Они не утверждают словарь USA Wrestling и не закрывают D-001/D-006.

Идентичность схватки: `(source, externalBoutId)`. Победитель, способ, клубы и hash в ключ не входят. Идентификаторы участников проверяются отдельно: их изменение при том же `externalBoutId` считается конфликтом идентичности, а не исправлением результата.

Идентичность спортсмена: `(source, athleteExternalId)`, если ID есть. Иначе карантин.

Идентичность турнира: `(source, tournamentExternalId)`, если ID есть. Совпадение только по названию не считается доказанной идентичностью.

## Еженедельный повторный импорт

- Новый `importRunId` на каждый запуск.
- Принятая запись импортируется только при существующем активном ImportRun; `source` записи должен совпадать с `source` запуска.
- Уже сохранённая идентичность при том же содержимом даёт duplicate.
- Новая идентичность даёт insert.
- Изменённый результат при тех же участниках даёт correction и новую версию.
- Конфликт идентификаторов участников при том же `externalBoutId` даёт Quarantine и не перезаписывает принятую запись.
- `ImportSummary` пакета совпадает с приращением счётчиков соответствующего ImportRun.
- После ошибки запуск можно повторить: уже записанные идентичности не дублируются.
- RAW и provenance сохраняются даже для карантина.

`contentHash` строится по каноническим значениям: source, externalBoutId, турнир, дата, дисциплина, возраст, `weightClass.value`/`unit`, identityKey участников, identityKey победителя, outcome, method, resultAvailableAt. В hash не входят RAW-строка веса, `sourceUrl`, клубы, отображаемые имена, `retrievedAt` и `importRunId`.

## Соответствие Prisma

Схема в BOUT-002 не изменяется.

| Каноническое поле | Сущность | Поле | Замечание |
|---|---|---|---|
| source | MatchRevision, ImportRun, External*Identity | source | У Match нет source |
| externalBoutId | MatchRevision | externalKey | nullable, нет глобальной уникальности |
| tournamentName | Tournament | name | |
| tournamentExternalId | ExternalTournamentIdentity | sourceKey | unique (source, sourceKey) |
| eventDate | Match | eventDate | в Prisma nullable |
| discipline | Discipline, Match | code, disciplineId | |
| ageDivision | Division, Match | code, divisionId | |
| weightClass | WeightClass, Match | code, weightClassId | нет unit |
| athlete name | Athlete | givenName, familyName | нет displayName |
| athlete externalId | ExternalAthleteIdentity | sourceKey | unique (source, sourceKey) |
| club | Club, AthleteClub | name | Club.name не unique |
| winnerName / winnerExternalId | Match / ExternalAthleteIdentity | winnerAthleteId / sourceKey | результат, не идентичность схватки; предпочтителен устойчивый ID участника |
| outcome / method | Match | outcome, method | |
| sourceUrl | Tournament, MatchRevision | sourceUrl, provenance | |
| resultAvailableAt | MatchRevision | availableAt | |
| retrievedAt | ImportRun | startedAt | нет поля на записи |
| recordVersion | MatchRevision | version | unique (matchId, version); payload прошлой версии не хранится |
| importRunId | ImportRun | id | ReviewItem не связан с ImportRun |
| quarantine | ReviewItem | reason, entityType, entityKey | нет raw payload |

Задействованные сущности: Athlete, ExternalAthleteIdentity, Club, AthleteClub, Tournament, ExternalTournamentIdentity, Discipline, Division, WeightClass, Match, MatchRevision, ImportRun, ReviewItem.

## Предложения по схеме (не внедрять в BOUT-002)

1. Добавить устойчивую идентичность схватки: отдельная `ExternalMatchIdentity` или unique `(source, externalKey)` и обязательный ключ у принятой записи.
2. Хранить в MatchRevision снимок результата: winner, method, outcome, hash, raw payload. Сейчас версия есть, предыдущее содержание восстановить нельзя.
3. Сделать `MatchRevision.externalKey` пригодным для повторного импорта: сейчас поле nullable и не уникально в рамках source.
4. Добавить WeightClass.unit или отдельное хранение исходной единицы.
5. Добавить Athlete.displayName либо явно согласовать разбор имени; не угадывать given/family.
6. Связать ReviewItem с ImportRun и сохранить причины/сырой ключ наблюдения.
7. Добавить retrievedAt на уровне наблюдения, не только startedAt запуска.
8. Уточнить уникальность Club и периоды AthleteClub, чтобы смена клуба не создавала нового спортсмена.
9. Не использовать изменяемый результат как часть уникального ключа Match.

Любая будущая миграция требует отдельного согласования, backup/rollback и запрета тестовых записей в production.

## Решения на согласование владельцу

- D-005: допустимость источника, хранения и публикации.
- D-012: порог идентичности; обязательность внешних ID в `0.1.0-proposed` — предложение, не принятое правило.
- D-006: словарь исходов; включать ли Bye/Forfeit/Injury Default/DQ в хранение и в ядро.
- D-001: дисциплины MVP и независимые пулы.
- Обязательны ли возрастная категория, единица веса и method для Validated.
- Можно ли принимать запись без tournamentExternalId.
- Как разбирать отображаемое имя на givenName/familyName.
- Нужна ли конвертация kg↔lb или только раздельное хранение.
- Нужно ли менять Synthetic demo, чтобы его HTML заполнял новые обязательные поля.

## Синтетический пример Validated

Вымышленные данные, не запись USA Wrestling. Пример полный относительно обязательных полей Validated `0.1.0-proposed`; `contentHash` показан как вычисляемое поле и в документации не фиксируется заранее.

```json
{
  "contractVersion": "0.1.0-proposed",
  "source": "synthetic-usaw-results",
  "externalBoutId": "SYN-CAN-001",
  "identityKey": "synthetic-usaw-results::bout::SYN-CAN-001",
  "tournamentName": "Synthetic Canonical Open",
  "tournamentExternalId": "SYN-TOUR-001",
  "tournamentIdentityKey": "synthetic-usaw-results::tournament::SYN-TOUR-001",
  "eventDate": "2026-01-10",
  "discipline": "folkstyle",
  "ageDivision": "u16",
  "weightClass": { "raw": "106 lb", "value": 106, "unit": "lb" },
  "athleteA": {
    "displayName": "Alex Rivera",
    "externalId": "SYN-ATH-001",
    "clubName": "North Mat Club",
    "identityKey": "synthetic-usaw-results::athlete::SYN-ATH-001"
  },
  "athleteB": {
    "displayName": "Jordan Hale",
    "externalId": "SYN-ATH-002",
    "clubName": "Eastfolk WC",
    "identityKey": "synthetic-usaw-results::athlete::SYN-ATH-002"
  },
  "winnerName": "Alex Rivera",
  "winnerExternalId": "SYN-ATH-001",
  "winnerIdentityKey": "synthetic-usaw-results::athlete::SYN-ATH-001",
  "outcome": "win",
  "method": "decision",
  "sourceUrl": "http://127.0.0.1/canonical/results",
  "resultAvailableAt": null,
  "retrievedAt": "2026-01-12T10:00:00.000Z",
  "importRunId": "run-canonical-1",
  "rawPayload": {
    "externalBoutId": "SYN-CAN-001",
    "winnerName": "Alex Rivera",
    "winnerExternalId": "SYN-ATH-001",
    "weightClass": "106 lb"
  },
  "contentHash": "<sha256 канонических значений>"
}
```

На Validated-записи также сохраняются RAW-компаньоны Normalized (`disciplineRaw`, `ageDivisionRaw`, `methodRaw`, `outcomeRaw`) и исходный `raw`. Они нужны для аудита и не заменяют канонические поля.
