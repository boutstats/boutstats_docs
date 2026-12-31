# boutstats.com — общепроектная документация

Комплект 0.5, 18.12.2026. Проект англоязычного сервиса рейтингов и статистики юных борцов. boutstats_docs — канонический источник документации (D-014, ACCEPTED 18.12.2026). Репозитории docs, frontend и backend публичные до завершения MVP; доступ ChatGPT ко всем трём подтверждён; в каждом есть первый коммит. Код и отчёты хранятся в целевых репозиториях. Решения D-001–D-012 остаются OPEN.

## Репозитории

- [Docs](https://github.com/boutstats/boutstats_docs) — общий контекст и задачи.
- [Frontend](https://github.com/boutstats/boutstats_frontend) — Next.js, shadcn/ui, lucide-react, motion, Tailwind CSS.
- [Backend](https://github.com/boutstats/boutstats_backend) — NestJS, Prisma, PostgreSQL (одна production БД).

## Начать работу

1. Прочитать [AGENTS.md](AGENTS.md) и [PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md).
2. D-014 утверждён. Выполнить [BOUT-000](docs/tasks/BOUT-000.md), затем [BOUT-001](docs/tasks/BOUT-001.md).
3. После принятия ревизии использовать её в задачах. Не вести несинхронизированные копии; снимок ChatGPT обновлять при принятии изменений.

## Карта документов

| Документ | Назначение |
|---|---|
| [PROJECT_INSTRUCTIONS](docs/PROJECT_INSTRUCTIONS.md) | Поле инструкций проекта ChatGPT |
| [PROJECT_CONTEXT](docs/PROJECT_CONTEXT.md) | Общий контекст |
| [REQUIREMENTS](docs/REQUIREMENTS.md) | Требования |
| [DATA_SOURCES](docs/DATA_SOURCES.md) | Источники и разрешения |
| [RATING_MODEL](docs/RATING_MODEL.md) | Справочные требования к внешнему ядру |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | Стек и границы компонентов |
| [DATABASE](docs/DATABASE.md) | Концептуальная схема |
| [DECISIONS](docs/DECISIONS.md) | Журнал решений |
| [ROADMAP](docs/ROADMAP.md) | План |
| [QA](docs/QA.md) | Критерии и проверки |
| [GITHUB_WORKFLOW](docs/GITHUB_WORKFLOW.md) | Ручной GitHub-процесс |
| [REPORT_TEMPLATE](docs/REPORT_TEMPLATE.md) | Шаблон отчёта |
| [BOUT-000](docs/tasks/BOUT-000.md) | Проверка процесса |
| [DATA_CONTRACT](docs/DATA_CONTRACT.md) | Канонический контракт схватки (PROPOSED) |
| [BOUT-001](docs/tasks/BOUT-001.md) | Исследование данных |
| [BOUT-002](docs/tasks/BOUT-002.md) | Контракт данных и нормализация |
| [RATING_ENGINE_CONTRACT](docs/RATING_ENGINE_CONTRACT.md) | Предварительный контракт внешнего рейтингового ядра (PROPOSED) |
| [BOUT-003](docs/tasks/BOUT-003.md) | Проверка источника USA Wrestling и план пилота |
| [BOUT-003.1](docs/tasks/BOUT-003.1.md) | Изолированный адаптер каталога USA Wrestling |
| [BOUT-004](docs/tasks/BOUT-004.md) | Контракт интеграции рейтингового ядра |
| [TOURNAMENT_CATALOG_STORAGE](docs/TOURNAMENT_CATALOG_STORAGE.md) | Предложение слоя наблюдений каталога и synthetic API (PROPOSED) |
| [BOUT-003.2](docs/tasks/BOUT-003.2.md) | Хранение наблюдений каталога и синтетический API чтения |
| [BOUT-003.3](docs/tasks/BOUT-003.3.md) | Демонстрационный UI каталога синтетических турниров |


Исходники tz_boutstats.com.docx и MWHR_v1_1_model.pdf остаются в разрешённом закрытом контексте владельца; в архив не включены. Markdown не отменяет исходные документы. Математическое ядро реализует другой разработчик; AI-агенты его не проектируют и не валидируют. Railway и production БД не проверялись в BOUT-003. Публичные HTML-страницы источника описаны в отчёте BOUT-003; разрешение на сбор, хранение и публикацию не подтверждено.
