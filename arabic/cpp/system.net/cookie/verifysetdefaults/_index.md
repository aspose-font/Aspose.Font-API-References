---
title: "System::Net::Cookie::VerifySetDefaults method"
linktitle: "VerifySetDefaults"
second_title: "Aspose.Font لـ C++"
description: "System::Net::Cookie::VerifySetDefaults method. يتحقق ويضبط قيم الخاصية الافتراضية في C++."
type: docs
weight: 4200
url: /ar/cpp/system.net/cookie/verifysetdefaults/
---
## Cookie::VerifySetDefaults method


يتحقق ويضبط قيم السمة الافتراضية.

```cpp
bool System::Net::Cookie::VerifySetDefaults(CookieVariant variant, System::SharedPtr<Uri> uri, bool isLocalDomain, String localDomain, bool setDefault, bool shouldThrow)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| variant | CookieVariant | مواصفة ملف تعريف الارتباط. |
| uri | System::SharedPtr\<Uri\> | مثيل فئة Uri الذي يُستخدم لتهيئة الحقول الداخلية. |
| isLocalDomain | bool | قيمة تشير إلى ما إذا كان يتم دفع ملف تعريف الارتباط إلى النطاق المحلي. |
| localDomain | سلسلة | اسم نطاق محلي. |
| setDefault | bool | قيمة تشير إلى ما إذا كان يجب تهيئة سمات ملف تعريف الارتباط باستخدام القيم الافتراضية. |
| shouldThrow | bool | قيمة تشير إلى ما إذا كان يجب رمي استثناء عندما تكون القيم المحددة غير صالحة. |

### ReturnValue

صحيح عندما تكون جميع القيم صالحة، وإلا خاطئ.

## انظر أيضًا

* Enum [CookieVariant](../../cookievariant/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [Cookie](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
