---
title: "System::Web::Services::Protocols::SoapClientMessage class"
linktitle: "SoapClientMessage"
second_title: "Aspose.Font لـ C++"
description: "System::Web::Services::Protocols::SoapClientMessage class. يمثل البيانات في طلب SOAP مرسل أو استجابة SOAP مستلمة. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء مثيل لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. دائمًا قم بلف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 300
url: /ar/cpp/system.web.services.protocols/soapclientmessage/
---
## SoapClientMessage class


يمثل البيانات في طلب SOAP مرسل أو استجابة SOAP مستلمة. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء مثيل لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. دائمًا قم بلف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class SoapClientMessage : public System::Web::Services::Protocols::SoapMessage
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Action](./get_action/)() override | يرجع قيمة سمة 'SOAPAction'. |
| [get_Client](./get_client/)() | يعيد مثيلًا من فئة وكيل العميل. |
| virtual [get_OneWay](./get_oneway/)() | يعيد قيمة تشير إلى ما إذا كان العميل لا ينتظر انتهاء الخادم من معالجة الطريقة. |
| [get_SoapVersion](./get_soapversion/)() override | يرجع نسخة SOAP المستخدمة. |
| [get_Url](./get_url/)() override | يرجع عنوان URL لخدمة XML [Web](../../system.web/). |
| [SoapClientMessage](./soapclientmessage/)(System::SharedPtr\<SoapHttpClientProtocol\>, System::SharedPtr\<SoapMethodStubInfo\>, String, System::ArrayPtr\<System::SharedPtr\<Object\>\>) | ينشئ نسخة جديدة. |
## الحقول

| حقل | الوصف |
| --- | --- |
| [MethodStubInfo](./methodstubinfo/) | معلومات RTTI. |
| [Parameters](./parameters/) | مجموعة من المعلمات. |
## انظر أيضًا

* Class [SoapMessage](../soapmessage/)
* Namespace [System::Web::Services::Protocols](../)
* Library [Aspose.Font for C++](../../)
