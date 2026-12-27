---
title: "Aspose::Font::RenderingPath::IPathSegment class"
linktitle: "IPathSegment"
second_title: "Aspose.Font para C++"
description: "Clase Aspose::Font::RenderingPath::IPathSegment. Representa la interfaz de cualquier segmento de ruta en C++."
type: docs
weight: 300
url: /es/cpp/aspose.font.renderingpath/ipathsegment/
---
## IPathSegment class


Representa la interfaz de cualquier segmento de ruta.

```cpp
class IPathSegment : public System::ICloneable
```

## Métodos

| Método | Descripción |
| --- | --- |
| virtual [CompareTo](./compareto/)(System::SharedPtr\<IPathSegment\>) |  |
| virtual [Copy](./copy/)() | Crea una copia del objeto segmento. |
| virtual [Shift](./shift/)(double, double) | Realiza un desplazamiento por las coordenadas x e y. |
| virtual [Transform](./transform/)(const System::SharedPtr\<TransformationMatrix\>\&) | Transforma las coordenadas con la matriz de transformación. |
## Ver también

* Class [ICloneable](../../system/icloneable/)
* Namespace [Aspose::Font::RenderingPath](../)
* Library [Aspose.Font for C++](../../)
