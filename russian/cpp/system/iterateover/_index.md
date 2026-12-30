---
title: "Метод System::IterateOver"
linktitle: "IterateOver"
second_title: "Aspose.Font для C++"
description: "Метод System::IterateOver. Это свойство функции оборачивает перечислимый (или итерируемый) объект, чтобы его можно было использовать в диапазонном for‑цикле. Эта перегрузка для Enumerable без методов begin(), end() с аргументом типа назначения для (auto& value : IterateOver<SomeType>(enumerable)) в C++."
type: docs
weight: 25000
url: /ru/cpp/system/iterateover/
---
## System::IterateOver(const Enumerable *) method


Это свойство функции оборачивает перечислимый (или итерируемый) объект, чтобы его можно было использовать в диапазонном for‑цикле. Эта перегрузка для Enumerable без методов begin(), end() с аргументом типа назначения для (auto& value : IterateOver<SomeType>(enumerable)).

```cpp
template<typename T,typename Enumerable> std::enable_if_t<!IsSmartPtr<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, T, Enumerable *>> System::IterateOver(const Enumerable *enumerable)
```


| Параметр | Описание |
| --- | --- |
| T | Тип назначения, который должен быть возвращён итератором. |
| Enumerable | Тип обёрнутого объекта. |

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(const Enumerable *) method


Это свойство функции оборачивает перечислимый (или итерируемый) объект, чтобы его можно было использовать в диапазонном for‑цикле. Эта перегрузка для Enumerable с типом назначения по умолчанию.

```cpp
template<typename Enumerable> std::enable_if_t<!IsSmartPtr<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, Details::ValueTypeOfEnumerable<Enumerable>, Enumerable *>> System::IterateOver(const Enumerable *enumerable)
```


| Параметр | Описание |
| --- | --- |
| Enumerable | Тип обёрнутого объекта. |

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Это свойство функции оборачивает перечислимый (или итерируемый) объект, чтобы его можно было использовать в диапазонном for‑цикле. Эта перегрузка для Enumerable с методами begin(), end() с другим типом назначения и оригинальным value_type итератора.

```cpp
template<typename T,typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value &&!std::is_same<typename Details::ReturnTypeTrait<T>::ReturnType, Details::IterableValueType<Enumerable>>::value, Details::CppIteratorAdapter<Enumerable, T>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Параметр | Описание |
| --- | --- |
| Enumerable | Тип обёрнутого объекта. |
| T | Тип назначения, который должен быть возвращён итератором. |

## См. также

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Это свойство функции оборачивает перечислимый (или итерируемый) объект, чтобы его можно было использовать в диапазонном for‑цикле. Эта перегрузка для Enumerable с методами begin(), end() с типом назначения, совпадающим с оригинальным value_type итератора.

```cpp
template<typename T,typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value &&std::is_same<typename Details::ReturnTypeTrait<T>::ReturnType, Details::IterableValueType<Enumerable>>::value, System::SmartPtr<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Параметр | Описание |
| --- | --- |
| Enumerable | Тип обёрнутого объекта. |
| T | Тип назначения, который должен быть возвращён итератором. |

## См. также

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Это свойство функции оборачивает перечислимый (или итерируемый) объект, чтобы его можно было использовать в диапазонном for‑цикле. Эта перегрузка для Enumerable с методами begin(), end() с аргументом типа назначения по умолчанию для (auto& value : IterateOver(enumerable)).

```cpp
template<typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value, System::SmartPtr<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Параметр | Описание |
| --- | --- |
| Enumerable | Тип обёрнутого объекта. |

## См. также

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Это свойство функции оборачивает перечислимый (или итерируемый) объект, чтобы его можно было использовать в диапазонном for‑цикле. Эта перегрузка для Enumerable без методов begin(), end() с аргументом типа назначения по умолчанию для (auto& value : IterateOver(enumerable)), аналогично следующему коду C#: foreach (var value in enumerable).

```cpp
template<typename Enumerable> std::enable_if_t<!Details::IsIterable<Enumerable>::value, Details::EnumeratorAdapter<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Параметр | Описание |
| --- | --- |
| Enumerable | Тип обёрнутого объекта. |

## См. также

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Это свойство функции оборачивает перечислимый (или итерируемый) объект, чтобы его можно было использовать в диапазонном for‑цикле. Эта перегрузка для Enumerable без методов begin(), end() с аргументом типа назначения для (auto& value : IterateOver<SomeType>(enumerable)).

```cpp
template<typename T,typename Enumerable> std::enable_if_t<!Details::IsIterable<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, T>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Параметр | Описание |
| --- | --- |
| T | Тип назначения, который должен быть возвращён итератором. |
| Enumerable | Тип обёрнутого объекта. |

## См. также

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
