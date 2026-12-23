---
title: "System::Reflection::FieldAttributes enum"
linktitle: "FieldAttributes"
second_title: "Aspose.Font 适用于 C++"
description: "System::Reflection::FieldAttributes 枚举。C++ 中的反射字段属性。"
type: docs
weight: 1300
url: /zh/cpp/system.reflection/fieldattributes/
---
## FieldAttributes enum


反射字段属性。

```cpp
enum class FieldAttributes
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| FieldAccessMask | 7 | 成员访问掩码。使用此掩码检索可访问性信息。 |
| PrivateScope | 0 | 不可引用的成员。 |
| 私有 | 1 | 私有成员。 |
| FamANDAssem | 2 | 私有和程序集范围的成员。 |
| 程序集 | 3 | 程序集范围的成员。 |
| 受保护 | 4 | 类型及其子类型可访问的成员。 |
| FamORAssem | 5 | 类型、子类型和程序集可访问的成员。 |
| 公共 | 6 | 任何人都可访问的成员。 |
| 静态 | 16 | 静态成员，与实例成员相对。 |
| InitOnly | 32 | 只能初始化且不可更改的常量成员。 |
| 字面 | 64 | 编译时常量成员。 |
| NotSerialized | 128 | 未序列化的成员。 |
| SpecialName | 512 | 以下名称之一的特殊字段。 |
| PinvokeImpl | 8192 | 互操作转发实现。 |
| ReservedMask | 38144 | 仅供运行时使用的保留标志。 |
| RTSpecialName | 1024 | 运行时应检查名称编码。 |
| HasFieldMarshal | 4096 | 封送信息已存在。 |
| HasDefault | 32768 | 默认值已存在。 |
| HasFieldRVA | 256 | RVA 已存在。 |

## 另请参阅

* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
