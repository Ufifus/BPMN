---
type: Container
title: Журнал аудита
description: Фиксирует юридически значимые действия пациента, врача и сервисов модуля.
resource: repo://docs/telemedicine-consultation-l1.dsl
tags: [audit, compliance, database]
timestamp: 2026-08-17T00:00:00Z
---

# Назначение

Отдельное хранилище аудита. [Оркестратор](consultation-api.md) пишет сюда действия [пациента](../actors/patient.md), [врача](../actors/doctor.md) и системные события.

Типовая точка записи в L1 — закрытие случая: вместе со статусом оплаты/ОМС фиксируется аудит завершения консультации.

# Citations

[1] [Structurizr DSL L1](../../docs/telemedicine-consultation-l1.dsl)
[2] [BPMN 2.0 L1](../../docs/telemedicine-consultation-l1.bpmn)
