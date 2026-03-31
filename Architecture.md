# Architecture

This page documents tagaudit's internal design for contributors.

## Package Layout

```
tagaudit/                    Core library
  analyzer.go                Main Analyzer struct, AnalyzePackages
  config.go                  Config struct, DefaultConfig, BaseConfig, DefaultRulesFunc
  finding.go                 Finding, Severity, SuggestedFix types
  rule.go                    Rule, FieldChecker, StructChecker interfaces; FieldInfo, StructInfo
  traverse.go                AST traversal: extractStructs, buildFieldInfos, resolveStruct
  analysiscompat.go          go/analysis adapters: NewAnalyzer, NewSingleRuleAnalyzer

  rules/                     Built-in rules
    rules.go                 All(), DefaultConfig(), init() hook for DefaultRulesFunc
    presets.go               JSONPreset, APIModelPreset, GORMPreset, DefaultKnownTagKeys
    analyzers.go             Analyzers() — one analysis.Analyzer per rule
    syntax.go                SyntaxRule (FieldChecker)
    naming.go                NamingRule (FieldChecker)
    options.go               OptionsRule (FieldChecker) + knownOptions map
    unexported.go            UnexportedRule (FieldChecker)
    unknownkeys.go           UnknownKeysRule (FieldChecker)
    completeness.go          CompletenessRule (StructChecker)
    duplicates.go            DuplicatesRule (StructChecker) + identifierTagKeys
    shadow.go                ShadowRule (StructChecker)
    util.go                  unwrapToStruct, posFromInfo, maxEmbedDepth

  cmd/tagaudit/              CLI
    main.go                  Entry point: cli.Execute()
    cli/
      root.go                Cobra root command, flags, buildConfig, runAnalysis
      fix.go                 applyFixes, applyFixesToFile
      output.go              outputText, outputJSON, JSONFinding, summary

  internal/
    configfile/              YAML config parsing
      configfile.go          FileConfig, Load, ToConfig, filterRules, ParseSeverity
    naming/                  String case conversion
      naming.go              ToSnakeCase, ToCamelCase, ToPascalCase, ToKebabCase, MatchesConvention
    distance/                String similarity
      levenshtein.go         Levenshtein, ClosestMatch
```

## Data Flow

### CLI Pipeline

```
CLI args + YAML config
        |
        v
  buildConfig()          Merge config file + flag overrides
        |
        v
  tagaudit.New(cfg)      Create Analyzer, classify rules as FieldChecker/StructChecker
        |
        v
  AnalyzePackages()
        |
        v
  packages.Load()        Load Go packages with type info (golang.org/x/tools/go/packages)
        |
        v
  extractStructs()       Walk AST: find TypeSpec, CompositeLit, ValueSpec with struct types
        |
        v
  buildFieldInfos()      For each struct: build FieldInfo per field, parse tags
        |
        v
  FieldChecker.CheckField()    Run per-field rules on each field
  StructChecker.CheckStruct()  Run per-struct rules with all fields
        |
        v
  severityAllowed()      Filter findings by MinSeverity
        |
        v
  sort by position       Sort findings by filename, line, column
        |
        v
  outputText/JSON()      Format and print
  (optional: applyFixes → re-analyze → output)
```

### go/analysis Pipeline

```
analysis.Pass            Provided by the analysis framework
        |
        v
  inspect.Analyzer       AST inspector (required dependency)
        |
        v
  insp.Preorder()        Visit TypeSpec, CompositeLit, ValueSpec nodes
        |
        v
  resolveStruct() / type assertion    Extract struct type and AST
        |
        v
  buildFieldInfos()      Same as CLI pipeline
        |
        v
  FieldChecker / StructChecker       Same rules
        |
        v
  buildDiagnostic()      Convert Finding → analysis.Diagnostic
        |
        v
  pass.Report()          Report to analysis framework
```

## Key Design Decisions

### Circular Import Avoidance

The core `tagaudit` package defines the `Rule` interface. The `rules` package implements it. But `tagaudit.DefaultConfig()` needs to return rules without importing the `rules` package.

Solution: `DefaultRulesFunc` is a package-level function variable in `tagaudit`. The `rules` package sets it in `init()`:

```go
// tagaudit/config.go
var DefaultRulesFunc func() []Rule

// rules/rules.go
func init() {
    tagaudit.DefaultRulesFunc = func() []tagaudit.Rule { return All() }
}
```

### FieldChecker vs StructChecker

Two separate interfaces because rules have fundamentally different scopes:

- **FieldChecker** — Each field is checked independently. Rules like `syntax`, `naming`, `options`, `unexported`, `unknownkeys` only need to look at one field at a time.
- **StructChecker** — The rule needs to see all fields together. Rules like `completeness` (are all fields tagged?), `duplicates` (any shared values?), and `shadow` (does outer override inner?) require cross-field comparison.

A rule can implement both if needed.

### Identifier Tags vs Constraint Tags

The `duplicates` and `shadow` rules only check tags where the value represents a unique field identifier:

```go
var identifierTagKeys = map[string]bool{
    "json": true, "xml": true, "yaml": true, "toml": true,
    "db": true, "bson": true, "csv": true, "avro": true, "parquet": true,
}
```

Tags like `validate`, `gorm`, `binding` are excluded because sharing values is normal (e.g., multiple fields can have `validate:"required"`).

### Embedded Struct Traversal

The `duplicates` and `shadow` rules need to look inside embedded structs to find conflicts. Key constraints:

- **Depth limit:** `maxEmbedDepth = 10` prevents excessive recursion.
- **Cycle protection:** A `visited` map of `*types.Named` prevents infinite loops on recursive type definitions.
- **Type unwrapping:** `unwrapToStruct()` handles pointer types, type aliases, and named types to reach the underlying struct.

### Fix Pipeline

Fixes use a simple line-based replacement strategy:

1. Group fixes by file.
2. Sort by line number in reverse (bottom-up) so earlier line numbers aren't shifted by replacements.
3. Find the backtick-quoted tag on the target line and replace its content.
4. Run `go/format` on the result.

This approach is simple and reliable. It doesn't use byte offsets (which can drift), and reverse ordering ensures each replacement is independent.

## Testing Strategy

### Test Data

Test fixtures live in `testdata/` organized by scenario:

- `basic/` — Standard structs, syntax errors, non-struct types
- `embedded/` — Embedded structs for duplicates/shadow/completeness
- `naming/` — Naming convention violations
- `alias/` — Type aliases and embedding through aliases
- `anon/` — Anonymous structs in composite literals and var declarations
- `src/analysistest/` — Fixtures for `go/analysis/analysistest` framework

### Test Patterns

- **Unit tests** (`rules/*_test.go`): Test individual rules with mock `FieldInfo`/`StructInfo` constructed using `go/types`.
- **Integration tests** (`analyzer_test.go`): Test `AnalyzePackages()` against real `testdata/` packages.
- **Analysis framework tests** (`analysiscompat_test.go`): Test `NewAnalyzer`/`NewSingleRuleAnalyzer` produce correctly named analyzers.
- **Coverage tests** (`rules/coverage_test.go`): Target specific uncovered code paths.

## CI/CD

### CI Pipeline (`.github/workflows/ci.yml`)

- Triggers: push to main, pull requests
- Matrix: Go 1.24 and 1.25
- Steps: build CLI, run tests with `-race` and coverage, upload to codecov, `go vet`, `staticcheck`

### Release Pipeline (`.github/workflows/release.yml`)

- Triggers: version tags (`v*`)
- Steps: run full test suite, generate changelog from commits, create GitHub Release

## See Also

- [[Custom Rules]] — Extension points
- [[Library API]] — Public API surface
- [[Go Analysis Integration]] — Analysis framework adapter details
