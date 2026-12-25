---
title: "طريقة System::Buffer::BlockCopy"
linktitle: "BlockCopy"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Buffer::BlockCopy. تفسر مصفوفتين محددتين من نوع معين كمصوفات خام من البايتات وتنسخ البيانات من إحداهما إلى الأخرى في C++."
type: docs
weight: 100
url: /ar/cpp/system/buffer/blockcopy/
---
## Buffer::BlockCopy(const SharedPtr\<Array\<TSrc\>\>\&, int, const SharedPtr\<Array\<TDst\>\>\&, int, int) method


يفسر مصفوفتين محددتين ذات نوع كمصوفات بايت خام وينسخ البيانات من إحداهما إلى الأخرى.

```cpp
template<typename TSrc,typename TDst> static void System::Buffer::BlockCopy(const SharedPtr<Array<TSrc>> &src, int srcOffset, const SharedPtr<Array<TDst>> &dst, int dstOffset, int count)
```


| معامل | الوصف |
| --- | --- |
| TSrc | نوع عناصر المصفوفة المصدر |
| TDst | نوع عناصر المصفوفة الوجهة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| src | const SharedPtr\<Array\<TSrc\>\>\& | المصفوفة المصدر |
| srcOffset | int | إزاحة بايت في المصفوفة المصدر التي يبدأ النسخ عندها |
| dst | const SharedPtr\<Array\<TDst\>\>\& | المصفوفة الوجهة |
| dstOffset | int | إزاحة بايت في مصفوفة الوجهة التي يبدأ عندها إدراج البيانات |
| عدد | int | عدد البايتات التي سيتم نسخها |

## انظر أيضًا

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const SharedPtr\<Array\<TSrc\>\>\&, int, const System::Details::ArrayView\<TDst\>\&, int, int) method


يفسر مصفوفتين محددتين ذات نوع كمصوفات بايت خام وينسخ البيانات من إحداهما إلى الأخرى.

```cpp
template<typename TSrc,typename TDst> static void System::Buffer::BlockCopy(const SharedPtr<Array<TSrc>> &src, int srcOffset, const System::Details::ArrayView<TDst> &dst, int dstOffset, int count)
```


| معامل | الوصف |
| --- | --- |
| TSrc | نوع عناصر المصفوفة المصدر |
| TDst | نوع عناصر عرض مصفوفة الوجهة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| src | const SharedPtr\<Array\<TSrc\>\>\& | المصفوفة المصدر |
| srcOffset | int | إزاحة بايت في المصفوفة المصدر التي يبدأ النسخ عندها |
| dst | const System::Details::ArrayView\<TDst\>\& | عرض مصفوفة الوجهة |
| dstOffset | int | إزاحة بايت في عرض مصفوفة الوجهة التي يبدأ عندها إدراج البيانات |
| عدد | int | عدد البايتات التي سيتم نسخها |

## انظر أيضًا

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const SharedPtr\<Array\<TSrc\>\>\&, int, const System::Details::StackArray\<TDst, ND\>\&, int, int) method


يفسر مصفوفتين محددتين ذات نوع كمصوفات بايت خام وينسخ البيانات من إحداهما إلى الأخرى.

```cpp
template<typename TSrc,typename TDst,std::size_t> static void System::Buffer::BlockCopy(const SharedPtr<Array<TSrc>> &src, int srcOffset, const System::Details::StackArray<TDst, ND> &dst, int dstOffset, int count)
```


| معامل | الوصف |
| --- | --- |
| TSrc | نوع عناصر المصفوفة المصدر |
| TDst | نوع عناصر مصفوفة المكدس الوجهة |
| ND | حجم مصفوفة المكدس الوجهة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| src | const SharedPtr\<Array\<TSrc\>\>\& | المصفوفة المصدر |
| srcOffset | int | إزاحة بايت في المصفوفة المصدر التي يبدأ النسخ عندها |
| dst | const System::Details::StackArray\<TDst, ND\>\& | مصفوفة المكدس الوجهة |
| dstOffset | int | إزاحة بايت في مصفوفة المكدس الوجهة التي يبدأ عندها إدراج البيانات |
| عدد | int | عدد البايتات التي سيتم نسخها |

## انظر أيضًا

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const SharedPtr\<ArrayBase\>\&, int, const SharedPtr\<ArrayBase\>\&, int, int) method


يفسر مصفوفتين محددتين كمصوفات بايت خام وينسخ البيانات من إحداهما إلى الأخرى.

```cpp
static void System::Buffer::BlockCopy(const SharedPtr<ArrayBase> &src, int srcOffset, const SharedPtr<ArrayBase> &dst, int dstOffset, int count)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| src | const SharedPtr\<ArrayBase\>\& | المصفوفة المصدر |
| srcOffset | int | إزاحة بايت في المصفوفة المصدر التي يبدأ النسخ عندها |
| dst | const SharedPtr\<ArrayBase\>\& | المصفوفة الوجهة |
| dstOffset | int | إزاحة بايت في مصفوفة الوجهة التي يبدأ عندها إدراج البيانات |
| عدد | int | عدد البايتات التي سيتم نسخها |

## انظر أيضًا

* Typedef [SharedPtr](../../sharedptr/)
* Class [ArrayBase](../../arraybase/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const System::Details::ArrayView\<TSrc\>\&, int, const SharedPtr\<Array\<TDst\>\>\&, int, int) method


يفسر مصفوفتين محددتين ذات نوع كمصوفات بايت خام وينسخ البيانات من إحداهما إلى الأخرى.

```cpp
template<typename TSrc,typename TDst> static void System::Buffer::BlockCopy(const System::Details::ArrayView<TSrc> &src, int srcOffset, const SharedPtr<Array<TDst>> &dst, int dstOffset, int count)
```


| معامل | الوصف |
| --- | --- |
| TSrc | نوع عناصر عرض مصفوفة المصدر |
| TDst | نوع عناصر المصفوفة الوجهة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| src | const System::Details::ArrayView\<TSrc\>\& | عرض مصفوفة المصدر |
| srcOffset | int | إزاحة بايت في عرض مصفوفة المصدر tho التي يبدأ عندها النسخ |
| dst | const SharedPtr\<Array\<TDst\>\>\& | المصفوفة الوجهة |
| dstOffset | int | إزاحة بايت في مصفوفة الوجهة التي يبدأ عندها إدراج البيانات |
| عدد | int | عدد البايتات التي سيتم نسخها |

## انظر أيضًا

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const System::Details::ArrayView\<TSrc\>\&, int, const System::Details::ArrayView\<TDst\>\&, int, int) method


يفسر مصفوفتين محددتين ذات نوع كمصوفات بايت خام وينسخ البيانات من إحداهما إلى الأخرى.

```cpp
template<typename TSrc,typename TDst> static void System::Buffer::BlockCopy(const System::Details::ArrayView<TSrc> &src, int srcOffset, const System::Details::ArrayView<TDst> &dst, int dstOffset, int count)
```


| معامل | الوصف |
| --- | --- |
| TSrc | نوع عناصر عرض مصفوفة المصدر |
| TDst | نوع عناصر عرض مصفوفة الوجهة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| src | const System::Details::ArrayView\<TSrc\>\& | عرض مصفوفة المصدر |
| srcOffset | int | إزاحة بايت في عرض مصفوفة المصدر tho التي يبدأ عندها النسخ |
| dst | const System::Details::ArrayView\<TDst\>\& | عرض مصفوفة الوجهة |
| dstOffset | int | إزاحة بايت في عرض مصفوفة الوجهة التي يبدأ عندها إدراج البيانات |
| عدد | int | عدد البايتات التي سيتم نسخها |

## انظر أيضًا

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const System::Details::StackArray\<TSrc, NS\>\&, int, const SharedPtr\<Array\<TDst\>\>\&, int, int) method


يفسر مصفوفتين محددتين ذات نوع كمصوفات بايت خام وينسخ البيانات من إحداهما إلى الأخرى.

```cpp
template<typename TSrc,std::size_t,typename TDst> static void System::Buffer::BlockCopy(const System::Details::StackArray<TSrc, NS> &src, int srcOffset, const SharedPtr<Array<TDst>> &dst, int dstOffset, int count)
```


| معامل | الوصف |
| --- | --- |
| TSrc | نوع عناصر مصفوفة المكدس المصدر |
| NS | حجم مصفوفة المكدس المصدر |
| TDst | نوع عناصر المصفوفة الوجهة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| src | const System::Details::StackArray\<TSrc, NS\>\& | مصفوفة المكدس المصدر |
| srcOffset | int | إزاحة بايت في مصفوفة المكدس المصدر tho التي يبدأ عندها النسخ |
| dst | const SharedPtr\<Array\<TDst\>\>\& | المصفوفة الوجهة |
| dstOffset | int | إزاحة بايت في مصفوفة الوجهة التي يبدأ عندها إدراج البيانات |
| عدد | int | عدد البايتات التي سيتم نسخها |

## انظر أيضًا

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const System::Details::StackArray\<TSrc, NS\>\&, int, const System::Details::StackArray\<TDst, ND\>\&, int, int) method


يفسر مصفوفتين محددتين ذات نوع كمصوفات بايت خام وينسخ البيانات من إحداهما إلى الأخرى.

```cpp
template<typename TSrc,std::size_t,typename TDst,std::size_t> static void System::Buffer::BlockCopy(const System::Details::StackArray<TSrc, NS> &src, int srcOffset, const System::Details::StackArray<TDst, ND> &dst, int dstOffset, int count)
```


| معامل | الوصف |
| --- | --- |
| TSrc | نوع عناصر مصفوفة المكدس المصدر |
| NS | حجم مصفوفة المكدس المصدر |
| TDst | نوع عناصر مصفوفة المكدس الوجهة |
| ND | حجم مصفوفة المكدس الوجهة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| src | const System::Details::StackArray\<TSrc, NS\>\& | مصفوفة المكدس المصدر |
| srcOffset | int | إزاحة بايت في مصفوفة المكدس المصدر tho التي يبدأ عندها النسخ |
| dst | const System::Details::StackArray\<TDst, ND\>\& | مصفوفة المكدس الوجهة |
| dstOffset | int | إزاحة بايت في مصفوفة المكدس الوجهة التي يبدأ عندها إدراج البيانات |
| عدد | int | عدد البايتات التي سيتم نسخها |

## انظر أيضًا

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const uint8_t *, int, uint8_t *, int, int) method


ينسخ عددًا محددًا من البايتات من المخزن المؤقت المصدر إلى المخزن المؤقت الوجهة.

```cpp
static void System::Buffer::BlockCopy(const uint8_t *src, int srcOffset, uint8_t *dst, int dstOffset, int count)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| src | const uint8_t * | مؤشر إلى مخزن المصدر |
| srcOffset | int | إزاحة بايت في مخزن المصدر التي يبدأ عندها النسخ |
| dst | uint8_t * | مؤشر إلى مخزن الوجهة |
| dstOffset | int | إزاحة بايت في مخزن الوجهة حيث يبدأ إدراج البيانات |
| عدد | int | عدد البايتات التي سيتم نسخها |

## انظر أيضًا

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
