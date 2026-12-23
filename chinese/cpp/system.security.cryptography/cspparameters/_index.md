---
title: "System::Security::Cryptography::CspParameters 类"
linktitle: "CspParameters"
second_title: "Aspose.Font 适用于 C++"
description: "System::Security::Cryptography::CspParameters 类。加密服务提供程序的参数。此类的对象只能使用 System::MakeObject() 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 System::SmartPtr 指针中，并使用该指针将其作为参数传递给 C++ 中的函数。"
type: docs
weight: 700
url: /zh/cpp/system.security.cryptography/cspparameters/
---
## CspParameters class


加密服务提供程序的参数。此类的对象只能使用 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。

```cpp
class CspParameters : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [CspParameters](./cspparameters/)() | 构造函数。 |
| [CspParameters](./cspparameters/)(int) | 构造函数。 |
| [CspParameters](./cspparameters/)(int, const System::String\&) | 构造函数。 |
| [CspParameters](./cspparameters/)(int, const System::String\&, const System::String\&) | 构造函数。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [KeyContainerName](./keycontainername/) | RTTI 信息。 |
| [KeyNumber](./keynumber/) | 指定非对称密钥是签名密钥还是交换密钥。 |
| [ProviderName](./providername/) | CSP 名称。 |
| [ProviderType](./providertype/) | CSP 类型。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
