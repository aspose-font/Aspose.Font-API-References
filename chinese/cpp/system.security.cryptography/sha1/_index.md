---
title: "System::Security::Cryptography::SHA1 类"
linktitle: "SHA1"
second_title: "Aspose.Font 适用于 C++"
description: "System::Security::Cryptography::SHA1 类。计算输入数据的 SHA1 哈希。在 C++ 中，SHA1 不是抽象类。该类的对象只能使用 System::MakeObject() 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 System::SmartPtr 指针中，并使用该指针在 C++ 中将其作为参数传递给函数。"
type: docs
weight: 4000
url: /zh/cpp/system.security.cryptography/sha1/
---
## SHA1 class


计算输入数据的 [SHA1](./) 哈希。在 C++ 中，[SHA1](./) 不是抽象类。该类的对象只能使用 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针在函数调用时作为参数传递。

```cpp
class SHA1 : public System::Security::Cryptography::HashAlgorithm
```

## 方法

| 方法 | 描述 |
| --- | --- |
| static [Create](./create/)() | 创建哈希算法实例。 |
| static [Create](./create/)(const String\&) | 创建哈希算法实例。 |
## 另请参阅

* Class [HashAlgorithm](../hashalgorithm/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
