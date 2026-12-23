---
title: "System::IO::File::Copy 方法"
linktitle: "复制"
second_title: "Aspose.Font 适用于 C++"
description: "System::IO::File::Copy 方法。将指定的文件复制到指定位置。如果目标文件已存在，则有一个参数指定是否应在 C++ 中覆盖它。"
type: docs
weight: 400
url: /zh/cpp/system.io/file/copy/
---
## File::Copy method


将指定文件复制到指定位置。如果目标文件已存在，则通过参数指定是否覆盖。

```cpp
static void System::IO::File::Copy(const String &sourceFileName, const String &destFileName, bool overwrite=false)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceFileName | const String\& | 要复制的文件的路径 |
| destFileName | const String\& | 要复制的文件的新位置的路径 |
| 覆盖 | bool | 如果应覆盖已存在的目标文件则为 true，如果目标文件已存在且复制应失败则为 false |

## 另请参阅

* Class [String](../../../system/string/)
* Class [File](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
