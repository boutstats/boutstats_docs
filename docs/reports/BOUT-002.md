# Отчёт BOUT-002 — docs

## Задача
- ID: BOUT-002
- Статус: READY_FOR_REVIEW
- Дата: 31.12.2026
- Task MD / Issue (ссылка): [docs/tasks/BOUT-002.md](../tasks/BOUT-002.md). Issue docs: https://github.com/boutstats/boutstats_docs/issues/2. Issue backend: https://github.com/boutstats/boutstats_backend/issues/6.
- Версия контекста: исходная `origin/main` `a2b2ce10f77850a54fb1aae52119ae7103c313b3`. Прочитаны README, AGENTS.md, PROJECT_CONTEXT.md, DECISIONS.md, GITHUB_WORKFLOW.md, DATA_SOURCES.md, DATABASE.md, ARCHITECTURE.md, REQUIREMENTS.md, QA.md, REPORT_TEMPLATE.md, BOUT-001.md.
- Целевой репозиторий (frontend/backend/docs; для cross-repo — все): docs и backend.
- Base commit / ветка: `a2b2ce10f77850a54fb1aae52119ae7103c313b3`, `main`. Рабочая ветка: `task/bout-002-data-contract`.

## Результат
- Цель и выполненная работа: добавлены спецификация BOUT-002 и проект канонического контракта `0.1.0-proposed`. Предложенные правила оставлены в статусе PROPOSED. Поля USA Wrestling помечены UNKNOWN. Исходный отчёт исследования BOUT-001 недоступен и это явно указано.
- Изменённые файлы и причины:
  - `docs/tasks/BOUT-002.md` — спецификация задачи.
  - `docs/DATA_CONTRACT.md` — проект контракта, слои, поля, идентичность, Prisma mapping, предложения схемы, OPEN-решения.
  - `docs/DATA_SOURCES.md` — ссылка на PROPOSED-контракт без изменения статуса D-005.
  - `README.md` — ссылки на DATA_CONTRACT и BOUT-002.
  - `docs/reports/BOUT-002.md` — этот отчёт.
- Вне scope: код приложений, Prisma, frontend, ACCEPTED-решения, реальный источник, математическое ядро.

## Критерии приёмки
| Критерий | Статус (pass/fail/not-run) | Доказательство |
|---|---|---|
| Спецификация BOUT-002 добавлена | pass | `docs/tasks/BOUT-002.md` |
| Проект контракта версионирован и помечен PROPOSED | pass | `docs/DATA_CONTRACT.md` |
| UNKNOWN отделены от подтверждённых синтетических полей | pass | таблица полей DATA_CONTRACT.md |
| Предложенные решения не отмечены ACCEPTED | pass | D-005/D-006/D-012 остаются OPEN |
| Относительные ссылки новых документов разрешаются | pass | BOUT-001.md, DATA_CONTRACT.md, DATA_SOURCES.md существуют |

## Проверки
| Команда | Результат | Ограничения |
|---|---|---|
| Сверка `origin/main` docs | `a2b2ce10f77850a54fb1aae52119ae7103c313b3` | локальный clone до работы был на другой ветке и обновлён до main |
| Наличие `docs/tasks/BOUT-001.md`, `docs/DATA_CONTRACT.md` | файлы существуют | внешние GitHub URL в этом проходе повторно не открывались после записи |
| Поиск ACCEPTED в новых docs | только формулировки «не ACCEPTED» | не смысловой аудит всего комплекта |
| Backend tests | выполняются в backend repo | этот отчёт не заменяет технический отчёт backend |

## Зависимости / интеграция (если применимо)
- N/A. Документы не добавляют зависимости и не описывают рассчитанные рейтинги.
- Ограничения production БД: N/A.

## Риски и follow-up
- Контракт нельзя считать подтверждённой моделью USA Wrestling.
- Следующий шаг: владелец передаёт docs PR и backend PR в ChatGPT. Merge только после отдельного решения.

## Передача
Ветка `task/bout-002-data-contract`. URL PR и head SHA — после push. Merge не выполнялся.
