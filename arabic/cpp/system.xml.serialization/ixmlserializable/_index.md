---
title: "الفئة System::Xml::Serialization::IXmlSerializable"
linktitle: "IXmlSerializable"
second_title: "Aspose.Font لـ C++"
description: "الفئة System::Xml::Serialization::IXmlSerializable. توفر تنسيقًا مخصصًا لتسلسل XML وإلغاء تسلسله. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 100
url: /ar/cpp/system.xml.serialization/ixmlserializable/
---
## IXmlSerializable class


توفر تنسيقًا مخصصًا لتسلسل XML وإلغاء تسلسله. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class IXmlSerializable : public virtual System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [GetSchema](./getschema/)() | كائن XmlSchema يصف تمثيل XML للكائن الذي تُعيده طريقة [WriteXml()](./writexml/) وتقبله طريقة [ReadXml()](./readxml/). |
| virtual [ReadXml](./readxml/)(System::SharedPtr\<System::Xml::XmlReader\>) | يفك تسلسل الكائن من تمثيله في XML. |
| virtual [WriteXml](./writexml/)(System::SharedPtr\<System::Xml::XmlWriter\>) | يسلسل الكائن الحالي إلى تمثيل XML. |
| virtual [~IXmlSerializable](./~ixmlserializable/)() | المدمر. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Xml::Serialization](../)
* Library [Aspose.Font for C++](../../)
