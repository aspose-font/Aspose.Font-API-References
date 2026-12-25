---
title: "طريقة System::IO::BinaryReader::Read"
linktitle: "قراءة"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::IO::BinaryReader::Read. تقرأ حرفًا واحدًا من تدفق الإدخال في C++."
type: docs
weight: 700
url: /ar/cpp/system.io/binaryreader/read/
---
## BinaryReader::Read() method


يقرأ حرفًا واحدًا من تدفق الإدخال.

```cpp
virtual int System::IO::BinaryReader::Read()
```


### ReturnValue

قراءة حرف مشفر بترميز UTF-16؛ إذا كان الحرف المقروء ممثلاً بنقطتي شفرة في ترميز UTF-16 فسيتم إرجاع الـ high surragate فقط.

## انظر أيضًا

* Class [BinaryReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## BinaryReader::Read(ArrayPtr\<char_t\>, int, int) method


يقرأ العدد المحدد من الأحرف من تدفق الإدخال، يحولها إلى ترميز UTF-16 ويكتب الأحرف الناتجة بترميز UTF-16 إلى مصفوفة الأحرف المحددة بدءًا من الموضع المحدد.

```cpp
virtual int System::IO::BinaryReader::Read(ArrayPtr<char_t> buffer, int index, int count)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الذاكرة المؤقتة | ArrayPtr\<char_t\> | مصفوفة الأحرف UTF-16 لكتابة الأحرف المقروءة من تدفق الإدخال إليها |
| المؤشر | int | فهرس يبدأ من الصفر في **buffer** لتحديد موقع بدء الكتابة |
| عدد | int | عدد الأحرف التي يجب قراءتها من الدفق |

### ReturnValue

عدد الأحرف المقروءة من دفق الإدخال

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [BinaryReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## BinaryReader::Read(ArrayPtr\<uint8_t\>, int, int) method


يقرأ العدد المحدد من البايتات من تدفق الإدخال ويكتبها في مصفوفة البايت المحددة.

```cpp
virtual int System::IO::BinaryReader::Read(ArrayPtr<uint8_t> buffer, int index, int count)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الذاكرة المؤقتة | ArrayPtr\<uint8_t\> | مصفوفة البايت لكتابة البايتات المقروءة إليها |
| المؤشر | int | موضع يبدأ من الصفر في **buffer** للبدء بالكتابة |
| عدد | int | عدد البايتات للقراءة |

### ReturnValue

عدد البايتات المقروءة

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [BinaryReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
