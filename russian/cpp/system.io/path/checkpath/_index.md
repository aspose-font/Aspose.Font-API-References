---
title: "System::IO::Path::CheckPath метод"
linktitle: "CheckPath"
second_title: "Aspose.Font для C++"
description: "System::IO::Path::CheckPath метод. Определяет, является ли указанный путь допустимым, проверяя, содержит ли он недопустимые символы. Исключение выбрасывается, если путь содержит недопустимые символы в C++."
type: docs
weight: 200
url: /ru/cpp/system.io/path/checkpath/
---
## Path::CheckPath method


Определяет, является ли указанный путь действительным, проверяя наличие недопустимых символов. Исключение генерируется, если путь содержит недопустимые символы.

```cpp
static void System::IO::Path::CheckPath(const String &path, const String &msg=s_msg_path, bool allow_empty=true)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| path | const String\& | Путь для проверки |
| msg | const String\& | Сообщение, передаваемое конструктору объекта исключения |
| allow_empty | bool | Указывает, следует ли считать пустую или нулевую строку корректным путем (true) или нет (false); если этот параметр false и **path** пуст, выбрасывается [ArgumentException](../../../system/argumentexception/); если этот параметр false и **path** равен null, выбрасывается ArgumentNullException. |

## См. также

* Class [String](../../../system/string/)
* Class [Path](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
