---
type: Software System
title: Видеоплатформа
description: Внешний или корпоративный сервис видеосвязи для проведения консультации.
resource: repo://docs/telemedicine-consultation-l1.dsl
tags: [video, external]
timestamp: 2026-08-17T00:00:00Z
---

# Назначение

Видеоплатформа предоставляет комнату и ссылки доступа. Модуль не реализует медиасам, а резервирует сеанс через [адаптер видеоплатформы](../containers/video-adapter.md).

# Контракт с модулем

- резерв комнаты на выбранный слот;
- ссылки для [пациента](../actors/patient.md) и [врача](../actors/doctor.md);
- технические параметры сеанса.

# Связанные концепты

- [L1. Телемедицинская консультация](../processes/telemedicine-consultation.md)
- [Адаптер уведомлений](../containers/notification-adapter.md) — доставляет ссылку участникам

# Citations

[1] [Structurizr DSL L1](../../docs/telemedicine-consultation-l1.dsl)
