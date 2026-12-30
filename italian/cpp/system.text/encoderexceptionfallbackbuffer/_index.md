---
title: "Classe System::Text::EncoderExceptionFallbackBuffer"
linktitle: "EncoderExceptionFallbackBuffer"
second_title: "Aspose.Font per C++"
description: "Classe System::Text::EncoderExceptionFallbackBuffer. Buffer per la strategia di fallback di codifica che lancia eccezioni. Non memorizza nulla in realtà, ma lancia eccezioni invece. Gli oggetti di questa classe dovrebbero essere allocati solo usando la funzione System::MakeObject() . Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e usa questo puntatore per passarla alle funzioni come argomento in C++."
type: docs
weight: 1200
url: /it/cpp/system.text/encoderexceptionfallbackbuffer/
---
## EncoderExceptionFallbackBuffer class


[Buffer](../../system/buffer/) for exception-throwing encoding fallback strategy. Doesn't store anything actually, but throws instead. Objects of this class should only be allocated using [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class EncoderExceptionFallbackBuffer : public System::Text::EncoderFallbackBuffer
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [EncoderExceptionFallbackBuffer](./encoderexceptionfallbackbuffer/)() | Costruttore. |
| [Fallback](./fallback/)(char_t, int) override | Gestisce i fallimenti di codifica. |
| [Fallback](./fallback/)(char_t, char_t, int) override | Gestisce i fallimenti di codifica. |
| [get_Remaining](./get_remaining/)() const override | Ottiene il numero di caratteri rimanenti. |
| [GetNextChar](./getnextchar/)() override | Restituisce il prossimo carattere disponibile. |
| [MovePrevious](./moveprevious/)() override | Si sposta al carattere precedente. |
## Vedi anche

* Class [EncoderFallbackBuffer](../encoderfallbackbuffer/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
