---
title: "طريقة System::Net::NetworkCredential::GetCredential"
linktitle: "GetCredential"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Net::NetworkCredential::GetCredential. تُرجع بيانات الاعتماد لاسم المضيف، المنفذ، ونوع المصادقة المحددين في C++."
type: docs
weight: 500
url: /ar/cpp/system.net/networkcredential/getcredential/
---
## NetworkCredential::GetCredential(String, int32_t, String) method


يرجع بيانات الاعتماد لاسم المضيف المحدد، المنفذ، ونوع المصادقة.

```cpp
System::SharedPtr<NetworkCredential> System::Net::NetworkCredential::GetCredential(String host, int32_t port, String authenticationType) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| host | سلسلة | اسم المضيف. |
| المنفذ | int32_t | رقم المنفذ. |
| authenticationType | سلسلة | نوع المصادقة. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [String](../../../system/string/)
* Class [NetworkCredential](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
## NetworkCredential::GetCredential(System::SharedPtr\<Uri\>, String) method


يرجع بيانات الاعتماد للـ URI المحدد ونوع المصادقة.

```cpp
System::SharedPtr<NetworkCredential> System::Net::NetworkCredential::GetCredential(System::SharedPtr<Uri> uri, String authenticationType) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| uri | System::SharedPtr\<Uri\> | معرف URI. |
| authenticationType | سلسلة | نوع المصادقة. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [NetworkCredential](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
