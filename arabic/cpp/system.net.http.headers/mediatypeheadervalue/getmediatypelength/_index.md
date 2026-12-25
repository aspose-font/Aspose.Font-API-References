---
title: "System::Net::Http::Headers::MediaTypeHeaderValue::GetMediaTypeLength طريقة"
linktitle: "GetMediaTypeLength"
second_title: "Aspose.Font لـ C++"
description: "System::Net::Http::Headers::MediaTypeHeaderValue::GetMediaTypeLength طريقة. يحول سلسلة مُمرَّرة من الفهرس المحدد إلى نسخة من فئة MediaTypeHeaderValue في C++."
type: docs
weight: 1000
url: /ar/cpp/system.net.http.headers/mediatypeheadervalue/getmediatypelength/
---
## MediaTypeHeaderValue::GetMediaTypeLength method


يحول سلسلة مُمرَّرة من الفهرس المحدد إلى نسخة من الفئة [MediaTypeHeaderValue](../) class.

```cpp
static int32_t System::Net::Http::Headers::MediaTypeHeaderValue::GetMediaTypeLength(String input, int32_t startIndex, HeaderFunc<System::SharedPtr<MediaTypeHeaderValue>> mediaTypeCreator, System::SharedPtr<MediaTypeHeaderValue> &parsedValue)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | سلسلة | سلسلة للتحليل. |
| startIndex | int32_t | موضع بدء للتحليل. |
| mediaTypeCreator | HeaderFunc\<System::SharedPtr\<MediaTypeHeaderValue\>\> | المندوب الذي يُستخدم لإنشاء نسخ من الفئة [MediaTypeHeaderValue](../) class. |
| parsedValue | System::SharedPtr\<MediaTypeHeaderValue\>\& | نسخة حيث سيتم تعيين كائن تم تحليله. |

### ReturnValue

يعيد طول الجزء الفرعي المُحلَّل، وإلا 0.

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [HeaderFunc](../../headerfunc/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [MediaTypeHeaderValue](../)
* Namespace [System::Net::Http::Headers](../../)
* Library [Aspose.Font for C++](../../../)
