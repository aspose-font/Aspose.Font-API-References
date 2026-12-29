---
title: "System::IO::DirectoryInfo::EnumerateDirectories metodu"
linktitle: "EnumerateDirectories"
second_title: "Aspose.Font C++ için"
description: "System::IO::DirectoryInfo::EnumerateDirectories metodu. C++'ta geçerli nesne tarafından temsil edilen dizinde bulunan tüm dizinleri içeren yinelenebilir bir koleksiyon döndürür."
type: docs
weight: 500
url: /tr/cpp/system.io/directoryinfo/enumeratedirectories/
---
## DirectoryInfo::EnumerateDirectories() method


Geçerli nesne tarafından temsil edilen dizinde bulunan tüm dizinleri içeren yinelenebilir bir koleksiyon döndürür.

```cpp
SharedPtr<IEnumerable<DirectoryInfoPtr>> System::IO::DirectoryInfo::EnumerateDirectories()
```

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [DirectoryInfoPtr](../../../system/directoryinfoptr/)
* Class [DirectoryInfo](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## DirectoryInfo::EnumerateDirectories(const String\&) method


Geçerli nesne tarafından temsil edilen dizinde belirtilen arama kriterlerini karşılayan dizinleri arar.

```cpp
SharedPtr<IEnumerable<DirectoryInfoPtr>> System::IO::DirectoryInfo::EnumerateDirectories(const String &searchPattern)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| searchPattern | const String\& | Aranacak dizinlerin ad deseni |

### ReturnValue

Adı **searchPattern** ile eşleşen bulunan dizinleri temsil eden [DirectoryInfo](../) nesnelerine ortak işaretçilerin sayılabilir koleksiyonu

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [DirectoryInfoPtr](../../../system/directoryinfoptr/)
* Class [String](../../../system/string/)
* Class [DirectoryInfo](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## DirectoryInfo::EnumerateDirectories(const String\&, SearchOption) method


Geçerli nesne tarafından temsil edilen dizinde veya geçerli nesne tarafından temsil edilen dizinde köklenen tüm dizin ağacında belirtilen arama kriterlerini karşılayan dizinleri arar.

```cpp
SharedPtr<IEnumerable<DirectoryInfoPtr>> System::IO::DirectoryInfo::EnumerateDirectories(const String &searchPattern, SearchOption searchOption)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| searchPattern | const String\& | Aranacak dizinlerin ad deseni |
| searchOption | SearchOption | Aramanın yalnızca geçerli nesne tarafından temsil edilen dizinde mi yoksa bu dizinden kök alan bütün dizin ağacında mı yapılacağını belirtir. |

### ReturnValue

Adı **searchPattern** ile eşleşen bulunan dizinleri temsil eden [DirectoryInfo](../) nesnelerine ortak işaretçilerin sayılabilir koleksiyonu

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [DirectoryInfoPtr](../../../system/directoryinfoptr/)
* Class [String](../../../system/string/)
* Enum [SearchOption](../../searchoption/)
* Class [DirectoryInfo](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
