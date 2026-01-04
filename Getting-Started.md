# Getting Started

## Installation

Install TinyTokenizer via NuGet:

```bash
dotnet add package TinyTokenizer
```

Or add a reference to the `TinyTokenizer` project in your solution.

## Basic Tokenization

The simplest way to tokenize text is with the `TokenizeToTokens()` extension method:

```csharp
using TinyTokenizer;

var tokens = "func(a, b)".TokenizeToTokens();

// tokens contains:
// - IdentToken("func")
// - BlockToken("(a, b)") with children:
//   - IdentToken("a")
//   - SymbolToken(",")
//   - WhitespaceToken(" ")
//   - IdentToken("b")
```

## With Options

Configure tokenization behavior using `TokenizerOptions`:

```csharp
var options = TokenizerOptions.Default
    .WithCommentStyles(CommentStyle.CStyleSingleLine, CommentStyle.CStyleMultiLine)
    .WithOperators(CommonOperators.CFamily);

var tokens = "x = 42; // comment".TokenizeToTokens(options);
```

## Using TinyAst (Recommended)

For most use cases, parse into a syntax tree for powerful querying and editing:

```csharp
using TinyTokenizer.Ast;

// Parse source into a syntax tree
var tree = SyntaxTree.Parse("function foo() { return 1; }");

// Access root and children
var root = tree.Root;
Console.WriteLine($"Root has {root.Children.Count} children");

// Find all identifiers
var idents = tree.Leaves.Where(l => l.Kind == NodeKind.Ident);
foreach (var ident in idents)
{
    Console.WriteLine(ident.Text);
}
```

## Querying Nodes

Use the `Query` static class for CSS-like selectors:

```csharp
using TinyTokenizer.Ast;

var tree = SyntaxTree.Parse("foo(x) + bar(y)");

// Find specific identifiers
var fooNodes = tree.Select(Query.Ident("foo"));  // [Ident("foo")]

// Find all identifiers
var allIdents = tree.Select(Query.AnyIdent);  // [Ident("foo"), Ident("x"), Ident("bar"), Ident("y")]

// Find function calls (ident followed by parens)
var funcCalls = tree.Select(Query.AnyIdent.FollowedBy(Query.ParenBlock));  // [Ident("foo"), Ident("bar")]
```

## Editing the Tree

Make batched mutations with undo/redo support:

```csharp
var tree = SyntaxTree.Parse("hello world");

tree.CreateEditor()
    .Replace(Query.Ident("hello"), "goodbye")
    .Replace(Query.Ident("world"), "universe")
    .Commit();

Console.WriteLine(tree.Root.ToFullString()); // "goodbye universe"

tree.Undo();
Console.WriteLine(tree.Root.ToFullString()); // "hello world"
```

## Next Steps

- **[[Token Types]]** — Learn about all token types
- **[[Configuration]]** — Configure operators, comments, symbols
- **[[TinyAst Guide]]** — Deep dive into the syntax tree API
- **[[Query API]]** — Master the query combinator system
