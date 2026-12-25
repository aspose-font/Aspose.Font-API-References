---
title: "طريقة System::Xml::XmlReaderSettings::get_NameTable"
linktitle: "get_NameTable"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlReaderSettings::get_NameTable. تُرجِع XmlNameTable المستخدمة لمقارنات السلاسل الذرية في C++."
type: docs
weight: 1500
url: /ar/cpp/system.xml/xmlreadersettings/get_nametable/
---
## XmlReaderSettings::get_NameTable method


تُرجِع [XmlNameTable](../../xmlnametable/) المستخدمة لمقارنات السلاسل الذرية.

```cpp
SharedPtr<XmlNameTable> System::Xml::XmlReaderSettings::get_NameTable()
```


### ReturnValue

‏[XmlNameTable](../../xmlnametable/) الذي يخزن جميع السلاسل الذرية المستخدمة من قبل جميع كائنات [XmlReader](../../xmlreader/) التي تم إنشاؤها باستخدام كائن [XmlReaderSettings](../) هذا. الافتراضي هو **nullptr**. ستستخدم كائن [XmlReader](../../xmlreader/) المُنشأ [NameTable](../../nametable/) جديد فارغ إذا كانت هذه القيمة **nullptr**.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNameTable](../../xmlnametable/)
* Class [XmlReaderSettings](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
