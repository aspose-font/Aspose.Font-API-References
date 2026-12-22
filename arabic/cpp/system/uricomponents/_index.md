---
title: "System::UriComponents عدد"
linktitle: "مكوّنات Uri"
second_title: "Aspose.Font لـ C++"
description: "System::UriComponents عدد. يمثل مكوّنات URI في C++."
type: docs
weight: 9900
url: /ar/cpp/system/uricomponents/
---
## UriComponents enum


يمثل مكونات URI.

```cpp
enum class UriComponents
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| المخطط | 1 | بيانات Scheme. |
| UserInfo | 2 | بيانات UserInfo. |
| Host | 4 | بيانات Host. |
| Port | 8 | بيانات Port. |
| SchemeAndServer | n/a | بيانات Scheme, Host و Port. |
| المسار | 16 | بيانات LocalPath. |
| استعلام | 32 | بيانات Query. |
| PathAndQuery | n/a | بيانات LocalPath و Query. |
| HttpRequestUrl | n/a | بيانات Scheme و Host و Port و Query و LocalPath. |
| Fragment | 64 | بيانات Fragment. |
| AbsoluteUri | n/a | بيانات Scheme و Host و Port و Quer و LocalPath و Fragment. |
| StrongPort | 128 | بيانات Port؛ إذا لم تكن بيانات Port موجودة في [Uri](../uri/) وتم تعيين منفذ افتراضي إلى Scheme، يتم إرجاع المنفذ الافتراضي؛ إذا لم يكن هناك منفذ افتراضي، يتم إرجاع -1. |
| HostAndPort | n/a | بيانات Host و Port؛ إذا لم تكن بيانات Port موجودة في [Uri](../uri/) وتم تعيين منفذ افتراضي إلى Scheme، يتم إرجاع المنفذ الافتراضي. إذا لم يكن هناك منفذ افتراضي، يتم إرجاع -1. |
| StrongAuthority | n/a | بيانات UserInfo و Host و Port. إذا لم تكن بيانات Port موجودة في [Uri](../uri/) وتم تعيين منفذ افتراضي إلى Scheme، يتم إرجاع المنفذ الافتراضي. إذا لم يكن هناك منفذ افتراضي، يتم إرجاع -1. |
| NormalizedHost | 256 |  |
| KeepDelimiter | 1073741824 | يحدد أن الفاصل يجب أن يُضمّن. |
| SerializationInfoString | n/a | السياق الكامل لـ [Uri](../uri/) المطلوب لـ [Uri](../uri/) Serializers. يتضمن السياق نطاق IPv6. |

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
