---
title: "System::Drawing::Drawing2D::CustomLineCap-klass"
linktitle: "CustomLineCap"
second_title: "Aspose.Font för C++"
description: "System::Drawing::Drawing2D::CustomLineCap-klass. Representerar en användardefinierad linjekap. Objekt av denna klass bör endast allokeras med hjälp av funktionen System::MakeObject() . Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 400
url: /sv/cpp/system.drawing.drawing2d/customlinecap/
---
## CustomLineCap class


Representerar en användardefinierad linjekap. Objekt av denna klass bör endast allokeras med hjälp av funktionen [System::MakeObject()](../../system/makeobject/) . Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/)-pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class CustomLineCap : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [Clone](./clone/)() | Returnerar en kopia av det aktuella objektet. |
| [CustomLineCap](./customlinecap/)(const SharedPtr\<GraphicsPath\>\&, const SharedPtr\<GraphicsPath\>\&, LineCap, float) | Skapar en ny instans av klassen [CustomLineCap](./) som representerar en användardefinierad linjekap med de angivna egenskaperna. |
| [Dispose](./dispose/)() | Frigör alla operativsystemresurser som förvärvats av det aktuella objektet. |
| [get_BaseCap](./get_basecap/)() const | Returnerar baslinjekap som denna anpassade kap är skapad från. |
| [get_BaseInset](./get_baseinset/)() const | Returnerar avståndet mellan linjen och kapet. |
| [get_StrokeJoin](./get_strokejoin/)() const | Returnerar värdet [LineJoin](../linejoin/) som bestämmer hur linjerna i detta anpassade lock sammanfogas. |
| [get_WidthScale](./get_widthscale/)() const | Returnerar skalan för detta anpassade lock. |
| [GetStrokeCaps](./getstrokecaps/)(LineCap\&, LineCap\&) | Hämtar start- och slutlinjelåsarna för det anpassade locket som representeras av det aktuella objektet. |
| [set_BaseCap](./set_basecap/)(LineCap) | Ställer in baslinjelåsvärdet för detta anpassade lock. |
| [set_BaseInset](./set_baseinset/)(float) | Ställer in avståndet mellan linjen och locket. |
| [set_StrokeJoin](./set_strokejoin/)(LineJoin) | Ställer in värdet [LineJoin](../linejoin/) som bestämmer hur linjerna i detta anpassade lock sammanfogas. |
| [set_WidthScale](./set_widthscale/)(float) | Ställer in skalvärdet för detta anpassade lock. |
| [SetStrokeCaps](./setstrokecaps/)(LineCap, LineCap) | Ställer in start- och slutlinjelåsarna för det anpassade locket som representeras av det aktuella objektet. |
## Se även

* Class [Object](../../system/object/)
* Namespace [System::Drawing::Drawing2D](../)
* Library [Aspose.Font for C++](../../)
