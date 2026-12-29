---
title: "System::Boolean class"
linktitle: "Булево"
second_title: "Aspose.Font для C++"
description: "System::Boolean class. Класс, который хранит статические члены типа System.Boolean .Net в C++."
type: docs
weight: 800
url: /ru/cpp/system/boolean/
---
## Boolean class


Класс, который хранит статические члены типа [System.Boolean](./) .[Net](../../system.net/).

```cpp
class Boolean
```

## Методы

| Метод | Описание |
| --- | --- |
| static [Parse](./parse/)(const String\&) | Преобразует указанную строку в значение типа bool. |
| static [TryParse](./tryparse/)(const String\&, bool\&) | Преобразует указанную строку в значение типа bool. |
## Поля

| Поле | Описание |
| --- | --- |
| static [FalseString](./falsestring/) | Представление булевого значения 'false' в виде [String](../string/). |
| static [TrueString](./truestring/) | Представление булевого значения 'true' в виде [String](../string/). |
## Примечания



```cpp
#include <system/boolean.h>

using namespace System;

int main()
{
  // Создайте булевую переменную.
  bool isWeekend = false;

  // Разберите входную строку и выведите результат.
  if (Boolean::TryParse(u"True", isWeekend))
  {
    std::cout << "Is weekend: " << (isWeekend ? "Yes" : "No");
  }
  else
  {
    std::cerr << "Something went wrong" << std::endl;
  }

  return 0;
}
/*
This code example produces the following output:
Is weekend: Yes
*/
```

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
