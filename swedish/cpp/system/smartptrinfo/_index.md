---
title: "System::SmartPtrInfo class"
linktitle: "SmartPtrInfo"
second_title: "Aspose.Font för C++"
description: "System::SmartPtrInfo class. Serviceklass för att testa och ändra SmartPtr''s innehåll utan att känna till den slutgiltiga typen. Används för skräpsamling och upptäckt av loopreferenser, etc. Tänk på det som en ''pekare till pekare''. Vi kan inte använda SmartPtr''s bastyp eftersom den inte har någon; istället använder vi denna ''info''-klass i C++."
type: docs
weight: 6500
url: /sv/cpp/system/smartptrinfo/
---
## SmartPtrInfo class


Serviceklass för att testa och ändra [SmartPtr](../smartptr/)'s innehåll utan att känna till den slutgiltiga typen. Används för skräpsamling och upptäckt av loopreferenser, etc. Tänk på det som en 'pekare till pekare'. Vi kan inte använda [SmartPtr](../smartptr/)'s bastyp eftersom den inte har någon; istället använder vi denna 'info'-klass.

```cpp
class SmartPtrInfo
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getInternalPtr](./getinternalptr/)() const | Hämtar råa objekt som den refererade pekaren pekar på. |
| [getObject](./getobject/)() const | Hämtar objekt som den refererade pekaren pekar på. |
| [getOwned](./getowned/)() const | Hämtar objektets ägda pekare. |
| [operator bool](./operatorbool/)() const | Kontrollerar om info-objektet pekar på en icke-null pekare. |
| [operator!](./operator!/)() const | Kontrollerar om info-objektet inte pekar på en icke-null pekare. |
| [operator->](./operator-_/)() const | Tillåter att anropa metoder för [Object](../object/) som pekas på av den refererade pekaren. |
| [operator<](./operator_/)(const SmartPtrInfo\&) const | Jämför mindre värden på pekare som refereras av två info-objekt. |
| [SmartPtrInfo](./smartptrinfo/)() | Skapar ett tomt [SmartPtrInfo](./)-objekt. |
| explicit [SmartPtrInfo](./smartptrinfo/)(const SmartPtr\<T\>\&) | Skapar ett [SmartPtrInfo](./)-objekt med information om en specifik smart pekare. |
## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
