---
title: "System::Reflection::ParameterInfo 类"
linktitle: "ParameterInfo"
second_title: "Aspose.Font 适用于 C++"
description: "System::Reflection::ParameterInfo 类。发现参数的属性并提供对参数元数据的访问。此类的对象应仅使用 System::MakeObject() 函数进行分配。切勿在栈上或使用 new 运算符创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 System::SmartPtr 指针中，并使用该指针将其作为参数传递给函数（C++）。"
type: docs
weight: 1000
url: /zh/cpp/system.reflection/parameterinfo/
---
## ParameterInfo class


发现参数的属性并提供对参数元数据的访问。此类的对象应仅使用 [System::MakeObject()](../../system/makeobject/) 函数进行分配。切勿在栈上或使用 new 运算符创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装成 [System::SmartPtr](../../system/smartptr/) 指针，并使用该指针将其作为参数传递给函数。

```cpp
class ParameterInfo : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [get_DefaultValue](./get_defaultvalue/)() const | 获取参数的默认值。 |
| [get_IsIn](./get_isin/)() const | 获取一个值，指示此参数是否为输入参数。 |
| [get_IsOptional](./get_isoptional/)() const | 获取一个值，指示此参数是否可选。 |
| [get_IsOut](./get_isout/)() const | 获取一个值，指示此参数是否为输出参数。 |
| [get_IsRetval](./get_isretval/)() const | 获取一个值，指示此参数是否为返回值（Retval）参数。 |
| [get_Name](./get_name/)() const | 获取参数的名称。 |
| [get_ParameterType](./get_parametertype/)() const | 获取此参数的类型。 |
| [get_Position](./get_position/)() const | 获取参数在形式参数列表中的零基位置。 |
| [ParameterInfo](./parameterinfo/)() | 初始化 [ParameterInfo](./) 类的新实例。 |
| [ParameterInfo](./parameterinfo/)(const String\&, int, const TypeInfo\&) | 初始化 [ParameterInfo](./) 类的新实例。 |
| [SetName](./setname/)(const String\&) | 设置参数的名称。 |
| [SetOptional](./setoptional/)(bool) | 设置可选标志。 |
| [SetParameterType](./setparametertype/)(const TypeInfo\&) | 设置参数的类型。 |
| [SetPosition](./setposition/)(int) | 设置参数在参数列表中的位置。 |
| [ToString](./tostring/)() const override | 返回表示当前 [ParameterInfo](./) 的字符串。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
