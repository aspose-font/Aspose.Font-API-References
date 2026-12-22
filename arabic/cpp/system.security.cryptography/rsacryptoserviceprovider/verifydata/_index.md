---
title: "طريقة System::Security::Cryptography::RSACryptoServiceProvider::VerifyData"
linktitle: "VerifyData"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Security::Cryptography::RSACryptoServiceProvider::VerifyData. تتحقق من توقيع البيانات في C++."
type: docs
weight: 1800
url: /ar/cpp/system.security.cryptography/rsacryptoserviceprovider/verifydata/
---
## RSACryptoServiceProvider::VerifyData method


يفحص توقيع البيانات.

```cpp
bool System::Security::Cryptography::RSACryptoServiceProvider::VerifyData(const ByteArrayPtr &buffer, const SharedPtr<Object> &halg, const ByteArrayPtr &signature)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| buffer | const ByteArrayPtr\& | [Data](../../../system.data/) للتحقق من التوقيع. |
| halg | const SharedPtr\<Object\>\& | خوارزمية التجزئة للاستخدام. |
| التوقيع | const ByteArrayPtr\& | التوقيع كما تم استلامه. |

### ReturnValue

صحيح إذا كان التوقيع صالحًا، خطأ خلاف ذلك.

## انظر أيضًا

* Typedef [ByteArrayPtr](../../../system/bytearrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSACryptoServiceProvider](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
