---
title: "System::Drawing::Printing::PrintDocument 类"
linktitle: "PrintDocument"
second_title: "Aspose.Font 适用于 C++"
description: "System::Drawing::Printing::PrintDocument 类。将输出发送到打印机，当从 Windows Forms 应用程序进行打印时。此类的对象只能使用 System::MakeObject() 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误或断言故障。始终将此类包装到 System::SmartPtr 指针中，并使用该指针在 C++ 中将其作为参数传递给函数。"
type: docs
weight: 500
url: /zh/cpp/system.drawing.printing/printdocument/
---
## PrintDocument class


将输出发送到打印机，当从 [Windows](../../system.windows/) Forms 应用程序进行打印时。此类的对象只能使用 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针在函数中作为参数传递。

```cpp
class PrintDocument : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [get_PrinterSettings](./get_printersettings/)() | 未实现。 |
| [Print](./print/)() | 未实现。 |
| [set_DocumentName](./set_documentname/)(const String\&) | 未实现。 |
| [set_PrintController](./set_printcontroller/)(const SharedPtr\<PrintController\>\&) | 未实现。 |
| [set_PrinterSettings](./set_printersettings/)(const SharedPtr\<PrinterSettings\>\&) | 未实现。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [PrintPage](./printpage/) | 当需要为当前页面输出打印内容时触发的事件。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Drawing::Printing](../)
* Library [Aspose.Font for C++](../../)
