---
title: "Конструктор System::Drawing::Bitmap::Bitmap"
linktitle: "Bitmap"
second_title: "Aspose.Font для C++"
description: "Конструктор System::Drawing::Bitmap::Bitmap. Создаёт новый объект Bitmap из указанного существующего изображения в C++."
type: docs
weight: 100
url: /ru/cpp/system.drawing/bitmap/bitmap/
---
## Bitmap::Bitmap(const SharedPtr\<Image\>\&) constructor


Создаёт новый объект [Bitmap](../) из указанного существующего изображения.

```cpp
System::Drawing::Bitmap::Bitmap(const SharedPtr<Image> &original)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| original | const SharedPtr\<Image\>\& | Существующее изображение, из которого создаётся растровое изображение |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Image](../../image/)
* Class [Bitmap](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## Bitmap::Bitmap(const SharedPtr\<Image\>\&, const Size\&) constructor


Создаёт новый объект [Bitmap](../) из указанного существующего изображения, масштабированного до указанного размера.

```cpp
System::Drawing::Bitmap::Bitmap(const SharedPtr<Image> &original, const Size &size)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| original | const SharedPtr\<Image\>\& | Существующее изображение, из которого создаётся растровое изображение |
| size | const Size\& | Размер нового изображения |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Image](../../image/)
* Class [Size](../../size/)
* Class [Bitmap](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## Bitmap::Bitmap(const SharedPtr\<Image\>\&, int, int) constructor


Создаёт новый объект [Bitmap](../) из указанного существующего изображения с шириной и высотой, масштабированными до указанных значений.

```cpp
System::Drawing::Bitmap::Bitmap(const SharedPtr<Image> &original, int width, int height)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| original | const SharedPtr\<Image\>\& | Существующее изображение, из которого создаётся растровое изображение |
| ширина | int | Ширина нового изображения |
| высота | int | Высота нового изображения |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Image](../../image/)
* Class [Bitmap](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## Bitmap::Bitmap(const SharedPtr\<System::IO::Stream\>\&, bool) constructor


Создаёт новый объект [Bitmap](../) из указанного потока.

```cpp
System::Drawing::Bitmap::Bitmap(const SharedPtr<System::IO::Stream> &stream, bool useIcm=false)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | const SharedPtr\<System::IO::Stream\>\& | Поток, содержащий данные изображения |
| useIcm | bool | IGNORED |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [Bitmap](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## Bitmap::Bitmap(const String\&) constructor


Создаёт новый объект [Bitmap](../) из указанного файла.

```cpp
System::Drawing::Bitmap::Bitmap(const String &filename)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| filename | const String\& | Имя файла, содержащего данные изображения |

## См. также

* Class [String](../../../system/string/)
* Class [Bitmap](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## Bitmap::Bitmap(const String\&, bool) constructor


Создаёт новый объект [Bitmap](../) из указанного файла.

```cpp
System::Drawing::Bitmap::Bitmap(const String &filename, bool useIcm)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| filename | const String\& | Имя файла, содержащего данные изображения |
| useIcm | bool | IGNORED |

## См. также

* Class [String](../../../system/string/)
* Class [Bitmap](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## Bitmap::Bitmap(int, int, Imaging::PixelFormat) constructor


Создаёт новый объект [Bitmap](../), представляющий растровое изображение с указанными шириной, высотой, форматом пикселей и данными пикселей.

```cpp
System::Drawing::Bitmap::Bitmap(int width, int height, Imaging::PixelFormat format=Imaging::PixelFormat::Format32bppArgb)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| ширина | int | Ширина изображения |
| высота | int | Высота изображения |
| формат | Imaging::PixelFormat | Пиксельный формат изображения |

## См. также

* Enum [PixelFormat](../../../system.drawing.imaging/pixelformat/)
* Class [Bitmap](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
