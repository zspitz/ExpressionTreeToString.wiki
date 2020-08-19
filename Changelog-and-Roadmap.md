## vNext

* [Additional formatters](https://github.com/zspitz/ExpressionTreeToString/issues/14)
* [Plugin architecture](https://github.com/zspitz/ExpressionTreeToString/issues/12)
* [Add parentheses when needed for order of operations](https://github.com/zspitz/ExpressionTreeToString/issues/15)
* [Allow writing to arbitrary positions in the WriterBase StringBuilder](https://github.com/zspitz/ExpressionTreeToString/issues/8)

## 2.1

* [Extensibility](https://github.com/zspitz/ExpressionTreeToString/wiki/Extensibility-and-plugin-mechanism)

## 2.0

* String rendering library is now in its own repo (this one).
* Namespace change to match package name -- `ExpressionTreeToString` -- and repo
* Test-objects available as separate NuGet package
* Nullable reference types

## 1.5

* [Object notation formatter](https://github.com/zspitz/ExpressionTreeToString/issues/14) -- uses the syntax for object initialization and collection initialization to describe objects
* [Textual tree formatter](https://github.com/zspitz/ExpressionTreeToString/issues/14) -- shows the same information as the treeview in [ExpressionTreeVisualizer](https://github.com/zspitz/ExpressionTreeVisualizer)
* [Rework testing framework](https://github.com/zspitz/ExpressionToString/issues/71) -- Splitting test methods into two parts:
  1. expression objects that can be reused in other contexts (pending [#89](https://github.com/zspitz/ExpressionToString/issues/89)), and
  2. results now are stored in text files instead of embedded into the assembly; making it easier to add tests against new formatters, and to allow [extending formatters](https://github.com/zspitz/ExpressionToString/issues/54).

## 1.4

* Improved [block rendering](https://github.com/zspitz/ExpressionToString/wiki/%60BlockExpression%60-rendering-in-C%23-and-Visual-Basic-formatters), for blocks and lambdas
* Improved [literal rendering](https://github.com/zspitz/ExpressionToString/wiki/String-rendering-library-overview#the-language-parameter)
* VB.NET `Like` operator implementation

## 1.3

* Factory methods formatter
* Use of paths to identify expression tree nodes, instead of the object's identity
* Separate [`language`](https://github.com/zspitz/ExpressionTreeToString/wiki#the-language-parameter) and [`formatter`](https://github.com/zspitz/ExpressionTreeToString/wiki#tostring-extension-methods)

## 1.2

* .NET 4 expressions, including `DynamicExpression`

## 1.1

* Initial release
