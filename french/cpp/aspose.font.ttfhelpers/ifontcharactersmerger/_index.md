---
title: "Classe Aspose::Font::TtfHelpers::IFontCharactersMerger"
linktitle: "IFontCharactersMerger"
second_title: "Aspose.Font pour C++"
description: "Classe Aspose::Font::TtfHelpers::IFontCharactersMerger. Déclare la fonctionnalité d'aide pour fusionner les polices TrueType. La police transmise par le paramètre font1 est considérée comme principale. Cela signifie que de nombreuses caractéristiques liées à la police fusionnée finale, telles que les métriques, la structure d'encodage et d'autres, seront prises à partir de cette police principale en C++."
type: docs
weight: 200
url: /fr/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger class


Déclare la fonctionnalité d'aide pour fusionner les polices TrueType. La [Font](../../aspose.font/font/) transmise par le paramètre font1 est considérée comme principale. Cela signifie que de nombreuses caractéristiques liées à la police fusionnée finale, telles que les métriques, la structure d'encodage et d'autres, seront prises à partir de cette police principale.

```cpp
class IFontCharactersMerger : public virtual System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | Fusionne les polices en fonction des listes de glyphes fournies. Recherche un code de caractère pour chaque glyphe fourni et ajoute le code de caractère trouvé avec le glyphe correspondant dans la nouvelle police résultante. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | Fusionne les polices en fonction des listes de codes de caractères fournies. Pour créer la police résultante souhaitée, il suffit de transmettre les codes de symboles des polices originales que vous souhaitez inclure dans la police résultante. Les [Glyphs](../../aspose.font.glyphs/) liés aux codes fournis seront trouvés automatiquement. Par exemple, si vous souhaitez inclure dans la police résultante les glyphes liés aux lettres A et B de la première police et les glyphes liés aux lettres C et D de la deuxième police, appelez simplement cette méthode ainsi : **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, \"NewFont\")**. |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | Cette version de méthode est conçue pour les cas où vous souhaitez définir explicitement les codes de caractères pour les glyphes dans la police résultante. Il n'est pas obligatoire que le code du glyphe que vous avez fourni soit présent dans la police originale. Le sens du code fourni est qu'il sera associé à l'identifiant de glyphe correspondant dans la police résultante. Ainsi, la règle pour traiter chaque paire transmise via le paramètre dictionnaire[code, glyph ideitifier] est que seul l'identifiant du glyphe sera pris de la police originale, puis il sera lié au code correspondant dans la police résultante. Cela peut être utile lorsque certains codes de la première police entrent en conflit avec les mêmes codes de la deuxième police. |
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::TtfHelpers](../)
* Library [Aspose.Font for C++](../../)
