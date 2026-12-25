---
title: "System::Net::CookieComparer classe"
linktitle: "CookieComparer"
second_title: "Aspose.Font per C++"
description: "System::Net::CookieComparer classe. Utilizzata per confrontare le istanze della classe Cookie. Gli oggetti di questa classe dovrebbero essere allocati solo usando la funzione System::MakeObject() function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into System::SmartPtr pointer and use this pointer to pass it to functions as argument in C++."
type: docs
weight: 400
url: /it/cpp/system.net/cookiecomparer/
---
## CookieComparer class


Utilizzato per confrontare le istanze della classe [Cookie](../cookie/) . Gli oggetti di questa classe dovrebbero essere allocati solo usando la funzione [System::MakeObject()](../../system/makeobject/) . Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class CookieComparer : public System::Collections::Generic::IComparer<System::SharedPtr<System::Net::Cookie>>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Compare](./compare/)(args_type, args_type) const override | Confronta gli oggetti specificati. |
| static [get_Instance](./get_instance/)() | Informazioni RTTI. |
## Vedi anche

* Class [IComparer](../../system.collections.generic/icomparer/)
* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
