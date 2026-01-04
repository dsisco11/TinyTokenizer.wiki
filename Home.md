# TinyTokenizer

A high-performance, zero-allocation tokenizer library for .NET 8+ with SIMD-optimized character matching and a powerful syntax tree API.

## Features

| Feature               | Description                                                        |
| --------------------- | ------------------------------------------------------------------ |
| **High Performance**  | Zero-allocation parsing with SIMD-optimized `SearchValues<char>`   |
| **TinyAst**           | Red-green syntax tree with fluent queries, editing, and undo/redo  |
| **Schema System**     | Unified configuration for tokenization + syntax node definitions   |
| **Syntax Nodes**      | Pattern-based AST matching (function calls, property access, etc.) |
| **TreeWalker**        | DOM-style filtered tree traversal                                  |
| **Async Streaming**   | Tokenize from `Stream` and `PipeReader` with `IAsyncEnumerable`    |
| **Full Tokenization** | Blocks, strings, numbers, comments, operators, tagged identifiers  |
| **Error Recovery**    | Gracefully handles malformed input and continues parsing           |

## Quick Example

```csharp
using TinyTokenizer;
using TinyTokenizer.Ast;

// Parse source into a syntax tree
var tree = SyntaxTree.Parse("function foo() { return 1; }");

// Query nodes with CSS-like selectors
var idents = tree.Select(Query.AnyIdent);  // [Ident("function"), Ident("foo"), Ident("return")]

// Fluent mutations with undo support
tree.CreateEditor()
    .Replace(Query.Ident("foo"), "bar")  // Matches: Ident("foo")
    .Insert(Query.BraceBlock.First().InnerStart(), "console.log('enter');")
    .Commit();

// Undo/redo
tree.Undo();
tree.Redo();
```

## Getting Started

→ **[[Getting Started]]** — Installation and basic usage

## Documentation

### Core Tokenization

- **[[Token Types]]** — `SimpleToken` vs `Token`, all concrete types
- **[[Configuration]]** — `TokenizerOptions`, operators, comments, symbols
- **[[Error Handling]]** — `ErrorToken` and recovery patterns

### TinyAst

- **[[TinyAst Guide]]** — `SyntaxTree`, red/green nodes, basic navigation
- **[[Schema]]** — Unified tokenization + syntax definitions
- **[[Trivia]]** — Whitespace and comment preservation

### Query System

- **[[Query API]]** — CSS-like selector API with all combinators

### Editing & Traversal

- **[[SyntaxEditor]]** — Batch mutations, undo/redo
- **[[TreeWalker]]** — DOM-style filtered traversal
- **[[Syntax Nodes]]** — Pattern-based AST matching

### Advanced

- **[[Async Streaming]]** — `Stream`, `PipeReader`, `IAsyncEnumerable`
- **[[Architecture]]** — Two-level design, zero-allocation patterns

### Reference

- **[[API Reference]]** — Core types, enums, operators, comments

## Requirements

- .NET 8.0 or later
- `CommunityToolkit.HighPerformance` (automatically included)

## License

MIT — See [LICENSE](https://github.com/yourrepo/TinyTokenizer/blob/main/LICENSE.txt)
