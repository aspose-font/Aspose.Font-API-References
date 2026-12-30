---
title: "System::Buffer::BlockCopy yöntemi"
linktitle: "BlockCopy"
second_title: "Aspose.Font C++ için"
description: "System::Buffer::BlockCopy yöntemi. Belirtilen iki tipli diziyi ham bayt dizileri olarak yorumlar ve C++'ta birinden diğerine veri kopyalar."
type: docs
weight: 100
url: /tr/cpp/system/buffer/blockcopy/
---
## Buffer::BlockCopy(const SharedPtr\<Array\<TSrc\>\>\&, int, const SharedPtr\<Array\<TDst\>\>\&, int, int) method


Belirtilen iki tipli diziyi ham bayt dizileri olarak yorumlar ve verileri birinden diğerine kopyalar.

```cpp
template<typename TSrc,typename TDst> static void System::Buffer::BlockCopy(const SharedPtr<Array<TSrc>> &src, int srcOffset, const SharedPtr<Array<TDst>> &dst, int dstOffset, int count)
```


| Parametre | Açıklama |
| --- | --- |
| TSrc | Kaynak dizinin eleman türü |
| TDst | Hedef dizinin eleman türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| src | const SharedPtr\<Array\<TSrc\>\>\& | Kaynak dizi |
| srcOffset | int | Kopyalamanın başladığı kaynak dizideki bayt ofseti |
| dst | const SharedPtr\<Array\<TDst\>\>\& | Hedef dizi |
| dstOffset | int | Veri eklemeye başlanacak hedef dizi içindeki bir byte offseti |
| sayım | int | Kopyalanacak byte sayısı |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const SharedPtr\<Array\<TSrc\>\>\&, int, const System::Details::ArrayView\<TDst\>\&, int, int) method


Belirtilen iki tipli diziyi ham bayt dizileri olarak yorumlar ve verileri birinden diğerine kopyalar.

```cpp
template<typename TSrc,typename TDst> static void System::Buffer::BlockCopy(const SharedPtr<Array<TSrc>> &src, int srcOffset, const System::Details::ArrayView<TDst> &dst, int dstOffset, int count)
```


| Parametre | Açıklama |
| --- | --- |
| TSrc | Kaynak dizinin eleman türü |
| TDst | Hedef dizi görünümünün öğe tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| src | const SharedPtr\<Array\<TSrc\>\>\& | Kaynak dizi |
| srcOffset | int | Kopyalamanın başladığı kaynak dizideki bayt ofseti |
| dst | const System::Details::ArrayView\<TDst\>\& | Hedef dizi görünümü |
| dstOffset | int | Veri eklemeye başlanacak hedef dizi görünümündeki bir byte offseti |
| sayım | int | Kopyalanacak byte sayısı |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const SharedPtr\<Array\<TSrc\>\>\&, int, const System::Details::StackArray\<TDst, ND\>\&, int, int) method


Belirtilen iki tipli diziyi ham bayt dizileri olarak yorumlar ve verileri birinden diğerine kopyalar.

```cpp
template<typename TSrc,typename TDst,std::size_t> static void System::Buffer::BlockCopy(const SharedPtr<Array<TSrc>> &src, int srcOffset, const System::Details::StackArray<TDst, ND> &dst, int dstOffset, int count)
```


| Parametre | Açıklama |
| --- | --- |
| TSrc | Kaynak dizinin eleman türü |
| TDst | Hedef yığın dizisinin öğe tipi |
| ND | Hedef yığın dizisinin boyutu |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| src | const SharedPtr\<Array\<TSrc\>\>\& | Kaynak dizi |
| srcOffset | int | Kopyalamanın başladığı kaynak dizideki bayt ofseti |
| dst | const System::Details::StackArray\<TDst, ND\>\& | Hedef yığın dizisi |
| dstOffset | int | Veri eklemeye başlanacak hedef yığın dizisindeki bir byte offseti |
| sayım | int | Kopyalanacak byte sayısı |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const SharedPtr\<ArrayBase\>\&, int, const SharedPtr\<ArrayBase\>\&, int, int) method


Belirtilen iki diziyi ham bayt dizileri olarak yorumlar ve verileri birinden diğerine kopyalar.

```cpp
static void System::Buffer::BlockCopy(const SharedPtr<ArrayBase> &src, int srcOffset, const SharedPtr<ArrayBase> &dst, int dstOffset, int count)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| src | const SharedPtr\<ArrayBase\>\& | Kaynak dizi |
| srcOffset | int | Kopyalamanın başladığı kaynak dizideki bayt ofseti |
| dst | const SharedPtr\<ArrayBase\>\& | Hedef dizi |
| dstOffset | int | Veri eklemeye başlanacak hedef dizi içindeki bir byte offseti |
| sayım | int | Kopyalanacak byte sayısı |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../sharedptr/)
* Class [ArrayBase](../../arraybase/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const System::Details::ArrayView\<TSrc\>\&, int, const SharedPtr\<Array\<TDst\>\>\&, int, int) method


Belirtilen iki tipli diziyi ham bayt dizileri olarak yorumlar ve verileri birinden diğerine kopyalar.

```cpp
template<typename TSrc,typename TDst> static void System::Buffer::BlockCopy(const System::Details::ArrayView<TSrc> &src, int srcOffset, const SharedPtr<Array<TDst>> &dst, int dstOffset, int count)
```


| Parametre | Açıklama |
| --- | --- |
| TSrc | Kaynak dizi görünümünün öğe tipi |
| TDst | Hedef dizinin eleman türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| src | const System::Details::ArrayView\<TSrc\>\& | Kaynak dizi görünümü |
| srcOffset | int | Kopyalamanın başladığı kaynak dizi görünümündeki bir byte offseti |
| dst | const SharedPtr\<Array\<TDst\>\>\& | Hedef dizi |
| dstOffset | int | Veri eklemeye başlanacak hedef dizi içindeki bir byte offseti |
| sayım | int | Kopyalanacak byte sayısı |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const System::Details::ArrayView\<TSrc\>\&, int, const System::Details::ArrayView\<TDst\>\&, int, int) method


Belirtilen iki tipli diziyi ham bayt dizileri olarak yorumlar ve verileri birinden diğerine kopyalar.

```cpp
template<typename TSrc,typename TDst> static void System::Buffer::BlockCopy(const System::Details::ArrayView<TSrc> &src, int srcOffset, const System::Details::ArrayView<TDst> &dst, int dstOffset, int count)
```


| Parametre | Açıklama |
| --- | --- |
| TSrc | Kaynak dizi görünümünün öğe tipi |
| TDst | Hedef dizi görünümünün öğe tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| src | const System::Details::ArrayView\<TSrc\>\& | Kaynak dizi görünümü |
| srcOffset | int | Kopyalamanın başladığı kaynak dizi görünümündeki bir byte offseti |
| dst | const System::Details::ArrayView\<TDst\>\& | Hedef dizi görünümü |
| dstOffset | int | Veri eklemeye başlanacak hedef dizi görünümündeki bir byte offseti |
| sayım | int | Kopyalanacak byte sayısı |

## Ayrıca Bakınız

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const System::Details::StackArray\<TSrc, NS\>\&, int, const SharedPtr\<Array\<TDst\>\>\&, int, int) method


Belirtilen iki tipli diziyi ham bayt dizileri olarak yorumlar ve verileri birinden diğerine kopyalar.

```cpp
template<typename TSrc,std::size_t,typename TDst> static void System::Buffer::BlockCopy(const System::Details::StackArray<TSrc, NS> &src, int srcOffset, const SharedPtr<Array<TDst>> &dst, int dstOffset, int count)
```


| Parametre | Açıklama |
| --- | --- |
| TSrc | Kaynak yığın dizisinin öğe tipi |
| NS | Kaynak yığın dizisinin boyutu |
| TDst | Hedef dizinin eleman türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| src | const System::Details::StackArray\<TSrc, NS\>\& | The source stack array |
| srcOffset | int | A byte offset in the tho source stack array at which copying starts |
| dst | const SharedPtr\<Array\<TDst\>\>\& | Hedef dizi |
| dstOffset | int | Veri eklemeye başlanacak hedef dizi içindeki bir byte offseti |
| sayım | int | Kopyalanacak byte sayısı |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const System::Details::StackArray\<TSrc, NS\>\&, int, const System::Details::StackArray\<TDst, ND\>\&, int, int) method


Belirtilen iki tipli diziyi ham bayt dizileri olarak yorumlar ve verileri birinden diğerine kopyalar.

```cpp
template<typename TSrc,std::size_t,typename TDst,std::size_t> static void System::Buffer::BlockCopy(const System::Details::StackArray<TSrc, NS> &src, int srcOffset, const System::Details::StackArray<TDst, ND> &dst, int dstOffset, int count)
```


| Parametre | Açıklama |
| --- | --- |
| TSrc | Kaynak yığın dizisinin öğe tipi |
| NS | Kaynak yığın dizisinin boyutu |
| TDst | Hedef yığın dizisinin öğe tipi |
| ND | Hedef yığın dizisinin boyutu |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| src | const System::Details::StackArray\<TSrc, NS\>\& | The source stack array |
| srcOffset | int | A byte offset in the tho source stack array at which copying starts |
| dst | const System::Details::StackArray\<TDst, ND\>\& | Hedef yığın dizisi |
| dstOffset | int | Veri eklemeye başlanacak hedef yığın dizisindeki bir byte offseti |
| sayım | int | Kopyalanacak byte sayısı |

## Ayrıca Bakınız

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const uint8_t *, int, uint8_t *, int, int) method


Belirtilen sayıda baytı kaynak tamponundan hedef tamponuna kopyalar.

```cpp
static void System::Buffer::BlockCopy(const uint8_t *src, int srcOffset, uint8_t *dst, int dstOffset, int count)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| src | const uint8_t * | Pointer to the source buffer |
| srcOffset | int | A byte offset in source buffer at which copying starts |
| dst | uint8_t * | Pointer to the destination buffer |
| dstOffset | int | A byte offset in the destination buffer at which to start inserting data |
| sayım | int | Kopyalanacak byte sayısı |

## Ayrıca Bakınız

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
