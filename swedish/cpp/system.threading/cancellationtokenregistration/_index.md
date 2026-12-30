---
title: "System::Threading::CancellationTokenRegistration-klass"
linktitle: "CancellationTokenRegistration"
second_title: "Aspose.Font för C++"
description: "System::Threading::CancellationTokenRegistration-klass. Representerar en registrering för en avboknings‑token‑återuppringning i C++."
type: docs
weight: 400
url: /sv/cpp/system.threading/cancellationtokenregistration/
---
## CancellationTokenRegistration class


Representerar en registrering för en avbokningstoken‑återuppringning.

```cpp
class CancellationTokenRegistration
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Dispose](./dispose/)() | Avslutar registreringen och tar bort återuppringningen från den associerade [CancellationTokenSource](../cancellationtokensource/). Efter att ha anropat denna metod kommer den registrerade återuppringningen inte längre att anropas när den associerade [CancellationTokenSource](../cancellationtokensource/) avbryts. |
## Anmärkningar


Denna klass möjliggör avregistrering av en återuppringning från en avbokningstoken. När den avslutas tar den bort återuppringningen från den associerade [CancellationTokenSource](../cancellationtokensource/).
Denna klass bör inte skapas direkt – den returneras av [CancellationToken](../cancellationtoken/) registreringsmetoder.

## Se även

* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
