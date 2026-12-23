---
title: "System::With 方法"
linktitle: "With"
second_title: "Aspose.Font 适用于 C++"
description: "System::With 方法。在 C++ 中克隆引用记录并对其应用初始化函数对象。"
type: docs
weight: 42200
url: /zh/cpp/system/with/
---
## System::With(const SharedPtr\<T\>\&, const A\&) method


克隆引用记录并对其应用初始化函数对象。

```cpp
template<typename T,typename A> SharedPtr<T> System::With(const SharedPtr<T> &record, const A &initializer)
```


| 参数 | 描述 |
| --- | --- |
| T | 要克隆的记录类型。 |
| A | 初始化函数对象的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 记录 | const SharedPtr\<T\>\& | 指向要克隆和初始化的对象的共享指针。 |
| 初始化器 | const A\& | 正在应用于记录克隆的初始化函数对象。 |

### ReturnValue

指向已克隆记录的共享指针。

## 另请参阅

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::With(const T\&, const A\&) method


复制结构体记录并对其应用初始化函数对象。

```cpp
template<typename T,typename A> T System::With(const T &record, const A &initializer)
```


| 参数 | 描述 |
| --- | --- |
| T | 要复制的记录类型。 |
| A | 初始化函数对象的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 记录 | const T\& | 要复制并初始化的记录。 |
| 初始化器 | const A\& | 初始化函数对象正在应用于记录副本。 |

### ReturnValue

已复制的记录。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
