---
title: "System::Threading::CountdownEvent class"
linktitle: "CountdownEvent"
second_title: "Aspose.Font для C++"
description: "System::Threading::CountdownEvent class. Блокирует ожидающих, пока счетчик не достигнет нуля. Объекты этого класса должны создаваться только с помощью System::MakeObject() в C++."
type: docs
weight: 600
url: /ru/cpp/system.threading/countdownevent/
---
## CountdownEvent class


Блокирует ожидающих, пока счетчик не достигнет нуля. Объекты этого класса должны создаваться только с помощью [System::MakeObject()](../../system/makeobject/).

```cpp
class CountdownEvent : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| [AddCount](./addcount/)() | Увеличивает счетчик; не допускается, пока счетчик равен нулю. |
| explicit [CountdownEvent](./countdownevent/)(int) |  |
| [get_CurrentCount](./get_currentcount/)() const | Текущий счетчик. |
| [get_InitialCount](./get_initialcount/)() const | Исходный счетчик, задаваемый при создании. |
| [get_IsSet](./get_isset/)() const | Истина, если счетчик равен нулю. |
| [Reset](./reset/)() | Сбрасывает счетчик до initialCount. Не допускается, пока существуют ожидающие. |
| [Signal](./signal/)() | Уменьшает счетчик; устанавливает внутреннее событие, когда он достигает 0. Выбрасывает System::InvalidOperationException, если уже равен нулю. |
| [SignalAndCheck](./signalandcheck/)() | Сигнализирует и, если счетчик становится нулем, возвращает true. |
| [Wait](./wait/)(int) | Блокирует, пока счетчик не достигнет нуля или не истечет тайм‑аут. |
| [Wait](./wait/)() | Блокирует бесконечно, пока счетчик не достигнет нуля. |
## См. также

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
