---
title: "Метод System::Equals< float, float >"
linktitle: "Equals< float, float >"
second_title: "Aspose.Font для C++"
description: "Метод System::Equals< float, float >. Специализация для значений с одинарной точностью. Хотя два значения NaN с плавающей точкой определены в IEC 60559:1989 как всегда неравные, контракт System.Object.Equals требует, чтобы переопределения удовлетворяли требованиям оператора эквивалентности. Поэтому System.Double.Equals и System.Single.Equals возвращают True при сравнении двух NaN, тогда как оператор равенства возвращает False в этом случае, как того требует стандарт в C++."
type: docs
weight: 20000
url: /ru/cpp/system/equals_float,float_/
---
## System::Equals< float, float > method


Специализация для значений с одинарной точностью. Хотя два значения NaN с плавающей точкой определены в IEC 60559:1989 как всегда неравные, контракт для [System.Object.Equals](../object/equals/) требует, чтобы переопределения удовлетворяли требованиям оператора эквивалентности. Поэтому System.Double.Equals и System.Single.Equals возвращают True при сравнении двух NaN, тогда как оператор равенства возвращает False в этом случае, как того требует стандарт.

```cpp
bool System::Equals<float, float>(const float &a, const float &b)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| a | const float\& | Первый сравниваемый операнд |
| b | const float\& | Второй сравниваемый операнд |

### ReturnValue

Истина, если оба значения NaN или равны, иначе — false

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
