---
title: "System::Security::Cryptography::DSASignatureDeformatter sınıfı"
linktitle: "DSASignatureDeformatter"
second_title: "Aspose.Font C++ için"
description: "System::Security::Cryptography::DSASignatureDeformatter sınıfı. DSA imzalarını doğrulamak için kullanılır. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek asla yığına (stack) ya da new operatörüyle oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirin."
type: docs
weight: 1100
url: /tr/cpp/system.security.cryptography/dsasignaturedeformatter/
---
## DSASignatureDeformatter class


[DSA](../dsa/) imzalarını doğrulamak için kullanılır. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek asla yığına (stack) ya da new operatörüyle oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin.

```cpp
class DSASignatureDeformatter : public System::Security::Cryptography::AsymmetricSignatureDeformatter
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)() | Yapıcı. |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | Yapıcı. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | Kullanılacak özet algoritmasını ayarlar. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | Doğrulama için kullanılacak anahtarı ayarlar. |
| [VerifySignature](./verifysignature/)(ArrayPtr\<uint8_t\>, ArrayPtr\<uint8_t\>) override | Belirtilen hash'in [DSA](../dsa/) imzasını doğrular. |
## Ayrıca Bakınız

* Class [AsymmetricSignatureDeformatter](../asymmetricsignaturedeformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
