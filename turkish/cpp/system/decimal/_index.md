---
title: "System::Decimal sınıfı"
linktitle: "Decimal"
second_title: "Aspose.Font C++ için"
description: "System::Decimal sınıfı. Ondalık bir sayıyı temsil eder. Bu tür, yığıt üzerinde tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. C++'ta bu tür nesneleri yönetmek için System::SmartPtr sınıfını asla kullanmayın."
type: docs
weight: 2100
url: /tr/cpp/system/decimal/
---
## Decimal class


Ondalık bir sayıyı temsil eder. Bu tür, yığıt üzerinde tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tür nesneleri yönetmek için [System::SmartPtr](../smartptr/) sınıfını asla kullanmayın.

```cpp
class Decimal
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| static [Add](./add/)(const Decimal\&, const Decimal\&) | Belirtilen iki [Decimal](./) değerini ekler. |
| static [Ceiling](./ceiling/)(const Decimal\&) | Belirtilen değerden büyük veya ona eşit olan en küçük tam sayı değerini döndürür. |
| static [Compare](./compare/)(const Decimal\&, const Decimal\&) | İlk [Decimal](./) nesnesi tarafından temsil edilen değerin, ikinci [Decimal](./) nesnesi tarafından temsil edilen değerden küçük, eşit veya büyük olup olmadığını belirler. |
| [CompareTo](./compareto/)(const Decimal\&) const | Geçerli nesne tarafından temsil edilen değerin, belirtilen nesne tarafından temsil edilen değerden küçük, eşit veya büyük olup olmadığını belirler. |
| [Decimal](./decimal/)() | 0'ı temsil eden bir örnek oluşturur. |
| [Decimal](./decimal/)(std::int8_t) | Belirtilen değeri temsil eden bir örnek oluşturur. |
| [Decimal](./decimal/)(std::int16_t) | Belirtilen değeri temsil eden bir örnek oluşturur. |
| [Decimal](./decimal/)(std::int32_t) | Belirtilen değeri temsil eden bir örnek oluşturur. |
| [Decimal](./decimal/)(std::int64_t) | Belirtilen değeri temsil eden bir örnek oluşturur. |
| [Decimal](./decimal/)(std::uint8_t) | Belirtilen değeri temsil eden bir örnek oluşturur. |
| [Decimal](./decimal/)(std::uint16_t) | Belirtilen değeri temsil eden bir örnek oluşturur. |
| [Decimal](./decimal/)(std::uint32_t) | Belirtilen değeri temsil eden bir örnek oluşturur. |
| [Decimal](./decimal/)(std::uint64_t) | Belirtilen değeri temsil eden bir örnek oluşturur. |
| [Decimal](./decimal/)(float) | Belirtilen değeri temsil eden bir örnek oluşturur. |
| [Decimal](./decimal/)(double) | Belirtilen değeri temsil eden bir örnek oluşturur. |
| explicit [Decimal](./decimal/)(const std::string\&) | Değerin dize temsili std::string sınıfının bir örneği olarak belirtildiğinde, bu değeri temsil eden bir örnek oluşturur. |
| [Decimal](./decimal/)(int32_t, int32_t, int32_t, bool, uint8_t) | Belirtilen bileşenlerden bir [Decimal](./) nesnesi oluşturur. |
| [Decimal](./decimal/)(const Decimal\&) | Belirtilen [Decimal](./) nesnesiyle aynı sayıyı temsil eden bir [Decimal](./) sınıf örneği oluşturur. |
| [Decimal](./decimal/)(const ArrayPtr\<int32_t\>\&) | İkili temsili içeren tamsayı dizisinden bir [Decimal](./) sınıf örneği oluşturur. |
| [Decimal](./decimal/)(std::nullptr_t) | Her zaman ArgumentNullException fırlatır. |
| [Decimal](./decimal/)(const number_type\&) | Belirtilen değeri temsil eden bir [Decimal](./) sınıf örneği oluşturur. |
| static [Divide](./divide/)(const Decimal\&, const Decimal\&) | Belirtilen iki [Decimal](./) değerini böler. |
| [Equals](./equals/)(const Decimal\&) const | Geçerli nesne ve belirtilen nesne tarafından temsil edilen değerlerin eşit olup olmadığını belirler. |
| [Equals](./equals/)(const SharedPtr\<Object\>\&) const | Geçerli nesne ve belirtilen nesne tarafından temsil edilen değerlerin eşit olup olmadığını belirler. |
| static [Equals](./equals/)(const Decimal\&, const Decimal\&) | Belirtilen nesneler tarafından temsil edilen değerlerin eşit olup olmadığını belirler. |
| static [Floor](./floor/)(const Decimal\&) | Belirtilen değerden küçük veya ona eşit olan en büyük tam sayı değerini döndürür. |
| static [FromOACurrency](./fromoacurrency/)(int64_t) | [Convert](../convert/) belirtilen OLE para birimi değerini eşdeğer [Decimal](./) değerine dönüştürür. UYGULANMADI. |
| static [GetBits](./getbits/)(const Decimal\&) | Belirtilen [Decimal](./) nesnesini temsil ettiği değerin ikili temsiline dönüştürür. |
| static [GetBytes](./getbytes/)(const Decimal\&, const System::ArrayPtr\<uint8_t\>\&) | [Convert](../convert/) belirtilen [Decimal](./) değerini bayt dizisine dönüştürür. |
| [GetHashCode](./gethashcode/)() const | Geçerli nesne için bir karma kodu döndürür. |
| [GetTypeCode](./gettypecode/)() const | Nesnenin tip kodunu alır. |
| static [Multiply](./multiply/)(const Decimal\&, const Decimal\&) | Belirtilen iki [Decimal](./) değerini çarpar. |
| static [Negate](./negate/)(const Decimal\&) | Belirtilen nesne tarafından temsil edilen değerin negatifinden elde edilen bir değeri temsil eden yeni bir [Decimal](./) sınıf örneği döndürür. |
| explicit [operator bool](./operatorbool/)() const | Geçerli nesne tarafından temsil edilen değeri bir boolean değere dönüştürür. |
| explicit [operator double](./operatordouble/)() const | Geçerli nesne tarafından temsil edilen değeri çift hassasiyetli kayan nokta değerine dönüştürür. |
| explicit [operator float](./operatorfloat/)() const | Geçerli nesne tarafından temsil edilen değeri tek hassasiyetli kayan nokta değerine dönüştürür. |
| [operator!=](./operator!=/)(const Decimal\&) const | Geçerli nesne ve belirtilen nesne tarafından temsil edilen değerlerin eşit olmadığını belirler. |
| [operator!=](./operator!=/)(std::nullptr_t) const | Geçerli nesne tarafından temsil edilen değerin 0'dan farklı olup olmadığını belirler. |
| [operator%](./operator%/)(const Decimal\&) const | Geçerli ve belirtilen nesneler tarafından temsil edilen değerlerle yapılan modulo işleminin sonucu olan bir değeri temsil eden yeni bir [Decimal](./) sınıf örneği döndürür. |
| [operator%=](./operator%=/)(const Decimal\&) | Geçerli nesneye, geçerli ve belirtilen nesneler tarafından temsil edilen değerlerle yapılan modulo işleminin sonucu olan yeni bir değer atar. |
| [operator*](./operator_/)(const Decimal\&) const | Geçerli ve belirtilen nesneler tarafından temsil edilen değerlerin çarpımının sonucu olan bir değeri temsil eden yeni bir [Decimal](./) sınıf örneği döndürür. |
| [operator*=](./operator_=/)(const Decimal\&) | Geçerli nesneye, geçerli ve belirtilen nesneler tarafından temsil edilen değerlerin çarpımının sonucu olan yeni bir değer atar. |
| [operator+](./operator+/)(const Decimal\&) const | Geçerli ve belirtilen nesneler tarafından temsil edilen değerlerin toplamının sonucu olan bir değeri temsil eden yeni bir [Decimal](./) sınıf örneği döndürür. |
| [operator++](./operator++/)() | Geçerli nesne tarafından temsil edilen değeri artırır. |
| [operator+=](./operator+=/)(const Decimal\&) | Geçerli nesneye, geçerli ve belirtilen nesneler tarafından temsil edilen değerlerin toplamı olan yeni bir değer atar. |
| [operator-](./operator-/)(const Decimal\&) const | Geçerli nesne tarafından temsil edilen değerden belirtilen nesne tarafından temsil edilen değerin çıkarılmasının sonucu olan bir değeri temsil eden yeni bir [Decimal](./) sınıf örneği döndürür. |
| [operator-](./operator-/)() const | Geçerli nesne tarafından temsil edilen değerin negatifinden elde edilen bir değeri temsil eden yeni bir [Decimal](./) sınıf örneği döndürür. |
| [operator--](./operator--/)() | Geçerli nesne tarafından temsil edilen değeri azaltır. |
| [operator-=](./operator-=/)(const Decimal\&) | Geçerli nesneye, geçerli nesne tarafından temsil edilen değerden belirtilen nesne tarafından temsil edilen değerin çıkarılmasının sonucu olan yeni bir değer atar. |
| [operator/](./operator//)(const Decimal\&) const | Geçerli nesne tarafından temsil edilen değerin, belirtilen nesne tarafından temsil edilen değere bölünmesinin sonucu olan bir değeri temsil eden yeni bir [Decimal](./) sınıf örneği döndürür. |
| [operator/=](./operator/=/)(const Decimal\&) | Geçerli nesneye, geçerli nesne tarafından temsil edilen değerin, belirtilen nesne tarafından temsil edilen değere bölünmesinin sonucu olan yeni bir değer atar. |
| [operator<](./operator_/)(const Decimal\&) const | Geçerli nesne tarafından temsil edilen değerin, belirtilen nesne tarafından temsil edilen değerden küçük olup olmadığını belirler. |
| [operator<=](./operator_=/)(const Decimal\&) const | Geçerli nesne tarafından temsil edilen değerin, belirtilen nesne tarafından temsil edilen değere küçük veya eşit olup olmadığını belirler. |
| [operator=](./operator=/)(const Decimal\&) | Belirtilen nesne tarafından temsil edilen değeri geçerli nesneye atar. |
| [operator==](./operator==/)(const Decimal\&) const | Geçerli nesne ve belirtilen nesne tarafından temsil edilen değerlerin eşit olup olmadığını belirler. |
| [operator==](./operator==/)(std::nullptr_t) const | Geçerli nesne tarafından temsil edilen değerin 0 olup olmadığını belirler. |
| [operator>](./operator_/)(const Decimal\&) const | Geçerli nesne tarafından temsil edilen değerin, belirtilen nesne tarafından temsil edilen değerden büyük olup olmadığını belirler. |
| [operator>=](./operator_=/)(const Decimal\&) const | Geçerli nesne tarafından temsil edilen değerin, belirtilen nesne tarafından temsil edilen değere eşit veya büyük olup olmadığını belirler. |
| static [Parse](./parse/)(const String\&) | Ondalık bir sayının dize temsili, [Decimal](./) sınıfının eşdeğer bir örneğine dönüştürülür. |
| static [Parse](./parse/)(const String\&, Globalization::NumberStyles) | Ondalık bir sayının dize temsili, belirtilen stil kullanılarak [Decimal](./) sınıfının eşdeğer bir örneğine dönüştürülür. |
| static [Parse](./parse/)(const String\&, const SharedPtr\<IFormatProvider\>\&) | Ondalık bir sayının dize temsili, belirtilen biçim sağlayıcı kullanılarak [Decimal](./) sınıfının eşdeğer bir örneğine dönüştürülür. |
| static [Parse](./parse/)(const String\&, Globalization::NumberStyles, const SharedPtr\<IFormatProvider\>\&) | Ondalık bir sayının dize temsili, belirtilen stil ve biçim sağlayıcı kullanılarak [Decimal](./) sınıfının eşdeğer bir örneğine dönüştürülür. |
| static [Remainder](./remainder/)(const Decimal\&, const Decimal\&) | İki [Decimal](./) değerin bölünmesinden kalan hesaplanır. |
| static [Round](./round/)(const Decimal\&, MidpointRounding) | Belirtilen değer en yakın tam sayıya yuvarlanır. Bir parametre, belirtilen değer iki en yakın sayıya eşit uzaklıkta olduğunda işlevin davranışını belirtir. |
| static [Round](./round/)(const Decimal\&, int, MidpointRounding) | Belirtilen değer, belirtilen kesirli basamak sayısına sahip en yakın değere yuvarlanır. Bir parametre, belirtilen değer iki en yakın sayıya eşit uzaklıkta olduğunda işlevin davranışını belirtir. |
| static [Subtract](./subtract/)(const Decimal\&, const Decimal\&) | Bir belirtilen [Decimal](./) değer, diğerinden çıkarılır. |
| static [ToByte](./tobyte/)(Decimal) | [Decimal](./) değer, işaretsiz 8-bit tam sayı değerine dönüştürülür. |
| static [ToDouble](./todouble/)(Decimal) | [Decimal](./) değer, çift duyarlıklı kayan nokta sayısına dönüştürülür. |
| static [ToInt16](./toint16/)(Decimal) | [Decimal](./) değer, işaretli 16-bit tam sayı değerine dönüştürülür. |
| static [ToInt32](./toint32/)(Decimal) | [Decimal](./) değer, işaretli 32-bit tam sayı değerine dönüştürülür. |
| static [ToInt64](./toint64/)(Decimal) | [Decimal](./) değer, işaretli 64-bit tam sayı değerine dönüştürülür. |
| static [ToOACurrency](./tooacurrency/)(const Decimal\&) | [Convert](../convert/) belirtilen [Decimal](./) değeri eşdeğer OLE para birimi değerine dönüştürür. UYGULANMADI. |
| static [ToSByte](./tosbyte/)(Decimal) | [Decimal](./) değer, işaretli 8-bit tam sayı değerine dönüştürülür. |
| static [ToSingle](./tosingle/)(Decimal) | [Decimal](./) değer, tek duyarlıklı kayan nokta sayısına dönüştürülür. |
| [ToStdString](./tostdstring/)() const | Nesne tarafından temsil edilen değerin dize temsili içeren bir std::string örneği döndürür. |
| [ToString](./tostring/)() const | Nesne tarafından temsil edilen değerin dize temsili döndürülür. |
| [ToString](./tostring/)(const SharedPtr\<IFormatProvider\>\&) const | Geçerli nesneyi, kültüre özgü biçim bilgilerini kullanarak dizeye dönüştürür. |
| [ToString](./tostring/)(const SharedPtr\<Globalization::CultureInfo\>\&) const |  |
| [ToString](./tostring/)(const SharedPtr\<Globalization::NumberFormatInfo\>\&) const |  |
| [ToString](./tostring/)(const Decimal\&, std::nullptr_t) const |  |
| [ToString](./tostring/)(const String\&, const SharedPtr\<IFormatProvider\>\&) const | Geçerli nesneyi, belirtilen dize biçimini ve belirtilen [IFormatProvider](../iformatprovider/) nesnesi tarafından sağlanan kültüre özgü biçim bilgilerini kullanarak dize temsiline dönüştürür. |
| [ToString](./tostring/)(const String\&, const SharedPtr\<Globalization::CultureInfo\>\&) const |  |
| [ToString](./tostring/)(const String\&, const SharedPtr\<Globalization::NumberFormatInfo\>\&) const |  |
| [ToString](./tostring/)(const String\&, std::nullptr_t) const |  |
| [ToStringInternal](./tostringinternal/)() const | Nesne tarafından temsil edilen değerin dize temsili döndürülür. Dahili kullanım için. |
| static [ToUInt16](./touint16/)(Decimal) | [Decimal](./) değer, işaretsiz 16-bit tam sayı değerine dönüştürülür. |
| static [ToUInt32](./touint32/)(Decimal) | [Decimal](./) değer, işaretsiz 32-bit tam sayı değerine dönüştürülür. |
| static [ToUInt64](./touint64/)(Decimal) | [Decimal](./) değerini işaretsiz 64-bit tamsayı değerine dönüştürür. |
| static [Truncate](./truncate/)(const Decimal\&) | Belirtilen [Decimal](./) nesnesi tarafından temsil edilen değerin tam kısmına eşit bir değeri temsil eden [Decimal](./) nesnesini, tüm kesirli basamaklar atılmış şekilde döndürür. |
| static [TryParse](./tryparse/)(const String\&, Decimal\&) | Bir sayının dize temsili içeren belirtilen dizeyi eşdeğer [Decimal](./) değerine dönüştürür. |
| static [TryParse](./tryparse/)(const String\&, Globalization::NumberStyles, const SharedPtr\<IFormatProvider\>\&, Decimal\&) | Sağlanan biçimlendirme bilgileri ve sayı stili kullanılarak, bir sayının dize temsili içeren belirtilen dizeyi eşdeğer [Decimal](./) değerine dönüştürür. |
| static [Type](./type/)() | [Decimal](./) sınıfının tip bilgilerini temsil eden [TypeInfo](../typeinfo/) nesnesine bir referans döndürür. |
| [~Decimal](./~decimal/)() | Yıkıcı. |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| static [MaxValue](./maxvalue/) | [Decimal](./) sınıfı tarafından temsil edilebilecek en büyük sayıyı temsil eder. |
| static [MinusOne](./minusone/) | -1 sayısını temsil eder. |
| static [MinValue](./minvalue/) | [Decimal](./) sınıfı tarafından temsil edilebilecek en küçük sayıyı temsil eder. |
| static [One](./one/) | 1 sayısını temsil eder. |
| static [Zero](./zero/) | 0 sayısını temsil eder. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [number_type](./number_type/) | Detail::decimal_number_type için bir takma addır. |
## Açıklamalar



```cpp
#include "system/console.h"
#include "system/decimal.h"

int main()
{
  using namespace System;

  Console::WriteLine(Decimal::MinValue);
  Console::WriteLine(Decimal::MaxValue);

  auto dividend = Decimal::One;
  auto divisor = 6;
  Console::WriteLine(dividend/divisor);

  return 0;
}
/*
This code example produces the following output:
-79228162514264337593543950335
79228162514264337593543950335
0,1666666666666666666666666667
*/
```

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
