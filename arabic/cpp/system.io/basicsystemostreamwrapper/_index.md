---
title: "System::IO::BasicSystemOStreamWrapper فئة"
linktitle: "BasicSystemOStreamWrapper"
second_title: "Aspose.Font لـ C++"
description: "System::IO::BasicSystemOStreamWrapper فئة. تمثل غلافًا يشبه std::ostream يستخدم BasicSystemIOStreamBuf كمخزن داخلي في C++."
type: docs
weight: 700
url: /ar/cpp/system.io/basicsystemostreamwrapper/
---
## BasicSystemOStreamWrapper class


تمثل غلافًا يشبه std::ostream يستخدم [BasicSystemIOStreamBuf](../basicsystemiostreambuf/) كمخزن داخلي.

```cpp
template<typename Elem,typename Traits>class BasicSystemOStreamWrapper : public std::basic_ostream<Elem, std::char_traits<Elem>>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [AssignRV](./assignrv/)(BasicSystemOStreamWrapper\&&) | يُستخدم في مُنشئ النقل ومُعامل الإسناد بالنقل لإعادة تعيين المؤشرات واستدعاء [swap()](./swap/). |
| [BasicSystemOStreamWrapper](./basicsystemostreamwrapper/)(SharedPtr\<Stream\>, SystemIOStreamWrappingMode) | ينشئ نسخة جديدة من [BasicSystemOStreamWrapper](./). |
| [BasicSystemOStreamWrapper](./basicsystemostreamwrapper/)(const BasicSystemOStreamWrapper\&) | منشئ النسخ. محذوف. |
| [BasicSystemOStreamWrapper](./basicsystemostreamwrapper/)(BasicSystemOStreamWrapper\&&) | منشئ نقل. |
| [operator=](./operator=/)(const BasicSystemOStreamWrapper\&) | عامل إسناد النسخ. محذوف. |
| [operator=](./operator=/)(BasicSystemOStreamWrapper\&&) | عامل إسناد النقل. |
| [swap](./swap/)(BasicSystemOStreamWrapper\&) | استدعاء swap *this و **right** إذا لم يكونا متساويين. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [char_type](./char_type/) |  |
| [Mybase](./mybase/) |  |
| [Mysb](./mysb/) |  |
| [traits_type](./traits_type/) |  |
## انظر أيضًا

* Namespace [System::IO](../)
* Library [Aspose.Font for C++](../../)
