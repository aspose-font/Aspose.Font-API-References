---
title: "System::IO::Stream::Write method"
linktitle: "Write"
second_title: "Aspose.Font C++ için"
description: "System::IO::Stream::Write yöntemi. Belirtilen bayt dizisinden belirtilen alt aralığı C++'ta akışa yazar."
type: docs
weight: 2600
url: /tr/cpp/system.io/stream/write/
---
## Stream::Write(const ArrayPtr\<uint8_t\>\&, int32_t, int32_t) method


Belirtilen bayt dizisinden belirtilen bayt alt aralığını akışa yazar.

```cpp
virtual void System::IO::Stream::Write(const ArrayPtr<uint8_t> &buffer, int32_t offset, int32_t count)=0
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tampon | const ArrayPtr\<uint8_t\>\& | Yazılacak baytları içeren dizi |
| ofset | int32_t | **buffer** içinde yazılacak alt aralığın başladığı öğenin 0 tabanlı indeksi |
| sayım | int32_t | Yazılacak alt aralıktaki öğe sayısı |

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Stream](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## Stream::Write(const System::Details::ArrayView\<uint8_t\>\&, int32_t, int32_t) method


Belirtilen bayt dizisinden belirtilen bayt alt aralığını akışa yazar.

```cpp
virtual void System::IO::Stream::Write(const System::Details::ArrayView<uint8_t> &buffer, int32_t offset, int32_t count)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tampon | const System::Details::ArrayView\<uint8_t\>\& | Yazılacak baytları içeren dizi görünümü |
| ofset | int32_t | **buffer** içinde yazılacak alt aralığın başladığı öğenin 0 tabanlı indeksi |
| sayım | int32_t | Yazılacak alt aralıktaki öğe sayısı |

## Ayrıca Bakınız

* Class [Stream](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## Stream::Write(const System::Details::StackArray\<uint8_t, N\>\&, int32_t, int32_t) method


Belirtilen bayt dizisinden belirtilen bayt alt aralığını akışa yazar.

```cpp
template<std::size_t> void System::IO::Stream::Write(const System::Details::StackArray<uint8_t, N> &buffer, int32_t offset, int32_t count)
```


| Parametre | Açıklama |
| --- | --- |
| N | Yığın dizisinin boyutu |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tampon | const System::Details::StackArray\<uint8_t, N\>\& | Yazılacak baytları içeren yığın dizisi |
| ofset | int32_t | **buffer** içinde yazılacak alt aralığın başladığı öğenin 0 tabanlı indeksi |
| sayım | int32_t | Yazılacak alt aralıktaki öğe sayısı |

## Ayrıca Bakınız

* Class [Stream](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## Stream::Write(const System::ReadOnlySpan\<uint8_t\>\&) method


Belirtilen bayt aralığından belirtilen bayt alt aralığını akışa yazar.

```cpp
virtual void System::IO::Stream::Write(const System::ReadOnlySpan<uint8_t> &buffer)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tampon | const System::ReadOnlySpan\<uint8_t\>\& | Yazılan baytları okumak için bayt aralığı |

## Ayrıca Bakınız

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Stream](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
