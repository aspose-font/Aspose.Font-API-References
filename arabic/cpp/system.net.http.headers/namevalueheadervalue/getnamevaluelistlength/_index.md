---
title: "System::Net::Http::Headers::NameValueHeaderValue::GetNameValueListLength method"
linktitle: "GetNameValueListLength"
second_title: "Aspose.Font لـ C++"
description: "System::Net::Http::Headers::NameValueHeaderValue::GetNameValueListLength method. يحول سلسلة مُمرَّرة من الفهرس المحدد إلى مجموعة من أمثلة الفئة NameValueHeaderValue ويعيد طول الجزء الفرعي المُحلَّل في C++."
type: docs
weight: 1000
url: /ar/cpp/system.net.http.headers/namevalueheadervalue/getnamevaluelistlength/
---
## NameValueHeaderValue::GetNameValueListLength method


يحوّل سلسلة مُمرَّرة من الفهرس المحدد إلى مجموعة من نسخ الفئة NameValueHeaderValue-class ويُرجع طول الجزء الفرعي المُحلَّل.

```cpp
static int32_t System::Net::Http::Headers::NameValueHeaderValue::GetNameValueListLength(String input, int32_t startIndex, char16_t delimiter, System::SharedPtr<ObjectCollection<System::SharedPtr<NameValueHeaderValue>>> nameValueCollection)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | سلسلة | سلسلة للتحليل. |
| startIndex | int32_t | موضع البداية للتحليل. |
| فاصل | char16_t | سلسلة تُستخدم لتحديد فواصل العناصر في السلسلة المحددة. |
| nameValueCollection | System::SharedPtr\<ObjectCollection\<System::SharedPtr\<NameValueHeaderValue\>\>\> | معامل الإخراج حيث سيتم تعيين مجموعة مُحلَّلة. |

### ReturnValue

طول الجزء الفرعي المُحلَّل.

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ObjectCollection](../../objectcollection/)
* Class [NameValueHeaderValue](../)
* Namespace [System::Net::Http::Headers](../../)
* Library [Aspose.Font for C++](../../../)
