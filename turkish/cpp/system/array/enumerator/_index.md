---
title: "System::Array::Enumerator class"
linktitle: "Enumerator"
second_title: "Aspose.Font C++ için"
description: "System::Array::Enumerator class. Bir Array nesnesinin öğelerinin dolaşımını sağlayan IEnumerator arayüzünü uygular. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu türün örneğini yığına (stack) veya new operatörüyle oluşturmayın, çünkü bu çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'da fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 7000
url: /tr/cpp/system/array/enumerator/
---
## Enumerator class


IEnumerator arayüzünü uygular; bu arayüz bir [Array](../) nesnesinin öğelerinin dolaşımını sağlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../makeobject/) işlevi kullanılarak ayrılmalıdır. Bu türün örneğini yığına (stack) veya new operatörüyle oluşturmayın, çünkü bu çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class Enumerator : public virtual System::Object,
                   public System::Collections::Generic::IEnumerator<T>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Enumerator](./enumerator/)(const SharedPtr\<Array\<T\>\>\&) | Belirtilen diziyi temsil eden yeni bir [Enumerator](./) nesnesi oluşturur. |
| [get_Current](./get_current/)() const override | Geçerli öğenin bir kopyasını döndürür. |
| [MoveNext](./movenext/)() override | Geçerli öğenin dizindeki indeksinin son öğeye işaret edip etmediğini kontrol eder ve işaret etmiyorsa ilerletir. |
| [Reset](./reset/)() override | Geçerli öğenin indeksini sıfırlar. |
| virtual [~Enumerator](./~enumerator/)() | Yıkıcı. |
## Ayrıca Bakınız

* Class [Object](../../object/)
* Class [IEnumerator](../../../system.collections.generic/ienumerator/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
