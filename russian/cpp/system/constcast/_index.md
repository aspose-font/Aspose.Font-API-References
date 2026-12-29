---
title: "System::ConstCast метод"
linktitle: "ConstCast"
second_title: "Aspose.Font для C++"
description: "System::ConstCast метод. Завершение устаревших привидений в C++."
type: docs
weight: 17600
url: /ru/cpp/system/constcast/
---
## System::ConstCast method


Завершение устаревших привидений.

```cpp
template<typename TTo,typename TFrom> CastResult<TTo>::type System::ConstCast(const SmartPtr<TFrom> &obj)
```


| Параметр | Описание |
| --- | --- |
| TTo | Тип целевого указываемого объекта. |
| TFrom | Тип исходного указываемого объекта. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | const SmartPtr\<TFrom\>\& | Указатель источника. |

### ReturnValue

Результат приведения, если приведение разрешено, иначе nullptr.
## Примечания


Выполняет const‑приведение для объектов [SmartPtr](../smartptr/).
## См. также

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
