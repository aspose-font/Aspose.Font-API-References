---
title: "طريقة System::Text::StringBuilder::Append"
linktitle: "إلحاق"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Text::StringBuilder::Append. تُضيف حرفًا إلى المُنشئ في C++."
type: docs
weight: 300
url: /ar/cpp/system.text/stringbuilder/append/
---
## StringBuilder::Append(char_t) method


يضيف حرفًا إلى builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(char_t c)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| c | char_t | قيمة الحرف. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(char_t, int) method


يضيف أحرفًا إلى builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(char_t c, int count)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| c | char_t | قيمة الحرف. |
| عدد | int | كم مرة لتكرار الحرف المُدرج. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const ArrayPtr\<char_t\>\&) method


يضيف مصفوفة الأحرف إلى المُنشئ.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const ArrayPtr<char_t> &arr)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| arr | const ArrayPtr\<char_t\>\& | الأحرف لإضافتها. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const ArrayPtr\<char_t\>\&, int, int) method


يضيف شريحة مصفوفة الأحرف إلى المُنشئ.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const ArrayPtr<char_t> &arr, int startIndex, int charCount)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| arr | const ArrayPtr\<char_t\>\& | الأحرف لإضافتها. |
| startIndex | int | فهرس بداية الجزء. |
| charCount | int | طول الشريحة. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const SharedPtr\<StringBuilder\>\&) method


يضيف محتوى المُنشئ إلى المُنشئ.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const SharedPtr<StringBuilder> &builder)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| المُنشئ | const SharedPtr\<StringBuilder\>\& | المُنشئ لإضافة المحتوى منه. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const SharedPtr\<T\>\&) method


يضيف تمثيل السلسلة للكائن إلى المُنشئ.

```cpp
template<class T> StringBuilder * System::Text::StringBuilder::Append(const SharedPtr<T> &obj)
```


| معامل | الوصف |
| --- | --- |
| T | نوع [Object](../../../system/object/). |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const SharedPtr\<T\>\& | [Object](../../../system/object/) لتسلسله وإضافته. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const String\&) method


يضيف السلسلة إلى المُنشئ.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const String &str)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| str | const String\& | [String](../../../system/string/) لإضافتها. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const String\&, int, int) method


يضيف شريحة السلسلة إلى المُنشئ.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const String &str, int startIndex, int charCount)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| str | const String\& | [String](../../../system/string/) لإضافتها. |
| startIndex | int | فهرس بداية الجزء. |
| charCount | int | طول الشريحة. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(double) method


يضيف قيمة عددية عائمة إلى المُنشئ.

```cpp
StringBuilder * System::Text::StringBuilder::Append(double df)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| df | double | القيمة لتسلسلها وإضافتها. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(E) method


يضيف تمثيل السلسلة لقيمة التعداد إلى المُنشئ.

```cpp
template<class E> std::enable_if<std::is_enum<E>::value, StringBuilder *>::type System::Text::StringBuilder::Append(E e)
```


| معامل | الوصف |
| --- | --- |
| E | [Enum](../../../system/enum/) نوع. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| e | ه | القيمة لتسلسلها وإضافتها. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(float) method


يضيف قيمة عددية عائمة إلى المُنشئ.

```cpp
StringBuilder * System::Text::StringBuilder::Append(float f)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| f | float | القيمة لتسلسلها وإضافتها. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(int) method


يضيف قيمة عدد صحيح إلى المُنشئ.

```cpp
StringBuilder * System::Text::StringBuilder::Append(int i)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| i | int | القيمة لتسلسلها وإضافتها. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(T) method


يضيف قيمة حسابية إلى المُنشئ.

```cpp
template<typename T> std::enable_if<std::is_arithmetic<T>::value, StringBuilder *>::type System::Text::StringBuilder::Append(T value)
```


| معامل | الوصف |
| --- | --- |
| T | نوع حسابي. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | T | القيمة لتسلسلها وإضافتها. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
