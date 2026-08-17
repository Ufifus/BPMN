---
type: Person
title: Пациент
description: Запрашивает телемедицинскую консультацию, выбирает слот и получает заключение.
resource: repo://docs/telemedicine-consultation-l1.dsl
tags: [actor, patient]
timestamp: 2026-08-17T00:00:00Z
---

# Роль

Пациент работает через [личный кабинет](../containers/patient-portal.md). Он запускает [L1-процесс](../processes/telemedicine-consultation.md), дает согласия, выбирает слот и в конце получает заключение.

# Что видит снаружи модуля

- приглашения и напоминания от [шлюза уведомлений](../systems/notification-gateway.md);
- ссылку на сеанс [видеоплатформы](../systems/video-platform.md);
- материалы консультации после публикации.

# Citations

[1] [Structurizr DSL L1](../../docs/telemedicine-consultation-l1.dsl)
