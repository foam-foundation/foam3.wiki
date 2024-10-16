### Design

FOAM parsers are base on "parse combinators".  They feature partial-eval on the next character to eliminate or reduce the number of options for the 'alternative' combinator.  The input data-structure, a PStream, is immutable, which simplifies the implementation because the stream doesn't need to have its state reset after backtracking. 

### Source Code

[Source](https://github.com/foam-framework/foam/blob/master/core/parse.js) (600 lines)

### Parser Examples

[Calculator parser](https://github.com/foam-framework/foam/blob/master/core/experimental/scaleParser.js)

[Simple Spreadsheet Formula parser](https://github.com/foam-framework/foam/blob/master/js/foam/demos/sevenguis/Cells.js) - [(Run)](http://foam-framework.github.io/foam/foam/index.html?model=foam.demos.sevenguis.Cells)

[CSS, Version #, and Protobuf parsers](https://github.com/foam-framework/foam/tree/master/js/foam/grammars)

[Template Language parser](https://github.com/foam-framework/foam/blob/master/core/TemplateUtil.js)

[Google Query Language parser](https://github.com/foam-framework/foam/blob/master/core/QueryParser.js)

[JSON Parser](https://github.com/foam-framework/foam/blob/master/core/JSONParser.js)