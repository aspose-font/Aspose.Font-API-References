---
title: "System::IO::StreamReader::StreamReader constructor"
linktitle: "StreamReader"
second_title: "Aspose.Font لـ C++"
description: "System::IO::StreamReader::StreamReader constructor. ينشئ مثيلاً لكائن StreamReader يقرأ الأحرف من الدفق الأساسي المحدد باستخدام ترميز UTF-8 ومخزن بحد افتراضي 1024 بايت في C++."
type: docs
weight: 100
url: /ar/cpp/system.io/streamreader/streamreader/
---
## StreamReader::StreamReader(const SharedPtr\<Stream\>\&) constructor


ينشئ مثيلاً لكائن [StreamReader](../) يقرأ الأحرف من الدفق الأساسي المحدد باستخدام ترميز UTF-8 ومخزن بحجم افتراضي 1024 بايت.

```cpp
System::IO::StreamReader::StreamReader(const SharedPtr<Stream> &stream)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دفق | const SharedPtr\<Stream\>\& | الدفق الأساسي لقراءة الأحرف منه |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const SharedPtr\<Stream\>\&, bool) constructor


ينشئ مثيلاً لكائن [StreamReader](../) يقرأ الأحرف من الدفق الأساسي المحدد باستخدام ترميز UTF-8 ومخزن بحجم افتراضي 1024 بايت. يحدد معامل ما إذا كان يجب تمكين اكتشاف علامة ترتيب البايت.

```cpp
System::IO::StreamReader::StreamReader(const SharedPtr<Stream> &stream, bool detectEncodingFromByteOrderMarks)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دفق | const SharedPtr\<Stream\>\& | الدفق الأساسي لقراءة الأحرف منه |
| detectEncodingFromByteOrderMarks | bool | صحيح للبحث عن علامات ترتيب البايت في بداية الدفق، وإلا - خطأ |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const SharedPtr\<Stream\>\&, const EncodingPtr\&) constructor


ينشئ مثيلاً لكائن [StreamReader](../) يقرأ الأحرف من الدفق الأساسي المحدد باستخدام الترميز المحدد ومخزن بحجم افتراضي 1024 بايت.

```cpp
System::IO::StreamReader::StreamReader(const SharedPtr<Stream> &stream, const EncodingPtr &encoding)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دفق | const SharedPtr\<Stream\>\& | الدفق الأساسي لقراءة الأحرف منه |
| encoding | const EncodingPtr\& | الترميز للاستخدام |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const SharedPtr\<Stream\>\&, const EncodingPtr\&, bool) constructor


ينشئ مثيلاً لكائن [StreamReader](../) يقرأ الأحرف من الدفق الأساسي المحدد باستخدام الترميز المحدد ومخزن بحجم افتراضي 1024 بايت. يحدد معامل ما إذا كان يجب تمكين اكتشاف علامة ترتيب البايت.

```cpp
System::IO::StreamReader::StreamReader(const SharedPtr<Stream> &stream, const EncodingPtr &encoding, bool detectEncodingFromByteOrderMarks)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دفق | const SharedPtr\<Stream\>\& | الدفق الأساسي لقراءة الأحرف منه |
| encoding | const EncodingPtr\& | الترميز للاستخدام |
| detectEncodingFromByteOrderMarks | bool | صحيح للبحث عن علامات ترتيب البايت في بداية الدفق، وإلا - خطأ |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const SharedPtr\<Stream\>\&, const EncodingPtr\&, bool, int) constructor


ينشئ مثيلاً لكائن [StreamReader](../) يقرأ الأحرف من الدفق الأساسي المحدد باستخدام الترميز المحدد ومخزن بالحجم المحدد. يحدد معامل ما إذا كان يجب تمكين اكتشاف علامة ترتيب البايت.

```cpp
System::IO::StreamReader::StreamReader(const SharedPtr<Stream> &stream, const EncodingPtr &encoding, bool detectEncodingFromByteOrderMarks, int bufferSize)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دفق | const SharedPtr\<Stream\>\& | الدفق الأساسي لقراءة الأحرف منه |
| encoding | const EncodingPtr\& | الترميز للاستخدام |
| detectEncodingFromByteOrderMarks | bool | صحيح للبحث عن علامات ترتيب البايت في بداية الدفق، وإلا - خطأ |
| bufferSize | int | الحد الأدنى لحجم المخزن بالبايت |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const SharedPtr\<Stream\>\&, const EncodingPtr\&, bool, int, bool) constructor


ينشئ مثيلاً لكائن [StreamReader](../) يقرأ الأحرف من الدفق الأساسي المحدد باستخدام الترميز المحدد ومخزن بالحجم المحدد. يحدد معامل ما إذا كان يجب تمكين اكتشاف علامة ترتيب البايت.

```cpp
System::IO::StreamReader::StreamReader(const SharedPtr<Stream> &stream, const EncodingPtr &encoding, bool detectEncodingFromByteOrderMarks, int bufferSize, bool leaveOpen)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دفق | const SharedPtr\<Stream\>\& | الدفق الأساسي لقراءة الأحرف منه |
| encoding | const EncodingPtr\& | الترميز للاستخدام |
| detectEncodingFromByteOrderMarks | bool | صحيح للبحث عن علامات ترتيب البايت في بداية الدفق، وإلا - خطأ |
| bufferSize | int | الحد الأدنى لحجم المخزن بالبايت |
| leaveOpen | bool | يخبر بعدم إغلاق الدفق عند التخلص من القارئ |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const System::String\&) constructor


ينشئ مثيلاً لكائن [StreamReader](../) يقرأ الأحرف من الملف المحدد باستخدام ترميز UTF-8 ومخزن بحجم افتراضي 4096 بايت.

```cpp
System::IO::StreamReader::StreamReader(const System::String &path)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| مسار | const System::String\& | مسار الملف لقراءة الأحرف منه |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const System::String\&, bool) constructor


ينشئ مثيلاً لكائن [StreamReader](../) يقرأ الأحرف من الملف المحدد باستخدام ترميز UTF-8 ومخزن بحجم افتراضي 4096 بايت. يحدد معامل ما إذا كان يجب تمكين اكتشاف علامة ترتيب البايت.

```cpp
System::IO::StreamReader::StreamReader(const System::String &path, bool detectEncodingFromByteOrderMarks)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| مسار | const System::String\& | مسار الملف لقراءة الأحرف منه |
| detectEncodingFromByteOrderMarks | bool | صحيح للبحث عن علامات ترتيب البايت في بداية الملف، وإلا - خطأ |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const System::String\&, const EncodingPtr\&) constructor


ينشئ مثيلاً لكائن [StreamReader](../) يقرأ الأحرف من الملف المحدد باستخدام الترميز المحدد ومخزن بحجم افتراضي 4096 بايت.

```cpp
System::IO::StreamReader::StreamReader(const System::String &path, const EncodingPtr &encoding)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| مسار | const System::String\& | مسار الملف لقراءة الأحرف منه |
| encoding | const EncodingPtr\& | الترميز للاستخدام |

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const System::String\&, const EncodingPtr\&, bool) constructor


ينشئ مثيلاً لكائن [StreamReader](../) يقرأ الأحرف من الدفق الأساسي المحدد باستخدام الترميز المحدد ومخزن بحجم افتراضي 4096 بايت. يحدد معامل ما إذا كان يجب تمكين اكتشاف علامة ترتيب البايت.

```cpp
System::IO::StreamReader::StreamReader(const System::String &path, const EncodingPtr &encoding, bool detectEncodingFromByteOrderMarks)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| مسار | const System::String\& | مسار الملف لقراءة الأحرف منه |
| encoding | const EncodingPtr\& | الترميز للاستخدام |
| detectEncodingFromByteOrderMarks | bool | صحيح للبحث عن علامات ترتيب البايت في بداية الملف، وإلا - خطأ |

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::StreamReader(const System::String\&, const EncodingPtr\&, bool, int) constructor


ينشئ مثيلاً لكائن [StreamReader](../) يقرأ الأحرف من الملف المحدد باستخدام الترميز المحدد ومخزن بالحجم المحدد. يحدد معامل ما إذا كان يجب تمكين اكتشاف علامة ترتيب البايت.

```cpp
System::IO::StreamReader::StreamReader(const System::String &path, const EncodingPtr &encoding, bool detectEncodingFromByteOrderMarks, int bufferSize)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| مسار | const System::String\& | مسار الملف لقراءة الأحرف منه |
| encoding | const EncodingPtr\& | الترميز للاستخدام |
| detectEncodingFromByteOrderMarks | bool | صحيح للبحث عن علامات ترتيب البايت في بداية الملف، وإلا - خطأ |
| bufferSize | int | الحد الأدنى لحجم المخزن بالبايت |

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
