---
title: "System::Reflection::MethodInfo class"
linktitle: "MethodInfo"
second_title: "Aspose.Font per C++"
description: "System::Reflection::MethodInfo class. Rappresenta le informazioni sul metodo di classe in C++."
type: docs
weight: 900
url: /it/cpp/system.reflection/methodinfo/
---
## MethodInfo class


Rappresenta le informazioni sul metodo di classe.

```cpp
class MethodInfo : public System::Reflection::MemberInfo
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [AddParameter](./addparameter/)(const SharedPtr\<ParameterInfo\>\&) | Aggiunge un parametro al metodo. |
| [get_MemberType](./get_membertype/)() const override | Ottiene un valore [MemberTypes](../membertypes/) che indica che questo membro è un metodo. |
| [get_ReturnType](./get_returntype/)() const | Ottiene il tipo di ritorno del metodo. |
| [GetParameters](./getparameters/)() const | Restituisce i parametri del metodo. |
| [MethodInfo](./methodinfo/)(const String\&) | Inizializza una nuova istanza della classe [MethodInfo](./). |
| [SetMemberType](./setmembertype/)(MemberTypes) | Imposta il tipo di membro (sovrascrive l'astratto). |
| [SetReturnType](./setreturntype/)(const TypeInfo\&) | Imposta il tipo di ritorno del metodo. |
## Vedi anche

* Class [MemberInfo](../memberinfo/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
