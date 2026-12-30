---
title: "System::ConsoleOutput sınıfı"
linktitle: "ConsoleOutput"
second_title: "Aspose.Font C++ için"
description: "System::ConsoleOutput sınıfı. Standart çıktı akışını temsil eder. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da operator new ile asla oluşturmayın; aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları oluşur. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirin."
type: docs
weight: 1700
url: /tr/cpp/system/consoleoutput/
---
## ConsoleOutput class


Standart çıktı akışını temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da operator new ile asla oluşturmayın; aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları oluşur. Bu sınıfı her zaman [System::SmartPtr](../smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin.

```cpp
class ConsoleOutput : public System::IO::TextWriter
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_Encoding](./get_encoding/)() override | Her zaman ASCII kodlamasını döndürür. |
| [Write](./write/)(bool) override | Belirtilen bool değerinin dize temsilini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(const SharedPtr\<Object\>\&) override | Belirtilen nesnenin dize temsilini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(char_t) override | Belirtilen karakter değerini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(Decimal) override | [Decimal](../decimal/) değerinin dize temsilini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(double) override | Çift duyarlıklı kayan nokta değerinin dize temsilini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(int32_t) override | 32-bit tam sayı değerinin dize temsilini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(int64_t) override | 64-bit tam sayı değerinin dize temsilini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(float) override | Tek duyarlıklı kayan nokta değerinin dize temsilini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(const String\&) override | Belirtilen dize nesnesini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(uint32_t) override | İşaretsiz 32-bit tam sayı değerinin dize temsilini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(uint64_t) override | İşaretsiz 64-bit tam sayı değerinin dize temsilini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(const ArrayPtr\<char_t\>\&) override | Belirtilen karakter dizisinin dize temsilini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(const ArrayPtr\<char_t\>\&, int32_t, int32_t) override | Belirtilen karakter dizisinin bir değer aralığının dize temsilini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(const char_t *) override | Belirtilen C-dizesini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(const TypeInfo\&) override | Belirtilen [TypeInfo](../typeinfo/) nesnesinin dize temsilini, mevcut nesnenin temsil ettiği çıktı akışına yazar. |
| [Write](./write/)(const char *) |  |
| [WriteLine](./writeline/)() override | Geçerli nesne tarafından temsil edilen çıktı akışına geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(const SharedPtr\<Object\>\&) override | Geçerli nesne tarafından temsil edilen çıktı akışına belirtilen nesnenin dize temsilini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(bool) override | Geçerli nesne tarafından temsil edilen çıktı akışına belirtilen bool değerinin dize temsilini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(char_t) override | Geçerli nesne tarafından temsil edilen çıktı akışına belirtilen karakter değerini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(Decimal) override | Geçerli nesne tarafından temsil edilen çıktı akışına [Decimal](../decimal/) değerinin dize temsilini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(double) override | Geçerli nesne tarafından temsil edilen çıktı akışına çift hassasiyetli kayan nokta değerinin dize temsilini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(int) override | Geçerli nesne tarafından temsil edilen çıktı akışına 32-bit tam sayı değerinin dize temsilini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(int64_t) override | Geçerli nesne tarafından temsil edilen çıktı akışına 64-bit tam sayı değerinin dize temsilini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(float) override | Geçerli nesne tarafından temsil edilen çıktı akışına tek hassasiyetli kayan nokta değerinin dize temsilini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(const String\&) override | Geçerli nesne tarafından temsil edilen çıktı akışına belirtilen dize nesnesini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(uint32_t) override | Geçerli nesne tarafından temsil edilen çıktı akışına işaretsiz 32-bit tam sayı değerinin dize temsilini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(uint64_t) override | Geçerli nesne tarafından temsil edilen çıktı akışına işaretsiz 64-bit tam sayı değerinin dize temsilini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(const ArrayPtr\<char_t\>\&) override | Geçerli nesne tarafından temsil edilen çıktı akışına belirtilen karakter dizisinin dize temsilini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(const ArrayPtr\<char_t\>\&, int32_t, int32_t) override | Geçerli nesne tarafından temsil edilen çıktı akışına belirtilen karakter dizisinin bir değer aralığının dize temsilini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(const char_t *) override | Geçerli nesne tarafından temsil edilen çıktı akışına belirtilen c-dizesini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(const TypeInfo\&) override | Geçerli nesne tarafından temsil edilen çıktı akışına belirtilen [TypeInfo](../typeinfo/) nesnesinin dize temsilini, ardından geçerli satır sonlandırıcısını yazar. |
| [WriteLine](./writeline/)(const char *) |  |
## Ayrıca Bakınız

* Class [TextWriter](../../system.io/textwriter/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
