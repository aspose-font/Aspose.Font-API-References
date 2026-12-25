---
title: "طريقة System::Xml::Schema::XmlSchema::Read"
linktitle: "قراءة"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::Schema::XmlSchema::Read. تقرأ مخطط XML من الدفق المقدم في C++."
type: docs
weight: 2900
url: /ar/cpp/system.xml.schema/xmlschema/read/
---
## XmlSchema::Read(const SharedPtr\<IO::Stream\>\&, ValidationEventHandler) method


تقرأ مخطط XML [Schema](../../) من الدفق المقدم.

```cpp
static SharedPtr<XmlSchema> System::Xml::Schema::XmlSchema::Read(const SharedPtr<IO::Stream> &stream, ValidationEventHandler validationEventHandler)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دفق | const SharedPtr\<IO::Stream\>\& | تدفق البيانات المقدم. |
| validationEventHandler | ValidationEventHandler | معالج حدث التحقق الذي يتلقى معلومات حول أخطاء بناء الجملة في XML [Schema](../../). |

### ReturnValue

الكائن [XmlSchema](../) الذي يمثل XML [Schema](../../).

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Typedef [ValidationEventHandler](../../validationeventhandler/)
* Class [XmlSchema](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchema::Read(const SharedPtr\<IO::TextReader\>\&, ValidationEventHandler) method


تقرأ مخطط XML [Schema](../../) من [IO::TextReader](../../../system.io/textreader/) المقدم.

```cpp
static SharedPtr<XmlSchema> System::Xml::Schema::XmlSchema::Read(const SharedPtr<IO::TextReader> &reader, ValidationEventHandler validationEventHandler)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| reader | const SharedPtr\<IO::TextReader\>\& | [IO::TextReader](../../../system.io/textreader/) الذي يحتوي على XML [Schema](../../) للقراءة. |
| validationEventHandler | ValidationEventHandler | معالج حدث التحقق الذي يتلقى معلومات حول أخطاء بناء الجملة في XML [Schema](../../). |

### ReturnValue

الكائن [XmlSchema](../) الذي يمثل XML [Schema](../../).

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TextReader](../../../system.io/textreader/)
* Typedef [ValidationEventHandler](../../validationeventhandler/)
* Class [XmlSchema](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchema::Read(const SharedPtr\<XmlReader\>\&, ValidationEventHandler) method


تقرأ مخطط XML [Schema](../../) من [XmlReader](../../../system.xml/xmlreader/) المقدم.

```cpp
static SharedPtr<XmlSchema> System::Xml::Schema::XmlSchema::Read(const SharedPtr<XmlReader> &reader, ValidationEventHandler validationEventHandler)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| reader | const SharedPtr\<XmlReader\>\& | [XmlReader](../../../system.xml/xmlreader/) الذي يحتوي على XML [Schema](../../) للقراءة. |
| validationEventHandler | ValidationEventHandler | معالج حدث التحقق الذي يتلقى معلومات حول أخطاء بناء الجملة في XML [Schema](../../). |

### ReturnValue

الكائن [XmlSchema](../) الذي يمثل XML [Schema](../../).

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlReader](../../../system.xml/xmlreader/)
* Typedef [ValidationEventHandler](../../validationeventhandler/)
* Class [XmlSchema](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
