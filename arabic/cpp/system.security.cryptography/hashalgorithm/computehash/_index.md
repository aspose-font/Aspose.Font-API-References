---
title: "System::Security::Cryptography::HashAlgorithm::ComputeHash method"
linktitle: "ComputeHash"
second_title: "Aspose.Font لـ C++"
description: "System::Security::Cryptography::HashAlgorithm::ComputeHash method. يجري تجزئة المخزن المؤقت في C++."
type: docs
weight: 200
url: /ar/cpp/system.security.cryptography/hashalgorithm/computehash/
---
## HashAlgorithm::ComputeHash(const ArrayPtr\<uint8_t\>\&) method


يحسب تجزئة للذاكرة المؤقتة.

```cpp
ArrayPtr<uint8_t> System::Security::Cryptography::HashAlgorithm::ComputeHash(const ArrayPtr<uint8_t> &buffer)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الذاكرة المؤقتة | const ArrayPtr\<uint8_t\>\& | مخزن المصدر. |

### ReturnValue

قيمة التجزئة المحسوبة.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [HashAlgorithm](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
## HashAlgorithm::ComputeHash(const ArrayPtr\<uint8_t\>\&, int, int) method


يحسب تجزئة لجزء من الذاكرة المؤقتة.

```cpp
ArrayPtr<uint8_t> System::Security::Cryptography::HashAlgorithm::ComputeHash(const ArrayPtr<uint8_t> &buffer, int offset, int count)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الذاكرة المؤقتة | const ArrayPtr\<uint8_t\>\& | مخزن المصدر. |
| الإزاحة | int | الإزاحة في مخزن المصدر. |
| عدد | int | عدد البايتات التي سيتم استخدامها من مخزن المصدر. |

### ReturnValue

قيمة التجزئة المحسوبة.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [HashAlgorithm](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
## HashAlgorithm::ComputeHash(SharedPtr\<IO::Stream\> const\&) method


يقرأ الدفق حتى النهاية ويحسب التجزئة للبيانات المقروءة.

```cpp
ArrayPtr<uint8_t> System::Security::Cryptography::HashAlgorithm::ComputeHash(SharedPtr<IO::Stream> const &inputStream)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| inputStream | SharedPtr\\<IO::Stream\\> const\\& | دفق لقراءة البيانات منه. |

### ReturnValue

قيمة التجزئة المحسوبة لكامل بيانات الدفق.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [HashAlgorithm](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
