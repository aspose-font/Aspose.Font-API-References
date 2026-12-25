---
title: "طريقة System::Uri::TryCreate"
linktitle: "TryCreate"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Uri::TryCreate. تُنشئ كائن Uri من القاعدة المحددة و URI النسبي في C++."
type: docs
weight: 4400
url: /ar/cpp/system/uri/trycreate/
---
## Uri::TryCreate(const SharedPtr\<Uri\>\&, const SharedPtr\<Uri\>\&, SharedPtr\<Uri\>\&) method


ينشئ كائن [Uri](../) من القاعدة المحددة و URI النسبي.

```cpp
static bool System::Uri::TryCreate(const SharedPtr<Uri> &baseUri, const SharedPtr<Uri> &relativeUri, SharedPtr<Uri> &result)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| baseUri | const SharedPtr\<Uri\>\& | URI القاعدة |
| relativeUri | const SharedPtr\<Uri\>\& | URI النسبي الذي يُضاف إلى URI القاعدة |
| result | SharedPtr\<Uri\>\& | معامل الإخراج الذي، إذا نجحت الإنشاء، يشير إلى كائن [Uri](../) الجديد المُنشأ عند إرجاع الطريقة |

### ReturnValue

صحيح إذا نجحت عملية الإنشاء، وإلا - خطأ

## انظر أيضًا

* Typedef [SharedPtr](../../sharedptr/)
* Class [Uri](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Uri::TryCreate(const SharedPtr\<Uri\>\&, const String\&, SharedPtr\<Uri\>\&) method


ينشئ كائن [Uri](../) من كائن [Uri](../) المحدد الذي يمثل URI القاعدة وتمثيل السلسلة لـ URI النسبي.

```cpp
static bool System::Uri::TryCreate(const SharedPtr<Uri> &baseUri, const String &relativeUri, SharedPtr<Uri> &result)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| baseUri | const SharedPtr\<Uri\>\& | URI القاعدة |
| relativeUri | const String\& | URI النسبي الذي يُضاف إلى URI القاعدة |
| result | SharedPtr\<Uri\>\& | معامل الإخراج الذي، إذا نجحت الإنشاء، يشير إلى كائن [Uri](../) الجديد المُنشأ عند إرجاع الطريقة |

### ReturnValue

صحيح إذا نجحت عملية الإنشاء، وإلا - خطأ

## انظر أيضًا

* Typedef [SharedPtr](../../sharedptr/)
* Class [String](../../string/)
* Class [Uri](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Uri::TryCreate(const String\&, UriKind, SharedPtr\<Uri\>\&) method


ينشئ كائن [Uri](../) يمثل URI المحدد؛ يُحدِّد معامل نوع URI.

```cpp
static bool System::Uri::TryCreate(const String &uriString, UriKind uriKind, SharedPtr<Uri> &result)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| uriString | const String\& | سلسلة URI التي سيُمثلها الكائن الجاري إنشاؤه |
| uriKind | UriKind | يحدد نوع URI |
| result | SharedPtr\<Uri\>\& | معامل الإخراج الذي، إذا نجحت الإنشاء، يشير إلى كائن [Uri](../) الجديد المُنشأ عند إرجاع الطريقة |

### ReturnValue

صحيح إذا نجحت عملية الإنشاء، وإلا - خطأ

## انظر أيضًا

* Class [String](../../string/)
* Enum [UriKind](../../urikind/)
* Typedef [SharedPtr](../../sharedptr/)
* Class [Uri](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
