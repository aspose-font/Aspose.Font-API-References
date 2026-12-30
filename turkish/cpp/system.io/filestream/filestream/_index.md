---
title: "System::IO::FileStream::FileStream yapıcı"
linktitle: "FileStream"
second_title: "Aspose.Font C++ için"
description: "C++'ta System::IO::FileStream sınıfının FileStream yapıcısını nasıl kullanılır?"
type: docs
weight: 100
url: /tr/cpp/system.io/filestream/filestream/
---
## FileStream::FileStream(const FileStream\&) constructor




```cpp
System::IO::FileStream::FileStream(const FileStream &)=delete
```

## Ayrıca Bakınız

* Class [FileStream](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## FileStream::FileStream(const String\&, FileMode) constructor


Belirtilen parametrelerle yeni bir [FileStream](../) sınıfı örneği oluşturur ve başlatır.

```cpp
System::IO::FileStream::FileStream(const String &path, FileMode mode)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | const String\& | Açılacak dosyanın yolu. |
| mod | FileMode | Dosyanın açılacağı modu belirtir. |

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Enum [FileMode](../../filemode/)
* Class [FileStream](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## FileStream::FileStream(const String\&, FileMode, FileAccess, FileShare, int32_t, bool) constructor


Belirtilen parametrelerle yeni bir [FileStream](../) sınıfı örneği oluşturur ve başlatır.

```cpp
System::IO::FileStream::FileStream(const String &path, FileMode mode, FileAccess access, FileShare share, int32_t buffer_size, bool useAsync)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | const String\& | Açılacak dosyanın yolu. |
| mod | FileMode | Dosyanın açılacağı modu belirtir. |
| access | FileAccess | İstenen erişim türü. |
| share | FileShare | Açılan dosyaya diğer [FileStream](../) nesnelerinin sahip olduğu erişim türü. |
| buffer_size | int32_t | Okuma ve yazma işlemleri sırasında tamponlanan bayt sayısı. |
| useAsync | bool | Asenkron I/O mu yoksa senkron I/O mu kullanılacağını belirtir. |
## Açıklamalar



Altta yatan işletim sistemi asenkron I/O'yu desteklemeyebilir.

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Enum [FileMode](../../filemode/)
* Enum [FileAccess](../../fileaccess/)
* Enum [FileShare](../../fileshare/)
* Class [FileStream](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## FileStream::FileStream(const String\&, FileMode, FileAccess, FileShare, int32_t, FileOptions) constructor


Belirtilen parametrelerle yeni bir [FileStream](../) sınıfı örneği oluşturur ve başlatır.

```cpp
System::IO::FileStream::FileStream(const String &path, FileMode mode, FileAccess access, FileShare share=FileShare::Read, int32_t buffer_size=DefaultBufferSize, FileOptions options=FileOptions::SequentialScan)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | const String\& | Açılacak dosyanın yolu. |
| mod | FileMode | Dosyanın açılacağı modu belirtir. |
| access | FileAccess | İstenen erişim türü. |
| share | FileShare | Açılan dosyaya diğer [FileStream](../) nesnelerinin sahip olduğu erişim türü. |
| buffer_size | int32_t | Okuma ve yazma işlemleri sırasında tamponlanan bayt sayısı. |
| options | FileOptions | Ek seçenekler. |

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Enum [FileMode](../../filemode/)
* Enum [FileAccess](../../fileaccess/)
* Enum [FileShare](../../fileshare/)
* Enum [FileOptions](../../fileoptions/)
* Class [FileStream](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
