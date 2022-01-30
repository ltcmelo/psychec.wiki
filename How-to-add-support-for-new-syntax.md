- **Lexical grammar**  

    1. Add a new enumerator that identifies the new token kind to the `SyntaxKind` enumeration in the file [SyntaxKind.h](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxKind.h).
    2. Add the spelling of the new token kind as an element of the array `tokenNames` in the file [SyntaxToken.cpp](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxToken.cpp). The position of the spelling added to the array must correspond to the position of the enumerator added to the enumeration before.
    3. Add an `if` case to classify the spelling of the new token kind in the file [Keywords.cpp](https://github.com/ltcmelo/psychec/blob/master/C/parser/Keywords.cpp). Condition the `if` with an according `LanguageDialect`, `LanguageExtensions`, or `MacroTranslations`.


- **Phrase structure grammar**  