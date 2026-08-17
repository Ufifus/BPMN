---
type: Reference
title: Что такое OKF
description: Открытая спецификация Google Cloud для переносимых знаний в виде каталога Markdown-файлов.
resource: https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing
tags: [okf, format, knowledge]
timestamp: 2026-08-17T00:00:00Z
---

# Суть

**OKF** (Open Knowledge Format) — открытая спецификация Google Cloud (v0.1, июнь 2026). Она фиксирует паттерн «LLM-wiki»: знание лежит на диске как каталог Markdown-файлов с YAML-frontmatter.

Это **формат, а не платформа**. Нет обязательного SDK, рантайма, аккаунта или центрального реестра. Бандл можно положить в Git, упаковать в `tar.gz`/`zip` или вложить как подкаталог репозитория.

# Зачем это нужно

Знания, которые нужны агентам, обычно размазаны по каталогам метаданных, вики, комментариям в коде и головам экспертов. OKF дает общий контракт:

- один файл = один концепт;
- путь файла без `.md` = идентификатор концепта;
- обязательное поле `type` в frontmatter;
- обычные Markdown-ссылки = связи между концептами.

Агент читает файлы напрямую. Человек правит их в любом редакторе. Git дает историю, ревью и откат.

# Что OKF не заменяет

| Рядом | Роль | OKF |
|-------|------|-----|
| RAG | Ищет сырые чанки в момент запроса | Хранит уже курируемые концепты и связи |
| MCP | Подключает агента к живым системам | Лежит на диске и объясняет, что эти системы значат |
| AGENTS.md | Говорит агенту, как вести себя в репозитории | Описывает предметные знания |
| OpenAPI / BPMN / C4 | Доменные схемы процессов и API | Ссылается на них и добавляет смысл вокруг |
| Каталог данных | Корпоративный реестр метаданных | Легкий переносимый слой знаний в Git |

# Жесткие правила v0.1

1. У каждого концепта есть разбираемый YAML-frontmatter.
2. В frontmatter есть непустое поле `type`.
3. Имена `index.md` и `log.md` зарезервированы: это оглавление и журнал, не концепты.

Все остальное намеренно свободное: типы не регистрируются централизованно, дополнительные поля разрешены, потребители должны терпеть неизвестные типы и битые ссылки.

# Как это связано с этим репозиторием

Исходные артефакты архитектуры остаются каноническими:

- BPMN 2.0: [`docs/telemedicine-consultation-l1.bpmn`](../../docs/telemedicine-consultation-l1.bpmn)
- C4 / Structurizr: [`docs/telemedicine-consultation-l1.dsl`](../../docs/telemedicine-consultation-l1.dsl)

OKF-хранилище рядом с ними — слой смысла: что такое [модуль телемедицины](../systems/telemedicine-module.md), как устроен [L1-процесс](../processes/telemedicine-consultation.md) и какие контейнеры его реализуют.

# Citations

[1] [How the Open Knowledge Format can improve data sharing](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing)
[2] [What is Open Knowledge Format?](https://openknowledgeformat.com/what-is-okf)
[3] [OKF specification](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
