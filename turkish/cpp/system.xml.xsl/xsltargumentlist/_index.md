---
title: "System::Xml::Xsl::XsltArgumentList sınıfı"
linktitle: "XsltArgumentList"
second_title: "Aspose.Font C++ için"
description: "System::Xml::Xsl::XsltArgumentList sınıfı. C++'ta XSLT parametreleri veya uzantı nesneleri olan değişken sayıda bağımsız değişken içerir."
type: docs
weight: 400
url: /tr/cpp/system.xml.xsl/xsltargumentlist/
---
## XsltArgumentList class


XSLT parametreleri veya uzantı nesneleri olabilen değişken sayıda bağımsız değişken içerir.

```cpp
class XsltArgumentList : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [AddExtensionObject](./addextensionobject/)(const String\&, const SharedPtr\<Object\>\&) | Yeni bir nesneyi [XsltArgumentList](./) listesine ekler ve onu ad alanı URI'siyle ilişkilendirir. |
| [AddParam](./addparam/)(const String\&, const String\&, const SharedPtr\<Object\>\&) | Bir parametreyi [XsltArgumentList](./) listesine ekler ve onu ad alanı nitelikli adıyla ilişkilendirir. |
| [Clear](./clear/)() | [XsltArgumentList](./) listesinden tüm parametreleri ve uzantı nesnelerini kaldırır. |
| [GetExtensionObject](./getextensionobject/)(const String\&) | Verilen ad alanıyla ilişkilendirilmiş nesneyi döndürür. |
| [GetParam](./getparam/)(const String\&, const String\&) | Ad alanı nitelikli adıyla ilişkilendirilmiş parametreyi döndürür. |
| [RemoveExtensionObject](./removeextensionobject/)(const String\&) | Ad alanı URI'sine sahip nesneyi [XsltArgumentList](./) listesinden kaldırır. |
| [RemoveParam](./removeparam/)(const String\&, const String\&) | Parametreyi [XsltArgumentList](./) listesinden kaldırır. |
| [XsltArgumentList](./xsltargumentlist/)() | Yeni bir [XsltArgumentList](./) örneği oluşturur. |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| [XsltMessageEncountered](./xsltmessageencountered/) | **xsl:message** öğesiyle stil sayfasında bir mesaj belirtildiğinde meydana gelir. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [Ptr](./ptr/) | Bu sınıfın bir örneğine yönelik paylaşımlı işaretçi için bir takma ad. |
## Açıklamalar



Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür örnekleri yığıt üzerinde veya new operatörüyle oluşturmayın, çünkü bu çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin.

## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Xml::Xsl](../)
* Library [Aspose.Font for C++](../../)
