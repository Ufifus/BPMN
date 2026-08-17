---
type: Reference
title: Как выглядит OKF-хранилище
description: Дерево файлов, YAML-frontmatter, зарезервированные имена и связи между концептами.
tags: [okf, format, bundle]
timestamp: 2026-08-17T00:00:00Z
---

# Внешний вид

OKF-хранилище — это обычная папка. В этом репозитории она лежит в `okf/` и выглядит так:

```text
okf/
|-- index.md
|-- log.md
|-- format/
|   |-- index.md
|   |-- what-is-okf.md
|   `-- how-it-looks.md
|-- systems/
|   |-- index.md
|   |-- telemedicine-module.md
|   |-- mis-core.md
|   |-- ehr.md
|   |-- billing.md
|   |-- video-platform.md
|   `-- notification-gateway.md
|-- containers/
|   |-- index.md
|   |-- patient-portal.md
|   |-- doctor-workspace.md
|   |-- consultation-api.md
|   |-- video-adapter.md
|   |-- notification-adapter.md
|   |-- telemedicine-db.md
|   `-- audit-log.md
|-- processes/
|   `-- telemedicine-consultation.md
`-- actors/
    |-- patient.md
    |-- doctor.md
    `-- operator.md
```

Это не база данных и не отдельный сервис. Это файлы, которые открываются в GitHub, Obsidian, VS Code или любом Markdown-просмотрщике.

# Один концепт

Каждый нерезервированный `.md` файл начинается с frontmatter. Обязательно только `type`. Остальные поля рекомендуемые.

```markdown
---
type: Software System
title: Модуль телемедицинских консультаций
description: Подсистема МИС, которая ведет заявки, сеансы и публикацию результатов.
resource: repo://docs/telemedicine-consultation-l1.dsl
tags: [mis, telemedicine, l1]
timestamp: 2026-08-17T00:00:00Z
---

# Назначение

Модуль оркестрирует консультацию от заявки пациента до публикации заключения.

Связан с [ядром МИС](../systems/mis-core.md) и [ЭМК](../systems/ehr.md).
```

Идентификатор этого концепта — `systems/telemedicine-module`.

# Зарезервированные файлы

| Файл | Роль |
|------|------|
| `index.md` | Оглавление каталога. Агент сначала читает его, потом открывает нужные концепты. В корне бандла можно указать `okf_version`. |
| `log.md` | Журнал изменений, новые записи сверху, даты в формате `YYYY-MM-DD`. |

Их нельзя использовать как концепты: у них нет обязательного `type`.

# Связи

Связи — обычные относительные Markdown-ссылки. Иерархия папок дает группировку, ссылки дают граф:

```mermaid
flowchart LR
  patient[actors/patient] --> process[processes/telemedicine-consultation]
  doctor[actors/doctor] --> process
  process --> module[systems/telemedicine-module]
  module --> api[containers/consultation-api]
  api --> ehr[systems/ehr]
  api --> billing[systems/billing]
  api --> video[systems/video-platform]
```

# Как читать хранилище

1. Открыть корневой [`index.md`](../index.md) — увидеть группы концептов.
2. Перейти в нужный каталог и снова прочитать его `index.md`.
3. Открыть один концепт и пройти по ссылкам, а не искать факты заново.

Так агент получает progressive disclosure: сначала карта, потом детали.

# Citations

[1] [Что такое OKF](what-is-okf.md)
[2] [OKF specification, bundle structure](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
