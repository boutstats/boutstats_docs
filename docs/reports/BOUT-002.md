# Отчёт BOUT-002 — docs

## Задача
- ID: BOUT-002
- Статус: READY_FOR_REVIEW
- Дата: 31.12.2026
- Task MD / Issue (ссылка): [docs/tasks/BOUT-002.md](../tasks/BOUT-002.md). Issue docs: https://github.com/boutstats/boutstats_docs/issues/2. Issue backend: https://github.com/boutstats/boutstats_backend/issues/6. Docs PR: https://github.com/boutstats/boutstats_docs/pull/3. Backend PR: https://github.com/boutstats/boutstats_backend/pull/7. Reviewed SHA docs: `75cb3da8330e338d2b1f11732da304d1acf4e25d`. Reviewed SHA backend: `64776d9451cdf7165092127241e25b179b844d6e`.
- Версия контекста: исходная `origin/main` `a2b2ce10f77850a54fb1aae52119ae7103c313b3`. Прочитаны README, AGENTS.md, PROJECT_CONTEXT.md, DECISIONS.md, GITHUB_WORKFLOW.md, DATA_CONTRACT.md, BOUT-002.md, QA.md, REPORT_TEMPLATE.md.
- Целевой репозиторий (frontend/backend/docs; для cross-repo — все): docs и backend.
- Base commit / ветка: `a2b2ce10f77850a54fb1aae52119ae7103c313b3`, `main`. Рабочая ветка: `task/bout-002-data-contract`.

## Результат
- Цель и выполненная работа: синхронизирован PROPOSED-контракт с исправлениями review. Добавлены правила идентификации победителя, конфликта идентичности схватки, канонического `contentHash`, целостности ImportRun и строгой валидации. Пример Validated приведён к обязательным полям контракта. Предложенные правила оставлены в статусе PROPOSED. Поля USA Wrestling помечены UNKNOWN.
- Изменённые файлы и причины:
  - `docs/DATA_CONTRACT.md` — синхронизация типов, правил идентичности, hash, ImportRun, валидации, Prisma mapping и полного синтетического примера Validated.
  - `docs/reports/BOUT-002.md` — этот отчёт.
- Вне scope: код приложений, Prisma, frontend, ACCEPTED-решения, реальный источник, математическое ядро. Спецификация `docs/tasks/BOUT-002.md` не переписывалась.

## Критерии приёмки
| Критерий | Статус (pass/fail/not-run) | Доказательство |
|---|---|---|
| Спецификация BOUT-002 сохранена | pass | `docs/tasks/BOUT-002.md` |
| Проект контракта версионирован и помечен PROPOSED | pass | `docs/DATA_CONTRACT.md` |
| UNKNOWN отделены от подтверждённых синтетических полей | pass | таблица полей DATA_CONTRACT.md; HTML-атрибуты pipeline названы синтетическими |
| Предложенные решения не отмечены ACCEPTED | pass | D-005/D-006/D-012 остаются OPEN |
| Пример Validated соответствует обязательным полям | pass | полный JSON-пример в DATA_CONTRACT.md |
| Относительные ссылки документов разрешаются | pass | BOUT-001.md, DATA_CONTRACT.md, BOUT-002.md существуют |

## Проверки
| Команда | Результат | Ограничения |
|---|---|---|
| Сверка reviewed SHA docs | `75cb3da8330e338d2b1f11732da304d1acf4e25d` | новый head SHA фиксируется после push |
| Наличие `docs/tasks/BOUT-001.md`, `docs/DATA_CONTRACT.md`, `docs/tasks/BOUT-002.md` | файлы существуют | внешние GitHub URL после записи отчёта повторно не открывались |
| Поиск ACCEPTED в DATA_CONTRACT.md | только формулировка «не является ACCEPTED» | не смысловой аудит всего комплекта |
| Статусы PROPOSED / OPEN / UNKNOWN | сохранены | правила review не объявлены принятыми решениями владельца |
| Backend tests | выполняются в backend repo | этот отчёт не заменяет технический отчёт backend |

## Зависимости / интеграция (если применимо)
- N/A. Документы не добавляют зависимости и не описывают рассчитанные рейтинги.
- Ограничения production БД: N/A.

## Риски и follow-up
- Контракт нельзя считать подтверждённой моделью USA Wrestling.
- Правило `winnerExternalId` и обязательность внешних ID остаются PROPOSED до решения владельца (D-012 OPEN).
- Следующий шаг: владелец передаёт docs PR и backend PR в ChatGPT. Merge только после отдельного решения.

## Передача
Ветка `task/bout-002-data-contract`. URL PR и head SHA — после push. Merge не выполнялся.
