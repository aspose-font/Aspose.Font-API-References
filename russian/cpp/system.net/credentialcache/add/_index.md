---
title: "Метод System::Net::CredentialCache::Add"
linktitle: "Сложить"
second_title: "Aspose.Font для C++"
description: "Метод System::Net::CredentialCache::Add. Добавляет указанные сетевые учётные данные в кэш в C++."
type: docs
weight: 400
url: /ru/cpp/system.net/credentialcache/add/
---
## CredentialCache::Add(String, int32_t, String, System::SharedPtr\<NetworkCredential\>) method


Добавляет указанные сетевые учётные данные в кэш.

```cpp
void System::Net::CredentialCache::Add(String host, int32_t port, String authenticationType, System::SharedPtr<NetworkCredential> credential)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | Строка | Имя хоста, с которым связаны учётные данные. |
| порт | int32_t | Номер порта. |
| authenticationType | Строка | Схема аутентификации. |
| учётные данные | System::SharedPtr\<NetworkCredential\> | Учётные данные для добавления. |

## См. также

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [NetworkCredential](../../networkcredential/)
* Class [CredentialCache](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
## CredentialCache::Add(System::SharedPtr\<Uri\>, String, System::SharedPtr\<NetworkCredential\>) method


Добавляет указанные сетевые учётные данные в кэш.

```cpp
void System::Net::CredentialCache::Add(System::SharedPtr<Uri> uriPrefix, String authenticationType, System::SharedPtr<NetworkCredential> credential)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| uriPrefix | System::SharedPtr\<Uri\> | Префикс URI ресурса, с которым связаны учетные данные. |
| authenticationType | Строка | Схема аутентификации. |
| учётные данные | System::SharedPtr\<NetworkCredential\> | Учётные данные для добавления. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [NetworkCredential](../../networkcredential/)
* Class [CredentialCache](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
