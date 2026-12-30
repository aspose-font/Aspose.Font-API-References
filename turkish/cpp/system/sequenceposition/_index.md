---
title: "System::SequencePosition class"
linktitle: "SequencePosition"
second_title: "Aspose.Font C++ için"
description: "System::SequencePosition class. Bir dizideki bir öğenin konumunu temsil eder. Bir segment nesnesine referansı (genellikle bir ReadOnlySequence tarafından tutulur) ve o segmente bir tam sayı offset'i sarar. Bu tür, yığında allocate edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. C++'ta bu türün nesnelerini yönetmek için System::SmartPtr sınıfını asla kullanmayın."
type: docs
weight: 6300
url: /tr/cpp/system/sequenceposition/
---
## SequencePosition class


Bir dizideki bir öğenin konumunu temsil eder. Bir segment nesnesine referansı (genellikle bir ReadOnlySequence tarafından tutulur) ve o segmente bir tam sayı offset'i sarar. Bu tür, yığında allocate edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu türün nesnelerini yönetmek için [System::SmartPtr](../smartptr/) sınıfını asla kullanmayın.

```cpp
class SequencePosition : public System::Details::BoxableObjectBase
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Equals](./equals/)(const SequencePosition\&) const | Mevcut [SequencePosition](./) ve belirtilenin aynı konumu temsil edip etmediğini belirler. |
| [GetHashCode](./gethashcode/)() const | Mevcut [SequencePosition](./) için bir hash kodu döndürür. |
| [GetInteger](./getinteger/)() const | Referans verilen segmenti eşlik eden tam sayı offset'ini alır. |
| [GetObject](./getobject/)() const | Bu konumun işaret ettiği segment referansını alır. |
| [SequencePosition](./sequenceposition/)() | Segment referansı olmayan varsayılan bir [SequencePosition](./) oluşturur. |
| explicit [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&) | Belirtilen segment referansını tanımlayan bir [SequencePosition](./) oluşturur. |
| [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&, int32_t) | Belirtilen segment referansını ve o segment içindeki bir tam sayı offset'ini tanımlayan bir [SequencePosition](./) oluşturur. |
## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
