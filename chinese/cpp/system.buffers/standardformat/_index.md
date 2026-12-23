---
title: "System::Buffers::StandardFormat 类"
linktitle: "StandardFormat"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::StandardFormat 类。表示具有可选精度的标准格式说明符。它包装一个格式符号（单个字符，例如 ''D''、''X''、''O'' 或 ''\\0'' 表示默认格式）以及范围在 [0, 99] 之间的可选精度。此类型应在栈上分配，并通过值或引用传递给函数。切勿在 C++ 中使用 System::SmartPtr 类来管理此类型的对象。"
type: docs
weight: 1000
url: /zh/cpp/system.buffers/standardformat/
---
## StandardFormat class


表示具有可选精度的标准格式说明符。它包装一个格式符号（单个字符，例如 'D'、'X'、'O'，或用于默认格式的 '\\0'）以及范围在 [0, 99] 之间的可选精度。此类型应在栈上分配，并通过值或引用传递给函数。切勿使用 [System::SmartPtr](../../system/smartptr/) 类来管理此类型的对象。

```cpp
class StandardFormat : public System::Details::BoxableObjectBase
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [Equals](./equals/)(const StandardFormat\&) const | 确定当前实例是否等于指定的实例。 |
| [get_Format](./get_format/)() const | 获取标准格式符号。 |
| [get_IsDefault](./get_isdefault/)() const | 确定此实例是否表示默认格式。 |
| [get_Precision](./get_precision/)() const | 获取此格式的精度（位数），如果没有则为 NoPrecision。 |
| [GetHashCode](./gethashcode/)() const | 返回当前 [StandardFormat](./) 的哈希码。 |
| [StandardFormat](./standardformat/)() | 构造一个表示默认格式的默认 [StandardFormat](./)。 |
| explicit [StandardFormat](./standardformat/)(char_t) | 构造一个具有指定格式符号且没有精度的 [StandardFormat](./)。 |
| [StandardFormat](./standardformat/)(char_t, uint8_t) | 构造一个具有指定格式符号和精度的 [StandardFormat](./)。 |
| [ToString](./tostring/)() const | 返回当前 [StandardFormat](./) 的字符串表示。默认格式实例表示为 "default"；否则表示为格式符号，后可选跟随精度，例如 "X"、"X4"、"O"。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| static constexpr [DefaultFormatSymbol](./defaultformatsymbol/) | 用于表示默认格式的符号。其 Format 等于该值且 Precision 等于 NoPrecision 的实例被视为默认。 |
| static constexpr [NoPrecision](./noprecision/) | 可以指定的最大精度值。该值的精度表示 "no explicit precision"（无显式精度）。 |
## 另请参阅

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
