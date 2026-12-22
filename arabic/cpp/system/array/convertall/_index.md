---
title: "System::Array::ConvertAll method"
linktitle: "ConvertAll"
second_title: "Aspose.Font لـ C++"
description: "System::Array::ConvertAll method. ينشئ كائن Array جديد ويملأه بعناصر المصفوفة المحددة بعد تحويلها إلى النوع **OutputType** باستخدام المفوض المحول المحدد في C++."
type: docs
weight: 5000
url: /ar/cpp/system/array/convertall/
---
## Array::ConvertAll(ArrayPtr\<InputType\>, Converter\<InputType, OutputType\>) method


ينشئ كائنًا جديدًا من [Array](../) ويملأه بعناصر المصفوفة المحددة بعد تحويلها إلى النوع **OutputType** باستخدام المفوض المحول المحدد.

```cpp
template<typename InputType,typename OutputType> static ArrayPtr<OutputType> System::Array<T>::ConvertAll(ArrayPtr<InputType> input_array, Converter<InputType, OutputType> converter)
```


| معامل | الوصف |
| --- | --- |
| InputType | نوع عناصر مصفوفة الإدخال |
| OutputType | نوع عناصر المصفوفة الناتجة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| input_array | ArrayPtr\<InputType\> | كائن [Array](../) |
| converter | Converter\<InputType, OutputType\> | كائن [Converter](../../converter/) يُستخدم لتحويل كل عنصر من مصفوفة الإدخال إلى قيم مكافئة من النوع **OutputType** |

### ReturnValue

مصفوفة جديدة تحتوي على قيم من النوع **OutputType** مكافئة لقيم **input_array**

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Converter](../../converter/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::ConvertAll(ArrayPtr\<InputType\>, std::function\<OutputType(InputType)>) method


ينشئ كائنًا جديدًا من [Array](../) ويملأه بعناصر المصفوفة المحددة بعد تحويلها إلى النوع **OutputType** باستخدام كائن الدالة المحول المحدد.

```cpp
template<typename InputType,typename OutputType> static ArrayPtr<OutputType> System::Array<T>::ConvertAll(ArrayPtr<InputType> input_array, std::function<OutputType(InputType)> converter)
```


| معامل | الوصف |
| --- | --- |
| InputType | نوع عناصر مصفوفة الإدخال |
| OutputType | نوع عناصر المصفوفة الناتجة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| input_array | ArrayPtr\<InputType\> | كائن [Array](../) |
| محول | std::function\<OutputType(InputType)> | كائن دالة يُستخدم لتحويل كل عنصر من مصفوفة الإدخال إلى قيم مكافئة من النوع **OutputType** |

### ReturnValue

مصفوفة جديدة تحتوي على قيم من النوع **OutputType** مكافئة لقيم **input_array**

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
