---
title: "Metodo System::Security::Cryptography::DSA::SignData"
linktitle: "SignData"
second_title: "Aspose.Font per C++"
description: "Metodo System::Security::Cryptography::DSA::SignData. Calcola il valore hash dell'array di dati specificato usando l'algoritmo hash specificato e firma il risultato in C++."
type: docs
weight: 500
url: /it/cpp/system.security.cryptography/dsa/signdata/
---
## DSA::SignData(const ByteArrayPtr\&, const HashAlgorithmName\&) method


Calcola il valore hash dell'array di dati specificato usando l'algoritmo hash specificato e firma il risultato.

```cpp
ByteArrayPtr System::Security::Cryptography::DSA::SignData(const ByteArrayPtr &data, const HashAlgorithmName &hash_algorithm)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| dati | const ByteArrayPtr\& | Array di dati in ingresso. |
| hash_algorithm | const HashAlgorithmName\& | Algoritmo hash. Restituisce la firma [DSA](../) per i dati di input. |

## Vedi anche

* Typedef [ByteArrayPtr](../../../system/bytearrayptr/)
* Class [DSA](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
## DSA::SignData(const ByteArrayPtr\&, int32_t, int32_t, const HashAlgorithmName\&) method


Calcola il valore hash dell'array di dati specificato usando l'algoritmo hash specificato e firma il risultato.

```cpp
ByteArrayPtr System::Security::Cryptography::DSA::SignData(const ByteArrayPtr &data, int32_t offset, int32_t count, const HashAlgorithmName &hash_algorithm)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| dati | const ByteArrayPtr\& | Array di dati in ingresso. |
| offset | int32_t | Offset in **data**. |
| count | int32_t | Numero di byte da utilizzare come dati in ingresso. |
| hash_algorithm | const HashAlgorithmName\& | Algoritmo hash. Restituisce la firma [DSA](../) per i dati di input. |

## Vedi anche

* Typedef [ByteArrayPtr](../../../system/bytearrayptr/)
* Class [DSA](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
## DSA::SignData(const StreamPtr\&, const HashAlgorithmName\&) method


Calcola il valore hash del flusso binario specificato usando l'algoritmo hash specificato e firma il risultato.

```cpp
ByteArrayPtr System::Security::Cryptography::DSA::SignData(const StreamPtr &stream, const HashAlgorithmName &hash_algorithm)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| flusso | const StreamPtr\& | Flusso binario. |
| hash_algorithm | const HashAlgorithmName\& | Algoritmo hash. Restituisce la firma [DSA](../) per i dati di input. |

## Vedi anche

* Typedef [ByteArrayPtr](../../../system/bytearrayptr/)
* Typedef [StreamPtr](../../../system/streamptr/)
* Class [DSA](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Font for C++](../../../)
