# boutstats.com — общепроектная документация

Комплект 0.5-proposed, 18.12.2026. Проект англоязычного сервиса рейтингов и статистики юных борцов. Назначение docs-репозитория определено владельцем; D-014 ещё OPEN: приватность, доступ и право первичной загрузки подтвердить. Данный комплект — предложение, не факт публикации в GitHub.

## Репозитории

- [Docs](https://github.com/boutstats/boutstats_docs) — общий контекст и задачи.
- [Frontend](https://github.com/boutstats/boutstats_frontend) — Next.js, shadcn/ui, lucide-react, motion, Tailwind CSS.
- [Backend](https://github.com/boutstats/boutstats_backend) — NestJS, Prisma, PostgreSQL (одна production БД).

## Начать работу

1. Прочитать [AGENTS.md](AGENTS.md) и [PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md).
2. Подтвердить D-014, разрешение на загрузку, провести [BOUT-000](docs/tasks/BOUT-000.md). Затем [BOUT-001](docs/tasks/BOUT-001.md).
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
| [BOUT-001](docs/tasks/BOUT-001.md) | Исследование данных |

Исходники tz_boutstats.com.docx и MWHR_v1_1_model.pdf остаются в разрешённом закрытом контексте владельца; в архив не включены. Markdown не отменяет исходные документы. Математическое ядро реализует другой разработчик; AI-агенты его не проектируют и не валидируют. Railway, production БД и доступ к источнику не проверены.
