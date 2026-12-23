---
title: "System::Security::Cryptography::HashAlgorithm 类"
linktitle: "HashAlgorithm"
second_title: "Aspose.Font 适用于 C++"
description: "System::Security::Cryptography::HashAlgorithm 类。用于散列算法的基类。此类的对象只能使用 System::MakeObject() 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 System::SmartPtr 指针中，并使用该指针将其作为参数传递给 C++ 函数。"
type: docs
weight: 1600
url: /zh/cpp/system.security.cryptography/hashalgorithm/
---
## HashAlgorithm class


用于散列算法的基类。此类的对象只能使用 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。

```cpp
class HashAlgorithm : public System::Security::Cryptography::ICryptoTransform
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [ComputeHash](./computehash/)(const ArrayPtr\<uint8_t\>\&) | 对缓冲区进行散列。 |
| [ComputeHash](./computehash/)(const ArrayPtr\<uint8_t\>\&, int, int) | 对缓冲区切片进行散列。 |
| [ComputeHash](./computehash/)(SharedPtr\<IO::Stream\> const\&) | 读取流直至结束并计算读取数据的散列。 |
| static [Create](./create/)(const String\&) | 根据名称创建散列算法。 |
| virtual [get_Hash](./get_hash/)() | 获取计算得到的散列码值。 |
| virtual [get_HashSize](./get_hashsize/)() | 获取计算得到的散列值的字节大小。 |
| [get_InputBlockSize](./get_inputblocksize/)() override | 输入块大小。 |
| [get_OutputBlockSize](./get_outputblocksize/)() override | 输出块大小。 |
| virtual [Initialize](./initialize/)() | 将散列器重置为初始状态。 |
| [TransformBlock](./transformblock/)(ArrayPtr\<uint8_t\>, int, int, ArrayPtr\<uint8_t\>, int) override | 处理数据块并将数据复制到输出数组。 |
| [TransformFinalBlock](./transformfinalblock/)(ArrayPtr\<uint8_t\>, int, int) override | 处理最后一个数据块并计算散列。 |
| virtual [~HashAlgorithm](./~hashalgorithm/)() | 析构函数。 |
## 另请参阅

* Class [ICryptoTransform](../icryptotransform/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
