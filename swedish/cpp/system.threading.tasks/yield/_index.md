---
title: "System::Threading::Tasks::Yield metod"
linktitle: "Yield"
second_title: "Aspose.Font för C++"
description: "System::Threading::Tasks::Yield metod. Skapar en väntbar uppgift som asynkront återlämnar kontrollen till det aktuella sammanhanget när den väntas på i C++."
type: docs
weight: 3200
url: /sv/cpp/system.threading.tasks/yield/
---
## System::Threading::Tasks::Yield method


Skapar en väntbar uppgift som asynkront återlämnar kontrollen till det aktuella sammanhanget när den väntas på.

```cpp
Runtime::CompilerServices::YieldAwaitable System::Threading::Tasks::Yield()
```


### ReturnValue

En YieldAwaitable som kan väntas på för att ge kontrollen.
## Anmärkningar



Denna metod är användbar för att tvinga en asynkron metod att avge kontroll, så att annat pågående arbete kan bearbetas innan den fortsätter.
## Se även

* Class [YieldAwaitable](../../system.runtime.compilerservices/yieldawaitable/)
* Namespace [System::Threading::Tasks](../)
* Library [Aspose.Font for C++](../../)
