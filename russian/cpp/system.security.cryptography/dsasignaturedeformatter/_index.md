---
title: "System::Security::Cryptography::DSASignatureDeformatter класс"
linktitle: "DSASignatureDeformatter"
second_title: "Aspose.Font для C++"
description: "System::Security::Cryptography::DSASignatureDeformatter класс. Используется для проверки подписей DSA. Объекты этого класса должны создаваться только с помощью функции System::MakeObject(). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам времени выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи его в функции в качестве аргумента в C++."
type: docs
weight: 1100
url: /ru/cpp/system.security.cryptography/dsasignaturedeformatter/
---
## DSASignatureDeformatter class


Используется для проверки подписей [DSA](../dsa/). Объекты этого класса должны создаваться только с помощью функции [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам времени выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

```cpp
class DSASignatureDeformatter : public System::Security::Cryptography::AsymmetricSignatureDeformatter
```

## Методы

| Метод | Описание |
| --- | --- |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)() | Конструктор. |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | Конструктор. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | Устанавливает используемый алгоритм хеширования. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | Устанавливает ключ, используемый для проверки. |
| [VerifySignature](./verifysignature/)(ArrayPtr\<uint8_t\>, ArrayPtr\<uint8_t\>) override | Проверяет подпись [DSA](../dsa/) указанного хеша. |
## См. также

* Class [AsymmetricSignatureDeformatter](../asymmetricsignaturedeformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
