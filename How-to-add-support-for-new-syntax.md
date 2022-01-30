- **Lexical grammar**  
    1. Add a new enumerator that identifies the new _token_ kind to the `SyntaxKind` enumeration in the file [SyntaxKind.h](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxKind.h).
    2. Add the spelling of the new _token_ kind as an element of the array `tokenNames` in the file [SyntaxToken.cpp](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxToken.cpp). The position of the spelling added to the array must correspond to the position of the enumerator (already) added to the enumeration.
    3. If necessary, add the language dialect of the new _token_ kind to the `LanguageDialect` class in the file [LanguageDialect.h](https://github.com/ltcmelo/psychec/blob/master/C/parser/LanguageDialect.h).
    4. If necessary, add the enablement of the new _token_ kind to the `LanguageExtensions` class in the files [LanguageExtensions.h](https://github.com/ltcmelo/psychec/blob/master/C/parser/LanguageExtensions.h) and [LanguageExtensions.cpp](https://github.com/ltcmelo/psychec/blob/master/C/parser/LanguageExtensions.cpp).
    5. If necessary, add the enablement of the new _token_ kind to the `MacroTranslations` class in the files [MacroTranslations.h](https://github.com/ltcmelo/psychec/blob/master/C/parser/MacroTranslations.h) and [MacroTranslations.cpp](https://github.com/ltcmelo/psychec/blob/master/C/parser/MacroTranslations.cpp).
    6. Add an `if` to classify the spelling of the new _token_ kind in the file [Keywords.cpp](https://github.com/ltcmelo/psychec/blob/master/C/parser/Keywords.cpp). Condition the `if` with an according `LanguageDialect`, `LanguageExtensions`, or `MacroTranslations`.


- **Phrase structure grammar**  
    1. Add a new enumerator that identifies the new _node_ kind to the `SyntaxKind` enumeration in the file [SyntaxKind.h](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxKind.h).
    2. Add a `case` for the new _node_ kind to the `to_string` function in the file [SyntaxNode.cpp](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxToken.cpp).
