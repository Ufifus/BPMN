---
type: Container
title: Адаптер видеоплатформы
description: Резервирует видеокомнату, формирует ссылки доступа и управляет техническими параметрами сеанса.
resource: repo://docs/telemedicine-consultation-l1.dsl
tags: [adapter, video]
timestamp: 2026-08-17T00:00:00Z
---

# Назначение

Изолирует [оркестратор](consultation-api.md) от конкретного API [видеоплатформы](../systems/video-platform.md).

На шаге «Подготовка сеанса» адаптер резервирует комнату и возвращает ссылку доступа. Ссылка затем уходит участникам через [адаптер уведомлений](notification-adapter.md).

# Citations

[1] [Structurizr DSL L1](../../docs/telemedicine-consultation-l1.dsl)
