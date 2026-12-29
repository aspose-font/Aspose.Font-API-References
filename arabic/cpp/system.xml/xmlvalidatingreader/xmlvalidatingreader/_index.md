---
title: "System::Xml::XmlValidatingReader::XmlValidatingReader منشئ"
linktitle: "XmlValidatingReader"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlValidatingReader::XmlValidatingReader منشئ. يهيئ مثيلاً جديداً من فئة XmlValidatingReader بالقيم المحددة في C++."
type: docs
weight: 100
url: /ar/cpp/system.xml/xmlvalidatingreader/xmlvalidatingreader/
---
## XmlValidatingReader::XmlValidatingReader(const SharedPtr\<IO::Stream\>\&, XmlNodeType, const SharedPtr\<XmlParserContext\>\&) constructor


يهيئ مثيلاً جديداً من الفئة [XmlValidatingReader](../) بالقيم المحددة.

```cpp
System::Xml::XmlValidatingReader::XmlValidatingReader(const SharedPtr<IO::Stream> &xmlFragment, XmlNodeType fragType, const SharedPtr<XmlParserContext> &context)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| xmlFragment | const SharedPtr\<IO::Stream\>\& | الدفق الذي يحتوي على مقطع XML للتحليل. |
| fragType | XmlNodeType | الـ [XmlNodeType](../../xmlnodetype/) لجزء XML. هذا يحدد ما يمكن للجزء أن يحتويه (انظر الجدول أدناه). |
| context | const SharedPtr\<XmlParserContext\>\& | الـ [XmlParserContext](../../xmlparsercontext/) الذي سيتم فيه تحليل جزء XML. يتضمن ذلك الـ [XmlNameTable](../../xmlnametable/) المستخدم، الترميز، نطاق الفضاء الاسمي، **xml:lang** الحالي، ونطاق **xml:space**. |
## ملاحظات



الجدول التالي يسرد القيم الصالحة لـ **fragType** وكيفية تحليل القارئ لكل من أنواع العقد المختلفة. |||
|-|-|
| XmlNodeType | قد يحتوي الجزء على |
| Element | أي محتوى عنصر صالح (على سبيل المثال، أي تركيبة من العناصر، التعليقات، تعليمات المعالجة، cdata، النص، وإشارات الكيانات). |
| Attribute | قيمة السمة (الجزء داخل الاقتباسات). |
| مستند | محتويات مستند XML كامل؛ هذا يفرض قواعد مستوى المستند. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Enum [XmlNodeType](../../xmlnodetype/)
* Class [XmlParserContext](../../xmlparsercontext/)
* Class [XmlValidatingReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlValidatingReader::XmlValidatingReader(const SharedPtr\<XmlReader\>\&) constructor


يهيئ مثيلاً جديداً من الفئة [XmlValidatingReader](../) التي تتحقق من صحة المحتوى المرجع من [XmlReader](../../xmlreader/) المحدد.

```cpp
System::Xml::XmlValidatingReader::XmlValidatingReader(const SharedPtr<XmlReader> &reader)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| reader | const SharedPtr\<XmlReader\>\& | الـ [XmlReader](../../xmlreader/) للقراءة منه أثناء التحقق. التنفيذ الحالي يدعم فقط [XmlTextReader](../../xmltextreader/). |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlReader](../../xmlreader/)
* Class [XmlValidatingReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlValidatingReader::XmlValidatingReader(const String\&, XmlNodeType, const SharedPtr\<XmlParserContext\>\&) constructor


يهيئ مثيلاً جديداً من الفئة [XmlValidatingReader](../) بالقيم المحددة.

```cpp
System::Xml::XmlValidatingReader::XmlValidatingReader(const String &xmlFragment, XmlNodeType fragType, const SharedPtr<XmlParserContext> &context)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| xmlFragment | const String\& | السلسلة التي تحتوي على مقطع XML للتحليل. |
| fragType | XmlNodeType | الـ [XmlNodeType](../../xmlnodetype/) لجزء XML. هذا يحدد أيضاً ما يمكن لسلسلة الجزء أن تحتويه (انظر الجدول أدناه). |
| context | const SharedPtr\<XmlParserContext\>\& | الـ [XmlParserContext](../../xmlparsercontext/) الذي سيتم فيه تحليل جزء XML. يتضمن ذلك الـ [NameTable](../../nametable/) المستخدم، الترميز، نطاق الفضاء الاسمي، **xml:lang** الحالي، ونطاق **xml:space**. |
## ملاحظات



الجدول التالي يسرد القيم الصالحة لـ **fragType** وكيفية تحليل القارئ لكل من أنواع العقد المختلفة. |||
|-|-|
| XmlNodeType | قد يحتوي الجزء على |
| Element | أي محتوى عنصر صالح (على سبيل المثال، أي تركيبة من العناصر، التعليقات، تعليمات المعالجة، cdata، النص، وإشارات الكيانات). |
| Attribute | قيمة السمة (الجزء داخل الاقتباسات). |
| مستند | محتويات مستند XML كامل؛ هذا يفرض قواعد مستوى المستند. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Enum [XmlNodeType](../../xmlnodetype/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlParserContext](../../xmlparsercontext/)
* Class [XmlValidatingReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
