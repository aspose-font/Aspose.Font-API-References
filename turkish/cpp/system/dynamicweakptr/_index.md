---
title: "System::DynamicWeakPtr sınıfı"
linktitle: "DynamicWeakPtr"
second_title: "Aspose.Font C++ için"
description: "System::DynamicWeakPtr sınıfı. Depolanan nesnenin şablon argümanlarının gösterici modlarını izleyen ve her atamadan sonra güncelleyen akıllı gösterici sınıfı. Bu tip, diğer nesnelerin silinmesini yönetmek için bir göstericidir. C++'ta yığıt (stack) üzerinde ayrılmalı ve fonksiyonlara değer olarak ya da const referansla geçirilmelidir."
type: docs
weight: 2400
url: /tr/cpp/system/dynamicweakptr/
---
## DynamicWeakPtr class


Depolanan nesnenin şablon argümanlarının işaretçi modlarını izleyen ve her atamadan sonra güncelleyen akıllı işaretçi sınıfı. Bu tip, diğer nesnenin silinmesini yönetmek için bir işaretçidir. Yığıt üzerinde ayrılmalı ve fonksiyonlara değer olarak ya da const referansla geçirilmelidir.

```cpp
template<typename T,SmartPtrMode,unsigned int ...>class DynamicWeakPtr : public System::SmartPtr<T>
```


| Parametre | Açıklama |
| --- | --- |
| İşaret edilen nesne | tip. |
| trunkMode | Akıllı göstericinin kendisinin modu, shared veya weak. |
| weakLeafs | Depolanan tipin şablon argümanlarının, weak gösterici moduna ayarlanması gereken indeksleri. |
## Nested classes

* Class [Reference](./reference/)
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [DynamicWeakPtr](./dynamicweakptr/)(std::nullptr_t) | Null bir akıllı gösterici oluşturur. |
| [DynamicWeakPtr](./dynamicweakptr/)(Pointee_ *) | Verilen nesneyi işaret eden bir akıllı gösterici oluşturur. |
| [DynamicWeakPtr](./dynamicweakptr/)(const SmartPtr_\&) | Akıllı göstericiyi kopya yapıcı ile oluşturur. |
| [DynamicWeakPtr](./dynamicweakptr/)(const SmartPtr\<Q\>\&) | Akıllı göstericiyi kopya yapıcı ile oluşturur. |
| [DynamicWeakPtr](./dynamicweakptr/)(const DynamicWeakPtr_\&) | Akıllı göstericiyi kopya yapıcı ile oluşturur. |
| [DynamicWeakPtr](./dynamicweakptr/)(SmartPtr_\&&) | Akıllı göstericiyi taşıma yapıcı ile oluşturur. |
| [operator=](./operator=/)(SmartPtr_\&&) | Akıllı göstericiyi taşıma atama ile atar. |
| [operator=](./operator=/)(const SmartPtr_\&) | Akıllı işaretçiyi kopya atar. |
| [operator=](./operator=/)(const SmartPtr\<Q\>\&) | Akıllı işaretçiyi kopya atar. |
| [operator=](./operator=/)(typename SmartPtr_::Pointee_ *) | Akıllı işaretçiyi atar. |
| [operator=](./operator=/)(std::nullptr_t) | Akıllı işaretçiyi null'a ayarlar. |
| [operator==](./operator==/)(std::nullptr_t) const | Akıllı işaretçinin null olup olmadığını denetler. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [DynamicWeakPtr_](./dynamicweakptr_/) | Kendi tip takma adı. |
| [Pointee_](./pointee_/) | İşaret edilen tip takma adı. |
| [SmartPtr_](./smartptr_/) | [SmartPtr](../smartptr/) temel sınıf takma adı. |

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
