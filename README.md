# microsoft

Shared root namespace for Microsoft documents. It declares `Microsoft` and nothing else; a package named `microsoft-x` extends it with `Microsoft.X`.

## Laws

- `Microsoft` is an uninhabited namespace. A package named `microsoft-x` declares `Microsoft.X` beneath it and depends on this package.
