---
title: "Klassen System::DynamicWeakPtr"
linktitle: "DynamicWeakPtr"
second_title: "Aspose.Font för C++"
description: "Klassen System::DynamicWeakPtr. Smart pointer-klass som spårar pekarlägen för mallargumenten i det lagrade objektet och uppdaterar dem efter varje tilldelning. Denna typ är en pekare för att hantera raderingen av andra objekt. Den bör allokeras på stacken och skickas till funktioner antingen som värde eller som konstant referens i C++."
type: docs
weight: 2400
url: /sv/cpp/system/dynamicweakptr/
---
## DynamicWeakPtr class


Smart‑pekarklass som spårar pekarlägen för mallargument i det lagrade objektet och uppdaterar dem efter varje tilldelning. Denna typ är en pekare för att hantera raderingen av andra objekt. Den bör allokeras på stacken och skickas till funktioner antingen som värde eller som konstant referens.

```cpp
template<typename T,SmartPtrMode,unsigned int ...>class DynamicWeakPtr : public System::SmartPtr<T>
```


| Parameter | Beskrivning |
| --- | --- |
| Pointee | typ. |
| trunkMode | Läge för smart pointer själv, shared eller weak. |
| weakLeafs | Index för mallargumenten av den lagrade typen som bör ställas in på weak pointer-läge. |
## Nested classes

* Class [Reference](./reference/)
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [DynamicWeakPtr](./dynamicweakptr/)(std::nullptr_t) | Skapar en null smart pointer. |
| [DynamicWeakPtr](./dynamicweakptr/)(Pointee_ *) | Skapar en smart pointer som pekar på det givna objektet. |
| [DynamicWeakPtr](./dynamicweakptr/)(const SmartPtr_\&) | Kopierar och konstruerar smart pointer. |
| [DynamicWeakPtr](./dynamicweakptr/)(const SmartPtr\<Q\>\&) | Kopierar och konstruerar smart pointer. |
| [DynamicWeakPtr](./dynamicweakptr/)(const DynamicWeakPtr_\&) | Kopierar och konstruerar smart pointer. |
| [DynamicWeakPtr](./dynamicweakptr/)(SmartPtr_\&&) | Flyttar och konstruerar smart pointer. |
| [operator=](./operator=/)(SmartPtr_\&&) | Flyttar och tilldelar smart pointer. |
| [operator=](./operator=/)(const SmartPtr_\&) | Kopierar och tilldelar smart pointer. |
| [operator=](./operator=/)(const SmartPtr\<Q\>\&) | Kopierar och tilldelar smart pointer. |
| [operator=](./operator=/)(typename SmartPtr_::Pointee_ *) | Tilldelar smart pointer. |
| [operator=](./operator=/)(std::nullptr_t) | Sätter smart pekare till null. |
| [operator==](./operator==/)(std::nullptr_t) const | Kontrollerar om smart pekare är null. |
## Typedefs

| Typedef | Beskrivning |
| --- | --- |
| [DynamicWeakPtr_](./dynamicweakptr_/) | Alias för egen typ. |
| [Pointee_](./pointee_/) | Alias för pekad typ. |
| [SmartPtr_](./smartptr_/) | [SmartPtr](../smartptr/) basisklass alias. |

## Se även

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
