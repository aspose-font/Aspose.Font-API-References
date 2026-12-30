---
title: "classe System::Drawing::Imaging::ImageAttributes"
linktitle: "ImageAttributes"
second_title: "Aspose.Font per C++"
description: "classe System::Drawing::Imaging::ImageAttributes. Rappresenta le informazioni su come i colori dell'immagine vengono manipolati durante il rendering. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò proverà errori di runtime e/o fault di asserzione. Avvolgere sempre questa classe in un puntatore System::SmartPtr e utilizzare tale puntatore per passarlo alle funzioni come argomento in C++."
type: docs
weight: 900
url: /it/cpp/system.drawing.imaging/imageattributes/
---
## ImageAttributes class


Rappresenta le informazioni su come i colori dell'immagine vengono manipolati durante il rendering. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò proverà errori di runtime e/o fault di asserzione. Avvolgere sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizzare tale puntatore per passarlo alle funzioni come argomento.

```cpp
class ImageAttributes : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [ClearBrushRemapTable](./clearbrushremaptable/)() | NON IMPLEMENTATO. |
| [ClearColorKey](./clearcolorkey/)(ColorAdjustType) | Cancella la chiave di colore per la categoria specificata. |
| [ClearColorMatrix](./clearcolormatrix/)(ColorAdjustType) | NON IMPLEMENTATO. |
| [ClearGamma](./cleargamma/)(ColorAdjustType) | NON IMPLEMENTATO. |
| [ClearNoOp](./clearnoop/)(ColorAdjustType) | NON IMPLEMENTATO. |
| [ClearOutputChannel](./clearoutputchannel/)(ColorAdjustType) | NON IMPLEMENTATO. |
| [ClearOutputChannelColorProfile](./clearoutputchannelcolorprofile/)(ColorAdjustType) | NON IMPLEMENTATO. |
| [ClearRemapTable](./clearremaptable/)(ColorAdjustType) | NON IMPLEMENTATO. |
| [ClearThreshold](./clearthreshold/)(ColorAdjustType) | NON IMPLEMENTATO. |
| [Clone](./clone/)() | Crea una copia dell'oggetto corrente. |
| [Dispose](./dispose/)() | Rilascia tutte le risorse del sistema operativo acquisite dall'oggetto corrente. |
| [GetAdjustedPalette](./getadjustedpalette/)(const SharedPtr\<ColorPalette\>\&, ColorAdjustType) | NON IMPLEMENTATO. |
| [ImageAttributes](./imageattributes/)() | Costruttore predefinito. |
| [SetBrushRemapTable](./setbrushremaptable/)(const ArrayPtr\<SharedPtr\<ColorMap\>\>\&) | NON IMPLEMENTATO. |
| [SetColorKey](./setcolorkey/)(Color, Color, ColorAdjustType) | Imposta l'intervallo di colore che viene reso trasparente durante il rendering. |
| [SetColorMatrices](./setcolormatrices/)(const SharedPtr\<ColorMatrix\>\&, const SharedPtr\<ColorMatrix\>\&, ColorMatrixFlag, ColorAdjustType) | NON IMPLEMENTATO. |
| [SetColorMatrix](./setcolormatrix/)(const SharedPtr\<ColorMatrix\>\&, ColorMatrixFlag, ColorAdjustType) | Imposta la matrice di regolazione del colore. |
| [SetGamma](./setgamma/)(float, ColorAdjustType) | NON IMPLEMENTATO. |
| [SetNoOp](./setnoop/)(ColorAdjustType) | NON IMPLEMENTATO. |
| [SetOutputChannel](./setoutputchannel/)(ColorChannelFlag, ColorAdjustType) | NON IMPLEMENTATO. |
| [SetOutputChannelColorProfile](./setoutputchannelcolorprofile/)(const String\&, ColorAdjustType) | NON IMPLEMENTATO. |
| [SetRemapTable](./setremaptable/)(const ArrayPtr\<SharedPtr\<ColorMap\>\>\&, ColorAdjustType) | NON IMPLEMENTATO. |
| [SetThreshold](./setthreshold/)(float, ColorAdjustType) | NON IMPLEMENTATO. |
| [SetWrapMode](./setwrapmode/)(Drawing2D::WrapMode, Color, bool) | Imposta la modalità di avvolgimento e il colore usati per decidere come ripetere una texture su una forma, o ai bordi della forma. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Drawing::Imaging](../)
* Library [Aspose.Font for C++](../../)
