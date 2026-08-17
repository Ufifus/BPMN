---
type: Software System
title: Оплата / ОМС
description: Проверка права на услугу, статусы оплаты, ДМС/ОМС и финансовое закрытие случая.
resource: repo://docs/telemedicine-consultation-l1.dsl
tags: [billing, oms, dms, external]
timestamp: 2026-08-17T00:00:00Z
---

# Назначение

Система оплаты и ОМС отвечает на два вопроса процесса:

1. можно ли оказать услугу этому [пациенту](../actors/patient.md) (право, согласия, оплата/полис);
2. чем закрыть случай после консультации (статус оплаты, ОМС/ДМС).

# Где участвует в процессе

- входной контроль заявки: если право на услугу не подтверждено, процесс уходит в отказ и предложение очного приема;
- закрытие случая: оркестратор обновляет финансовый статус вместе с аудитом.

# Связанные концепты

- [API и оркестратор консультаций](../containers/consultation-api.md)
- [L1. Телемедицинская консультация](../processes/telemedicine-consultation.md)

# Citations

[1] [Structurizr DSL L1](../../docs/telemedicine-consultation-l1.dsl)
[2] [BPMN 2.0 L1](../../docs/telemedicine-consultation-l1.bpmn)
