---
title: "System::Drawing::Rectangle Klasse"
linktitle: "Rectangle"
second_title: "Aspose.Font für C++"
description: "System::Drawing::Rectangle Klasse. Stellt einen rechteckigen Bereich eines Bildes dar, definiert durch ganzzahlige X- und Y-Koordinaten seiner oberen linken Ecke sowie seiner Breite und Höhe. Dieser Typ sollte auf dem Stack alloziert und an Funktionen per Wert oder Referenz übergeben werden. Verwenden Sie niemals die System::SmartPtr Klasse, um Objekte dieses Typs in C++ zu verwalten."
type: docs
weight: 1900
url: /de/cpp/system.drawing/rectangle/
---
## Rectangle class


Stellt einen rechteckigen Bereich eines Bildes dar, definiert durch ganzzahlige X- und Y-Koordinaten seiner oberen linken Ecke sowie seiner Breite und Höhe. Dieser Typ sollte auf dem Stack alloziert und an Funktionen per Wert oder Referenz übergeben werden. Verwenden Sie niemals die [System::SmartPtr](../../system/smartptr/) Klasse, um Objekte dieses Typs zu verwalten.

```cpp
class Rectangle
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [Ceiling](./ceiling/)(const RectangleF\&) | Erstellt ein [Rectangle](./)-Objekt aus dem angegebenen [RectangleF](../rectanglef/)-Objekt, indem die Positions- und Größenwerte des [RectangleF](../rectanglef/)-Objekts auf die nächsthöheren Ganzzahlen gerundet werden. |
| [Contains](./contains/)(int, int) const | Bestimmt, ob der angegebene Punkt innerhalb des vom aktuellen Objekt dargestellten Rechtecks liegt. |
| [Contains](./contains/)(const Point\&) const | Bestimmt, ob der angegebene Punkt innerhalb des vom aktuellen Objekt dargestellten Rechtecks liegt. |
| [Contains](./contains/)(const Rectangle\&) const | Bestimmt, ob das angegebene Rechteck innerhalb des vom aktuellen Objekt dargestellten Rechtecks liegt. |
| [Equals](./equals/)(const Rectangle\&) const | Bestimmt, ob die vom aktuellen und dem angegebenen Objekt dargestellten Rechtecke identisch sind. |
| static [FromLTRB](./fromltrb/)(int, int, int, int) | Erstellt ein neues [Rectangle](./)-Objekt, das ein Rechteck mit den angegebenen Kantenpositionen darstellt. |
| [get_Bottom](./get_bottom/)() const | Gibt die y‑Koordinate der unteren Kante des vom aktuellen Objekt dargestellten Rechtecks zurück. |
| [get_Height](./get_height/)() const | Gibt die Höhe des vom aktuellen Objekt dargestellten Rechtecks zurück. |
| [get_IsEmpty](./get_isempty/)() const | Bestimmt, ob X‑ und Y‑Koordinaten der oberen linken Ecke des vom aktuellen Objekt dargestellten Rechtecks sowie dessen Breite und Höhe den Wert 0 haben. |
| [get_Left](./get_left/)() const | Gibt die X‑Koordinate der linken Kante des vom aktuellen Objekt dargestellten Rechtecks zurück. |
| [get_Location](./get_location/)() const | Gibt eine Instanz der [Point](../point/)-Klasse zurück, die den Ort der oberen linken Ecke des vom aktuellen Objekt dargestellten Rechtecks angibt. |
| [get_Right](./get_right/)() const | Gibt die X‑Koordinate der rechten Kante des vom aktuellen Objekt dargestellten Rechtecks zurück. |
| [get_Size](./get_size/)() const | Gibt eine Instanz der [Size](../size/)-Klasse zurück, die die Breite und Höhe des vom aktuellen Objekt dargestellten Rechtecks angibt. |
| [get_Top](./get_top/)() const | Gibt die Y‑Koordinate der oberen Kante des vom aktuellen Objekt dargestellten Rechtecks zurück. |
| [get_Width](./get_width/)() const | Gibt die Breite des vom aktuellen Objekt dargestellten Rechtecks zurück. |
| [get_X](./get_x/)() const | Gibt die X‑Koordinate der oberen linken Ecke des vom aktuellen Objekt dargestellten Rechtecks zurück. |
| [get_Y](./get_y/)() const | Gibt die Y‑Koordinate der oberen linken Ecke des vom aktuellen Objekt dargestellten Rechtecks zurück. |
| [GetHashCode](./gethashcode/)() const | Gibt einen Hash‑Code des aktuellen Objekts zurück. |
| [Inflate](./inflate/)(int, int) | Erhöht die Breite und Höhe des vom aktuellen Objekt dargestellten Rechtecks und behält dabei die Position des geometrischen Zentrums des Rechtecks bei. Breite und Höhe werden in beide Richtungen um die angegebenen Beträge vergrößert. |
| [Inflate](./inflate/)(const Size\&) | Erhöht die Breite und Höhe des vom aktuellen Objekt dargestellten Rechtecks und behält dabei die Lage des geometrischen Zentrums des Rechtecks bei. Die Breite und Höhe werden in beide Richtungen um die durch die Breiten- und Höhenwerte des angegebenen Größenobjekts festgelegten Beträge entsprechend erhöht. |
| static [Inflate](./inflate/)(const Rectangle\&, int, int) | Erhöht die Breite und Höhe des vom angegebenen Objekt dargestellten Rechtecks und behält dabei die Lage des geometrischen Zentrums des Rechtecks bei. Die Breite und Höhe werden in beide Richtungen um die angegebenen Beträge erhöht. |
| [Intersect](./intersect/)(const Rectangle\&) | Ersetzt das vom aktuellen Objekt dargestellte Rechteck durch das Rechteck, das sich aus seiner Schnittmenge mit dem vom angegebenen Objekt dargestellten Rechteck ergibt. |
| static [Intersect](./intersect/)(const Rectangle\&, const Rectangle\&) | Gibt ein Rechteck zurück, das das Ergebnis der Schnittmenge der angegebenen Rechtecke ist. |
| [IntersectsWith](./intersectswith/)(const Rectangle\&) | Bestimmt, ob die vom aktuellen und vom angegebenen Objekt dargestellten Rechtecke sich überschneiden. |
| [Offset](./offset/)(const Point\&) | Verschiebt die Position des vom aktuellen Objekt dargestellten Rechtecks um die angegebenen Beträge. |
| [Offset](./offset/)(int, int) | Verschiebt die Position des vom aktuellen Objekt dargestellten Rechtecks um die angegebenen Beträge. |
| [operator RectangleF](./operatorrectanglef/)() const | Gibt ein [RectangleF](../rectanglef/)-Objekt zurück, das ein dem vom aktuellen Objekt dargestellten Rechteck entsprechendes Rechteck darstellt. |
| [operator!=](./operator!=/)(std::nullptr_t) const | Gibt immer true zurück. |
| [operator==](./operator==/)(std::nullptr_t) const | Gibt immer false zurück. |
| [Rectangle](./rectangle/)() | Erstellt eine neue Instanz eines [Rectangle](./)-Objekts, das ein Rechteck mit X- und Y-Koordinaten sowie Breiten- und Höhenwerten von 0 darstellt. |
| [Rectangle](./rectangle/)(int, int, int, int) | Erstellt eine neue Instanz eines [Rectangle](./)-Objekts, das ein Rechteck mit den angegebenen Koordinaten seiner oberen linken Ecke sowie Breite und Höhe darstellt. |
| [Rectangle](./rectangle/)(const Point\&, const Size\&) | Erstellt eine neue Instanz eines [Rectangle](./)-Objekts, das ein Rechteck mit den Koordinaten seiner oberen linken Ecke, angegeben als Instanz der [Point](../point/)-Klasse, sowie Breite und Höhe als Instanz der [Size](../size/)-Klasse darstellt. |
| [Rectangle](./rectangle/)(const System::Windows::Forms::Screen::Rectangle_\&) | Erstellt eine neue Instanz eines [Rectangle](./)-Objekts, das das dem angegebenen Rechteck entsprechende Rechteck darstellt. |
| static [Round](./round/)(const RectangleF\&) | Erstellt ein [Rectangle](./)-Objekt aus dem angegebenen [RectangleF](../rectanglef/)-Objekt, indem die Positions- und Größenwerte des [RectangleF](../rectanglef/)-Objekts auf die nächsten Ganzzahlen gerundet werden. |
| [set_Height](./set_height/)(int) | Setzt die Höhe des vom aktuellen Objekt dargestellten Rechtecks. |
| [set_Location](./set_location/)(Point) | Setzt die Position der oberen linken Ecke des vom aktuellen Objekt dargestellten Rechtecks. |
| [set_Size](./set_size/)(Size) | Setzt die Breite und Höhe des vom aktuellen Objekt dargestellten Rechtecks. |
| [set_Width](./set_width/)(int) | Setzt die Breite des vom aktuellen Objekt dargestellten Rechtecks. |
| [set_X](./set_x/)(int) | Setzt die X-Koordinate der oberen linken Ecke des vom aktuellen Objekt dargestellten Rechtecks. |
| [set_Y](./set_y/)(int) | Setzt die Y-Koordinate der oberen linken Ecke des vom aktuellen Objekt dargestellten Rechtecks. |
| [ToString](./tostring/)() const | Gibt die Zeichenkettenrepräsentation des aktuellen Objekts zurück. |
| static [Truncate](./truncate/)(const RectangleF\&) | Erstellt ein [Rectangle](./)-Objekt aus dem angegebenen [RectangleF](../rectanglef/)-Objekt, indem die Positions- und Größenwerte des [RectangleF](../rectanglef/)-Objekts auf die nächstniedrigeren Ganzzahlen abgeschnitten werden. |
| static [Union](./union/)(const Rectangle\&, const Rectangle\&) | Gibt ein Rechteck zurück, das das Ergebnis der Vereinigung der angegebenen Rechtecke ist. |
## Felder

| Feld | Beschreibung |
| --- | --- |
| static [Empty](./empty/) | Ein leeres Rechteck, d.h. ein Rechteck, dessen Lage- und Größenwerte Null sind. |
## Siehe auch

* Namespace [System::Drawing](../)
* Library [Aspose.Font for C++](../../)
