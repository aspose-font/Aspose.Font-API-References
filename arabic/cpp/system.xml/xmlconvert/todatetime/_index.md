---
title: "طريقة System::Xml::XmlConvert::ToDateTime"
linktitle: "ToDateTime"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlConvert::ToDateTime. تقوم بتحويل String إلى ما يعادل DateTime في C++."
type: docs
weight: 1400
url: /ar/cpp/system.xml/xmlconvert/todatetime/
---
## XmlConvert::ToDateTime(const String\&) method


يقوم بتحويل [String](../../../system/string/) إلى ما يعادل [DateTime](../../../system/datetime/).

```cpp
static DateTime System::Xml::XmlConvert::ToDateTime(const String &s)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| s | const String\& | السلسلة للتحويل. |

### ReturnValue

ما يعادل السلسلة من نوع [DateTime](../../../system/datetime/).

## انظر أيضًا

* Class [DateTime](../../../system/datetime/)
* Class [String](../../../system/string/)
* Class [XmlConvert](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlConvert::ToDateTime(const String\&, const ArrayPtr\<String\>\&) method


يقوم بتحويل [String](../../../system/string/) إلى ما يعادل [DateTime](../../../system/datetime/).

```cpp
static DateTime System::Xml::XmlConvert::ToDateTime(const String &s, const ArrayPtr<String> &formats)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| s | const String\& | السلسلة للتحويل. |
| formats | const ArrayPtr\<String\>\& | مصفوفة تحتوي على هياكل الصيغة التي سيتم تطبيقها على [DateTime](../../../system/datetime/) المحول. الصيغ الصالحة تشمل "yyyy-MM-ddTHH:mm:sszzzzzz" وتفرعاتها. |

### ReturnValue

ما يعادل السلسلة من نوع [DateTime](../../../system/datetime/).

## انظر أيضًا

* Class [DateTime](../../../system/datetime/)
* Class [String](../../../system/string/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [XmlConvert](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlConvert::ToDateTime(const String\&, const String\&) method


يقوم بتحويل [String](../../../system/string/) إلى ما يعادل [DateTime](../../../system/datetime/).

```cpp
static DateTime System::Xml::XmlConvert::ToDateTime(const String &s, const String &format)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| s | const String\& | السلسلة للتحويل. |
| format | const String\& | هيكل الصيغة الذي سيُطبق على [DateTime](../../../system/datetime/) المحول. الصيغ الصالحة تشمل "yyyy-MM-ddTHH:mm:sszzzzzz" وتفرعاتها. يتم التحقق من صحة السلسلة وفقًا لهذه الصيغة. |

### ReturnValue

ما يعادل السلسلة من نوع [DateTime](../../../system/datetime/).

## انظر أيضًا

* Class [DateTime](../../../system/datetime/)
* Class [String](../../../system/string/)
* Class [XmlConvert](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlConvert::ToDateTime(const String\&, XmlDateTimeSerializationMode) method


يقوم بتحويل [String](../../../system/string/) إلى [DateTime](../../../system/datetime/) باستخدام [XmlDateTimeSerializationMode](../../xmldatetimeserializationmode/) المحدد.

```cpp
static DateTime System::Xml::XmlConvert::ToDateTime(const String &s, XmlDateTimeSerializationMode dateTimeOption)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| s | const String\& | قيمة [String](../../../system/string/) المراد تحويلها. |
| dateTimeOption | XmlDateTimeSerializationMode | إحدى قيم التعداد التي تحدد ما إذا كان يجب تحويل التاريخ إلى الوقت المحلي أو الحفاظ عليه كوقت عالمي منسق (UTC)، إذا كان التاريخ بتوقيت UTC. |

### ReturnValue

[DateTime](../../../system/datetime/) ما يعادل [String](../../../system/string/).

## انظر أيضًا

* Class [DateTime](../../../system/datetime/)
* Class [String](../../../system/string/)
* Enum [XmlDateTimeSerializationMode](../../xmldatetimeserializationmode/)
* Class [XmlConvert](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
