---
type: Container
title: АРМ врача
description: Позволяет врачу принять пациента, провести консультацию и оформить медицинское заключение.
resource: repo://docs/telemedicine-consultation-l1.dsl
tags: [ui, doctor, workspace]
timestamp: 2026-08-17T00:00:00Z
---

# Назначение

Рабочее место [врача](../actors/doctor.md). АРМ получает карточку консультации из [оркестратора](consultation-api.md) и отправляет туда заключение, назначения и рекомендации.

# Шаги врача в L1

1. провести видеоконсультацию и собрать анамнез;
2. оформить заключение, назначения и рекомендации.

Видеосеанс идет через [видеоплатформу](../systems/video-platform.md); АРМ использует ссылку, подготовленную [адаптером видео](video-adapter.md).

# Citations

[1] [Structurizr DSL L1](../../docs/telemedicine-consultation-l1.dsl)
[2] [L1. Телемедицинская консультация](../processes/telemedicine-consultation.md)
