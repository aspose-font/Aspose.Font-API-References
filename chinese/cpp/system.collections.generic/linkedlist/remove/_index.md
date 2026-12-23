---
title: "System::Collections::Generic::LinkedList::Remove 方法"
linktitle: "删除"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::LinkedList::Remove 方法。在 C++ 中，从列表中删除节点。"
type: docs
weight: 2300
url: /zh/cpp/system.collections.generic/linkedlist/remove/
---
## LinkedList::Remove(const SharedPtr\<LinkedListNode\<T\>\>\&) method


从列表中移除节点。

```cpp
void System::Collections::Generic::LinkedList<T>::Remove(const SharedPtr<LinkedListNode<T>> &node)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| node | const SharedPtr\<LinkedListNode\<T\>\>\& | 要删除的节点。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [LinkedListNode](../../linkedlistnode/)
* Class [LinkedList](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## LinkedList::Remove(const T\&) method


从列表中移除指定 **element** 的第一次出现。

```cpp
bool System::Collections::Generic::LinkedList<T>::Remove(const T &element) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| element | const T\& | 要删除的元素。 |

### ReturnValue

如果找到并删除了 **element** 则为 true，否则为 false。

## 另请参阅

* Class [LinkedList](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
