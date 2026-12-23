---
title: "System::Buffer::ByteLength 方法"
linktitle: "ByteLength"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffer::ByteLength 方法。确定指定数组中所有元素占用的字节数（C++）。"
type: docs
weight: 200
url: /zh/cpp/system/buffer/bytelength/
---
## Buffer::ByteLength(const SharedPtr\<Array\<T\>\>\&) method


确定指定数组中所有元素占用的字节数。

```cpp
template<class T> static int System::Buffer::ByteLength(const SharedPtr<Array<T>> &array)
```


| 参数 | 描述 |
| --- | --- |
| T | 数组中元素的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 数组 | const SharedPtr\<Array\<T\>\>\& | 一个数组 |

### ReturnValue

指定数组中所有元素占用的字节数

## 另请参阅

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::ByteLength(const System::Details::ArrayView\<T\>\&) method


确定指定数组中所有元素占用的字节数。

```cpp
template<class T> static int System::Buffer::ByteLength(const System::Details::ArrayView<T> &array)
```


| 参数 | 描述 |
| --- | --- |
| T | 数组视图中元素的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 数组 | const System::Details::ArrayView\<T\>\& | 数组视图 |

### ReturnValue

指定数组视图中所有元素占用的字节数

## 另请参阅

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::ByteLength(const System::Details::StackArray\<T, N\>\&) method


确定指定数组中所有元素占用的字节数。

```cpp
template<class T,std::size_t> static int System::Buffer::ByteLength(const System::Details::StackArray<T, N> &array)
```


| 参数 | 描述 |
| --- | --- |
| T | 堆栈数组中元素的类型 |
| N | 堆栈数组的大小 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 数组 | const System::Details::StackArray\<T, N\>\& | 堆栈数组 |

### ReturnValue

指定堆栈数组中所有元素占用的字节数

## 另请参阅

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
