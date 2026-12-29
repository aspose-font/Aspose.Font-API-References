---
title: "Método System::Decimal::Round"
linktitle: "Round"
second_title: "Aspose.Font para C++"
description: "Método System::Decimal::Round. Redondea el valor especificado al valor más cercano con el número especificado de dígitos fraccionarios. Un parámetro especifica el comportamiento de la función si el valor especificado está igualmente cerca de dos números más cercanos en C++."
type: docs
weight: 4400
url: /es/cpp/system/decimal/round/
---
## Decimal::Round(const Decimal\&, int, MidpointRounding) method


Redondea el valor especificado al valor más cercano con el número especificado de dígitos fraccionarios. Un parámetro especifica el comportamiento de la función si el valor especificado está igualmente cerca de los dos valores más cercanos.

```cpp
static Decimal System::Decimal::Round(const Decimal &d, int digits, MidpointRounding mode=MidpointRounding::ToEven)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| d | const Decimal\& | El valor a redondear |
| dígitos | int | El número de dígitos fraccionarios en el valor redondeado |
| modo | MidpointRounding | Especifica cómo realizar el redondeo si **value** está igualmente cerca de dos números más cercanos. |

### ReturnValue

El número con la cantidad especificada de dígitos más cercano a **value**

## Ver también

* Enum [MidpointRounding](../../midpointrounding/)
* Class [Decimal](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Decimal::Round(const Decimal\&, MidpointRounding) method


Redondea el valor especificado al número entero más cercano. Un parámetro especifica el comportamiento de la función si el valor especificado está igualmente cerca de los dos números más cercanos.

```cpp
static Decimal System::Decimal::Round(const Decimal &d, MidpointRounding mode=MidpointRounding::ToEven)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| d | const Decimal\& | El valor a redondear |
| modo | MidpointRounding | Especifica cómo realizar el redondeo si **value** está igualmente cerca de dos números más cercanos. |

### ReturnValue

**d** rounded to the nearest integral value

## Ver también

* Enum [MidpointRounding](../../midpointrounding/)
* Class [Decimal](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
