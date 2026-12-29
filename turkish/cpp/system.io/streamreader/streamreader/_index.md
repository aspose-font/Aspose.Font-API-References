---
title: "System::IO::StreamReader::StreamReader yapıcı"
linktitle: "StreamReader"
second_title: "Aspose.Font C++ için"
description: "System::IO::StreamReader::StreamReader yapıcı. C++'da UTF-8 kodlamasını ve varsayılan 1024 bayt boyutundaki bir tamponu kullanarak belirtilen temel akıştan karakter okuyan bir StreamReader nesnesi örneği oluşturur."
type: docs
weight: 100
url: /tr/cpp/system.io/streamreader/streamreader/
---
## StreamReader::StreamReader(const SharedPtr\<Stream\>\&) constructor


Belirtilen temel akıştan UTF-8 kodlamasını ve varsayılan 1024 bayt boyutundaki bir tamponu kullanarak karakter okuyan bir [StreamReader](../) nesnesi örneği oluşturur.

```cpp
System::IO::StreamReader::StreamReader(const SharedPtr<Stream> &stream)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | const SharedPtr\<Stream\>\& | Karakterlerin okunacağı temel akış |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const SharedPtr\<Stream\>\&, bool) constructor


Belirtilen temel akıştan UTF-8 kodlamasını ve varsayılan 1024 bayt boyutundaki bir tamponu kullanarak karakter okuyan bir [StreamReader](../) nesnesi örneği oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir.

```cpp
System::IO::StreamReader::StreamReader(const SharedPtr<Stream> &stream, bool detectEncodingFromByteOrderMarks)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | const SharedPtr\<Stream\>\& | Karakterlerin okunacağı temel akış |
| detectEncodingFromByteOrderMarks | bool | Akışın başında bayt sırası işaretlerini aramak için true, aksi takdirde false |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const SharedPtr\<Stream\>\&, const EncodingPtr\&) constructor


Belirtilen temel akıştan belirtilen kodlamayı ve varsayılan 1024 bayt boyutundaki bir tamponu kullanarak karakter okuyan bir [StreamReader](../) nesnesi örneği oluşturur.

```cpp
System::IO::StreamReader::StreamReader(const SharedPtr<Stream> &stream, const EncodingPtr &encoding)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | const SharedPtr\<Stream\>\& | Karakterlerin okunacağı temel akış |
| kodlama | const EncodingPtr\& | Kullanılacak kodlama |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const SharedPtr\<Stream\>\&, const EncodingPtr\&, bool) constructor


Belirtilen temel akıştan belirtilen kodlamayı ve varsayılan 1024 bayt boyutundaki bir tamponu kullanarak karakter okuyan bir [StreamReader](../) nesnesi örneği oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir.

```cpp
System::IO::StreamReader::StreamReader(const SharedPtr<Stream> &stream, const EncodingPtr &encoding, bool detectEncodingFromByteOrderMarks)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | const SharedPtr\<Stream\>\& | Karakterlerin okunacağı temel akış |
| kodlama | const EncodingPtr\& | Kullanılacak kodlama |
| detectEncodingFromByteOrderMarks | bool | Akışın başında bayt sırası işaretlerini aramak için true, aksi takdirde false |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const SharedPtr\<Stream\>\&, const EncodingPtr\&, bool, int) constructor


Belirtilen temel akıştan belirtilen kodlamayı ve belirtilen boyuttaki bir tamponu kullanarak karakter okuyan bir [StreamReader](../) nesnesi örneği oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir.

```cpp
System::IO::StreamReader::StreamReader(const SharedPtr<Stream> &stream, const EncodingPtr &encoding, bool detectEncodingFromByteOrderMarks, int bufferSize)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | const SharedPtr\<Stream\>\& | Karakterlerin okunacağı temel akış |
| kodlama | const EncodingPtr\& | Kullanılacak kodlama |
| detectEncodingFromByteOrderMarks | bool | Akışın başında bayt sırası işaretlerini aramak için true, aksi takdirde false |
| bufferSize | int | Tamponun minimum boyutu (bayt cinsinden) |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const SharedPtr\<Stream\>\&, const EncodingPtr\&, bool, int, bool) constructor


Belirtilen temel akıştan belirtilen kodlamayı ve belirtilen boyuttaki bir tamponu kullanarak karakter okuyan bir [StreamReader](../) nesnesi örneği oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir.

```cpp
System::IO::StreamReader::StreamReader(const SharedPtr<Stream> &stream, const EncodingPtr &encoding, bool detectEncodingFromByteOrderMarks, int bufferSize, bool leaveOpen)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| stream | const SharedPtr\<Stream\>\& | Karakterlerin okunacağı temel akış |
| kodlama | const EncodingPtr\& | Kullanılacak kodlama |
| detectEncodingFromByteOrderMarks | bool | Akışın başında bayt sırası işaretlerini aramak için true, aksi takdirde false |
| bufferSize | int | Tamponun minimum boyutu (bayt cinsinden) |
| leaveOpen | bool | Okuyucu iptal edildiğinde akışın kapatılmamasını söyler |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const System::String\&) constructor


Belirtilen dosyadan UTF-8 kodlamasını ve varsayılan 4096 bayt boyutundaki bir tamponu kullanarak karakter okuyan bir [StreamReader](../) nesnesi örneği oluşturur.

```cpp
System::IO::StreamReader::StreamReader(const System::String &path)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | const System::String\& | Karakterlerin okunacağı dosyanın yolu |

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const System::String\&, bool) constructor


Belirtilen dosyadan UTF-8 kodlamasını ve varsayılan 4096 bayt boyutundaki bir tamponu kullanarak karakter okuyan bir [StreamReader](../) nesnesi örneği oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir.

```cpp
System::IO::StreamReader::StreamReader(const System::String &path, bool detectEncodingFromByteOrderMarks)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | const System::String\& | Karakterlerin okunacağı dosyanın yolu |
| detectEncodingFromByteOrderMarks | bool | Dosyanın başında bayt sırası işaretlerini aramak için true, aksi takdirde false |

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const System::String\&, const EncodingPtr\&) constructor


Belirtilen dosyadan belirtilen kodlamayı ve varsayılan 4096 bayt boyutundaki bir tamponu kullanarak karakter okuyan bir [StreamReader](../) nesnesi örneği oluşturur.

```cpp
System::IO::StreamReader::StreamReader(const System::String &path, const EncodingPtr &encoding)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | const System::String\& | Karakterlerin okunacağı dosyanın yolu |
| kodlama | const EncodingPtr\& | Kullanılacak kodlama |

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const System::String\&, const EncodingPtr\&, bool) constructor


Belirtilen temel akıştan belirtilen kodlamayı ve varsayılan 4096 bayt boyutundaki bir tamponu kullanarak karakter okuyan bir [StreamReader](../) nesnesi örneği oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir.

```cpp
System::IO::StreamReader::StreamReader(const System::String &path, const EncodingPtr &encoding, bool detectEncodingFromByteOrderMarks)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | const System::String\& | Karakterlerin okunacağı dosyanın yolu |
| kodlama | const EncodingPtr\& | Kullanılacak kodlama |
| detectEncodingFromByteOrderMarks | bool | Dosyanın başında bayt sırası işaretlerini aramak için true, aksi takdirde false |

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const System::String\&, const EncodingPtr\&, bool, int) constructor


Belirtilen dosyadan belirtilen kodlamayı ve belirtilen boyuttaki bir tamponu kullanarak karakter okuyan bir [StreamReader](../) nesnesi örneği oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir.

```cpp
System::IO::StreamReader::StreamReader(const System::String &path, const EncodingPtr &encoding, bool detectEncodingFromByteOrderMarks, int bufferSize)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | const System::String\& | Karakterlerin okunacağı dosyanın yolu |
| kodlama | const EncodingPtr\& | Kullanılacak kodlama |
| detectEncodingFromByteOrderMarks | bool | Dosyanın başında bayt sırası işaretlerini aramak için true, aksi takdirde false |
| bufferSize | int | Tamponun minimum boyutu (bayt cinsinden) |

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
