---
title: "System::Diagnostics::PerformanceCounter класс"
linktitle: "PerformanceCounter"
second_title: "Aspose.Font для C++"
description: "System::Diagnostics::PerformanceCounter класс. Заглушка‑класс для того, чтобы скомпилировать переводимый код, использующий PerformanceCounter. Объекты этого класса должны создаваться только с помощью функции System::MakeObject(). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам времени выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи его в функции в качестве аргумента в C++."
type: docs
weight: 200
url: /ru/cpp/system.diagnostics/performancecounter/
---
## PerformanceCounter class


Заглушка‑класс для того, чтобы скомпилировать переводимый код, использующий PerformanceCounter. Объекты этого класса должны создаваться только с помощью функции [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам времени выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

```cpp
class PerformanceCounter : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| [Close](./close/)() | Останавливает все операции подсчёта производительности. |
| [NextValue](./nextvalue/)() | Получает следующее измеренное значение. |
| [PerformanceCounter](./performancecounter/)() | Создаёт счётчик производительности. |
| [PerformanceCounter](./performancecounter/)(const String\&, const String\&) | Создаёт счётчик производительности для определённой категории. |
| [PerformanceCounter](./performancecounter/)(const String\&, const String\&, const String\&, const String\&) | Создает счетчик производительности для определенной категории и имени экземпляра. |
## См. также

* Class [Object](../../system/object/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
