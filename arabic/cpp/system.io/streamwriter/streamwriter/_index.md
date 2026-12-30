---
title: "System::IO::StreamWriter::StreamWriter مُنشئ"
linktitle: "StreamWriter"
second_title: "Aspose.Font لـ C++"
description: "System::IO::StreamWriter::StreamWriter مُنشئ. يُنشئ نسخة من كائن StreamWriter الذي يكتب الأحرف إلى الدفق الأساسي المحدد باستخدام ترميز UTF-8 ومخزن مؤقت بحجم افتراضي 1024 بايت في C++."
type: docs
weight: 100
url: /ar/cpp/system.io/streamwriter/streamwriter/
---
## StreamWriter::StreamWriter(const SharedPtr\<Stream\>\&) constructor


يُنشئ نسخة من كائن [StreamWriter](../) الذي يكتب الأحرف إلى الدفق الأساسي المحدد باستخدام ترميز UTF-8 ومخزن مؤقت بحجم افتراضي 1024 بايت.

```cpp
System::IO::StreamWriter::StreamWriter(const SharedPtr<Stream> &stream)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دفق | const SharedPtr\<Stream\>\& | دفق البيانات الأساسي لكتابة الأحرف إليه |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::StreamWriter(const SharedPtr\<Stream\>\&, const EncodingPtr\&) constructor


ينشئ مثيلاً لكائن [StreamWriter](../) يكتب الأحرف إلى الدفق الأساسي المحدد باستخدام الترميز المحدد ومخزن بحد حجم افتراضي قدره 1024 بايت.

```cpp
System::IO::StreamWriter::StreamWriter(const SharedPtr<Stream> &stream, const EncodingPtr &encoding)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دفق | const SharedPtr\<Stream\>\& | دفق البيانات الأساسي لكتابة الأحرف إليه |
| encoding | const EncodingPtr\& | الترميز للاستخدام |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::StreamWriter(const SharedPtr\<Stream\>\&, const EncodingPtr\&, int, bool) constructor


ينشئ مثيلاً لكائن [StreamWriter](../) يكتب الأحرف إلى الدفق الأساسي المحدد باستخدام الترميز المحدد ومخزن بالحجم المحدد. تُحدِّد معلمة ما إذا كان يجب إغلاق الدفق الأساسي عند التخلص من كائن [StreamWriter](../).

```cpp
System::IO::StreamWriter::StreamWriter(const SharedPtr<Stream> &stream, const EncodingPtr &encoding, int buffer_size, bool leave_open=false)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دفق | const SharedPtr\<Stream\>\& | دفق البيانات الأساسي لكتابة الأحرف إليه |
| encoding | const EncodingPtr\& | الترميز للاستخدام |
| buffer_size | int | الحد الأدنى لحجم المخزن بالبايت |
| leave_open | bool | يحدد ما إذا كان يجب ترك الدفق الأساسي مفتوحًا بعد التخلص من كائن [StreamWriter](../) الحالي. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../stream/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::StreamWriter(const String\&) constructor


ينشئ مثيلاً لكائن [StreamWriter](../) يكتب الأحرف إلى الملف المحدد باستخدام ترميز UTF-8 ومخزن بحجم افتراضي قدره 1024 بايت.

```cpp
System::IO::StreamWriter::StreamWriter(const String &path)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| مسار | const String\& | مسار الملف لكتابة الأحرف إليه |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::StreamWriter(const String\&, bool, const EncodingPtr\&, int) constructor


ينشئ مثيلاً لكائن [StreamWriter](../) يكتب الأحرف إلى الملف المحدد باستخدام الترميز المحدد وحجم المخزن. تُحدِّد معلمة ما إذا كان يجب إلحاق البيانات بالملف أو استبدال الملف.

```cpp
System::IO::StreamWriter::StreamWriter(const String &path, bool append, const EncodingPtr &encoding, int buffer_size)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| مسار | const String\& | مسار الملف لكتابة الأحرف إليه |
| append | bool | يحدد ما إذا كان يجب إلحاق البيانات بالملف المحدد (true) أو استبدال الملف (false). |
| encoding | const EncodingPtr\& | الترميز للاستخدام |
| buffer_size | int | حجم المخزن للاستخدام |

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::StreamWriter(const String\&, bool, const EncodingPtr\&) constructor


ينشئ مثيلاً لكائن [StreamWriter](../) يكتب الأحرف إلى الملف المحدد باستخدام الترميز المحدد ومخزن بحجم افتراضي قدره 1024 بايت. تُحدِّر معلمة ما إذا كان يجب إلحاق البيانات بالملف أو استبدال الملف.

```cpp
System::IO::StreamWriter::StreamWriter(const String &path, bool append, const EncodingPtr &encoding=System::Text::Encoding::get_UTF8Unmarked())
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| مسار | const String\& | مسار الملف لكتابة الأحرف إليه |
| append | bool | يحدد ما إذا كان يجب إلحاق البيانات بالملف المحدد (true) أو استبدال الملف (false). |
| encoding | const EncodingPtr\& | الترميز للاستخدام |

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
