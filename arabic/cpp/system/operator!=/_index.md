---
title: "طريقة System::operator!="
linktitle: "operator!="
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام طريقة operator!= للفئة في C++."
type: docs
weight: 27900
url: /ar/cpp/system/operator!=/
---
## System::operator!=(ArraySegment\<T\>, ArraySegment\<T\>) method




```cpp
template<typename T> bool System::operator!=(ArraySegment<T> a, ArraySegment<T> b)
```

## انظر أيضًا

* Class [ArraySegment](../arraysegment/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(Chars\&, const String\&) method


[String](../string/) comparison.

```cpp
template<class Chars,typename std::enable_if< IsStringLiteral< Chars, char_t >::value >::type *> bool System::operator!=(Chars &left, const String &right)
```


| معامل | الوصف |
| --- | --- |
| Chars | [String](../string/) نوع الحرفي. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| left | Chars\& | [String](../string/) حرفي للمقارنة. |
| right | const String\& | [String](../string/) للمقارنة. |

### ReturnValue

false إذا تطابقت السلاسل، true خلاف ذلك.

## انظر أيضًا

* Class [String](../string/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(const SharedPtr\<Object\>\&, const String\&) method


[Object](../object/) and string comparison.

```cpp
bool System::operator!=(const SharedPtr<Object> &left, const String &right)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| left | const SharedPtr\<Object\>\& | [Object](../object/) لتحويل إلى سلسلة ومقارنة. |
| right | const String\& | [String](../string/) للمقارنة. |

### ReturnValue

false إذا كان تمثيل الكائن كسلسلة يساوي السلسلة، true خلاف ذلك.

## انظر أيضًا

* Typedef [SharedPtr](../sharedptr/)
* Class [Object](../object/)
* Class [String](../string/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(const SharedPtr\<Uri\>\&, const SharedPtr\<Uri\>\&) method


يحدد ما إذا كانت عناوين URI الممثلة بواسطة الكائنات الحالية والمحددة غير متساوية.

```cpp
bool System::operator!=(const SharedPtr<Uri> &uri1, const SharedPtr<Uri> &uri2)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| uri1 | const SharedPtr\<Uri\>\& | الكائن [Uri](../uri/) الأول للمقارنة |
| uri2 | const SharedPtr\<Uri\>\& | الكائن [Uri](../uri/) الثاني للمقارنة |

### ReturnValue

True إذا كانت عناوين URI غير متساوية، وإلا - false

## انظر أيضًا

* Typedef [SharedPtr](../sharedptr/)
* Class [Uri](../uri/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(const SmartPtr\<X\>\&, const SmartPtr\<Y\>\&) method


يقارن عدم المساواة مؤشرين ذكيين.

```cpp
template<class X,class Y> bool System::operator!=(const SmartPtr<X> &x, const SmartPtr<Y> &y)
```


| معامل | الوصف |
| --- | --- |
| X | نوع العنصر المشار إليه للمؤشر الأول. |
| Y | نوع العنصر المشار إليه للمؤشر الثاني. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | const SmartPtr\<X\>\& | المؤشر الأول للمقارنة. |
| y | const SmartPtr\<Y\>\& | المؤشر الثاني للمقارنة. |

### ReturnValue

خطأ إذا كان المؤشران متطابقين، صحيح خلاف ذلك.

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(const SmartPtr\<X\>\&, const Y *) method


مقارنة عدم المساواة للمؤشر الذكي مقابل مؤشر بسيط (C).

```cpp
template<class X,class Y> std::enable_if<std::is_base_of<Object, Y>::value &&detail::has_no_operator_equal<X, Y>::value, bool>::type System::operator!=(const SmartPtr<X> &x, const Y *y)
```


| معامل | الوصف |
| --- | --- |
| X | نوع المؤشر الذكي. |
| Y | نوع المؤشر البسيط. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | const SmartPtr\<X\>\& | المؤشر الذكي للمقارنة (يسار). |
| y | const Y * | المؤشر للمقارنة (يمين). |

### ReturnValue

خطأ إذا كان المؤشران متطابقين، صحيح خلاف ذلك.

## انظر أيضًا

* Class [Object](../object/)
* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(const T1\&, const Nullable\<T2\>\&) method


يحدد ما إذا كانت القيمة المحددة غير مساوية للقيمة التي يمثلها الكائن [Nullable](../nullable/) المحدد عن طريق تطبيق [operator!=()](./) على هاتين القيمتين.

```cpp
template<typename T1,typename T2> std::enable_if<!IsNullable<T1>::value, bool>::type System::operator!=(const T1 &some, const Nullable<T2> &other)
```


| معامل | الوصف |
| --- | --- |
| T1 | نوع القيمة المقارنة الأولى |
| T2 | النوع الأساسي للكائن [Nullable](../nullable/) الذي يمثل القيمة المقارنة الثانية |

| معامل | نوع | الوصف |
| --- | --- | --- |
| بعض | const T1\& | مرجع ثابت إلى القيمة التي ستُستخدم كمقارنة أولى |
| other | const Nullable\<T2\>\& | مرجع ثابت إلى الكائن [Nullable](../nullable/) الذي تم تمثيل قيمته لاستخدامها كمقارنة ثانية |

### ReturnValue

صحيح إذا كانت القيم المقارنة غير متساوية، وإلا - خطأ

## انظر أيضًا

* Class [Nullable](../nullable/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(const X *, const SmartPtr\<Y\>\&) method


مقارنة المساواة للمؤشر الذكي مقابل مؤشر بسيط (C).

```cpp
template<class X,class Y> std::enable_if<std::is_base_of<Object, X>::value &&detail::has_no_operator_equal<X, Y>::value, bool>::type System::operator!=(const X *x, const SmartPtr<Y> &y)
```


| معامل | الوصف |
| --- | --- |
| X | نوع المؤشر البسيط. |
| Y | نوع المؤشر الذكي. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | const X * | المؤشر للمقارنة (يمين). |
| y | const SmartPtr\<Y\>\& | المؤشر الذكي للمقارنة (يسار). |

### ReturnValue

خطأ إذا كان المؤشران متطابقين، صحيح خلاف ذلك.

## انظر أيضًا

* Class [Object](../object/)
* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(SmartPtr\<X\> const\&, std::nullptr_t) method


يتحقق مما إذا كان المؤشر الذكي غير فارغ.

```cpp
template<class X> bool System::operator!=(SmartPtr<X> const &x, std::nullptr_t)
```


| معامل | الوصف |
| --- | --- |
| X | نوع الكائن المشار إليه للمؤشر. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | SmartPtr\<X\> const\& | المؤشر للتحقق. |

### ReturnValue

خطأ إذا كان المؤشر فارغًا، صحيح خلاف ذلك.

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(std::nullptr_t, const DateTimeOffset\&) method




```cpp
bool System::operator!=(std::nullptr_t, const DateTimeOffset &)
```

## انظر أيضًا

* Class [DateTimeOffset](../datetimeoffset/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(std::nullptr_t, const Nullable\<T\>\&) method


يحدد ما إذا كان الكائن [Nullable](../nullable/) المحدد يمثل قيمة غير مساوية للفراغ.

```cpp
template<typename T> bool System::operator!=(std::nullptr_t, const Nullable<T> &other)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| other | std::nullptr_t | مرجع ثابت إلى كائن [Nullable](../nullable/) للاختبار |

### ReturnValue

صحيح إذا كان الكائن المحدد يمثل قيمة غير فارغة، خطأ خلاف ذلك

## انظر أيضًا

* Class [Nullable](../nullable/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(std::nullptr_t, const String\&) method


يتحقق مما إذا كانت السلسلة فارغة.

```cpp
bool System::operator!=(std::nullptr_t, const String &str)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| str | std::nullptr_t | [String](../string/) للتحقق. |

### ReturnValue

خطأ إذا كانت السلسلة فارغة، صحيح خلاف ذلك.

## انظر أيضًا

* Class [String](../string/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(std::nullptr_t, DateTime) method




```cpp
bool System::operator!=(std::nullptr_t, DateTime)
```

## انظر أيضًا

* Class [DateTime](../datetime/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(std::nullptr_t, SmartPtr\<X\> const\&) method


يتحقق مما إذا كان المؤشر الذكي غير فارغ.

```cpp
template<class X> bool System::operator!=(std::nullptr_t, SmartPtr<X> const &x)
```


| معامل | الوصف |
| --- | --- |
| X | نوع الكائن المشار إليه للمؤشر. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | std::nullptr_t | المؤشر للتحقق. |

### ReturnValue

خطأ إذا كان المؤشر فارغًا، صحيح خلاف ذلك.

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(std::nullptr_t, TimeSpan) method




```cpp
bool System::operator!=(std::nullptr_t, TimeSpan)
```

## انظر أيضًا

* Class [TimeSpan](../timespan/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::operator!=(T\&, const String\&) method


[String](../string/) comparison.

```cpp
template<class T,typename std::enable_if< IsStringPointer< T, char_t >::value >::type *> bool System::operator!=(T &left, const String &right)
```


| معامل | الوصف |
| --- | --- |
| T | [String](../string/) نوع المؤشر. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| left | T\& | [String](../string/) مؤشر للمقارنة. |
| right | const String\& | [String](../string/) للمقارنة. |

### ReturnValue

false إذا تطابقت السلاسل، true خلاف ذلك.

## انظر أيضًا

* Class [String](../string/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
