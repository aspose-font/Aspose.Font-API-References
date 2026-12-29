---
title: "System::Drawing::Image class"
linktitle: "Image"
second_title: "Aspose.Font C++ için"
description: "System::Drawing::Image sınıfı. System::Drawing::Bitmap ve System::Drawing::Metafile sınıfları için temel işlevsellik sağlayan bir temel sınıftır. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve C++'ta fonksiyonlara argüman olarak geçirmek için bu işaretçiyi kullanın."
type: docs
weight: 1200
url: /tr/cpp/system.drawing/image/
---
## Image class


Temel işlevsellik sağlayan [System::Drawing::Bitmap](../bitmap/) ve System::Drawing::Metafile sınıfları için bir temel sınıftır. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve fonksiyonlara argüman olarak geçirmek için bu işaretçiyi kullanın.

```cpp
class Image : public virtual System::IDisposable
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [Clone](./clone/)() | Mevcut nesnenin bir kopyasını oluşturur. |
| [Dispose](./dispose/)() override | Mevcut nesne tarafından edinilen tüm kaynakları serbest bırakır. |
| static [FromFile](./fromfile/)(const String\&, bool) | Belirtilen dosyadan bir [Image](./) nesnesi oluşturur. |
| static [FromHbitmap](./fromhbitmap/)(IntPtr) | Belirtilen GDI bitmap'inden bir [Bitmap](../bitmap/) nesnesi oluşturur. |
| static [FromStream](./fromstream/)(const SharedPtr\<System::IO::Stream\>\&, bool, bool) | Belirtilen akıştan bir [Image](./) nesnesi oluşturur. |
| virtual [get_Flags](./get_flags/)() const | Görüntünün özelliklerini temsil eden ImageFlags enum değerlerinin bit düzeyinde birleşimini döndürür. |
| [get_FrameDimensionsList](./get_framedimensionslist/)() const | Mevcut nesne tarafından temsil edilen görüntü içindeki çerçevelerin boyutlarını temsil eden GUID'lerin bir dizisini döndürür. |
| virtual [get_Height](./get_height/)() const | Görüntünün piksel cinsinden yüksekliğini döndürür. |
| [get_HorizontalResolution](./get_horizontalresolution/)() const | Mevcut nesne tarafından temsil edilen görüntünün inç başına piksel cinsinden yatay çözünürlüğünü döndürür. |
| virtual [get_Palette](./get_palette/)() const | Mevcut nesne tarafından temsil edilen görüntü tarafından kullanılan renk paletini döndürür. |
| virtual [get_PixelFormat](./get_pixelformat/)() const | Mevcut nesne tarafından temsil edilen görüntünün piksel biçimini döndürür. |
| virtual [get_PropertyIdList](./get_propertyidlist/)() const | Bu görüntüde depolanan özellik öğelerinin kimliklerini alır. |
| virtual [get_PropertyItems](./get_propertyitems/)() const | Bu görüntüde depolanan tüm özellik öğelerini (meta veri parçalarını) alır. |
| virtual [get_RawFormat](./get_rawformat/)() const | Mevcut nesne tarafından temsil edilen görüntünün dosya biçimini döndürür. |
| [get_Size](./get_size/)() const | Görüntünün piksel cinsinden genişlik ve yüksekliğini temsil eden bir [Size](../size/) nesnesi döndürür. |
| virtual [get_Tag](./get_tag/)() const | Görüntü hakkında ek veri sağlayan bir nesneyi alır. |
| [get_VerticalResolution](./get_verticalresolution/)() const | Mevcut nesne tarafından temsil edilen görüntünün inç başına piksel cinsinden dikey çözünürlüğünü döndürür. |
| virtual [get_Width](./get_width/)() const | Görüntünün piksel cinsinden genişliğini döndürür. |
| [GetBounds](./getbounds/)(GraphicsUnit\&) | Belirtilen ölçüm birimlerinde görüntünün sınırlarını döndürür. |
| [GetFrameCount](./getframecount/)(const Imaging::FrameDimensionPtr\&) | Belirtilen çerçeve boyutunun çerçeve sayısını döndürür. |
| static [GetPixelFormatSize](./getpixelformatsize/)(Imaging::PixelFormat) | Belirtilen piksel biçiminde renk derinliğini temsil etmek için kullanılan bit sayısını döndürür. |
| [GetPropertyItem](./getpropertyitem/)(int) const | Bu görüntüden belirtilen kimliğe sahip özellik öğesini alır. |
| virtual [GetSkBitmap](./getskbitmap/)() const | Temel bir SkBitmap nesnesini döndürür. |
| [GetThumbnailImage](./getthumbnailimage/)(int, int, Image::GetThumbnailImageAbort, IntPtr) | Bu [System::Drawing::Image](./) nesnesi için bir küçük resim alır. |
| static [IsAlphaPixelFormat](./isalphapixelformat/)(Imaging::PixelFormat) | Belirtilen piksel biçiminin alfa bilgisi içerip içermediğini belirler. |
| virtual [IsMultiImage](./ismultiimage/)() const | Orijinal biçimin çoklu görüntü olup olmadığını döndürür. |
| virtual [RotateFlip](./rotateflip/)(RotateFlipType) | Görüntüyü 90 derecenin katları kadar döndür ve çevir. |
| [Save](./save/)(const String\&) | Mevcut nesne tarafından temsil edilen görüntüyü belirtilen dosyaya PNG formatında kaydeder. |
| [Save](./save/)(const String\&, const Imaging::ImageFormatPtr\&) | Mevcut nesne tarafından temsil edilen görüntüyü belirtilen dosyaya belirtilen formatta kaydeder. |
| [Save](./save/)(const SharedPtr\<System::IO::Stream\>\&, const Imaging::ImageFormatPtr\&) | Mevcut nesne tarafından temsil edilen görüntüyü belirtilen akışa belirtilen formatta kaydeder. |
| [Save](./save/)(const String\&, const Imaging::ImageCodecInfoPtr\&, const Imaging::EncoderParametersPtr\&) | Mevcut nesne tarafından temsil edilen görüntüyü belirtilen kodlayıcı ve kodlayıcı parametrelerini kullanarak belirtilen dosyaya kaydeder. |
| [Save](./save/)(const SharedPtr\<System::IO::Stream\>\&, const Imaging::ImageCodecInfoPtr\&, const Imaging::EncoderParametersPtr\&) | Mevcut nesne tarafından temsil edilen görüntüyü belirtilen kodlayıcı ve kodlayıcı parametrelerini kullanarak belirtilen akışa kaydeder. |
| [SaveAdd](./saveadd/)(const Imaging::EncoderParametersPtr\&) | Önceki bir [Save()](./save/) yöntemi çağrısında belirtilen dosyaya veya akışa bir çerçeve ekler. |
| [SaveAdd](./saveadd/)(const SharedPtr\<Image\>\&, const Imaging::EncoderParametersPtr\&) | Önceki bir [Save()](./save/) yöntemi çağrısında belirtilen dosyaya veya akışa bir çerçeve ekler. |
| [SelectActiveFrame](./selectactiveframe/)(const Imaging::FrameDimensionPtr\&, int) | Belirtilen çerçeveyi seçer. |
| virtual [set_Palette](./set_palette/)(Imaging::ColorPalettePtr) | Mevcut nesne tarafından temsil edilen görüntü tarafından kullanılan renk paletini ayarlar. |
| virtual [set_Tag](./set_tag/)(const System::SharedPtr\<System::Object\>) | Görüntü hakkında ek veri sağlayan bir nesneyi ayarlar. |
| [SetPropertyItem](./setpropertyitem/)(const SharedPtr\<Imaging::PropertyItem\>\&) | Bu görüntü için belirtilen özellik öğesini ayarlar. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [GetThumbnailImageAbort](./getthumbnailimageabort/) | GetThumbnailImage yürütmesini iptal etmek için bir geri arama. |
## Ayrıca Bakınız

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Drawing](../)
* Library [Aspose.Font for C++](../../)
