---
title: "System::Security::Cryptography::DSASignatureFormatter 类"
linktitle: "DSASignatureFormatter"
second_title: "Aspose.Font 适用于 C++"
description: "System::Security::Cryptography::DSASignatureFormatter 类。用于创建 DSA 签名。此类的对象只能通过 System::MakeObject() 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言失败。始终将此类包装在 System::SmartPtr 指针中，并使用该指针将其作为参数传递给 C++ 函数。"
type: docs
weight: 1200
url: /zh/cpp/system.security.cryptography/dsasignatureformatter/
---
## DSASignatureFormatter class


用于创建 [DSA](../dsa/) 签名。此类的对象只能通过 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言失败。始终将此类包装在 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。

```cpp
class DSASignatureFormatter : public System::Security::Cryptography::AsymmetricSignatureFormatter
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [CreateSignature](./createsignature/)(ArrayPtr\<uint8_t\>) override | 为指定的哈希创建 [DSA](../dsa/) 签名。 |
| [DSASignatureFormatter](./dsasignatureformatter/)() | 构造函数。 |
| [DSASignatureFormatter](./dsasignatureformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | 构造函数。 |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | 设置要使用的哈希算法。 |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | 设置用于签名的密钥。 |
## 另请参阅

* Class [AsymmetricSignatureFormatter](../asymmetricsignatureformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
