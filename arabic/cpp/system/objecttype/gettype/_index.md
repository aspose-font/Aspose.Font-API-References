---
title: "طريقة System::ObjectType::GetType"
linktitle: "GetType"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::ObjectType::GetType. تنفّذ ترجمة typeof(). تحميل زائد لـ Void في C++."
type: docs
weight: 100
url: /ar/cpp/system/objecttype/gettype/
---
## ObjectType::GetType() method


تنفّذ ترجمة typeof(). تحميل زائد لـ [Void](../../void/).

```cpp
const System::TypeInfo & System::ObjectType::GetType()
```

## انظر أيضًا

* Class [TypeInfo](../../typeinfo/)
* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType() method


تنفّذ ترجمة typeof(). تحميل زائد لـ bool.

```cpp
const System::TypeInfo & System::ObjectType::GetType()
```

## انظر أيضًا

* Class [TypeInfo](../../typeinfo/)
* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType() method


تنفّذ ترجمة typeof(). تحميل زائد لـ int64_t.

```cpp
const System::TypeInfo & System::ObjectType::GetType()
```

## انظر أيضًا

* Class [TypeInfo](../../typeinfo/)
* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType() method


تنفّذ ترجمة typeof(). تحميل زائد لـ int32_t.

```cpp
const System::TypeInfo & System::ObjectType::GetType()
```

## انظر أيضًا

* Class [TypeInfo](../../typeinfo/)
* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType() method


تنفّذ ترجمة typeof(). تحميل زائد لـ char16_t.

```cpp
const System::TypeInfo & System::ObjectType::GetType()
```

## انظر أيضًا

* Class [TypeInfo](../../typeinfo/)
* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType() method


تنفّذ ترجمة typeof(). تحميل زائد لـ uint8_t.

```cpp
const System::TypeInfo & System::ObjectType::GetType()
```

## انظر أيضًا

* Class [TypeInfo](../../typeinfo/)
* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType() method


ينفّذ ترجمة typeof(). نسخة مخصصة للهياكل والمؤشرات.

```cpp
template<typename T> static std::enable_if<!std::is_fundamental<T>::value &&!std::is_enum<T>::value &&IsBoxable<T>::value &&!detail::is_a<T, MulticastDelegate>::value &&!IsNullable<T>::value, constSystem::TypeInfo &>::type System::ObjectType::GetType()
```


| معامل | الوصف |
| --- | --- |
| T | نوع بدائي. |

### ReturnValue

إشارة ثابتة إلى بنية [TypeInfo](../../typeinfo/) التي تصف البنية المحددة أو نوع المؤشر إذا تم استدعاؤها لـ [SmartPtr](../../smartptr/).

## انظر أيضًا

* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType() method


ينفّذ ترجمة typeof(). تحميل زائد لـ MutlicastDelegate.

```cpp
template<typename T> static std::enable_if<detail::is_a<T, MulticastDelegate>::value, constSystem::TypeInfo &>::type System::ObjectType::GetType()
```


| معامل | الوصف |
| --- | --- |
| T | نوع MutlicastDelegate. |

### ReturnValue

إشارة ثابتة إلى بنية [TypeInfo](../../typeinfo/) التي تصف البنية المحددة.

## انظر أيضًا

* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType() method


تنفّذ ترجمة typeof(). تحميل زائد لـ [Nullable](../../nullable/).

```cpp
template<typename T> static std::enable_if<IsNullable<T>::value, constSystem::TypeInfo &>::type System::ObjectType::GetType()
```


| معامل | الوصف |
| --- | --- |
| T | نوع [Nullable](../../nullable/). |

### ReturnValue

إشارة ثابتة إلى بنية [TypeInfo](../../typeinfo/) التي تصف البنية المحددة.

## انظر أيضًا

* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType() method


ينفّذ ترجمة typeof(). نسخة مخصصة للهياكل والمؤشرات.

```cpp
template<typename T> static std::enable_if<(!std::is_fundamental<T>::value &&!std::is_enum<T>::value &&!IsBoxable<T>::value)||IsExceptionWrapper<T>::value, constSystem::TypeInfo &>::type System::ObjectType::GetType()
```


| معامل | الوصف |
| --- | --- |
| T | نوع بدائي. |

### ReturnValue

إشارة ثابتة إلى بنية [TypeInfo](../../typeinfo/) التي تصف البنية المحددة.

## انظر أيضًا

* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType() method


ينفّذ ترجمة typeof(). نسخة مخصصة لأنواع التعداد.

```cpp
template<typename T> static std::enable_if<std::is_enum<T>::value, constSystem::TypeInfo &>::type System::ObjectType::GetType()
```


| معامل | الوصف |
| --- | --- |
| T | نوع بدائي. |

### ReturnValue

إشارة ثابتة إلى بنية [TypeInfo](../../typeinfo/) التي تصف النوع المحدد.

## انظر أيضًا

* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType() method


ينفّذ ترجمة typeof(). نسخة مخصصة للأنواع الأولية.

```cpp
template<typename T> static std::enable_if<std::is_fundamental<T>::value &&!std::is_enum<T>::value, constSystem::TypeInfo &>::type System::ObjectType::GetType()
```


| معامل | الوصف |
| --- | --- |
| T | نوع بدائي. |

### ReturnValue

إشارة ثابتة إلى بنية [TypeInfo](../../typeinfo/) التي تصف النوع المحدد.

## انظر أيضًا

* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType(const String\&) method


ينفّذ ترجمة typeof(). تحميل زائد لنوع string.

```cpp
static const System::TypeInfo & System::ObjectType::GetType(const String &obj)
```


| معامل | الوصف |
| --- | --- |
| T | نوع بدائي. |

### ReturnValue

إشارة ثابتة إلى بنية [TypeInfo](../../typeinfo/) التي تصف نوع [String](../../string/).

## انظر أيضًا

* Class [TypeInfo](../../typeinfo/)
* Class [String](../../string/)
* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType(const T\&) method


ينفّذ ترجمة typeof(). نسخة مخصصة للاستثناءات.

```cpp
template<typename T> static std::enable_if<IsExceptionWrapper<T>::value, constSystem::TypeInfo &>::type System::ObjectType::GetType(const T &obj)
```


| معامل | الوصف |
| --- | --- |
| T | نوع [Exception](../../exception/). |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const T\& | [Object](../../object/) للحصول على [TypeInfo](../../typeinfo/) الخاص به. |

### ReturnValue

إشارة ثابتة إلى بنية [TypeInfo](../../typeinfo/) التي تصف الفئة النهائية للكائن الممرّر.

## انظر أيضًا

* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType(const T\&) method


ينفّذ ترجمة typeof(). نسخة مخصصة للهياكل.

```cpp
template<typename T> static std::enable_if<!IsExceptionWrapper<T>::value &&!IsSmartPtr<T>::value &&!std::is_fundamental<T>::value &&!std::is_enum<T>::value &&!IsNullable<T>::value, constSystem::TypeInfo &>::type System::ObjectType::GetType(const T &obj)
```


| معامل | الوصف |
| --- | --- |
| T | نوع البنية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const T\& | [Object](../../object/) للحصول على [TypeInfo](../../typeinfo/) الخاص به. |

### ReturnValue

إشارة ثابتة إلى بنية [TypeInfo](../../typeinfo/) التي تصف الفئة النهائية للكائن الممرّر.

## انظر أيضًا

* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType(const T\&) method


ينفّذ ترجمة typeof(). نسخة مخصصة للمؤشرات الذكية.

```cpp
template<typename T> static std::enable_if<IsSmartPtr<T>::value, constSystem::TypeInfo &>::type System::ObjectType::GetType(const T &obj)
```


| معامل | الوصف |
| --- | --- |
| T | نوع كائن المؤشر. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const T\& | [Object](../../object/) للحصول على [TypeInfo](../../typeinfo/) الخاص به. |

### ReturnValue

إشارة ثابتة إلى بنية [TypeInfo](../../typeinfo/) التي تصف الفئة النهائية للكائن الممرّر.

## انظر أيضًا

* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType(const T) method


تنفّذ ترجمة typeof(). تحميل زائد لـ أنواع [Nullable](../../nullable/).

```cpp
template<typename T> static std::enable_if<IsNullable<T>::value, constSystem::TypeInfo &>::type System::ObjectType::GetType(const T obj)
```


| معامل | الوصف |
| --- | --- |
| T | نوع [Nullable](../../nullable/). |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const T | متجاهل |

### ReturnValue

إشارة ثابتة إلى بنية [TypeInfo](../../typeinfo/) التي تصف نوع الكائن الممرّر.

## انظر أيضًا

* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectType::GetType(const T) method


ينفّذ ترجمة typeof(). نسخة مخصصة للأنواع الأولية.

```cpp
template<typename T> static std::enable_if<std::is_fundamental<T>::value||std::is_enum<T>::value, constSystem::TypeInfo &>::type System::ObjectType::GetType(const T obj)
```


| معامل | الوصف |
| --- | --- |
| T | نوع بدائي. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const T | متجاهل |

### ReturnValue

إشارة ثابتة إلى بنية [TypeInfo](../../typeinfo/) التي تصف نوع الكائن الممرّر.

## انظر أيضًا

* Class [ObjectType](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
