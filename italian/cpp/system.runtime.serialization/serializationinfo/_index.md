---
title: "System::Runtime::Serialization::SerializationInfo classe"
linktitle: "SerializationInfo"
second_title: "Aspose.Font per C++"
description: "System::Runtime::Serialization::SerializationInfo class. Contiene un insieme di campi nominati che rappresentano l'oggetto serializzato. Non implementato. Gli oggetti di questa classe devono essere allocati solo usando la funzione System::MakeObject() function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into System::SmartPtr pointer and use this pointer to pass it to functions as argument in C++."
type: docs
weight: 400
url: /it/cpp/system.runtime.serialization/serializationinfo/
---
## SerializationInfo class


Contiene un insieme di campi nominati che rappresentano l'oggetto serializzato. Non implementato. Gli oggetti di questa classe devono essere allocati solo usando la funzione [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class SerializationInfo : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [AddValue](./addvalue/)(const System::String\&, float) | Imposta valore float. Not implemented. |
| [AddValue](./addvalue/)(const System::String\&, short) | Imposta valore short. Not implemented. |
| [AddValue](./addvalue/)(const System::String\&, bool) | Imposta valore booleano. Not implemented. |
| [AddValue](./addvalue/)(const System::String\&, const System::SharedPtr\<System::Object\>\&) | Imposta valore oggetto. Not implemented. |
| [AddValue](./addvalue/)(const System::String\&, const System::SharedPtr\<System::Object\>\&, const System::TypeInfo\&) | Imposta valore oggetto con tipo specificato. Not implemented. |
| [GetValue](./getvalue/)(const System::String\&, const System::TypeInfo\&) | Recupera un valore dal deposito [SerializationInfo](./) store. Not implemented. |
| [SerializationInfo](./serializationinfo/)(const System::TypeInfo\&, const System::SharedPtr\<IFormatterConverter\>\&) | Informazioni RTTI. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Runtime::Serialization](../)
* Library [Aspose.Font for C++](../../)
