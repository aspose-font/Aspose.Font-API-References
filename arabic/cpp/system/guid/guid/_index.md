---
title: "منشئ System::Guid::Guid"
linktitle: "Guid"
second_title: "Aspose.Font لـ C++"
description: "منشئ System::Guid::Guid. يُنشئ كائنًا يمثل GUID مكوّنًا من جميع الأصفار في C++."
type: docs
weight: 100
url: /ar/cpp/system/guid/guid/
---
## Guid::Guid() constructor


ينشئ كائنًا يمثل GUID مكوّن من جميع الأصفار.

```cpp
System::Guid::Guid()
```

## انظر أيضًا

* Class [Guid](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Guid::Guid(const ArrayPtr\<uint8_t\>\&) constructor


ينشئ كائنًا يمثل GUID محدد كمصفوفة من قيم عددية صحيحة غير موقعة 8-بت.

```cpp
System::Guid::Guid(const ArrayPtr<uint8_t> &b)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| b | const ArrayPtr\<uint8_t\>\& | مصفوفة بايت تحتوي على البايتات الفردية لـ GUID |

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Guid](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Guid::Guid(const Guid\&) constructor


ينشئ كائنًا يمثل نفس GUID كما في الكائن المحدد.

```cpp
System::Guid::Guid(const Guid &guid)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| guid | const Guid\& | كائن [Guid](../) الذي يُنسخ منه قيمة GUID |

## انظر أيضًا

* Class [Guid](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Guid::Guid(const String\&) constructor


ينشئ كائنًا يمثل GUID محدد كسلسلة نصية.

```cpp
System::Guid::Guid(const String &g)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| g | const String\& | التمثيل النصي لـ GUID الذي سيمثله الكائن الجاري إنشاؤه |

## انظر أيضًا

* Class [String](../../string/)
* Class [Guid](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Guid::Guid(const System::Details::ArrayView\<uint8_t\>\&) constructor


ينشئ كائنًا يمثل GUID محدد كعرض لمصفوفة من قيم عددية صحيحة غير موقعة 8-بت.

```cpp
System::Guid::Guid(const System::Details::ArrayView<uint8_t> &b)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| b | const System::Details::ArrayView\<uint8_t\>\& | مصفوفة بايت تحتوي على البايتات الفردية لـ GUID |

## انظر أيضًا

* Class [Guid](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Guid::Guid(int32_t, int16_t, int16_t, const ArrayPtr\<uint8_t\>\&) constructor


يُنشئ نسخة من فئة [Guid](../) من المكونات المحددة لـ GUID.

```cpp
System::Guid::Guid(int32_t a, int16_t b, int16_t c, const ArrayPtr<uint8_t> &d)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| a | int32_t | البتات 0-31 من GUID |
| b | int16_t | البتات 32-47 من GUID |
| c | int16_t | البتات 48-63 من GUID |
| d | const ArrayPtr\<uint8_t\>\& | مصفوفة بايت تحتوي على البتات 64-127 من GUID |

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Guid](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Guid::Guid(int32_t, int16_t, int16_t, const System::Details::ArrayView\<uint8_t\>\&) constructor


يُنشئ نسخة من فئة [Guid](../) من المكونات المحددة لـ GUID.

```cpp
System::Guid::Guid(int32_t a, int16_t b, int16_t c, const System::Details::ArrayView<uint8_t> &d)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| a | int32_t | البتات 0-31 من GUID |
| b | int16_t | البتات 32-47 من GUID |
| c | int16_t | البتات 48-63 من GUID |
| d | const System::Details::ArrayView\<uint8_t\>\& | عرض لمصفوفة بايت يحتوي على البتات 64-127 من GUID |

## انظر أيضًا

* Class [Guid](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Guid::Guid(int32_t, int16_t, int16_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t) constructor


ينشئ مثيلاً من فئة [Guid](../) من الأعداد الصحيحة غير الموقعة والبايتات المحددة.

```cpp
System::Guid::Guid(int32_t a, int16_t b, int16_t c, uint8_t d, uint8_t e, uint8_t f, uint8_t g, uint8_t h, uint8_t i, uint8_t j, uint8_t k)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| a | int32_t | البتات 0-31 من GUID |
| b | int16_t | البتات 32-47 من GUID |
| c | int16_t | البتات 48-63 من GUID |
| d | uint8_t | البتات 64-71 من GUID |
| e | uint8_t | البتات 72-79 من GUID |
| f | uint8_t | البتات 80-87 من GUID |
| g | uint8_t | البتات 88-95 من GUID |
| h | uint8_t | البتات 96-103 من GUID |
| i | uint8_t | البتات 104-111 من GUID |
| j | uint8_t | البتات 112-119 من GUID |
| k | uint8_t | البتات 120-127 من GUID |

## انظر أيضًا

* Class [Guid](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Guid::Guid(uint32_t, uint16_t, uint16_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t) constructor


ينشئ مثيلاً من فئة [Guid](../) من الأعداد الصحيحة غير الموقعة والبايتات المحددة.

```cpp
System::Guid::Guid(uint32_t a, uint16_t b, uint16_t c, uint8_t d, uint8_t e, uint8_t f, uint8_t g, uint8_t h, uint8_t i, uint8_t j, uint8_t k)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| a | uint32_t | البتات 0-31 من GUID |
| b | uint16_t | البتات 32-47 من GUID |
| c | uint16_t | البتات 48-63 من GUID |
| d | uint8_t | البتات 64-71 من GUID |
| e | uint8_t | البتات 72-79 من GUID |
| f | uint8_t | البتات 80-87 من GUID |
| g | uint8_t | البتات 88-95 من GUID |
| h | uint8_t | البتات 96-103 من GUID |
| i | uint8_t | البتات 104-111 من GUID |
| j | uint8_t | البتات 112-119 من GUID |
| k | uint8_t | البتات 120-127 من GUID |

## انظر أيضًا

* Class [Guid](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
