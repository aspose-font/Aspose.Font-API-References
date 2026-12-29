---
title: "فئة System::Collections::BitArray"
linktitle: "BitArray"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Collections::BitArray. مصفوفة من البتات يمكن الوصول إليها عبر الفهرس. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبدًا بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيسبّب أخطاء تشغيلية و/أو أعطال تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 100
url: /ar/cpp/system.collections/bitarray/
---
## BitArray class


[Array](../../system/array/) of bits which can be addressed by index. Objects of this class should only be allocated using [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class BitArray : public virtual System::Object,
                 public System::Collections::Generic::ICollection<bool>
```

## Nested classes

* Class [Enumerator](./enumerator/)
* Class [Reference](./reference/)
## الطرق

| طريقة | الوصف |
| --- | --- |
| [Add](./add/)(const bool\&) override | يضيف القيمة إلى نهاية الحاوية. |
| [And](./and/)(const BitArrayPtr\&) | يحسب العملية البتية "and" بين مجموعتين من BitSets. |
| [BitArray](./bitarray/)(const bitset\&) | منشئ النسخ. |
| [BitArray](./bitarray/)(const BitArray\&) | منشئ النسخ. |
| [BitArray](./bitarray/)(const BitArrayPtr\&) | منشئ النسخ. |
| [BitArray](./bitarray/)(const System::ArrayPtr\<bool\>\&) | منشئ النسخ. |
| [BitArray](./bitarray/)(const System::ArrayPtr\<uint8_t\>\&) | منشئ النسخ. |
| [BitArray](./bitarray/)(const System::ArrayPtr\<int\>\&) | منشئ النسخ. |
| [BitArray](./bitarray/)(int, bool) | منشئ تعبئة. |
| [Clear](./clear/)() override | يحذف جميع العناصر. |
| [Contains](./contains/)(const bool\&) const override | يتحقق مما إذا كانت القيمة المحددة موجودة في الحاوية. غير مُنفّذة. |
| [CopyTo](./copyto/)(System::ArrayPtr\<bool\>, int) override | ينسخ البيانات إلى عناصر المصفوفة الموجودة. |
| [data](./data/)() | الوصول إلى بنية البيانات الأساسية. |
| [data](./data/)() const | الوصول إلى بنية البيانات الأساسية. |
| [Get](./get/)(int) const | يحصل على عنصر [BitArray](./). |
| [get_Count](./get_count/)() const override | يحصل على حجم الحاوية. |
| [get_Length](./get_length/)() const | يحصل على حجم الحاوية. |
| [GetEnumerator](./getenumerator/)() override | ينشئ كائن عداد. |
| [idx_get](./idx_get/)(int) const | دالة جالب. |
| [idx_set](./idx_set/)(int, bool) | دالة مُعيّن. |
| [Not](./not/)() | يعكس BitSet. |
| [operator!=](./operator!=/)(const BitArray\&) const | عامل مقارنة بت. |
| [operator==](./operator==/)(const BitArray\&) const | عامل مقارنة بت. |
| [operator[]](./operator[]/)(int) | دالة الوصول. |
| [Or](./or/)(const BitArrayPtr\&) | يحسب 'or' البتية بين مجموعتين من BitSets. |
| [Remove](./remove/)(const bool\&) override | يرجع أول حدوث للقيمة المحددة. غير مُنفّذ. |
| [Set](./set/)(int, bool) | يضبط عنصر [BitArray](./). |
| [SetAll](./setall/)(bool) | يضبط جميع العناصر إلى قيمة محددة. |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تنفيذ رسمي لآلية وسائط القالب الضعيفة؛ غير قابل للتطبيق على هذه الفئة. |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | يحصل على تنفيذ begin const iterator للحاوية الحالية. |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | يحصل على تنفيذ begin iterator للحاوية الحالية. |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | يحصل على تنفيذ end const iterator للحاوية الحالية. |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | يحصل على تنفيذ end iterator للحاوية الحالية. |
| [Xor](./xor/)(const BitArrayPtr\&) | يحسب 'xor' البتية بين مجموعتين من BitSets. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [bitset](./bitset/) | معلومات RTTI. |
## ملاحظات



```cpp
#include <system/collections/bitarray.h>
#include <system/smart_ptr.h>

using namespace System;
using namespace System::Collections::Generic;

void Print(const System::SmartPtr<System::Collections::Generic::IEnumerable<bool>> &bitArray)
{
  for (const auto item: bitArray)
  {
    std::cout << item << ' ';
  }
  std::cout << std::endl;
}

int main()
{
  // ينشئ نسخة جديدة من فئة BitArray.
  auto bitArray = MakeObject<System::Collections::BitArray>(3);

  // طباعة القيم.
  Print(bitArray);

  return 0;
}
/*
This code example produces the following output:
0 0 0
*/
```

## انظر أيضًا

* Class [Object](../../system/object/)
* Class [ICollection](../../system.collections.generic/icollection/)
* Namespace [System::Collections](../)
* Library [Aspose.Font for C++](../../)
