---
title: "Метод System::ForceStaticCast"
linktitle: "ForceStaticCast"
second_title: "Aspose.Font для C++"
description: "Метод System::ForceStaticCast. Выполняет реальное статическое приведение типов объектов SmartPtr в C++."
type: docs
weight: 22000
url: /ru/cpp/system/forcestaticcast/
---
## System::ForceStaticCast method


Выполняет реальное статическое приведение типов объектов [SmartPtr](../smartptr/).

```cpp
template<typename TTo,typename TFrom> CastResult<TTo>::type System::ForceStaticCast(SmartPtr<TFrom> const &obj)
```


| Параметр | Описание |
| --- | --- |
| TTo | Тип целевого указываемого объекта. |
| TFrom | Тип исходного указываемого объекта. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | Указатель источника. |

### ReturnValue

Результат приведения, если приведение разрешено, иначе поведение не определено.

## См. также

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
