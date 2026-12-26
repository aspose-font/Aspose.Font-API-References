---
title: "Метод System::Security::Cryptography::RSACryptoServiceProvider::VerifyData"
linktitle: "VerifyData"
second_title: "Aspose.Font для C++"
description: "Метод System::Security::Cryptography::RSACryptoServiceProvider::VerifyData. Проверяет подпись данных в C++."
type: docs
weight: 1800
url: /ru/cpp/system.security.cryptography/rsacryptoserviceprovider/verifydata/
---
## RSACryptoServiceProvider::VerifyData method


Проверяет подпись данных.

```cpp
bool System::Security::Cryptography::RSACryptoServiceProvider::VerifyData(const ByteArrayPtr &buffer, const SharedPtr<Object> &halg, const ByteArrayPtr &signature)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| buffer | const ByteArrayPtr\& | [Data](../../../system.data/) для проверки подписи. |
| halg | const SharedPtr\<Object\>\& | Алгоритм хеширования для использования. |
| подпись | const ByteArrayPtr\& | Подпись как получена. |

### ReturnValue

True, если подпись действительна, иначе false.

## См. также

* Typedef [ByteArrayPtr](../../../system/bytearrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSACryptoServiceProvider](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
