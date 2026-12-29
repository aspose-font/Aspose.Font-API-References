---
title: "الفئة FileSystemStreamSource"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "الفئة Aspose.Font.Sources.FileSystemStreamSource. تمثل مصدر تدفق يعتمد على نظام الملفات"
type: docs
weight: 760
url: /ar/net/aspose.font.sources/filesystemstreamsource/
---
## FileSystemStreamSource class

يمثل مصدر تدفق يعتمد على نظام الملفات.

```csharp
public class FileSystemStreamSource : StreamSource
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [FileSystemStreamSource](filesystemstreamsource/)(string) | يُهيئ كائن `FileSystemStreamSource` جديد. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [FileName](../../aspose.font.sources/filesystemstreamsource/filename/) { get; set; } | يحصل أو يعيّن اسم الملف. |
| [Offset](../../aspose.font.sources/streamsource/offset/) { get; set; } | يحصل أو يعيّن الإزاحة داخل المصدر. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../aspose.font.sources/filesystemstreamsource/clone/)() | ينسخ كائن FileSystemStreamSource. |
| override [GetFontStream](../../aspose.font.sources/filesystemstreamsource/getfontstream/)() | يعيد تدفق ملف الخط. لا تنس إغلاق التدفق بعد الاستخدام. |
| virtual [MustCloseAfterUse](../../aspose.font.sources/streamsource/mustcloseafteruse/)() | قد يمنع الورثة إغلاق التدفق. يعيد true إذا كان مصدر التدفق يرغب في إغلاق التدفق بعد الاستخدام. وإلا يعيد false. |

### انظر أيضًا

* class [StreamSource](../streamsource/)
* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


