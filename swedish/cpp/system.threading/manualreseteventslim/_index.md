---
title: "System::Threading::ManualResetEventSlim klass"
linktitle: "ManualResetEventSlim"
second_title: "Aspose.Font för C++"
description: "System::Threading::ManualResetEventSlim klass. En lättviktig manual-reset‑händelse som snurrar kort innan den faller tillbaka till kärnväntet. Objekt av denna klass bör endast allokeras med System::MakeObject(). Skapa aldrig instanser på stacken eller via operator new i C++."
type: docs
weight: 1000
url: /sv/cpp/system.threading/manualreseteventslim/
---
## ManualResetEventSlim class


En lättviktig manual-reset‑händelse som snurrar kort innan den faller tillbaka till kärnväntet. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/). Skapa aldrig instanser på stacken eller via operator new.

```cpp
class ManualResetEventSlim : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_IsSet](./get_isset/)() const | Sant om den för närvarande är signalerad. |
| [get_SpinCount](./get_spincount/)() const | Spin‑antal som används innan återgång till kärnväntet. |
| [ManualResetEventSlim](./manualreseteventslim/)() | Standardkonstruktor: initialt inte signalerad, standard spin‑antal. |
| explicit [ManualResetEventSlim](./manualreseteventslim/)(bool) |  |
| [ManualResetEventSlim](./manualreseteventslim/)(bool, int) |  |
| [Reset](./reset/)() | Återställer tillståndet till icke‑signalerat. |
| [Set](./set/)() | Sätter tillståndet till signalerat och frigör alla väntare. |
| [Wait](./wait/)(int) | Blockerar tills signalerat eller tidsgränsen löper ut. |
| [Wait](./wait/)() | Blockerar på obestämd tid tills signalerat. |
## Se även

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
