---
title: "System::IO::DirectoryInfo::EnumerateFileSystemInfos طريقة"
linktitle: "EnumerateFileSystemInfos"
second_title: "Aspose.Font لـ C++"
description: "System::IO::DirectoryInfo::EnumerateFileSystemInfos طريقة. تُرجع مجموعة قابلة للتعداد تحتوي على جميع الملفات والأدلة الموجودة في الدليل الممثل بواسطة الكائن الحالي في C++."
type: docs
weight: 700
url: /ar/cpp/system.io/directoryinfo/enumeratefilesysteminfos/
---
## DirectoryInfo::EnumerateFileSystemInfos() method


يعيد مجموعة قابلة للتعداد تحتوي على جميع الملفات والأدلة الموجودة في الدليل الممثل بواسطة الكائن الحالي.

```cpp
SharedPtr<IEnumerable<FileSystemInfoPtr>> System::IO::DirectoryInfo::EnumerateFileSystemInfos()
```

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [FileSystemInfoPtr](../../../system/filesysteminfoptr/)
* Class [DirectoryInfo](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## DirectoryInfo::EnumerateFileSystemInfos(const String\&) method


يبحث عن الملفات والأدلة التي تلبي معايير البحث المحددة في الدليل الممثل بواسطة الكائن الحالي.

```cpp
SharedPtr<IEnumerable<FileSystemInfoPtr>> System::IO::DirectoryInfo::EnumerateFileSystemInfos(const String &searchPattern)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| searchPattern | const String\& | نمط اسم الملفات والأدلة للبحث عنها |

### ReturnValue

مجموعة قابلة للتعداد من المؤشرات المشتركة إلى كائنات [FileSystemInfo](../../filesysteminfo/) التي تمثل الملفات والأدلة التي تم العثور عليها والتي تتطابق أسماؤها مع **searchPattern**

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [FileSystemInfoPtr](../../../system/filesysteminfoptr/)
* Class [String](../../../system/string/)
* Class [DirectoryInfo](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## DirectoryInfo::EnumerateFileSystemInfos(const String\&, SearchOption) method


يبحث عن الملفات والأدلة التي تلبي معايير البحث المحددة إما في الدليل الممثل بواسطة الكائن الحالي أو في شجرة الأدلة الكاملة المتجذرة في الدليل الممثل بواسطة الكائن الحالي.

```cpp
SharedPtr<IEnumerable<FileSystemInfoPtr>> System::IO::DirectoryInfo::EnumerateFileSystemInfos(const String &searchPattern, SearchOption searchOption)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| searchPattern | const String\& | نمط اسم الملفات والأدلة للبحث عنها |
| searchOption | SearchOption | يحدد ما إذا كان يجب إجراء البحث في الدليل الذي يمثله الكائن الحالي فقط أم في شجرة الأدلة بالكامل المتجذرة في الدليل الذي يمثله الكائن الحالي |

### ReturnValue

مجموعة قابلة للتعداد من المؤشرات المشتركة إلى كائنات [FileSystemInfo](../../filesysteminfo/) التي تمثل الملفات والأدلة التي تم العثور عليها والتي تتطابق أسماؤها مع **searchPattern**

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [FileSystemInfoPtr](../../../system/filesysteminfoptr/)
* Class [String](../../../system/string/)
* Enum [SearchOption](../../searchoption/)
* Class [DirectoryInfo](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
