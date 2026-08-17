---
type: Software System
title: ЭМК МИС
description: Электронная медицинская карта, протоколы консультаций и медицинские документы.
resource: repo://docs/telemedicine-consultation-l1.dsl
tags: [mis, ehr, documents]
timestamp: 2026-08-17T00:00:00Z
---

# Назначение

ЭМК хранит медицинский результат консультации: протокол, заключение, назначения и рекомендации [врача](../actors/doctor.md).

[Оркестратор](../containers/consultation-api.md) обращается к ЭМК дважды в L1-процессе:

1. при подготовке сеанса — чтобы связать случай с картой и регистратурой;
2. при публикации результатов — чтобы сохранить протокол и меддокументы.

# Граница ответственности

Модуль телемедицины не заменяет ЭМК. Он создает телемедицинский случай и передает в ЭМК оформленные документы. Каноническое хранение меддокументов остается в ЭМК.

# Связанные концепты

- [Модуль телемедицинских консультаций](telemedicine-module.md)
- [L1. Телемедицинская консультация](../processes/telemedicine-consultation.md)
- [Журнал аудита](../containers/audit-log.md)

# Citations

[1] [Structurizr DSL L1](../../docs/telemedicine-consultation-l1.dsl)
[2] [BPMN 2.0 L1](../../docs/telemedicine-consultation-l1.bpmn)
