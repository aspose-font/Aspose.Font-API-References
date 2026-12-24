---
title: "System::Text::DecoderReplacementFallback Klasse"
linktitle: "DecoderReplacementFallback"
second_title: "Aspose.Font für C++"
description: "System::Text::DecoderReplacementFallback Klasse. Stellt eine Fallback-Strategie bereit, bei der ein fehlerhaftes Symbol durch einen Platzhalter ersetzt wird. Objekte dieser Klasse sollten nur mittels System::MakeObject() Funktion alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 800
url: /de/cpp/system.text/decoderreplacementfallback/
---
## DecoderReplacementFallback class


Stellt eine Fallback-Strategie bereit, bei der ein fehlerhaftes Symbol durch einen Platzhalter ersetzt wird. Objekte dieser Klasse sollten nur mittels [System::MakeObject()](../../system/makeobject/) Funktion alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class DecoderReplacementFallback : public System::Text::DecoderFallback
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [CreateFallbackBuffer](./createfallbackbuffer/)() override | Erstellt einen Fallback-Puffer. |
| [DecoderReplacementFallback](./decoderreplacementfallback/)() | Konstruktor, der den Standard-\"?\"-Ersetzungsstring verwendet. |
| [DecoderReplacementFallback](./decoderreplacementfallback/)(const String\&) | Konstruktor. |
| [get_DefaultString](./get_defaultstring/)() const | Liefert den Ersetzungsstring. |
| [get_MaxCharCount](./get_maxcharcount/)() const override | Ermittelt die maximale Anzahl von Zeichen, die die Instanz zurückgeben kann. |
## Siehe auch

* Class [DecoderFallback](../decoderfallback/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
