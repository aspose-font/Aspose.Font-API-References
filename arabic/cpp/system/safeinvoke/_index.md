---
title: "System::SafeInvoke method"
linktitle: "SafeInvoke"
second_title: "Aspose.Font لـ C++"
description: "System::SafeInvoke method. تنفيذ ترجمة عامل ''?.'' في C++."
type: docs
weight: 39000
url: /ar/cpp/system/safeinvoke/
---
## System::SafeInvoke method


تنفيذ ترجمة عامل '?.'.

```cpp
template<typename T0,typename T1> static auto System::SafeInvoke(T0 &&expr, T1 &&func)
```


| معامل | الوصف |
| --- | --- |
| T0 | نوع التعبير. |
| T1 | نوع الدالة اللامبدا التي تغلف تعبير 'WhenTrue'. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| expr | T0\\&& | قيمة التعبير. |
| func | T1\\&& | تعبير 'WhenTrue' مرتبط بـ functor. |

### ReturnValue

إذا كانت قيمة expr غير فارغة، تُرجع func المستدعى بقيمتها كوسيط أول، وإلا تُرجع null.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
