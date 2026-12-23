---
title: "System::Decimal::Round 方法"
linktitle: "Round"
second_title: "Aspose.Font 适用于 C++"
description: "System::Decimal::Round 方法。将指定值四舍五入到具有指定小数位数的最近值。参数指定当指定值同等接近两个最近数字时函数的行为（C++）。"
type: docs
weight: 4400
url: /zh/cpp/system/decimal/round/
---
## Decimal::Round(const Decimal\&, int, MidpointRounding) method


将指定值四舍五入到具有指定小数位数的最近值。若指定值同等接近两个最近的值，则由参数指定函数的行为。

```cpp
static Decimal System::Decimal::Round(const Decimal &d, int digits, MidpointRounding mode=MidpointRounding::ToEven)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| d | const Decimal\& | 要四舍五入的值 |
| 小数位数 | int | 四舍五入值的小数位数 |
| 模式 | MidpointRounding | 指定当 **value** 与两个最近的数字等距时的舍入方式。 |

### ReturnValue

最接近 **value** 且具有指定位数的数字

## 另请参阅

* Enum [MidpointRounding](../../midpointrounding/)
* Class [Decimal](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Decimal::Round(const Decimal\&, MidpointRounding) method


将指定值四舍五入到最近的整数。若指定值同等接近两个最近的整数，则由参数指定函数的行为。

```cpp
static Decimal System::Decimal::Round(const Decimal &d, MidpointRounding mode=MidpointRounding::ToEven)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| d | const Decimal\& | 要四舍五入的值 |
| 模式 | MidpointRounding | 指定当 **value** 与两个最近的数字等距时的舍入方式。 |

### ReturnValue

**d** rounded to the nearest integral value

## 另请参阅

* Enum [MidpointRounding](../../midpointrounding/)
* Class [Decimal](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
