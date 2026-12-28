---
title: "System::Threading::SynchronizationContext klass"
linktitle: "SynchronizationContext"
second_title: "Aspose.Font för C++"
description: "System::Threading::SynchronizationContext klass. Tillhandahåller grundläggande funktionalitet för att sprida ett synkroniseringskontext över olika synkroniseringsoperationer i C++."
type: docs
weight: 1400
url: /sv/cpp/system.threading/synchronizationcontext/
---
## SynchronizationContext class


Tillhandahåller grundläggande funktionalitet för att sprida ett synkroniseringskontext över olika synkroniseringsoperationer.

```cpp
class SynchronizationContext : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| static [get_Current](./get_current/)() | Hämtar synkroniseringskontexten för den aktuella tråden. |
| virtual [Post](./post/)(SendOrPostCallback, SharedPtr\<Object\>) | Kör återuppringning asynkront. |
| virtual [Send](./send/)(SendOrPostCallback, SharedPtr\<Object\>) | Kör återuppringning synkront. |
| static [SetSynchronizationContext](./setsynchronizationcontext/)(const SharedPtr\<SynchronizationContext\>\&) | Ställer in synkroniseringskontexten för den aktuella tråden. |
| [SynchronizationContext](./synchronizationcontext/)() | RTTI-information. |
## Anmärkningar


Denna klass möjliggör spridning av synkroniseringskontext mellan trådar och används för att vidarebefordra återuppringningar eller anrop till rätt tråd eller synkroniseringskontext.
Dummy-implementation.

## Se även

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
