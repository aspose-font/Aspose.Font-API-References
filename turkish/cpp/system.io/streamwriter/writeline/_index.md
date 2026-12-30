---
title: "System::IO::StreamWriter::WriteLine metodu"
linktitle: "WriteLine"
second_title: "Aspose.Font C++ için"
description: "System::IO::StreamWriter::WriteLine metodu. C++'ta akışa satır sonlandırıcı karakterlerini yazar."
type: docs
weight: 1100
url: /tr/cpp/system.io/streamwriter/writeline/
---
## StreamWriter::WriteLine() method


Satır sonu karakterlerini akışa yazar.

```cpp
void System::IO::StreamWriter::WriteLine() override
```

## Ayrıca Bakınız

* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::WriteLine(const ArrayPtr\<char_t\>\&) method


Belirtilen diziden tüm karakterleri, ardından satır sonu karakterlerini akışa yazar.

```cpp
void System::IO::StreamWriter::WriteLine(const ArrayPtr<char_t> &buffer) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tampon | const ArrayPtr\<char_t\>\& | Yazılacak karakterleri içeren dizi |

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::WriteLine(const ArrayPtr\<char_t\>\&, int32_t, int32_t) method


Belirtilen karakter dizisinden UTF-16 karakterlerinin belirtilen alt aralığını, ardından satır sonu karakterlerini akışa yazar.

```cpp
void System::IO::StreamWriter::WriteLine(const ArrayPtr<char_t> &buffer, int32_t index, int32_t count) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tampon | const ArrayPtr\<char_t\>\& | Yazılacak karakterleri içeren dizi |
| indeks | int32_t | Yazılacak alt aralığın başladığı **buffer** içindeki öğenin 0 tabanlı indeksi |
| sayım | int32_t | Yazılacak alt aralıktaki karakter sayısı; -1, alt aralığın **buffer** dizisinin sonuna kadar sürdüğünü belirtir |

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::WriteLine(const char_t *) method


Belirtilen c-dizgisini, ardından satır sonu karakterlerini akışa yazar.

```cpp
void System::IO::StreamWriter::WriteLine(const char_t *buffer) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tampon | const char_t * | Yazılacak c-dizgisi |

## Ayrıca Bakınız

* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::WriteLine(const SharedPtr\<Object\>\&) method


Belirtilen nesnenin dize temsilini, ardından satır sonu karakterlerini akışa yazar.

```cpp
void System::IO::StreamWriter::WriteLine(const SharedPtr<Object> &obj) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const SharedPtr\<Object\>\& | Yazılacak nesne |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::WriteLine(const String\&) method


Belirtilen dizeyi, ardından satır sonu karakterlerini akışa yazar.

```cpp
void System::IO::StreamWriter::WriteLine(const String &value) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const String\& | Yazılacak dize |

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::WriteLine(const System::SharedPtr\<T\>\&) method


Belirtilen nesnenin dize temsilini, ardından satır sonu karakterlerini akışa yazar.

```cpp
template<typename T> void System::IO::StreamWriter::WriteLine(const System::SharedPtr<T> &obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | Objenin türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const System::SharedPtr\<T\>\& | Yazılacak nesne |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
