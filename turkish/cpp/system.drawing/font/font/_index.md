---
title: "System::Drawing::Font::Font yapıcı"
linktitle: "Font"
second_title: "Aspose.Font C++ için"
description: "System::Drawing::Font::Font yapıcı. C++'da belirtilen mevcut yazı tipini belirtilen yazı tipi stiliyle temsil eden Font sınıfının yeni bir örneğini oluşturur."
type: docs
weight: 100
url: /tr/cpp/system.drawing/font/font/
---
## Font::Font(const SharedPtr\<Font\>\&, FontStyle) constructor


Belirtilen mevcut fontu ve belirtilen font stilini temsil eden yeni bir [Font](../) sınıfı örneği oluşturur.

```cpp
System::Drawing::Font::Font(const SharedPtr<Font> &prototype, FontStyle new_style)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| prototip | const SharedPtr\<Font\>\& | Yeni fontun oluşturulacağı mevcut font |
| new_style | FontStyle | Yeni fonta uygulanacak bir font stili |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontStyle](../../fontstyle/)
* Class [Font](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Font(const SharedPtr\<FontFamily\>\&, float, FontStyle, GraphicsUnit, uint8_t, bool) constructor


Yeni bir [Font](../) sınıfı örneği oluşturur.

```cpp
System::Drawing::Font::Font(const SharedPtr<FontFamily> &family, float em_size, FontStyle style, GraphicsUnit unit=GraphicsUnit::Point, uint8_t gdi_charset=1, bool gdi_vertical_font=false)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| family | const SharedPtr\<FontFamily\>\& | Yeni fontun font ailesi |
| em_size | float | Yeni fontun **unit** parametresiyle belirtilen birimlerdeki em boyutu |
| style | FontStyle | Yeni fontun stili |
| unit | GraphicsUnit | Yeni fontun ölçüm birimleri |
| gdi_charset | uint8_t | Yeni font için kullanılacak bir GDI karakter kümesi |
| gdi_vertical_font | bool | Yeni font bir GDI dikey fontundan türetilmişse doğru |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontFamily](../../fontfamily/)
* Enum [FontStyle](../../fontstyle/)
* Enum [GraphicsUnit](../../graphicsunit/)
* Class [Font](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Font(const SharedPtr\<FontFamily\>\&, float, GraphicsUnit) constructor


Yeni bir [Font](../) sınıfı örneği oluşturur.

```cpp
System::Drawing::Font::Font(const SharedPtr<FontFamily> &family, float em_size, GraphicsUnit unit=GraphicsUnit::Point)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| family | const SharedPtr\<FontFamily\>\& | Yeni fontun font ailesi |
| em_size | float | Yeni fontun **unit** parametresiyle belirtilen birimlerdeki em boyutu |
| unit | GraphicsUnit | Yeni fontun ölçüm birimleri |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontFamily](../../fontfamily/)
* Enum [GraphicsUnit](../../graphicsunit/)
* Class [Font](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Font(const String\&, float, FontStyle, GraphicsUnit, uint8_t, bool) constructor


Yeni bir [Font](../) sınıfı örneği oluşturur.

```cpp
System::Drawing::Font::Font(const String &family_name, float em_size, FontStyle style, GraphicsUnit unit=GraphicsUnit::Point, uint8_t gdi_charset=1, bool gdi_vertical_font=false)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| family_name | const String\& | Yeni fontun font ailesinin adı |
| em_size | float | Yeni fontun **unit** parametresiyle belirtilen birimlerdeki em boyutu |
| style | FontStyle | Yeni fontun stili |
| unit | GraphicsUnit | Yeni fontun ölçüm birimleri |
| gdi_charset | uint8_t | Yeni font için kullanılacak bir GDI karakter kümesi |
| gdi_vertical_font | bool | Yeni font bir GDI dikey fontundan türetilmişse doğru |

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Enum [FontStyle](../../fontstyle/)
* Enum [GraphicsUnit](../../graphicsunit/)
* Class [Font](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Font(const String\&, float, GraphicsUnit) constructor


Yeni bir [Font](../) sınıfı örneği oluşturur.

```cpp
System::Drawing::Font::Font(const String &family_name, float em_size, GraphicsUnit unit=GraphicsUnit::Point)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| family_name | const String\& | Yeni fontun font ailesinin adı |
| em_size | float | Yeni fontun **unit** parametresiyle belirtilen birimlerdeki em boyutu |
| unit | GraphicsUnit | Yeni fontun ölçüm birimleri |

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Enum [GraphicsUnit](../../graphicsunit/)
* Class [Font](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
