---
title: "Метод System::MakeWeakPtr"
linktitle: "MakeWeakPtr"
second_title: "Aspose.Font для C++"
description: "Метод System::MakeWeakPtr. Преобразует необработанный указатель в слабый указатель. Перегрузка для const‑указателей. Полезно, например, при использовании переменной ''this'' в методах C#, переведённых как const в C++."
type: docs
weight: 27200
url: /ru/cpp/system/makeweakptr/
---
## System::MakeWeakPtr(const X *) method


Преобразует необработанный указатель в слабый указатель. Перегрузка для const‑указателей. Полезно, например, при использовании переменной 'this' в методах C#, переведённых как const.

```cpp
template<class X> SmartPtr<X> System::MakeWeakPtr(const X *p)
```


| Параметр | Описание |
| --- | --- |
| X | Тип указываемого объекта. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| p | const X * | Необработанный указатель на объект. |

### ReturnValue

Слабый умный указатель на объект.

## См. также

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeWeakPtr(X *) method


Преобразует необработанный указатель в слабый указатель.

```cpp
template<class X> SmartPtr<X> System::MakeWeakPtr(X *p)
```


| Параметр | Описание |
| --- | --- |
| X | Тип указываемого объекта. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| p | X * | Необработанный указатель на объект. |

### ReturnValue

Слабый умный указатель на объект.

## См. также

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
