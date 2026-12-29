---
title: "System::SequencePosition klass"
linktitle: "SequencePosition"
second_title: "Aspose.Font för C++"
description: "System::SequencePosition klass. Representerar positionen för ett element i en sekvens. Den omsluter en referens till ett segmentobjekt (vanligtvis hålls av en ReadOnlySequence) och ett heltalsavstånd i det segmentet. Denna typ bör allokeras på stacken och skickas till funktioner som värde eller referens. Använd aldrig System::SmartPtr‑klassen för att hantera objekt av denna typ i C++."
type: docs
weight: 6300
url: /sv/cpp/system/sequenceposition/
---
## SequencePosition class


Representerar positionen för ett element i en sekvens. Den omsluter en referens till ett segmentobjekt (vanligtvis hålls av en ReadOnlySequence) och ett heltalsavstånd i det segmentet. Denna typ bör allokeras på stacken och skickas till funktioner som värde eller referens. Använd aldrig [System::SmartPtr](../smartptr/) klass för att hantera objekt av denna typ.

```cpp
class SequencePosition : public System::Details::BoxableObjectBase
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Equals](./equals/)(const SequencePosition\&) const | Bestämmer om den aktuella [SequencePosition](./) och den angivna representerar samma position. |
| [GetHashCode](./gethashcode/)() const | Returnerar en hashkod för den aktuella [SequencePosition](./). |
| [GetInteger](./getinteger/)() const | Hämtar det heltalsavstånd som följer med det refererade segmentet. |
| [GetObject](./getobject/)() const | Hämtar segmentreferensen som den här positionen pekar på. |
| [SequencePosition](./sequenceposition/)() | Skapar en standard [SequencePosition](./) som inte refererar till något segment. |
| explicit [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&) | Skapar en [SequencePosition](./) som identifierar den angivna segmentreferensen. |
| [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&, int32_t) | Skapar en [SequencePosition](./) som identifierar den angivna segmentreferensen och ett heltalsavstånd inom det segmentet. |
## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
