---
title: "Класс System::Threading::ManualResetEventSlim"
linktitle: "ManualResetEventSlim"
second_title: "Aspose.Font для C++"
description: "Класс System::Threading::ManualResetEventSlim. Лёгкое событие с ручным сбросом, которое коротко крутится (spin) перед переходом к ожиданию в ядре. Объекты этого класса должны создаваться только с помощью System::MakeObject(). Никогда не создавайте экземпляры в стеке или через оператор new в C++."
type: docs
weight: 1000
url: /ru/cpp/system.threading/manualreseteventslim/
---
## ManualResetEventSlim class


Лёгкое событие с ручным сбросом, которое коротко крутится перед переходом к ожиданию в ядре. Объекты этого класса должны создаваться только с помощью [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляры в стеке или через оператор new.

```cpp
class ManualResetEventSlim : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_IsSet](./get_isset/)() const | Истина, если в данный момент сигнализировано. |
| [get_SpinCount](./get_spincount/)() const | Количество спинов, используемое перед переходом к ожиданию в ядре. |
| [ManualResetEventSlim](./manualreseteventslim/)() | Конструктор по умолчанию: изначально не сигнализирован, количество спинов по умолчанию. |
| explicit [ManualResetEventSlim](./manualreseteventslim/)(bool) |  |
| [ManualResetEventSlim](./manualreseteventslim/)(bool, int) |  |
| [Reset](./reset/)() | Сбрасывает состояние в несигнализированное. |
| [Set](./set/)() | Устанавливает состояние в сигнализированное и освобождает всех ожидающих. |
| [Wait](./wait/)(int) | Блокирует до сигнализации или истечения тайм‑аута. |
| [Wait](./wait/)() | Блокирует бесконечно до сигнализации. |
## См. также

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
