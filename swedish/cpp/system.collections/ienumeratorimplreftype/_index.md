---
title: "System::Collections::IEnumeratorImplRefType-klass"
linktitle: "IEnumeratorImplRefType"
second_title: "Aspose.Font för C++"
description: "System::Collections::IEnumeratorImplRefType-klass. Wrapper som skapar icke-generisk IEnumerator-implementation över den generiska Iteratorn IEnumeratorImplRefType – wrapper för referenstyper i C++."
type: docs
weight: 800
url: /sv/cpp/system.collections/ienumeratorimplreftype/
---
## IEnumeratorImplRefType class


Wrapper som skapar icke-generisk [IEnumerator](../ienumerator/) implementation över den generiska Iteratorn [IEnumeratorImplRefType](./) – wrapper för referenstyper.

```cpp
template<typename T>class IEnumeratorImplRefType : public System::Collections::IEnumerator
```


| Parameter | Beskrivning |
| --- | --- |
| T | Elementtyp. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_Current](./get_current/)() const override | Hämtar aktuellt element. |
| [IEnumeratorImplRefType](./ienumeratorimplreftype/)(System::SharedPtr\<System::Collections::Generic::IEnumerator\<System::SharedPtr\<T\>\>\>) | wrapperkonstruktor |
| [MoveNext](./movenext/)() override | Flyttar enumeratorn till nästa element. Om inget element har refererats tidigare, sätts referensen till det första tillgängliga elementet. Om behållarens slut nås görs inget. |

## Se även

* Class [IEnumerator](../ienumerator/)
* Namespace [System::Collections](../)
* Library [Aspose.Font for C++](../../)
