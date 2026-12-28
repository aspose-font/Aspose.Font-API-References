---
title: "System::Console sınıfı"
linktitle: "Konsol"
second_title: "Aspose.Font C++ için"
description: "System::Console sınıfı. Verileri standart çıktı akışına gönderme yöntemleri sağlar. Bu, örnek hizmetleri olmayan statik bir türdür. C++'ta hiçbir şekilde onun örneklerini oluşturmayın."
type: docs
weight: 1600
url: /tr/cpp/system/console/
---
## Console class


Verileri standart çıktı akışına göndermek için yöntemler sağlar. Bu, örnek hizmeti olmayan statik bir tiptir. Onun örneklerini hiçbir şekilde oluşturmayın.

```cpp
class Console
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| static [Beep](./beep/)() | UYGULANMADI. |
| static [get_Error](./get_error/)() | Standart hata akışını temsil eden nesneye işaret eden bir paylaşımlı işaretçi döndürür. |
| static [get_In](./get_in/)() | Standart giriş akışını temsil eden nesneye işaret eden bir paylaşımlı işaretçi döndürür. |
| static [get_Out](./get_out/)() | Standart çıktı akışını temsil eden nesneye işaret eden bir paylaşımlı işaretçi döndürür. |
| static [Mute](./mute/)(bool) | Standart çıktı akışını sessize alır veya sesini açar. |
| static [ReadKey](./readkey/)() | UYGULANMADI. |
| static [set_Title](./set_title/)(const String\&) | Konsol pencere başlığını ayarlar. |
| static [SetError](./seterror/)(const SharedPtr\<System::IO::TextWriter\>\&) | Belirtilen nesneyi sınıfın Error özelliğine atar. |
| static [SetIn](./setin/)(const SharedPtr\<System::IO::TextReader\>\&) | In özelliğini belirtilen TextReader nesnesine ayarlar. |
| static [SetOut](./setout/)(const SharedPtr\<System::IO::TextWriter\>\&) | Belirtilen nesneyi sınıfın Out özelliğine atar. |
| static [Write](./write/)(const SharedPtr\<T\>\&) | Belirtilen nesnenin dize temsilini standart çıktı akışına yazar. |
| static [Write](./write/)(bool) | Bool değerinin dize temsilini standart çıktı akışına yazar. |
| static [Write](./write/)(char_t) | Belirtilen karakter değerini standart çıktı akışına yazar. |
| static [Write](./write/)(const ArrayPtr\<char_t\>\&) | Belirtilen karakter dizisinin dize temsilini standart çıktı akışına yazar. |
| static [Write](./write/)(const Decimal\&) | Standart çıktı akışına [Decimal](../decimal/) değerinin dize temsilini yazar. |
| static [Write](./write/)(double) | Çift duyarlıklı kayan nokta değerinin dize temsilini standart çıktı akışına yazar. |
| static [Write](./write/)(float) | Tek duyarlıklı kayan nokta değerinin dize temsilini standart çıktı akışına yazar. |
| static [Write](./write/)(int32_t) | 32-bit tam sayı değerinin dize temsilini standart çıktı akışına yazar. |
| static [Write](./write/)(int64_t) | 64-bit tam sayı değerinin dize temsilini standart çıktı akışına yazar. |
| static [Write](./write/)(const String\&) | Belirtilen dize nesnesini standart çıktı akışına yazar. |
| static [Write](./write/)(const char_t *) | Belirtilen c-dizesini standart çıktı akışına yazar. |
| static [Write](./write/)(const TypeInfo\&) | Standart çıktı akışına [TypeInfo](../typeinfo/) değerinin dize temsilini yazar. |
| static [Write](./write/)(uint32_t) | İmzalı olmayan 32-bit tamsayı değerinin dize temsilini standart çıktı akışına yazar. |
| static [Write](./write/)(uint64_t) | İmzalı olmayan 64-bit tamsayı değerinin dize temsilini standart çıktı akışına yazar. |
| static [Write](./write/)(const ArrayPtr\<char_t\>\&, int32_t, int32_t) | Belirtilen karakter dizisinin belirtilen aralığının dize temsilini standart çıktı akışına yazar. |
| static [Write](./write/)(const String\&, Args\&&...) | Belirtilen formatına göre biçimlendirilmiş belirtilen argümanların dize temsilini standart çıktı akışına yazar. |
| static [Write](./write/)(const char *) |  |
| static [WriteLine](./writeline/)() | Mevcut satır sonlandırıcısını standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(const SharedPtr\<T\>\&) | Belirtilen nesnenin dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(bool) | Bool değerinin dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(char_t) | Belirtilen karakter değerini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(const ArrayPtr\<char_t\>\&) | Belirtilen karakter dizisinin dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(const Decimal\&) | [Decimal](../decimal/) değerinin dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(double) | Çift duyarlıklı kayan nokta değerinin dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(float) | Tek duyarlıklı kayan nokta değerinin dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(int32_t) | 32-bit tamsayı değerinin dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(int64_t) | 64-bit tamsayı değerinin dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(const String\&) | Belirtilen dize nesnesini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(const char_t *) | Belirtilen C-dizesini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(const TypeInfo\&) | [TypeInfo](../typeinfo/) değerinin dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(uint32_t) | İmzalı olmayan 32-bit tamsayı değerinin dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(uint64_t) | İmzalı olmayan 64-bit tamsayı değerinin dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(const ArrayPtr\<char_t\>\&, int, int) | Belirtilen karakter dizisinin belirtilen aralığının dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(const Exception\&) | Belirtilen [Exception](../exception/) nesnesinin dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(const String\&, Args\&&...) | Belirtilen formatına göre biçimlendirilmiş belirtilen argümanların dize temsilini, ardından mevcut satır sonlandırıcısını, standart çıktı akışına yazar. |
| static [WriteLine](./writeline/)(const char *) |  |
## Açıklamalar



```cpp
#include "system/console.h"
#include <array>

int main()
{
  using namespace System;

  // Merhaba mesajını yazdır.
  Console::WriteLine(u"Hello, world!");

  // 'std::array' sınıfının bir örneğini oluştur.
  std::array<int, 5> arr = {1, 2, 3, 4, 5};

  // Dizinin elemanlarını yazdır.
  for (auto el: arr)
  {
    Console::Write(u"{0} ", el);
  }
  Console::WriteLine();

  return 0;
}
/*
This code example produces the following output:
Hello, world!
1 2 3 4 5
*/
```

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
