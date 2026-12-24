---
title: "System::CastEnumerableTo Methode"
linktitle: "CastEnumerableTo"
second_title: "Aspose.Font für C++"
description: "System::CastEnumerableTo Methode. Führt das explizite Casten von Elementen des angegebenen aufzählbaren Objekts in einen anderen Typ in C++ durch."
type: docs
weight: 16900
url: /de/cpp/system/castenumerableto/
---
## System::CastEnumerableTo(const From\&) method


Führt das explizite Casten von Elementen des angegebenen aufzählbaren Objekts in einen anderen Typ durch.

```cpp
template<class To,class From> std::enable_if<System::detail::has_method_get_Count<From>::value, Collections::Generic::ListPtr<To>>::type System::CastEnumerableTo(const From &enumerable)
```


| Parameter | Beschreibung |
| --- | --- |
| Zu | Der Typ, zu dem die Elemente des enumerable-Objekts statisch umgewandelt werden sollen |
| From | Der Typ des enumerable-Objekts |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| enumerable | const From\& | ist Erbe eines Enumerable-Objekts mit definierter get_Count-Methode und enthält die zu konvertierenden Elemente |

### ReturnValue

Ein Zeiger auf eine neue Sammlung, die Elemente des Typs **To** enthält, die den Elementen von **enumerable** entsprechen

## Siehe auch

* Class [ListPtr](../../system.collections.generic/listptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::CastEnumerableTo(const From\&) method


Führt das explizite Casten von Elementen des angegebenen aufzählbaren Objekts in einen anderen Typ durch.

```cpp
template<class To,class From> std::enable_if<!System::detail::has_method_get_Count<From>::value, Collections::Generic::ListPtr<To>>::type System::CastEnumerableTo(const From &enumerable)
```


| Parameter | Beschreibung |
| --- | --- |
| Zu | Der Typ, zu dem die Elemente des enumerable-Objekts statisch umgewandelt werden sollen |
| From | Der Typ des enumerable-Objekts |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| enumerable | const From\& | Enumerable-Objekt, das die zu konvertierenden Elemente enthält |

### ReturnValue

Ein Zeiger auf eine neue Sammlung, die Elemente des Typs **To** enthält, die den Elementen von **enumerable** entsprechen

## Siehe auch

* Class [ListPtr](../../system.collections.generic/listptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
