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
    3. Identify, for the class that will represent the new _node_ kind, the appropriate `AST_`-prefixed macro in the file [SyntaxNodes.h](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxNodes.h).
    4. Add a new class to represent the new _node_ kind in one of the files [SyntaxNodes_Common.h](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxNodes_Common.h), [SyntaxNodes_Declarations.h](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxNodes_Declarations.h), [SyntaxNodes_Expressions.h](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxNodes_Expressions.h), or [SyntaxNodes_Statements.h](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxNodes_Statements.h).
    5. Add two cast-like `as_`-prefixed methods (a `const` and a non-`const`) for the new _node_ kind in the file [SyntaxNode.h](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxNode.h).
    6. Add a `visit`-prefixed methods for the new _node_ kind in the file [SyntaxVisitor.h](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxVisitor.h).
    7. Add a rewriter for the new _node_ kind in the file [SyntaxDumper.h](https://github.com/ltcmelo/psychec/blob/master/C/syntax/SyntaxDumper.h).

- **Lists**  
    1. Add a new `typedef` the file [Fwds.h](https://github.com/ltcmelo/psychec/blob/master/C/Fwds.h).
