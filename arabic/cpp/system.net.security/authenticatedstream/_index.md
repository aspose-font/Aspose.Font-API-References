---
title: "فئة System::Net::Security::AuthenticatedStream"
linktitle: "AuthenticatedStream"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Net::Security::AuthenticatedStream. تحتوي على الأساليب لتمرير الاعتمادات عبر التدفق. يجب تخصيص كائنات هذه الفئة باستخدام الدالة System::MakeObject() فقط. لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 100
url: /ar/cpp/system.net.security/authenticatedstream/
---
## AuthenticatedStream class


تحتوي على الأساليب لتمرير الاعتمادات عبر التدفق. يجب تخصيص كائنات هذه الفئة باستخدام الدالة [System::MakeObject()](../../system/makeobject/) فقط. لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class AuthenticatedStream : public System::IO::Stream
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [get_IsAuthenticated](./get_isauthenticated/)() const | يرجع قيمة تشير إلى ما إذا تم تمرير المصادقة بنجاح. |
| virtual [get_IsEncrypted](./get_isencrypted/)() const | يرجع قيمة تشير إلى ما إذا كانت البيانات المرسلة عبر هذا التدفق مشفرة. |
| virtual [get_IsMutuallyAuthenticated](./get_ismutuallyauthenticated/)() const | يرجع قيمة تشير إلى ما إذا كان الخادم والعميل قد تم مصادقتهما. |
| virtual [get_IsServer](./get_isserver/)() const | يرجع قيمة تشير إلى ما إذا كان الطرف المحلي للاتصال هو الخادم. |
| virtual [get_IsSigned](./get_issigned/)() const | يرجع قيمة تشير إلى ما إذا كانت البيانات المرسلة عبر هذا التدفق موقعة. |
| [get_LeaveInnerStreamOpen](./get_leaveinnerstreamopen/)() const | معلومات RTTI. |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [Null](../../system.io/stream/null/) | دفق بدون تخزين أساسي. |
## انظر أيضًا

* Class [Stream](../../system.io/stream/)
* Namespace [System::Net::Security](../)
* Library [Aspose.Font for C++](../../)
