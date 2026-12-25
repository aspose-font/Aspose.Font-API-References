---
title: "طريقة System::Xml::XmlValidatingReader::get_LocalName"
linktitle: "get_LocalName"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlValidatingReader::get_LocalName. تُرجع الاسم المحلي للعقدة الحالية في C++."
type: docs
weight: 1600
url: /ar/cpp/system.xml/xmlvalidatingreader/get_localname/
---
## XmlValidatingReader::get_LocalName method


يرجع الاسم المحلي للعقدة الحالية.

```cpp
String System::Xml::XmlValidatingReader::get_LocalName() override
```


### ReturnValue

اسم العقدة الحالية مع إزالة البادئة. على سبيل المثال، **LocalName** هو **book** للعنصر **<bk:book>**. لأنواع العقد التي لا تملك اسمًا (مثل **[Text](../../../system.text/)**، **Comment**، وما إلى ذلك)، تُرجِع هذه الطريقة [String::Empty](../../../system/string/empty/).

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlValidatingReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
