---
title: "System::String::String 构造函数"
linktitle: "字符串"
second_title: "Aspose.Font 适用于 C++"
description: "System::String::String 构造函数。默认构造函数。创建在 C++ 中被视为 null 的字符串对象。"
type: docs
weight: 100
url: /zh/cpp/system/string/string/
---
## String::String() constructor


默认构造函数。创建被视为 null 的字符串对象。

```cpp
System::String::String()
```

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(codeporting_icu::UnicodeString\&&) constructor


移动构造函数。

```cpp
System::String::String(codeporting_icu::UnicodeString &&str) noexcept
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | codeporting_icu::UnicodeString\&& | UnicodeString 包装为 [String](../)。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const ArrayPtr\<char16_t\>\&) constructor


将整个字符数组转换为字符串。

```cpp
System::String::String(const ArrayPtr<char16_t> &arr)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arr | const ArrayPtr\<char16_t\>\& | [Array](../../array/) 转换为字符串。 |

## 另请参阅

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const ArrayPtr\<char16_t\>\&, int, int) constructor


将字符数组的子范围转换为字符串。如果参数超出数组边界，则构造空字符串。

```cpp
System::String::String(const ArrayPtr<char16_t> &arr, int offset, int len)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arr | const ArrayPtr\<char16_t\>\& | 字符数组。 |
| offset | int | 子数组起始索引。 |
| len | int | 子数组长度。 |

## 另请参阅

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const char *, int) constructor


从字符字符串指针和显式长度构造字符串。

```cpp
System::String::String(const char *str, int length)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const char * | [String](../) 指向 UTF8 数据的指针，可能是字面量或数组。 |
| 长度 | int | 显式字符串长度 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const char16_t *, int) constructor


从字符字符串指针和显式长度构造字符串。

```cpp
System::String::String(const char16_t *str, int length)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const char16_t * | [String](../) 指针，可能是字面量或数组。 |
| 长度 | int | 显式字符串长度 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const char16_t *, int, int) constructor


从起始位置的字符字符串指针使用长度构造字符串。

```cpp
System::String::String(const char16_t *str, int start, int length)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const char16_t * | [String](../) 指针，可能是字面量或数组。 |
| 开始 | int | 起始位置。 |
| length | int | [String](../) 长度。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const char16_t, int) constructor


填充构造函数。

```cpp
System::String::String(const char16_t ch, int count)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| ch | const char16_t | 填充字符。 |
| count | int | 目标长度。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const codeporting_icu::UnicodeString\&) constructor


将 UnicodeString 包装为 [String](../)。

```cpp
System::String::String(const codeporting_icu::UnicodeString &str)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const codeporting_icu::UnicodeString\& | UnicodeString 包装为 [String](../)。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const ReadOnlySpan\<char16_t\>\&) constructor


初始化 [System.String](../) 类的新实例，以指定的只读跨度中指示的 Unicode 字符。

```cpp
System::String::String(const ReadOnlySpan<char16_t> &value)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const ReadOnlySpan\<char16_t\>\& | 只读的 Unicode 字符跨度。 |

## 另请参阅

* Class [ReadOnlySpan](../../readonlyspan/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const std::string\&) constructor


从以 UTF-8 格式呈现的 std::string 字符串创建 [String](../)。

```cpp
System::String::String(const std::string &utf8str)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| utf8str | const std::string\& | std::string 字符串转换为 [String](../)。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const std::u16string\&) constructor


从 utf16 字符串创建 [String](../)。

```cpp
System::String::String(const std::u16string &str)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const std::u16string\& | Utf16 字符串转换为 [String](../)。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const std::u32string\&) constructor


从 std::u32string 字符串创建 [String](../)。

```cpp
System::String::String(const std::u32string &u32str)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| u32str | const std::u32string\& | std::u32string 字符串转换为 [String](../)。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const std::wstring\&) constructor


从宽字符字符串创建 [String](../)。

```cpp
System::String::String(const std::wstring &str)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const std::wstring\& | 宽字符字符串转换为 [String](../)。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const String\&) constructor


拷贝构造函数。

```cpp
System::String::String(const String &str)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const String\& | [String](../) 用于复制。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const T\&, typename std::enable_if\<IsStringPointer\<T, char\>::value\>::type *) constructor


基于字符字符串指针构造字符串。将指向的字符串视为 UTF8 编码的以 null 结尾，并根据 null 字符计算目标字符串长度。

```cpp
template<typename T> System::String::String(const T &value, typename std::enable_if<IsStringPointer<T, char>::value>::type *=nullptr)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const T\& | 字符字符串指针。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const T\&, typename std::enable_if\<IsStringPointer\<T, char16_t\>::value\>::type *) constructor


基于字符字符串指针构造字符串。将指向的字符串视为以 null 结尾，并根据 null 字符计算目标字符串长度。

```cpp
template<typename T> System::String::String(const T &value, typename std::enable_if<IsStringPointer<T, char16_t>::value>::type *=nullptr)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const T\& | 字符字符串指针。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const T\&, typename std::enable_if\<IsStringPointer\<T, wchar_t\>::value\>::type *) constructor


基于宽字符字符串指针构造字符串。将指向的字符串视为以 null 结尾，并根据 null 字符计算目标字符串长度。由于在某些平台上 wchar_t 的转换耗时较长，因而不允许隐式转换。

```cpp
template<typename T> System::String::String(const T &value, typename std::enable_if<IsStringPointer<T, wchar_t>::value>::type *=nullptr)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const T\& | 字符字符串指针。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const T\&, typename std::enable_if\<std::is_same\<T, std::nullptr_t\>::value\>::type *) constructor


nullptr 构造函数。声明为模板以解决与其他模板构造函数的优先级冲突。

```cpp
template<typename T> System::String::String(const T &value, typename std::enable_if<std::is_same<T, std::nullptr_t>::value>::type *=nullptr)
```


| 参数 | 描述 |
| --- | --- |
| T | 应为 nullptr_t |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const T\& | nullptr |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const wchar_t *, int) constructor


从宽字符字符串指针和显式长度构造字符串。由于在某些平台上 wchar_t 的转换耗时较长，因而不允许隐式转换。

```cpp
System::String::String(const wchar_t *str, int length)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | const wchar_t * | [String](../) 指针，可能是字面量或数组。 |
| 长度 | int | 显式字符串长度 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(const wchar_t, int) constructor


填充构造函数。由于在某些平台上 wchar_t 的转换耗时较长，因而不允许隐式转换。

```cpp
System::String::String(const wchar_t ch, int count=1)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| ch | const wchar_t | 填充字符。 |
| count | int | 目标长度。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(String\&&) constructor


移动构造函数。

```cpp
System::String::String(String &&str) noexcept
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| str | String\&& | [String](../) 用于移动数据。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(T\&, typename std::enable_if\<IsStringLiteral\<T, char\>::value\>::type *) constructor


基于字符串字面量构造字符串。将字面量视为 UTF8 编码的以 null 结尾的字符串，并根据字面量大小计算目标字符串长度。

```cpp
template<typename T> System::String::String(T &value, typename std::enable_if<IsStringLiteral<T, char>::value>::type *=nullptr)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | T\& | [String](../) 字面指针。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(T\&, typename std::enable_if\<IsStringLiteral\<T, char16_t\>::value\>::type *) constructor


基于字符串字面量构造字符串。将字面量视为以 null 结尾的字符串，并根据字面量大小计算目标字符串长度。

```cpp
template<typename T> System::String::String(T &value, typename std::enable_if<IsStringLiteral<T, char16_t>::value>::type *=nullptr)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | T\& | [String](../) 字面指针。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::String(T\&, typename std::enable_if\<IsStringLiteral\<T, wchar_t\>::value\>::type *) constructor


基于宽字符串字面量构造字符串。将字面量视为以 null 结尾的字符串，并根据字面量大小计算目标字符串长度。某些平台上 wchar_t 的转换耗时较长，因此不允许隐式转换。

```cpp
template<typename T> System::String::String(T &value, typename std::enable_if<IsStringLiteral<T, wchar_t>::value>::type *=nullptr)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | T\& | [String](../) 字面指针。 |

## 另请参阅

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
