---
title: "System::SafeInvoke metod"
linktitle: "SafeInvoke"
second_title: "Aspose.Font för C++"
description: "System::SafeInvoke metod. Implementation av ''?.''-operatorns översättning i C++."
type: docs
weight: 39000
url: /sv/cpp/system/safeinvoke/
---
## System::SafeInvoke method


Implementation av '?.'-operatorns översättning.

```cpp
template<typename T0,typename T1> static auto System::SafeInvoke(T0 &&expr, T1 &&func)
```


| Parameter | Beskrivning |
| --- | --- |
| T0 | uttryckstyp. |
| T1 | Typ av lambda som kapslar in 'WhenTrue'-uttrycket. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| uttryck | T0\&& | uttrycksvärde. |
| funktion | T1\&& | 'WhenTrue'-uttryck bundet till funktor. |

### ReturnValue

Om expr-värdet inte är null, returneras func som anropas med dess värde som första argument, annars returneras null.

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
