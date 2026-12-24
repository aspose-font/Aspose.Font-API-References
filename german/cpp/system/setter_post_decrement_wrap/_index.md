---
title: "System::setter_post_decrement_wrap Methode"
linktitle: "setter_post_decrement_wrap"
second_title: "Aspose.Font für C++"
description: "System::setter_post_decrement_wrap Methode. Der Übersetzer übersetzt C#-Postdekrement‑Ausdrücke, die auf die Eigenschaft einer Instanz abzielen, für die Setter und Getter definiert sind, in einen Aufruf dieser Funktion (Überladung für const‑Getter) in C++."
type: docs
weight: 39700
url: /de/cpp/system/setter_post_decrement_wrap/
---
## System::setter_post_decrement_wrap(Host *const, T(HostConstGet::*)() const, void(HostSet::*)(T)) method


Der Übersetzer übersetzt C#-Postdekrement-Ausdrücke, die auf die Eigenschaft einer Instanz abzielen, für die Setter und Getter definiert sind, in den Aufruf dieser Funktion (Überladung für const-Getter).

```cpp
template<typename T,typename Host,typename HostConstGet,typename HostSet> std::enable_if<std::is_base_of<HostConstGet, Host>::value &&std::is_base_of<HostSet, Host>::value, T>::type System::setter_post_decrement_wrap(Host *const host, T(HostConstGet::*pGetter)() const, void(HostSet::*pSetter)(T))
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der Eigenschaft. |
| Host | - Klasse der Instanz, die geändert werden soll |
| HostConstGet | - Host selbst oder dessen Basistyp, in dem der Getter der Eigenschaft definiert ist |
| HostSet | - Host selbst oder dessen Basistyp, in dem der Setter der Eigenschaft definiert ist |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| host | Host *const | Instanz, für die Getter und Setter aufgerufen werden. |
| pGetter | T(HostConstGet::*)() const | Funktionszeiger, der auf die Getter-Funktion der Eigenschaft zeigt |
| pSetter | void(HostSet::*)(T) | Funktionszeiger, der auf die Setter-Funktion der Eigenschaft zeigt |

### ReturnValue

Der Wert der Eigenschaft vor dem Inkrementieren

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::setter_post_decrement_wrap(Host *const, T(HostGet::*)(), void(HostSet::*)(T)) method


Der Übersetzer übersetzt C#-Postdekrement-Ausdrücke, die auf die Eigenschaft einer Instanz abzielen, für die Setter und Getter definiert sind, in den Aufruf dieser Funktion (Überladung für nicht-const-Getter).

```cpp
template<typename T,typename Host,typename HostGet,typename HostSet> std::enable_if<std::is_base_of<HostGet, Host>::value &&std::is_base_of<HostSet, Host>::value, T>::type System::setter_post_decrement_wrap(Host *const host, T(HostGet::*pGetter)(), void(HostSet::*pSetter)(T))
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der Eigenschaft. |
| Host | - Klasse der Instanz, die geändert werden soll |
| HostGet | - Host selbst oder dessen Basistyp, in dem der Getter der Eigenschaft definiert ist |
| HostSet | - Host selbst oder dessen Basistyp, in dem der Setter der Eigenschaft definiert ist |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| host | Host *const | Instanz, für die Getter und Setter aufgerufen werden. |
| pGetter | T(HostGet::*)() | Funktionszeiger, der auf die Getter-Funktion der Eigenschaft zeigt |
| pSetter | void(HostSet::*)(T) | Funktionszeiger, der auf die Setter-Funktion der Eigenschaft zeigt |

### ReturnValue

Der Wert der Eigenschaft vor dem Inkrementieren

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::setter_post_decrement_wrap(T(*)(), void(*)(T)) method


Der Übersetzer übersetzt C#-Postdekrement-Ausdrücke, die auf die Eigenschaft einer Klasse abzielen, für die Setter und Getter definiert sind, in den Aufruf dieser Funktion.

```cpp
template<typename T> T System::setter_post_decrement_wrap(T(*pGetter)(), void(*pSetter)(T))
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der Eigenschaft |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| pGetter | T(*)() | Funktionszeiger, der auf die freie Getter-Funktion der Eigenschaft zeigt |
| pSetter | void(*)(T) | Funktionszeiger, der auf die freie Setter-Funktion der Eigenschaft zeigt |

### ReturnValue

Der Wert der Eigenschaft vor dem Inkrementieren

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
