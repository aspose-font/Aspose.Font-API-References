---
title: "منشئ System::Reflection::PropertyInfo::PropertyInfo"
linktitle: "PropertyInfo"
second_title: "Aspose.Font لـ C++"
description: "System::Reflection::PropertyInfo::PropertyInfo منشئ. المنشئ. خاصية ذات getter ثابت فقط في C++."
type: docs
weight: 100
url: /ar/cpp/system.reflection/propertyinfo/propertyinfo/
---
## PropertyInfo::PropertyInfo(String, System::SharedPtr\<PropertyType\>(ClassType::*)() const) constructor


منشئ. خاصية ذات دالة الحصول الثابتة فقط.

```cpp
template<class PropertyType,typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, System::SharedPtr<PropertyType>(ClassType::*get_prop_method)() const)
```


| معامل | الوصف |
| --- | --- |
| PropertyType | نوع الخاصية. |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| get_prop_method | System::SharedPtr\<PropertyType\>(ClassType::*)() const | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, System::SharedPtr\<PropertyType\>(ClassType::*)()) constructor


منشئ. خاصية ذات دالة الحصول غير الثابتة فقط.

```cpp
template<class PropertyType,typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, System::SharedPtr<PropertyType>(ClassType::*get_prop_method)())
```


| معامل | الوصف |
| --- | --- |
| PropertyType | نوع الخاصية. |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| get_prop_method | System::SharedPtr\<PropertyType\>(ClassType::*)() | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, void(ClassType::*)(bool), bool(ClassType::*)() const) constructor


يبني معلومات خاصية منطقية من فئة ذات دالة الحصول الثابتة.

```cpp
template<typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, void(ClassType::*set_prop_method)(bool), bool(ClassType::*get_prop_method)() const)
```


| معامل | الوصف |
| --- | --- |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| set_prop_method | void(ClassType::*)(bool) | طريقة setter. |
| get_prop_method | bool(ClassType::*)() const | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, void(ClassType::*)(bool), bool(ClassType::*)()) constructor


يبني معلومات خاصية منطقية.

```cpp
template<typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, void(ClassType::*set_prop_method)(bool), bool(ClassType::*get_prop_method)())
```


| معامل | الوصف |
| --- | --- |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| set_prop_method | void(ClassType::*)(bool) | طريقة setter. |
| get_prop_method | bool(ClassType::*)() | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, void(ClassType::*)(int64_t), int64_t(ClassType::*)() const) constructor


يُنشئ معلومات الخاصية int64_t من الفئة باستخدام getter ثابت.

```cpp
template<typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, void(ClassType::*set_prop_method)(int64_t), int64_t(ClassType::*get_prop_method)() const)
```


| معامل | الوصف |
| --- | --- |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| set_prop_method | void(ClassType::*)(int64_t) | طريقة setter. |
| get_prop_method | int64_t(ClassType::*)() const | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, void(ClassType::*)(int64_t), int64_t(ClassType::*)()) constructor


يبني معلومات خاصية int64_t.

```cpp
template<typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, void(ClassType::*set_prop_method)(int64_t), int64_t(ClassType::*get_prop_method)())
```


| معامل | الوصف |
| --- | --- |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| set_prop_method | void(ClassType::*)(int64_t) | طريقة setter. |
| get_prop_method | int64_t(ClassType::*)() | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, void(ClassType::*)(System::Decimal), System::Decimal(ClassType::*)() const) constructor


يبني معلومات الخاصية [Decimal](../../../system/decimal/) من الفئة ذات getter ثابت.

```cpp
template<typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, void(ClassType::*set_prop_method)(System::Decimal), System::Decimal(ClassType::*get_prop_method)() const)
```


| معامل | الوصف |
| --- | --- |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| set_prop_method | void(ClassType::*)(System::Decimal) | طريقة setter. |
| get_prop_method | System::Decimal(ClassType::*)() const | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [Decimal](../../../system/decimal/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, void(ClassType::*)(System::Decimal), System::Decimal(ClassType::*)()) constructor


يبني معلومات الخاصية [Decimal](../../../system/decimal/).

```cpp
template<typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, void(ClassType::*set_prop_method)(System::Decimal), System::Decimal(ClassType::*get_prop_method)())
```


| معامل | الوصف |
| --- | --- |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| set_prop_method | void(ClassType::*)(System::Decimal) | طريقة setter. |
| get_prop_method | System::Decimal(ClassType::*)() | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [Decimal](../../../system/decimal/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, void(ClassType::*)(System::Nullable\<NullableType\>), System::Nullable\<NullableType\>(ClassType::*)() const) constructor


المنشئ. خاصية [Nullable](../../../system/nullable/) ذات getter ثابت فقط.

```cpp
template<class NullableType,typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, void(ClassType::*set_prop_method)(System::Nullable<NullableType>), System::Nullable<NullableType>(ClassType::*get_prop_method)() const)
```


| معامل | الوصف |
| --- | --- |
| PropertyType | نوع الخاصية. |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| set_prop_method | void(ClassType::*)(System::Nullable\<NullableType\>) | طريقة setter. |
| get_prop_method | System::Nullable\<NullableType\>(ClassType::*)() const | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [Nullable](../../../system/nullable/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, void(ClassType::*)(System::Nullable\<NullableType\>), System::Nullable\<NullableType\>(ClassType::*)()) constructor


المنشئ. خاصية [Nullable](../../../system/nullable/) ذات setter و getter.

```cpp
template<class NullableType,typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, void(ClassType::*set_prop_method)(System::Nullable<NullableType>), System::Nullable<NullableType>(ClassType::*get_prop_method)())
```


| معامل | الوصف |
| --- | --- |
| PropertyType | نوع الخاصية. |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| set_prop_method | void(ClassType::*)(System::Nullable\<NullableType\>) | طريقة setter. |
| get_prop_method | System::Nullable\<NullableType\>(ClassType::*)() | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [Nullable](../../../system/nullable/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, void(ClassType::*)(System::SharedPtr\<PropertyType\>), System::SharedPtr\<PropertyType\>(ClassType::*)() const) constructor


منشئ.

```cpp
template<class PropertyType,typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, void(ClassType::*set_prop_method)(System::SharedPtr<PropertyType>), System::SharedPtr<PropertyType>(ClassType::*get_prop_method)() const)
```


| معامل | الوصف |
| --- | --- |
| PropertyType | نوع الخاصية. |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| set_prop_method | void(ClassType::*)(System::SharedPtr\<PropertyType\>) | طريقة setter. |
| get_prop_method | System::SharedPtr\<PropertyType\>(ClassType::*)() const | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, void(ClassType::*)(System::SharedPtr\<PropertyType\>), System::SharedPtr\<PropertyType\>(ClassType::*)()) constructor


المُنشئ. [Object](../../../system/object/) خاصية مع مُستخرج فقط.

```cpp
template<class PropertyType,typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, void(ClassType::*set_prop_method)(System::SharedPtr<PropertyType>), System::SharedPtr<PropertyType>(ClassType::*get_prop_method)())
```


| معامل | الوصف |
| --- | --- |
| PropertyType | نوع الخاصية. |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| set_prop_method | void(ClassType::*)(System::SharedPtr\<PropertyType\>) | طريقة setter. |
| get_prop_method | System::SharedPtr\<PropertyType\>(ClassType::*)() | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, void(ClassType::*)(System::String), System::String(ClassType::*)() const) constructor


يبني معلومات خاصية السلسلة من فئة ذات دالة الحصول الثابتة.

```cpp
template<typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, void(ClassType::*set_prop_method)(System::String), System::String(ClassType::*get_prop_method)() const)
```


| معامل | الوصف |
| --- | --- |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| set_prop_method | void(ClassType::*)(System::String) | طريقة setter. |
| get_prop_method | System::String(ClassType::*)() const | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
## PropertyInfo::PropertyInfo(String, void(ClassType::*)(System::String), System::String(ClassType::*)()) constructor


يبني معلومات خاصية السلسلة.

```cpp
template<typename ClassType> System::Reflection::PropertyInfo::PropertyInfo(String name, void(ClassType::*set_prop_method)(System::String), System::String(ClassType::*get_prop_method)())
```


| معامل | الوصف |
| --- | --- |
| ClassType | نوع الفئة التي تنتمي إليها الخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | اسم الخاصية. |
| set_prop_method | void(ClassType::*)(System::String) | طريقة setter. |
| get_prop_method | System::String(ClassType::*)() | طريقة getter. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [PropertyInfo](../)
* Namespace [System::Reflection](../../)
* Library [Aspose.Font for C++](../../../)
