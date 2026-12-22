---
title: "System::Web::Services::Protocols::SoapDocumentServiceAttribute class"
linktitle: "SoapDocumentServiceAttribute"
second_title: "Aspose.Font لـ C++"
description: "System::Web::Services::Protocols::SoapDocumentServiceAttribute class. يحدد التنسيق الافتراضي لطلبات SOAP والاستجابات. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء مثيل لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. دائمًا قم بلف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 500
url: /ar/cpp/system.web.services.protocols/soapdocumentserviceattribute/
---
## SoapDocumentServiceAttribute class


يحدد التنسيق الافتراضي لطلبات SOAP والاستجابات. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء مثيل لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. دائمًا قم بلف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class SoapDocumentServiceAttribute : public System::Attribute
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_ParameterStyle](./get_parameterstyle/)() | معلومات RTTI. |
| [get_RoutingStyle](./get_routingstyle/)() | يحصل على قيمة توضح كيفية توجيه رسائل SOAP إلى الخدمة. |
| [get_Use](./get_use/)() | يحصل على تنسيق المعلمات. |
| [set_ParameterStyle](./set_parameterstyle/)(SoapParameterStyle) | يضبط قيمة تشير إلى ما إذا كانت المعلمات محصورة داخل عنصر XML واحد تحت عنصر 'Body'. |
| [set_RoutingStyle](./set_routingstyle/)(SoapServiceRoutingStyle) | يحدد قيمة توضح كيفية توجيه رسائل SOAP إلى الخدمة. |
| [set_Use](./set_use/)(Description::SoapBindingUse) | يحدد تنسيق المعلمات. |
| [SoapDocumentServiceAttribute](./soapdocumentserviceattribute/)() | ينشئ نسخة جديدة. |
| [SoapDocumentServiceAttribute](./soapdocumentserviceattribute/)(Description::SoapBindingUse) | ينشئ نسخة جديدة. |
| [SoapDocumentServiceAttribute](./soapdocumentserviceattribute/)(Description::SoapBindingUse, SoapParameterStyle) | ينشئ نسخة جديدة. |
## انظر أيضًا

* Class [Attribute](../../system/attribute/)
* Namespace [System::Web::Services::Protocols](../)
* Library [Aspose.Font for C++](../../)
