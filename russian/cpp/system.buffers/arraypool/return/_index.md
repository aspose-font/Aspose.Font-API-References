---
title: "Метод System::Buffers::ArrayPool::Return"
linktitle: "Ввод"
second_title: "Aspose.Font для C++"
description: "Метод System::Buffers::ArrayPool::Return. Возвращает ранее арендованный буфер обратно в пул в C++."
type: docs
weight: 300
url: /ru/cpp/system.buffers/arraypool/return/
---
## ArrayPool::Return method


Возвращает ранее арендованный буфер обратно в пул.

```cpp
void System::Buffers::ArrayPool<T>::Return(const ArrayPtr<T> &array, bool clearArray=false)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| array | const ArrayPtr\<T\>\& | Буфер, полученный ранее из [Rent()](../rent/). |
| clearArray | bool | Если true, содержимое буфера очищается перед помещением в пул. |
## Примечания



Массивы, длина которых не соответствует конфигурации этого пула (например, те, которые были выделены через [Rent()](../rent/) с длиной, превышающей m_maxArrayLength, или пришли из другого пула), не помещаются в пул и просто освобождаются механизмом подсчёта ссылок / [GC](../../../system/gc/).

## См. также

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
