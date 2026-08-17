---
type: Container
title: Личный кабинет пациента
description: Позволяет подать заявку, дать согласия, выбрать слот и получить материалы консультации.
resource: repo://docs/telemedicine-consultation-l1.dsl
tags: [ui, patient, portal]
timestamp: 2026-08-17T00:00:00Z
---

# Назначение

Веб/мобильный UI для [пациента](../actors/patient.md). Кабинет не оркестрирует процесс сам: он передает заявку, согласия и выбранный слот в [API консультаций](consultation-api.md) по HTTPS/JSON.

# Шаги пациента в L1

1. инициировать консультацию;
2. подать заявку, выбрать профиль помощи и дать согласия;
3. выбрать врача и слот, если заявка допущена;
4. получить заключение и материалы после публикации.

# Citations

[1] [Structurizr DSL L1](../../docs/telemedicine-consultation-l1.dsl)
[2] [L1. Телемедицинская консультация](../processes/telemedicine-consultation.md)
