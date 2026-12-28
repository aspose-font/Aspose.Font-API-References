---
title: "System::Buffers::ArrayPool::Return metodu"
linktitle: "Dön"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::ArrayPool::Return method. Daha önce kiralanmış bir tamponu C++'ta havuza geri döndürür."
type: docs
weight: 300
url: /tr/cpp/system.buffers/arraypool/return/
---
## ArrayPool::Return method


Daha önce kiralanmış bir tamponu havuza geri döndürür.

```cpp
void System::Buffers::ArrayPool<T>::Return(const ArrayPtr<T> &array, bool clearArray=false)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| array | const ArrayPtr\<T\>\& | Daha önce [Rent()](../rent/) üzerinden elde edilen tampon. |
| clearArray | bool | Doğru ise, tampon içeriği havuza eklenmeden önce temizlenir. |
## Açıklamalar



Bu havuzun yapılandırmasıyla uzunluğu eşleşmeyen diziler (ör. [Rent()](../rent/) tarafından m_maxArrayLength değerinin ötesinde tahsis edilenler veya başka bir havuzdan gelenler) havuza eklenmez ve yalnızca referans sayımı / [GC](../../../system/gc/) mekanizmasıyla serbest bırakılır.

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
