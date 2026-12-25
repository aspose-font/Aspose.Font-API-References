---
title: "System::Security::Cryptography::RSACryptoServiceProvider::VerifyData method"
linktitle: "VerifyData"
second_title: "Aspose.Font per C++"
description: "System::Security::Cryptography::RSACryptoServiceProvider::VerifyData method. Verifica la firma dei dati in C++."
type: docs
weight: 1800
url: /it/cpp/system.security.cryptography/rsacryptoserviceprovider/verifydata/
---
## RSACryptoServiceProvider::VerifyData method


Controlla la firma dei dati.

```cpp
bool System::Security::Cryptography::RSACryptoServiceProvider::VerifyData(const ByteArrayPtr &buffer, const SharedPtr<Object> &halg, const ByteArrayPtr &signature)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| buffer | const ByteArrayPtr\& | [Data](../../../system.data/) per verificare la firma di. |
| halg | const SharedPtr\<Object\>\& | Algoritmo di hash da utilizzare. |
| firma | const ByteArrayPtr\& | Firma così ricevuta. |

### ReturnValue

Vero se la firma è valida, falso altrimenti.

## Vedi anche

* Typedef [ByteArrayPtr](../../../system/bytearrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSACryptoServiceProvider](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
