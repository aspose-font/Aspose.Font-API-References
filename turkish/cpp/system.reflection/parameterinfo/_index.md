---
title: "System::Reflection::ParameterInfo class"
linktitle: "ParameterInfo"
second_title: "Aspose.Font C++ için"
description: "System::Reflection::ParameterInfo sınıfı. Bir parametrenin özniteliklerini keşfeder ve parametre meta verilerine erişim sağlar. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da operator new ile oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'de fonksiyonlara argüman olarak geçirin."
type: docs
weight: 1000
url: /tr/cpp/system.reflection/parameterinfo/
---
## ParameterInfo class


Bir parametrenin özniteliklerini keşfeder ve parametre meta verilerine erişim sağlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da operator new ile oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin.

```cpp
class ParameterInfo : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_DefaultValue](./get_defaultvalue/)() const | Parametrenin varsayılan değerini alır. |
| [get_IsIn](./get_isin/)() const | Bunun bir giriş parametresi olup olmadığını gösteren bir değer alır. |
| [get_IsOptional](./get_isoptional/)() const | Bu parametrenin isteğe bağlı olup olmadığını gösteren bir değer alır. |
| [get_IsOut](./get_isout/)() const | Bunun bir çıktı parametresi olup olmadığını gösteren bir değer alır. |
| [get_IsRetval](./get_isretval/)() const | Bunun bir Retval parametresi olup olmadığını gösteren bir değer alır. |
| [get_Name](./get_name/)() const | Parametrenin adını alır. |
| [get_ParameterType](./get_parametertype/)() const | Bu parametrenin tipini alır. |
| [get_Position](./get_position/)() const | Parametrenin resmi parametre listesinde sıfır tabanlı konumunu alır. |
| [ParameterInfo](./parameterinfo/)() | [ParameterInfo](./) sınıfının yeni bir örneğini başlatır. |
| [ParameterInfo](./parameterinfo/)(const String\&, int, const TypeInfo\&) | [ParameterInfo](./) sınıfının yeni bir örneğini başlatır. |
| [SetName](./setname/)(const String\&) | Parametrenin adını ayarlar. |
| [SetOptional](./setoptional/)(bool) | İsteğe bağlı bayrağını ayarlar. |
| [SetParameterType](./setparametertype/)(const TypeInfo\&) | Parametrenin tipini ayarlar. |
| [SetPosition](./setposition/)(int) | Parametrenin parametre listesindeki konumunu ayarlar. |
| [ToString](./tostring/)() const override | Geçerli [ParameterInfo](./) nesnesini temsil eden bir dize döndürür. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
