---
title: "System::Web::Services::Protocols::SoapHttpClientProtocol فئة"
linktitle: "SoapHttpClientProtocol"
second_title: "Aspose.Font لـ C++"
description: "System::Web::Services::Protocols::SoapHttpClientProtocol فئة. يجب أن ترث خدمات وكيل العميل هذه الفئة عندما يُستخدم SOAP. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() . لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أعطال التأكيد. دائمًا قم بلف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 900
url: /ar/cpp/system.web.services.protocols/soaphttpclientprotocol/
---
## SoapHttpClientProtocol class


يجب أن ترث خدمات وكيل العميل هذه الفئة عندما يُستخدم SOAP. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/) . لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أعطال التأكيد. دائمًا قم بلف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class SoapHttpClientProtocol : public System::Web::Services::Protocols::HttpWebClientProtocol
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Discover](./discover/)() | يربط المثال الحالي بخدمة XML [Web](../../system.web/). |
| [get_SoapVersion](./get_soapversion/)() | يحصل على إصدار SOAP. |
| [InitializeSerializers](./initializeserializers/)(const System::TypeInfo\&, System::SharedPtr\<System::Xml::Serialization::XmlSerializerImplementation\>, String) | يُهيئ الحقول الداخلية. |
| [set_SoapVersion](./set_soapversion/)(SoapProtocolVersion) | يضبط إصدار SOAP. |
| [SoapHttpClientProtocol](./soaphttpclientprotocol/)() | ينشئ نسخة جديدة. |
## الحقول

| حقل | الوصف |
| --- | --- |
| [uri](../webclientprotocol/uri/) | معرف URI لخدمة XML [Web](../../system.web/). |
## انظر أيضًا

* Class [HttpWebClientProtocol](../httpwebclientprotocol/)
* Namespace [System::Web::Services::Protocols](../)
* Library [Aspose.Font for C++](../../)
