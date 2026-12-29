---
title: "طريقة System::Xml::XmlReader::ReadElementString"
linktitle: "ReadElementString"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlReader::ReadElementString. تقرأ عنصرًا يحتوي على نص فقط. ومع ذلك، يُنصح باستخدام طريقة XmlReader::ReadElementContentAsString بدلاً من ذلك، لأنها توفر طريقة أكثر بساطة للتعامل مع هذه العملية في C++."
type: docs
weight: 6400
url: /ar/cpp/system.xml/xmlreader/readelementstring/
---
## XmlReader::ReadElementString() method


تقرأ عنصرًا يحتوي على نص فقط. ومع ذلك، يُنصح باستخدام طريقة [XmlReader::ReadElementContentAsString](../readelementcontentasstring/) بدلاً من ذلك، لأنها توفر طريقة أكثر بساطة للتعامل مع هذه العملية.

```cpp
virtual String System::Xml::XmlReader::ReadElementString()
```


### ReturnValue

النص الموجود في العنصر الذي تم قراءته. سلسلة فارغة إذا كان العنصر فارغًا.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlReader::ReadElementString(String, String) method


يتحقق من أن قيمتي [XmlReader::get_LocalName](../get_localname/) و[XmlReader::get_NamespaceURI](../get_namespaceuri/) للعنصر الموجود تطابق السلاسل المعطاة قبل قراءة عنصر يحتوي على نص فقط. ومع ذلك، يُنصح باستخدام طريقة [XmlReader::ReadElementContentAsString](../readelementcontentasstring/) بدلاً من ذلك، لأنها توفر طريقة أكثر بساطة للتعامل مع هذه العملية.

```cpp
virtual String System::Xml::XmlReader::ReadElementString(String localname, String ns)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الاسم المحلي | سلسلة | الاسم المحلي للتحقق منه. |
| ns | سلسلة | معرف مساحة الاسم للتحقق منه. |

### ReturnValue

النص الموجود في العنصر الذي تم قراءته. سلسلة فارغة إذا كان العنصر فارغًا.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlReader::ReadElementString(String) method


يتحقق من أن قيمة [XmlReader::get_Name](../get_name/) للعنصر الموجود تطابق السلسلة المعطاة قبل قراءة عنصر يحتوي على نص فقط. ومع ذلك، يُنصح باستخدام طريقة [XmlReader::ReadElementContentAsString](../readelementcontentasstring/) بدلاً من ذلك، لأنها توفر طريقة أكثر بساطة للتعامل مع هذه العملية.

```cpp
virtual String System::Xml::XmlReader::ReadElementString(String name)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | الاسم للتحقق منه. |

### ReturnValue

النص الموجود في العنصر الذي تم قراءته. سلسلة فارغة إذا كان العنصر فارغًا.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
