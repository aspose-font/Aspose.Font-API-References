---
title: "System::ArraySegment sınıfı"
linktitle: "ArraySegment"
second_title: "Aspose.Font C++ için"
description: "System::ArraySegment sınıfı. Tek boyutlu bir dizinin bir segmentini temsil eder. Bu tür, yığına (stack) tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. C++'ta bu türün nesnelerini yönetmek için System::SmartPtr sınıfını asla kullanmayın."
type: docs
weight: 500
url: /tr/cpp/system/arraysegment/
---
## ArraySegment class


Tek boyutlu bir dizinin bir segmentini temsil eder. Bu tür, yığına tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu türün nesnelerini yönetmek için [System::SmartPtr](../smartptr/) sınıfını asla kullanmayın.

```cpp
template<typename T>class ArraySegment : public System::Object
```


| Parametre | Açıklama |
| --- | --- |
| T | Dizi segmenti öğelerinin türü. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [ArraySegment](./arraysegment/)(System::ArrayPtr\<T\>) |  |
| [ArraySegment](./arraysegment/)(System::ArrayPtr\<T\>, int32_t, int32_t) |  |
| [ArraySegment](./arraysegment/)() |  |
| [Equals](./equals/)(System::SharedPtr\<Object\>) override |  |
| [Equals](./equals/)(ArraySegment\<T\>) |  |
| [get_Array](./get_array/)() const |  |
| [get_Count](./get_count/)() const |  |
| [get_Offset](./get_offset/)() const |  |
| [GetHashCode](./gethashcode/)() const override | C# [Object.GetHashCode()](../object/gethashcode/) metodunun analoğu. Özel nesnelerin hashlenmesini sağlar. |
| [operator[]](./operator[]/)(int32_t) const |  |
| [Slice](./slice/)(int32_t, int32_t) |  |
| [ToArray](./toarray/)() const |  |
## Açıklamalar



```cpp
#include <system/array_segment.h>
#include <system/smart_ptr.h>

using namespace System;

void Print(const SmartPtr<ArraySegment<String>> &segment)
{
  for (auto i = segment->get_Offset(); i < segment->get_Offset() + segment->get_Count(); i++)
  {
    std::cout << segment->get_Array()[i] << ' ';
  }
  std::cout << std::endl;
}

int main()
{
  // Diziyi oluştur ve doldur.
  auto array = System::MakeObject<Array<String>>(3);
  array[0] = u"First";
  array[1] = u"Second";
  array[2] = u"Third";

  // Tüm diziyi içeren dizi segmentini oluştur.
  auto fullArray = MakeObject<ArraySegment<String>>(array);

  // Dizi segmenti öğelerini yazdır.
  Print(fullArray);

  // Dizinin segmentini oluştur.
  auto segment = MakeObject<ArraySegment<String>>(array, 1, 2);

  // Dizi segmenti öğelerini yazdır.
  Print(segment);

  return 0;
}
/*
This code example produces the following output:
First Second Third
Second Third
*/
```

## Ayrıca Bakınız

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
