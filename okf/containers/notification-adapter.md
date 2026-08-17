---
type: Container
title: Адаптер уведомлений
description: Готовит приглашения, напоминания и уведомления о готовности заключения.
resource: repo://docs/telemedicine-consultation-l1.dsl
tags: [adapter, notifications]
timestamp: 2026-08-17T00:00:00Z
---

# Назначение

Превращает события оркестратора в сообщения и отдает их [шлюзу уведомлений](../systems/notification-gateway.md).

# События L1

- приглашения и напоминания после создания случая;
- уведомление о заключении после публикации;
- сообщение об отказе, если заявка не прошла проверку.

# Citations

[1] [Structurizr DSL L1](../../docs/telemedicine-consultation-l1.dsl)
[2] [BPMN 2.0 L1](../../docs/telemedicine-consultation-l1.bpmn)
