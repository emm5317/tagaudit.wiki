# Go Analysis Integration

tagaudit provides `go/analysis.Analyzer` implementations for integration with golangci-lint, multichecker, singlechecker, and other tools in the Go analysis ecosystem.

## Analyzer Types

### Combined Analyzer

Runs all configured rules as a single analyzer:

```go
func tagaudit.NewAnalyzer(cfg *Config) *analysis.Analyzer
```

- **Name:** `tagaudit`
- **Doc:** `comprehensive struct tag validation`
- **Requires:** `inspect.Analyzer`

```go
import (
    "github.com/emm5317/tagaudit"
    "github.com/emm5317/tagaudit/rules"
)

analyzer := tagaudit.NewAnalyzer(rules.DefaultConfig())
```

### Single-Rule Analyzer

Runs exactly one rule, allowing individual enable/disable in tools:

```go
func tagaudit.NewSingleRuleAnalyzer(rule Rule, cfg *Config) *analysis.Analyzer
```

- **Name:** `tagaudit_<ruleID>` (e.g., `tagaudit_syntax`, `tagaudit_naming`)
- **Doc:** the rule's `Description()`
- **Requires:** `inspect.Analyzer`

```go
syntaxAnalyzer := tagaudit.NewSingleRuleAnalyzer(&rules.SyntaxRule{}, rules.DefaultConfig())
// syntaxAnalyzer.Name == "tagaudit_syntax"
```

### All Rule Analyzers

Convenience function that returns one analyzer per built-in rule:

```go
func rules.Analyzers(cfg *Config) []*analysis.Analyzer
```

Returns 8 analyzers: `tagaudit_syntax`, `tagaudit_naming`, `tagaudit_options`, `tagaudit_unexported`, `tagaudit_unknownkeys`, `tagaudit_completeness`, `tagaudit_duplicates`, `tagaudit_shadow`.

## Usage with multichecker

Run all rules as separate analyzers:

```go
package main

import (
    "github.com/emm5317/tagaudit/rules"
    "golang.org/x/tools/go/analysis/multichecker"
)

func main() {
    cfg := rules.DefaultConfig()
    multichecker.Main(rules.Analyzers(cfg)...)
}
```

Or as a single combined analyzer:

```go
package main

import (
    "github.com/emm5317/tagaudit"
    "github.com/emm5317/tagaudit/rules"
    "golang.org/x/tools/go/analysis/multichecker"
)

func main() {
    multichecker.Main(tagaudit.NewAnalyzer(rules.DefaultConfig()))
}
```

## Usage with singlechecker

```go
package main

import (
    "github.com/emm5317/tagaudit"
    "github.com/emm5317/tagaudit/rules"
    "golang.org/x/tools/go/analysis/singlechecker"
)

func main() {
    singlechecker.Main(tagaudit.NewAnalyzer(rules.DefaultConfig()))
}
```

## How Findings Map to Diagnostics

tagaudit converts its internal `Finding` type to `analysis.Diagnostic`:

| Finding field | Diagnostic field | Mapping |
|--------------|-----------------|---------|
| Severity | Category | `f.Severity.String()` (e.g., `"warning"`) |
| RuleID + Message | Message | `"[rule-id] message"` |
| Pos | Pos | Tag position if available, else field position |
| End | End | Tag end position if available |
| Fix | SuggestedFixes | TextEdit replacing the tag literal |

### Suggested Fixes

When a `Finding` has a `Fix` and the field has a tag literal, the diagnostic includes an `analysis.SuggestedFix` with a `TextEdit` that replaces the entire tag (backtick to backtick):

```go
analysis.SuggestedFix{
    Message: fix.Description,
    TextEdits: []analysis.TextEdit{{
        Pos:     field.Tag.Pos(),     // opening backtick
        End:     field.Tag.End(),     // closing backtick
        NewText: []byte("`" + fix.NewTagValue + "`"),
    }},
}
```

This means tools that support suggested fixes (like gopls) can offer one-click corrections.

## golangci-lint Plugin

To use tagaudit as a golangci-lint plugin, you can create a plugin binary that exposes the analyzers. The general approach:

1. Create a Go module with a `main` package that uses the `golang.org/x/tools/go/analysis` plugin interface.
2. Export the analyzers via `rules.Analyzers(cfg)` or `tagaudit.NewAnalyzer(cfg)`.
3. Build as a plugin and configure in `.golangci.yml`.

Refer to the [golangci-lint custom linters documentation](https://golangci-lint.run/plugins/module-plugins/) for the current plugin mechanism.

## Combining with Other Analyzers

tagaudit analyzers work alongside any other `go/analysis` analyzers:

```go
package main

import (
    "github.com/emm5317/tagaudit"
    "github.com/emm5317/tagaudit/rules"
    "golang.org/x/tools/go/analysis/multichecker"
    "golang.org/x/tools/go/analysis/passes/printf"
    "golang.org/x/tools/go/analysis/passes/shadow"
)

func main() {
    multichecker.Main(
        tagaudit.NewAnalyzer(rules.DefaultConfig()),
        printf.Analyzer,
        shadow.Analyzer,
    )
}
```

## See Also

- [[Library API]] — Programmatic usage without go/analysis
- [[Custom Rules]] — Writing rules that work with go/analysis
- [[Rules Reference]] — What each analyzer checks
