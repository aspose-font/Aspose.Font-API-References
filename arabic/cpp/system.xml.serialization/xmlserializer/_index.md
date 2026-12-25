---
title: "فئة System::Xml::Serialization::XmlSerializer"
linktitle: "XmlSerializer"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Xml::Serialization::XmlSerializer. تُجري تسلسلًا وإلغاء تسلسل للكائنات إلى ومن مستندات XML. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبدًا بإنشاء مثيل من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 600
url: /ar/cpp/system.xml.serialization/xmlserializer/
---
## XmlSerializer class


تُجري تسلسلًا وإلغاء تسلسل للكائنات إلى ومن مستندات XML. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبدًا بإنشاء مثيل من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class XmlSerializer : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [CanDeserialize](./candeserialize/)(System::SharedPtr\<XmlReader\>) | يتحقق مما إذا كان القارئ المحدد في حالة قابلة للإلغاء التسلسل. |
| [Deserialize](./deserialize/)(System::SharedPtr\<IO::Stream\>) | يلغى تسلسل مستند XML إلى كائن. |
| [Deserialize](./deserialize/)(System::SharedPtr\<IO::TextReader\>) | يلغى تسلسل مستند XML إلى كائن. |
| [Deserialize](./deserialize/)(System::SharedPtr\<XmlReader\>) | يلغى تسلسل مستند XML إلى كائن. |
| [Deserialize](./deserialize/)(System::SharedPtr\<XmlReader\>, String) | يلغى تسلسل مستند XML إلى كائن. |
| [Serialize](./serialize/)(System::SharedPtr\<IO::Stream\>, System::SharedPtr\<Object\>) | يسلسل المستند إلى XML. |
| [Serialize](./serialize/)(System::SharedPtr\<IO::TextWriter\>, System::SharedPtr\<Object\>) | يسلسل المستند إلى XML. |
| [Serialize](./serialize/)(System::SharedPtr\<XmlWriter\>, System::SharedPtr\<Object\>) | يسلسل المستند إلى XML. |
| [Serialize](./serialize/)(System::SharedPtr\<IO::Stream\>, System::SharedPtr\<Object\>, System::SharedPtr\<XmlSerializerNamespaces\>) | يسلسل المستند إلى XML. |
| [Serialize](./serialize/)(System::SharedPtr\<IO::TextWriter\>, System::SharedPtr\<Object\>, System::SharedPtr\<XmlSerializerNamespaces\>) | يسلسل المستند إلى XML. |
| [Serialize](./serialize/)(System::SharedPtr\<XmlWriter\>, System::SharedPtr\<Object\>, System::SharedPtr\<XmlSerializerNamespaces\>) | يسلسل المستند إلى XML. |
| [Serialize](./serialize/)(System::SharedPtr\<XmlWriter\>, System::SharedPtr\<Object\>, System::SharedPtr\<XmlSerializerNamespaces\>, String) | يسلسل المستند إلى XML. |
| [Serialize](./serialize/)(System::SharedPtr\<XmlWriter\>, System::SharedPtr\<Object\>, System::SharedPtr\<XmlSerializerNamespaces\>, String, String) | يسلسل المستند إلى XML. |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [EncodingNamespace](./encodingnamespace/) | اسم مساحة الاسم للترميز. |
| static [WsdlNamespace](./wsdlnamespace/) | RTTI. |
| static [WsdlTypesNamespace](./wsdltypesnamespace/) | اسم مساحة الاسم لأنواع WSDL. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Xml::Serialization](../)
* Library [Aspose.Font for C++](../../)
