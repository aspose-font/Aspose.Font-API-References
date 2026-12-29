---
title: "Aspose::Font::CffDataProviders::NameIndexDataProvider classe"
linktitle: "NameIndexDataProvider"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::CffDataProviders::NameIndexDataProvider classe. Dichiara la funzionalità per accedere alla struttura CFF Name INDEX in C++."
type: docs
weight: 500
url: /it/cpp/aspose.font.cffdataproviders/nameindexdataprovider/
---
## NameIndexDataProvider class


Dichiara la funzionalità per accedere alla struttura CFF Name INDEX.

```cpp
class NameIndexDataProvider : public Aspose::Font::CffDataProviders::ICffIndexDataProvider
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [AddName](./addname/)(const System::String\&) | Aggiunge un nome di carattere alla struttura Name INDEX. Utilizza questo metodo con cautela perché ogni nome di carattere nella struttura CFF Name INDEX deve avere una struttura DICT corrispondente nell'indice Top DICT secondo la specifica CFF. |
| virtual [get_Count](./get_count/)() | Il numero di oggetti nella struttura CFF INDEX. |
| virtual [GetName](./getname/)(int32_t) | Ottiene il nome del carattere all'indice specificato. |
| virtual [GetRawBytes](./getrawbytes/)() | Ottiene tutti i byte della struttura CFF INDEX. |
| virtual [idx_get](./idx_get/)(int32_t) | Ottiene/imposta il nome del carattere all'indice specificato. |
| virtual [idx_set](./idx_set/)(int32_t, System::String) | Ottiene/imposta il nome del carattere all'indice specificato. |
| virtual [RemoveName](./removename/)(int32_t) | Rimuove il nome all'indice specificato. Utilizza questo metodo con cautela perché ogni nome di carattere nella struttura CFF Name INDEX deve avere una struttura DICT corrispondente nell'indice Top DICT secondo la specifica CFF. |
| virtual [SetName](./setname/)(const System::String\&, int32_t) | Imposta il nome del carattere all'indice specificato. |
## Vedi anche

* Class [ICffIndexDataProvider](../icffindexdataprovider/)
* Namespace [Aspose::Font::CffDataProviders](../)
* Library [Aspose.Font for C++](../../)
