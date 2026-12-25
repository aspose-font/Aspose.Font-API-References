---
title: "System::Text::EncoderReplacementFallbackBuffer::Fallback Methode"
linktitle: "Fallback"
second_title: "Aspose.Font für C++"
description: "System::Text::EncoderReplacementFallbackBuffer::Fallback Methode. Behandelt Kodierungsfehler in C++."
type: docs
weight: 200
url: /de/cpp/system.text/encoderreplacementfallbackbuffer/fallback/
---
## EncoderReplacementFallbackBuffer::Fallback(char_t, int) method


Behandelt Codierungsfehler.

```cpp
virtual bool System::Text::EncoderReplacementFallbackBuffer::Fallback(char_t charUnknown, int index) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| charUnknown | char_t | Unbekanntes Zeichen; ignoriert. |
| Index | int | Unbekannte Zeichenposition; ignoriert. |

### ReturnValue

True, wenn eine Ersetzungszeichenkette bereitgestellt wird und nicht leer ist, sonst false.

## Siehe auch

* Class [EncoderReplacementFallbackBuffer](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncoderReplacementFallbackBuffer::Fallback(char_t, char_t, int) method


Behandelt Codierungsfehler.

```cpp
virtual bool System::Text::EncoderReplacementFallbackBuffer::Fallback(char_t charUnknownHigh, char_t charUnknownLow, int index) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| charUnknownHigh | char_t | Hoher Teil des Surrogatpaars, das den Fehler ausgelöst hat. |
| charUnknownLow | char_t | Niedriger Teil des Surrogatpaars, das den Fehler ausgelöst hat. |
| Index | int | Unbekannte Zeichenposition; ignoriert. |

### ReturnValue

True, wenn eine Ersetzungszeichenkette bereitgestellt wird und nicht leer ist, sonst false.

## Siehe auch

* Class [EncoderReplacementFallbackBuffer](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
