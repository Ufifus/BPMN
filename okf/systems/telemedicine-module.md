---
type: Software System
title: Модуль телемедицинских консультаций
description: Подсистема МИС, которая управляет заявками, сеансами, документированием и публикацией результатов телемедицинских консультаций.
resource: repo://docs/telemedicine-consultation-l1.dsl
tags: [mis, telemedicine, core, l1]
timestamp: 2026-08-17T00:00:00Z
---

# Назначение

Модуль — ядро L1-контура. Он принимает заявку [пациента](../actors/patient.md), готовит сеанс, дает [врачу](../actors/doctor.md) провести консультацию и публикует заключение.

Процесс описан в [L1. Телемедицинская консультация](../processes/telemedicine-consultation.md).

# Контейнеры

| Контейнер | Роль |
|-----------|------|
| [Личный кабинет пациента](../containers/patient-portal.md) | Заявка, согласия, слот, материалы |
| [АРМ врача](../containers/doctor-workspace.md) | Прием и заключение |
| [API и оркестратор](../containers/consultation-api.md) | Проверки, случай, публикация |
| [Адаптер видеоплатформы](../containers/video-adapter.md) | Комната и ссылки доступа |
| [Адаптер уведомлений](../containers/notification-adapter.md) | Приглашения и статусы |
| [База данных телемедицины](../containers/telemedicine-db.md) | Состояние заявок и сеансов |
| [Журнал аудита](../containers/audit-log.md) | Юридически значимые действия |

# Смежные системы

- [Ядро МИС](mis-core.md) — запись на прием и расписание
- [ЭМК МИС](ehr.md) — протокол, заключение, назначения
- [Оплата / ОМС](billing.md) — право на услугу и финансовое закрытие
- [Видеоплатформа](video-platform.md) — видеокомната
- [Шлюз уведомлений](notification-gateway.md) — доставка сообщений

# Citations

[1] [Structurizr DSL L1](../../docs/telemedicine-consultation-l1.dsl)
[2] [BPMN 2.0 L1](../../docs/telemedicine-consultation-l1.bpmn)
