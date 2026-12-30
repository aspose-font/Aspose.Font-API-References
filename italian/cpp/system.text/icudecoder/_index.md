---
title: "Classe System::Text::ICUDecoder"
linktitle: "ICUDecoder"
second_title: "Aspose.Font per C++"
description: "Classe System::Text::ICUDecoder. Decodificatore che utilizza ICU per la decodifica. Gli oggetti di questa classe dovrebbero essere allocati solo usando la funzione System::MakeObject() . Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e usa questo puntatore per passarla alle funzioni come argomento in C++."
type: docs
weight: 2200
url: /it/cpp/system.text/icudecoder/
---
## ICUDecoder class


[Decoder](../decoder/) that uses ICU for decoding. Objects of this class should only be allocated using [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class ICUDecoder : public System::Text::Decoder
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [Convert](./convert/)(ArrayPtr\<uint8_t\>, int, int, ArrayPtr\<char_t\>, int, int, bool, int\&, int\&, bool\&) | Converte byte in caratteri. |
| virtual [Convert](./convert/)(const uint8_t *, int, char_t *, int, bool, int\&, int\&, bool\&) | Converte byte in caratteri. |
| virtual [GetCharCount](./getcharcount/)(ArrayPtr\<uint8_t\>, int, int) | Ottiene il numero di caratteri necessari per decodificare un buffer. |
| virtual [GetCharCount](./getcharcount/)(ArrayPtr\<uint8_t\>, int, int, bool) | Ottiene il numero di caratteri necessari per decodificare un buffer. |
| virtual [GetCharCount](./getcharcount/)(const uint8_t *, int, bool) | Ottiene il numero di caratteri necessari per decodificare un buffer. |
| virtual [GetChars](./getchars/)(ArrayPtr\<uint8_t\>, int, int, ArrayPtr\<char_t\>, int) | Ottiene i caratteri risultanti dalla decodifica di un buffer. |
| virtual [GetChars](./getchars/)(ArrayPtr\<uint8_t\>, int, int, ArrayPtr\<char_t\>, int, bool) | Ottiene i caratteri risultanti dalla decodifica di un buffer. |
| virtual [GetChars](./getchars/)(const uint8_t *, int, char_t *, int, bool) | Ottiene i caratteri risultanti dalla decodifica di un buffer. |
| [ICUDecoder](./icudecoder/)(ICUEncoding *) | Costruttore. |
| virtual [Reset](./reset/)() | Imposta le variabili interne allo stato iniziale. |
| virtual [~ICUDecoder](./~icudecoder/)() | Distruttore. |
## Typedefs

| Definizione di tipo | Descrizione |
| --- | --- |
| [Base](./base/) | [Base](./base/) tipo. |
## Vedi anche

* Class [Decoder](../decoder/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
