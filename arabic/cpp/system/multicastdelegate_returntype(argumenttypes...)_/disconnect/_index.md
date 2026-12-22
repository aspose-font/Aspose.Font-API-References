---
title: "طريقة System::MulticastDelegate< ReturnType(ArgumentTypes...)>::disconnect"
linktitle: "disconnect"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::MulticastDelegate< ReturnType(ArgumentTypes...)>::disconnect. يزيل المفوض المحدد من مجموعة المفوضين في C++."
type: docs
weight: 500
url: /ar/cpp/system/multicastdelegate_returntype(argumenttypes...)_/disconnect/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::disconnect(Callback) method


يزيل المفوض المحدد من مجموعة المفوضين.

```cpp
MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::disconnect(Callback callback)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| دالة رد الاتصال | استدعاء رد | المفوض لإزالته من المجموعة |

### ReturnValue

مرجع إلى الذات

## انظر أيضًا

* Typedef [Callback](../callback/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::disconnect(MemberType ClassType::*, ClassType *) method


يزيل الطريقة غير الثابتة المحددة للكائن المحدد من مجموعة المفوضين.

```cpp
template<class MemberType,class ClassType> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::disconnect(MemberType ClassType::*member, ClassType *obj)
```


| معامل | الوصف |
| --- | --- |
| MemberType | نوع الطريقة غير الساكنة التي سيتم إزالتها من مجموعة المفوضين |
| ClassType | نوع طريقة الكائن التي سيتم إزالتها من مجموعة المفوضين |

| معامل | نوع | الوصف |
| --- | --- | --- |
| عضو | MemberType ClassType::* | مؤشر إلى الطريقة غير الساكنة للكائن المحدد |
| obj | ClassType * | مؤشر إلى طريقة عضو كائن سيتم إزالتها من مجموعة المفوضين |

### ReturnValue

مرجع إلى الذات

## انظر أيضًا

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::disconnect(MemberType ClassType::*, const SharedPtr\<ClassType\>\&) method


يزيل الطريقة غير الثابتة المحددة للكائن المحدد من مجموعة المفوضين.

```cpp
template<class MemberType,class ClassType> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::disconnect(MemberType ClassType::*member, const SharedPtr<ClassType> &obj)
```


| معامل | الوصف |
| --- | --- |
| MemberType | نوع الطريقة غير الساكنة التي سيتم إزالتها من مجموعة المفوضين |
| ClassType | نوع طريقة الكائن التي سيتم إزالتها من مجموعة المفوضين |

| معامل | نوع | الوصف |
| --- | --- | --- |
| عضو | MemberType ClassType::* | مؤشر إلى الطريقة غير الساكنة للكائن المحدد |
| obj | const SharedPtr\<ClassType\>\& | مؤشر مشترك إلى طريقة عضو كائن سيتم إزالتها من مجموعة المفوضين |

### ReturnValue

مرجع إلى الذات

## انظر أيضًا

* Typedef [SharedPtr](../../sharedptr/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::disconnect(MulticastDelegate\&) method


يزيل كائن MulticastDelegate المحدد من مجموعة المفوضين.

```cpp
MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::disconnect(MulticastDelegate &other)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| أخرى | MulticastDelegate\\& | مثال من فئة MulticastDelegate لإزالتها من مجموعة المفوضين |

### ReturnValue

مرجع إلى الذات

## انظر أيضًا

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::disconnect(T\&&) method


يزيل مفوضي كائن MulticastDelegate المؤقت المحدد من مجموعة المفوضين.

```cpp
template<class T,typename std::enable_if< std::is_same< T, MulticastDelegate >::value, int >::type> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::disconnect(T &&other)
```


| معامل | الوصف |
| --- | --- |
| T | يجب أن تكون بالضبط MulticastDelegate (قيمة rvalue فقط)؛ مقيدة بحيث لا تزال الكائنات القابلة للاستدعاء الأخرى تُحل إلى [disconnect(Callback)](./) |

| معامل | نوع | الوصف |
| --- | --- | --- |
| أخرى | T\&& | مثال مؤقت من فئة MulticastDelegate لإزالتها من مجموعة المفوضين |

### ReturnValue

مرجع إلى الذات

## انظر أيضًا

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
