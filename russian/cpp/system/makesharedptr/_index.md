---
title: "Метод System::MakeSharedPtr"
linktitle: "MakeSharedPtr"
second_title: "Aspose.Font для C++"
description: "Метод System::MakeSharedPtr. Преобразует сырой указатель в умный указатель. Перегрузка для указателей const. Полезно, например, при использовании ''this'' переменной в методах C#, переводимых как const в C++."
type: docs
weight: 26700
url: /ru/cpp/system/makesharedptr/
---
## System::MakeSharedPtr(const X *) method


Преобразует сырой указатель в умный указатель. Перегрузка для указателей const. Полезно, например, при использовании 'this' переменной в методах C#, переводимых как const.

```cpp
template<class X> SmartPtr<X> System::MakeSharedPtr(const X *p)
```


| Параметр | Описание |
| --- | --- |
| X | Тип указываемого объекта. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| p | const X * | Необработанный указатель на объект. |

### ReturnValue

Разделяемый умный указатель на объект.

## См. также

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeSharedPtr(X *) method


Преобразует сырой указатель в умный указатель.

```cpp
template<class X> SmartPtr<X> System::MakeSharedPtr(X *p)
```


| Параметр | Описание |
| --- | --- |
| X | Тип указываемого объекта. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| p | X * | Необработанный указатель на объект. |

### ReturnValue

Разделяемый умный указатель на объект.

## См. также

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
