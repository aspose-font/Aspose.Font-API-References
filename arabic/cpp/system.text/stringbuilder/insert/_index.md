---
title: "طريقة System::Text::StringBuilder::Insert"
linktitle: "إدراج"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Text::StringBuilder::Insert. يُدرج الأحرف في الموضع الثابت للمنشئ في C++."
type: docs
weight: 1300
url: /ar/cpp/system.text/stringbuilder/insert/
---
## StringBuilder::Insert(int, const System::ArrayPtr\<char_t\>\&, int, int) method


يدرج الأحرف في الموضع الثابت للمُنشئ.

```cpp
StringBuilder * System::Text::StringBuilder::Insert(int index, const System::ArrayPtr<char_t> &chars, int startIndex, int charCount)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| المؤشر | int | الموضع لإدراج الأحرف فيه. |
| chars | const System::ArrayPtr\<char_t\>\& | [Array](../../../system/array/) لإدراج شريحة منها. |
| startIndex | int | فهرس بداية شريحة [Array](../../../system/array/). |
| charCount | int | طول شريحة [Array](../../../system/array/). |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Insert(int, char_t) method


يدرج الحرف في الموضع الثابت للمُنشئ.

```cpp
StringBuilder * System::Text::StringBuilder::Insert(int startIndex, char_t ch)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| startIndex | int | الموضع لإدراج الأحرف فيه. |
| ch | char_t | الحرف لإدراجه. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Insert(int, const String\&) method


يدرج السلسلة في الموضع الثابت للمُنشئ.

```cpp
StringBuilder * System::Text::StringBuilder::Insert(int startIndex, const String &str)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| startIndex | int | الموضع لإدراج الأحرف فيه. |
| str | const String\& | [String](../../../system/string/) لإدراجه. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Insert(int, T) method


يدرج القيمة في الموضع الثابت للمُنشئ.

```cpp
template<typename T> std::enable_if<std::is_arithmetic<T>::value, StringBuilder *>::type System::Text::StringBuilder::Insert(int startIndex, T value)
```


| معامل | الوصف |
| --- | --- |
| معامل | نوع. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| startIndex | int | الموضع لإدراج الأحرف فيه. |
| القيمة | T | القيمة لتنسيقها وإدراجها. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Insert(int32_t, const String\&, int32_t) method


يدرج السلسلة المتكررة في الموضع الثابت للمُنشئ.

```cpp
StringBuilder * System::Text::StringBuilder::Insert(int32_t index, const String &value, int32_t count)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| المؤشر | int32_t | الموضع لإدراج الأحرف فيه. |
| value | const String\& | [String](../../../system/string/) لإدراجه. |
| عدد | int32_t | كم مرة لتكرار سلسلة **value**. |

### ReturnValue

المؤشر this.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
