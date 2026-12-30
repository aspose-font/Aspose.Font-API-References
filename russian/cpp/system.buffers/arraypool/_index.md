---
title: "System::Buffers::ArrayPool класс"
linktitle: "ArrayPool"
second_title: "Aspose.Font для C++"
description: "Класс System::Buffers::ArrayPool. Предоставляет потокобезопасный пул для повторного использования управляемых экземпляров массивов (ArrayPtr<T>) в C++."
type: docs
weight: 200
url: /ru/cpp/system.buffers/arraypool/
---
## ArrayPool class


Предоставляет потокобезопасный пул для повторного использования управляемых экземпляров массивов ([ArrayPtr<T>](../../system/arrayptr/)).

```cpp
template<typename T>class ArrayPool : public System::Object
```


| Параметр | Описание |
| --- | --- |
| T | Тип элементов, хранящихся в пулах массивов. |
## Методы

| Метод | Описание |
| --- | --- |
| explicit [ArrayPool](./arraypool/)(int32_t, int32_t) | Создаёт экземпляр [ArrayPool](./). |
| static [Create](./create/)(int32_t, int32_t) | Создаёт новый экземпляр пула с пользовательскими параметрами конфигурации. |
| static [get_Shared](./get_shared/)() | Получает общий экземпляр пула для всего процесса. Экземпляр создаётся лениво при первом обращении и настраивается с параметрами по умолчанию. |
| [Rent](./rent/)(int32_t) | Получает буфер длиной не менее **minimumLength**. |
| [Return](./return/)(const ArrayPtr\<T\>\&, bool) | Возвращает ранее арендованный буфер обратно в пул. |

## См. также

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
