---
title: "System::Text::StringBuilder::Append méthode"
linktitle: "Ajouter"
second_title: "Aspose.Font pour C++"
description: "System::Text::StringBuilder::Append méthode. Ajoute un caractère au builder en C++."
type: docs
weight: 300
url: /fr/cpp/system.text/stringbuilder/append/
---
## StringBuilder::Append(char_t) method


Ajoute un caractère au constructeur.

```cpp
StringBuilder * System::Text::StringBuilder::Append(char_t c)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| c | char_t | Valeur du caractère. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(char_t, int) method


Ajoute des caractères au constructeur.

```cpp
StringBuilder * System::Text::StringBuilder::Append(char_t c, int count)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| c | char_t | Valeur du caractère. |
| count | int | Combien de fois répéter le caractère à insérer. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const ArrayPtr\<char_t\>\&) method


Ajoute le tableau de caractères au builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const ArrayPtr<char_t> &arr)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| arr | const ArrayPtr\<char_t\>\& | Caractères à ajouter. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const ArrayPtr\<char_t\>\&, int, int) method


Ajoute une tranche du tableau de caractères au builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const ArrayPtr<char_t> &arr, int startIndex, int charCount)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| arr | const ArrayPtr\<char_t\>\& | Caractères à ajouter. |
| startIndex | int | Indice de début de la tranche. |
| charCount | int | Longueur de la tranche. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const SharedPtr\<StringBuilder\>\&) method


Ajoute le contenu du builder au builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const SharedPtr<StringBuilder> &builder)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| builder | const SharedPtr\<StringBuilder\>\& | Builder à partir duquel ajouter du contenu. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const SharedPtr\<T\>\&) method


Ajoute la représentation sous forme de chaîne de l'objet au builder.

```cpp
template<class T> StringBuilder * System::Text::StringBuilder::Append(const SharedPtr<T> &obj)
```


| Paramètre | Description |
| --- | --- |
| T | [Object](../../../system/object/) type. |

| Paramètre | Type | Description |
| --- | --- | --- |
| obj | const SharedPtr\<T\>\& | [Object](../../../system/object/) à sérialiser et ajouter. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const String\&) method


Ajoute la chaîne au builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const String &str)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| str | const String\& | [String](../../../system/string/) à ajouter. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Class [String](../../../system/string/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const String\&, int, int) method


Ajoute une tranche de chaîne au builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const String &str, int startIndex, int charCount)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| str | const String\& | [String](../../../system/string/) à ajouter. |
| startIndex | int | Indice de début de la tranche. |
| charCount | int | Longueur de la tranche. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Class [String](../../../system/string/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(double) method


Ajoute une valeur à virgule flottante au builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(double df)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| df | double | Valeur à sérialiser et ajouter. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(E) method


Ajoute la représentation sous forme de chaîne de la valeur d'énumération au builder.

```cpp
template<class E> std::enable_if<std::is_enum<E>::value, StringBuilder *>::type System::Text::StringBuilder::Append(E e)
```


| Paramètre | Description |
| --- | --- |
| E | [Enum](../../../system/enum/) type. |

| Paramètre | Type | Description |
| --- | --- | --- |
| e | E | Valeur à sérialiser et ajouter. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(float) method


Ajoute une valeur à virgule flottante au builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(float f)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| f | float | Valeur à sérialiser et ajouter. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(int) method


Ajoute une valeur entière au builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(int i)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| i | int | Valeur à sérialiser et ajouter. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(T) method


Ajoute une valeur arithmétique au builder.

```cpp
template<typename T> std::enable_if<std::is_arithmetic<T>::value, StringBuilder *>::type System::Text::StringBuilder::Append(T value)
```


| Paramètre | Description |
| --- | --- |
| T | Type arithmétique. |

| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | T | Valeur à sérialiser et ajouter. |

### ReturnValue

Ce pointeur.

## Voir aussi

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
