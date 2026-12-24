---
title: "Classe System::Text::Encodings::Web::JavaScriptEncoder"
linktitle: "JavaScriptEncoder"
second_title: "Aspose.Font pour C++"
description: "Classe System::Text::Encodings::Web::JavaScriptEncoder. Représente un encodeur de texte JavaScript/JSON utilisé pour échapper les caractères qui ne sont pas sûrs d'être incorporés directement dans une littérale de chaîne JavaScript ou JSON en C++."
type: docs
weight: 100
url: /fr/cpp/system.text.encodings.web/javascriptencoder/
---
## JavaScriptEncoder class


Représente un encodeur de texte JavaScript/JSON utilisé pour échapper les caractères qui ne sont pas sûrs à intégrer directement dans un littéral de chaîne JavaScript ou JSON.

```cpp
class JavaScriptEncoder : public System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Encode](./encode/)(ReadOnlySpan\<char16_t\>, Span\<char16_t\>, int32_t\&, int32_t\&, bool) | Échappe une plage d'entrée UTF-16 vers une plage de destination UTF-16. |
| [EncodeUtf8](./encodeutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&, bool) | Échappe une plage d'entrée UTF-8 vers une plage de destination UTF-8. |
| [FindFirstCharacterToEncode](./findfirstcharactertoencode/)(const char16_t *, int32_t) const | Trouve l'index du premier caractère UTF-16 qui doit être échappé. |
| [FindFirstCharacterToEncodeUtf8](./findfirstcharactertoencodeutf8/)(ReadOnlySpan\<uint8_t\>) const | Trouve l'index du premier octet UTF-8 qui doit être échappé. |
| static [get_Default](./get_default/)() | Renvoie l'instance partagée de l'encodeur par défaut. |
| explicit [JavaScriptEncoder](./javascriptencoder/)(bool) | Construit un encodeur en mode par défaut ou détendu. |
## Remarques


Deux modes sont fournis:* l'encodeur par défaut échappe tous les caractères non-ASCII et les caractères sensibles au HTML sous la forme \uXXXX;
* the relaxed encoder escapes only the characters that are mandatory for JSON ("\\", '"' and control characters) and passes everything else through.


## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Text::Encodings::Web](../)
* Library [Aspose.Font for C++](../../)
