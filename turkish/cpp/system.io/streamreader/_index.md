---
title: "System::IO::StreamReader sınıfı"
linktitle: "StreamReader"
second_title: "Aspose.Font C++ için"
description: "System::IO::StreamReader sınıfı. Bayt akışından karakter okuyan bir okuyucuyu temsil eder. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Yığını üzerinde veya operator new kullanarak bu tipin örneği oluşturulmaz, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıf her zaman System::SmartPtr işaretçisiyle sarılmalı ve bu işaretçi C++'ta fonksiyonlara argüman olarak geçirilmelidir."
type: docs
weight: 2200
url: /tr/cpp/system.io/streamreader/
---
## StreamReader class


Bayt akışından karakter okuyan bir okuyucuyu temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Yığını üzerinde veya operator new kullanarak bu tipin örneği oluşturulmaz, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıf her zaman [System::SmartPtr](../../system/smartptr/) işaretçisiyle sarılmalı ve bu işaretçi fonksiyonlara argüman olarak geçirilmelidir.

```cpp
class StreamReader : public System::IO::TextReader
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Close](./close/)() override | Mevcut ve temel akışları kapatır. |
| [Dispose](./dispose/)() override | Mevcut nesne tarafından kullanılan tüm kaynakları serbest bırakır ve altında yatan akışı kapatır. |
| [get_BaseStream](./get_basestream/)() const | Temel akışı temsil eden bir nesneye ortak işaretçi döndürür. |
| [get_CurrentEncoding](./get_currentencoding/)() | Şu anda kullanılan kodlamayı döndürür. |
| [get_EndOfStream](./get_endofstream/)() | Akışın sonuna ulaşılıp ulaşılmadığını gösteren bir değer döndürür. |
| [Peek](./peek/)() override | Akışın okuma imlecini değiştirmeden akıştan tek bir karakter okur. |
| [Read](./read/)() override | Akıştan tek bir karakter okur. |
| [Read](./read/)(ArrayPtr\<char_t\>, int, int) override | Akıştan belirtilen sayıda karakteri okur, bunları UTF-16 kodlamasına dönüştürür ve elde edilen UTF-16 karakterlerini belirtilen konumdan başlayarak belirtilen karakter dizisine yazar. |
| [ReadLine](./readline/)() override | Akıştan karakterleri mevcut satırın sonuna kadar okur. |
| [ReadToEnd](./readtoend/)() override | Akıştan karakterleri akışın sonuna kadar okur. |
| [StreamReader](./streamreader/)(const SharedPtr\<Stream\>\&) | Belirtilen temel akışı UTF-8 kodlamasıyla ve varsayılan 1024 bayt boyutundaki bir tampon kullanarak karakter okuyan bir [StreamReader](./) nesnesi oluşturur. |
| [StreamReader](./streamreader/)(const SharedPtr\<Stream\>\&, bool) | Belirtilen temel akışı UTF-8 kodlamasıyla ve varsayılan 1024 bayt boyutundaki bir tampon kullanarak karakter okuyan bir [StreamReader](./) nesnesi oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir. |
| [StreamReader](./streamreader/)(const SharedPtr\<Stream\>\&, const EncodingPtr\&) | Belirtilen temel akışı belirtilen kodlamayla ve varsayılan 1024 bayt boyutundaki bir tampon kullanarak karakter okuyan bir [StreamReader](./) nesnesi oluşturur. |
| [StreamReader](./streamreader/)(const SharedPtr\<Stream\>\&, const EncodingPtr\&, bool) | Belirtilen temel akışı belirtilen kodlamayla ve varsayılan 1024 bayt boyutundaki bir tampon kullanarak karakter okuyan bir [StreamReader](./) nesnesi oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir. |
| [StreamReader](./streamreader/)(const SharedPtr\<Stream\>\&, const EncodingPtr\&, bool, int) | Belirtilen temel akışı belirtilen kodlamayla ve belirtilen boyuttaki bir tampon kullanarak karakter okuyan bir [StreamReader](./) nesnesi oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir. |
| [StreamReader](./streamreader/)(const SharedPtr\<Stream\>\&, const EncodingPtr\&, bool, int, bool) | Belirtilen temel akışı belirtilen kodlamayla ve belirtilen boyuttaki bir tampon kullanarak karakter okuyan bir [StreamReader](./) nesnesi oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir. |
| [StreamReader](./streamreader/)(const System::String\&) | Belirtilen dosyayı UTF-8 kodlamasıyla ve varsayılan 4096 bayt boyutundaki bir tampon kullanarak karakter okuyan bir [StreamReader](./) nesnesi oluşturur. |
| [StreamReader](./streamreader/)(const System::String\&, bool) | Belirtilen dosyayı UTF-8 kodlamasıyla ve varsayılan 4096 bayt boyutundaki bir tampon kullanarak karakter okuyan bir [StreamReader](./) nesnesi oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir. |
| [StreamReader](./streamreader/)(const System::String\&, const EncodingPtr\&) | Belirtilen dosyayı belirtilen kodlamayla ve varsayılan 4096 bayt boyutundaki bir tampon kullanarak karakter okuyan bir [StreamReader](./) nesnesi oluşturur. |
| [StreamReader](./streamreader/)(const System::String\&, const EncodingPtr\&, bool) | Belirtilen kodlamayı kullanarak ve varsayılan 4096 bayt boyutundaki bir tamponla, belirtilen temel akıştan karakter okuyan bir [StreamReader](./) nesnesinin bir örneğini oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir. |
| [StreamReader](./streamreader/)(const System::String\&, const EncodingPtr\&, bool, int) | Belirtilen kodlamayı kullanarak ve belirtilen boyuttaki bir tamponla, belirtilen dosyadan karakter okuyan bir [StreamReader](./) nesnesinin bir örneğini oluşturur. Bir parametre, bayt sırası işareti algılamasının etkinleştirilip etkinleştirilmeyeceğini belirtir. |
| [~StreamReader](./~streamreader/)() | Yıkıcı. |
## Ayrıca Bakınız

* Class [TextReader](../textreader/)
* Namespace [System::IO](../)
* Library [Aspose.Font for C++](../../)
