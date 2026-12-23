---
title: "System::IO::FileMode 枚举"
linktitle: "FileMode"
second_title: "Aspose.Font 适用于 C++"
description: "System::IO::FileMode 枚举。指定在 C++ 中文件的打开方式。"
type: docs
weight: 3100
url: /zh/cpp/system.io/filemode/
---
## FileMode enum


指定文件应如何打开。

```cpp
enum class FileMode
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| CreateNew | 1 | 创建一个新文件。如果文件已存在，则抛出异常。 |
| Create | 2 | 创建一个新文件。如果文件已存在，则会被覆盖。 |
| Open | 3 | 打开一个已存在的文件。如果文件不存在，则抛出异常。 |
| OpenOrCreate | 4 | 打开一个已存在的文件，或在文件不存在时创建一个新文件。 |
| Truncate | 5 | 打开一个已存在的文件并将其截断至空。如果文件不存在，则抛出异常。 |
| 追加 | 6 | 打开一个已存在的文件并定位到文件末尾，或在文件不存在时创建一个新文件。 |

## 另请参阅

* Namespace [System::IO](../)
* Library [Aspose.Font for C++](../../)
