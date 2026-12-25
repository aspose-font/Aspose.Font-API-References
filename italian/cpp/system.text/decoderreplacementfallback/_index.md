---
title: "System::Text::DecoderReplacementFallback class"
linktitle: "DecoderReplacementFallback"
second_title: "Aspose.Font per C++"
description: "System::Text::DecoderReplacementFallback class. Fornisce una strategia di fallback che sostituisce il simbolo errato con un segnaposto. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject() function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into System::SmartPtr pointer and use this pointer to pass it to functions as argument in C++."
type: docs
weight: 800
url: /it/cpp/system.text/decoderreplacementfallback/
---
## DecoderReplacementFallback class


Fornisce una strategia di fallback che sostituisce il simbolo errato con un segnaposto. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class DecoderReplacementFallback : public System::Text::DecoderFallback
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [CreateFallbackBuffer](./createfallbackbuffer/)() override | Crea il buffer di fallback. |
| [DecoderReplacementFallback](./decoderreplacementfallback/)() | Costruttore che utilizza la stringa di sostituzione predefinita "?". |
| [DecoderReplacementFallback](./decoderreplacementfallback/)(const String\&) | Costruttore. |
| [get_DefaultString](./get_defaultstring/)() const | Restituisce la stringa di sostituzione. |
| [get_MaxCharCount](./get_maxcharcount/)() const override | Ottiene il conteggio massimo di caratteri che l'istanza può restituire. |
## Vedi anche

* Class [DecoderFallback](../decoderfallback/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
