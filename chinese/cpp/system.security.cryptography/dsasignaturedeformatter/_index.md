---
title: "System::Security::Cryptography::DSASignatureDeformatter 类"
linktitle: "DSASignatureDeformatter"
second_title: "Aspose.Font 适用于 C++"
description: "System::Security::Cryptography::DSASignatureDeformatter 类。用于验证 DSA 签名。此类的对象应仅通过 System::MakeObject() 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 System::SmartPtr 指针中，并使用该指针将其作为参数传递给 C++ 中的函数。"
type: docs
weight: 1100
url: /zh/cpp/system.security.cryptography/dsasignaturedeformatter/
---
## DSASignatureDeformatter class


用于验证 [DSA](../dsa/) 签名。此类的对象应仅通过 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。

```cpp
class DSASignatureDeformatter : public System::Security::Cryptography::AsymmetricSignatureDeformatter
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)() | 构造函数。 |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | 构造函数。 |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | 设置要使用的哈希算法。 |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | 设置用于验证的密钥。 |
| [VerifySignature](./verifysignature/)(ArrayPtr\<uint8_t\>, ArrayPtr\<uint8_t\>) override | 验证指定哈希的 [DSA](../dsa/) 签名。 |
## 另请参阅

* Class [AsymmetricSignatureDeformatter](../asymmetricsignaturedeformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
