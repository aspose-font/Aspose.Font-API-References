---
title: "System::IO::Directory::Delete 方法"
linktitle: "删除"
second_title: "Aspose.Font 适用于 C++"
description: "System::IO::Directory::Delete 方法。删除指定的文件或目录。在 C++ 中不会抛出异常。"
type: docs
weight: 200
url: /zh/cpp/system.io/directory/delete/
---
## Directory::Delete method


删除指定的文件或目录。不会抛出异常。

```cpp
static void System::IO::Directory::Delete(const String &path, bool recursive=false)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | const String\& | 要删除的目录或文件的路径 |
| recursive | bool | 如果 **path** 指定的是非空目录，则 **recursive** 指定是否应递归删除所有目录内容；如果 **path** 指定的目录非空且 **recursive** 为 'false'，则操作失败 |

## 另请参阅

* Class [String](../../../system/string/)
* Class [Directory](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
