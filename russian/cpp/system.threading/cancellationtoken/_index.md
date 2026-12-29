---
title: "System::Threading::CancellationToken класс"
linktitle: "CancellationToken"
second_title: "Aspose.Font для C++"
description: "System::Threading::CancellationToken класс. Распространяет уведомление о том, что операции должны быть отменены. Этот класс предоставляет механизм кооперативной отмены между потоками, позволяя одному потоку уведомлять другие, что операция должна быть отменена в C++."
type: docs
weight: 300
url: /ru/cpp/system.threading/cancellationtoken/
---
## CancellationToken class


Распространяет уведомление о том, что операции должны быть отменены. Этот класс предоставляет механизм кооперативной отмены между потоками, позволяя одному потоку уведомлять другие, что операция должна быть отменена.

```cpp
class CancellationToken : public System::Details::BoxableObjectBase
```

## Методы

| Метод | Описание |
| --- | --- |
| [CancellationToken](./cancellationtoken/)() | Конструктор по умолчанию. |
| [get_CanBeCanceled](./get_canbecanceled/)() const | Возвращает, может ли этот токен находиться в состоянии отмены. |
| [get_IsCancellationRequested](./get_iscancellationrequested/)() const | Возвращает, был ли запрошен запрос отмены для этого токена. |
| static [get_None](./get_none/)() | Возвращает пустое значение [System::Threading::CancellationToken](./). |
| [Register](./register/)(const Action<>\&) const | Регистрирует обратный вызов, который будет выполнен при запросе отмены. |
| [ThrowIfCancellationRequested](./throwifcancellationrequested/)() const | Выбрасывает OperationCanceledException, если была запрошена отмена. |
## Примечания



[CancellationToken](./) может быть отменён только через связанный [CancellationTokenSource](../cancellationtokensource/).

## См. также

* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
