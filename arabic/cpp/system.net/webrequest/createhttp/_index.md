---
title: "System::Net::WebRequest::CreateHttp طريقة"
linktitle: "CreateHttp"
second_title: "Aspose.Font لـ C++"
description: "System::Net::WebRequest::CreateHttp طريقة. ينشئ نسخة جديدة من الفئة WebRequest باستخدام الـ URI المحدد في C++."
type: docs
weight: 300
url: /ar/cpp/system.net/webrequest/createhttp/
---
## WebRequest::CreateHttp(String) method


ينشئ نسخة جديدة من الفئة [WebRequest](../) باستخدام URI المحدد.

```cpp
static System::SharedPtr<HttpWebRequest> System::Net::WebRequest::CreateHttp(String requestUriString)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| requestUriString | String | معرف URI الذي يُستخدم لإنشاء نسخة جديدة من الفئة [WebRequest](../). |

### ReturnValue

مثال جديد من فئة WebRequest-class.
## ملاحظات



سيتم إلقاء استثناء NotSupportedException عندما يبدأ الـ URI المحدد بأي مخطط باستثناء [http://](http://) أو [https://](https://).

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [HttpWebRequest](../../httpwebrequest/)
* Class [String](../../../system/string/)
* Class [WebRequest](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
## WebRequest::CreateHttp(System::SharedPtr\<Uri\>) method


ينشئ نسخة جديدة من الفئة [WebRequest](../) باستخدام URI المحدد.

```cpp
static System::SharedPtr<HttpWebRequest> System::Net::WebRequest::CreateHttp(System::SharedPtr<Uri> requestUri)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| requestUri | System::SharedPtr\<Uri\> | معرف URI الذي يُستخدم لإنشاء نسخة جديدة من الفئة [WebRequest](../). |

### ReturnValue

مثال جديد من فئة WebRequest-class.
## ملاحظات



سيتم إلقاء استثناء NotSupportedException عندما يبدأ الـ URI المحدد بأي مخطط باستثناء [http://](http://) أو [https://](https://).

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [HttpWebRequest](../../httpwebrequest/)
* Class [Uri](../../../system/uri/)
* Class [WebRequest](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
