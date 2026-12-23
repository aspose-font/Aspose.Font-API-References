---
title: "System::Web::Services::WebServiceAttribute class"
linktitle: "WebServiceAttribute"
second_title: "Aspose.Font 适用于 C++"
description: "System::Web::Services::WebServiceAttribute class. 为 XML Web 服务添加额外信息。此类的对象只能使用 System::MakeObject() 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 System::SmartPtr 指针中，并使用该指针将其作为参数传递给 C++ 中的函数。"
type: docs
weight: 300
url: /zh/cpp/system.web.services/webserviceattribute/
---
## WebServiceAttribute class


为 XML [Web](../../system.web/) 服务添加额外信息。此类的对象只能使用 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。

```cpp
class WebServiceAttribute : public System::Attribute
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [get_Description](./get_description/)() | 获取包含 XML [Web](../../system.web/) 服务描述的消息。 |
| [get_Name](./get_name/)() | 获取 XML [Web](../../system.web/) 服务的名称。 |
| [get_Namespace](./get_namespace/)() | 获取用于 XML [Web](../../system.web/) 服务的默认命名空间。 |
| [set_Description](./set_description/)(String) | 设置包含 XML [Web](../../system.web/) 服务描述的消息。 |
| [set_Name](./set_name/)(String) | 设置 XML [Web](../../system.web/) 服务的名称。 |
| [set_Namespace](./set_namespace/)(String) | 设置用于 XML [Web](../../system.web/) 服务的默认命名空间。 |
| [WebServiceAttribute](./webserviceattribute/)() | 构造一个新实例。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| static [DefaultNamespace](./defaultnamespace/) | RTTI 信息。 |
## 另请参阅

* Class [Attribute](../../system/attribute/)
* Namespace [System::Web::Services](../)
* Library [Aspose.Font for C++](../../)
