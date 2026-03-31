# Library API

tagaudit can be used as a Go library for programmatic struct tag validation.

## Import Paths

```go
import (
    "github.com/emm5317/tagaudit"          // core: Analyzer, Config, Finding, Rule interfaces
    "github.com/emm5317/tagaudit/rules"     // built-in rules, presets, DefaultConfig
)
```

## Quick Start

```go
a := tagaudit.New(rules.DefaultConfig())
findings, err := a.AnalyzePackages("./...")
if err != nil {
    log.Fatal(err)
}

for _, f := range findings {
    fmt.Println(f)
}
```

## Creating an Analyzer

```go
func tagaudit.New(cfg *Config) *Analyzer
```

Creates a new analyzer with the given configuration. The analyzer separates rules into field-level and struct-level checkers internally.

If `cfg` is `nil`, `DefaultConfig()` is used (which includes all rules if the `rules` package is imported).

## Running Analysis

```go
func (a *Analyzer) AnalyzePackages(patterns ...string) ([]Finding, error)
```

Loads and analyzes Go packages matching the given patterns. Patterns follow the same conventions as `go build`:
- `./...` — all packages in the module
- `./internal/models` — a specific package
- `./api/...` — all packages under a directory

Returns findings sorted by file position (filename, then line, then column). Returns an error if package loading fails.

## Working with Findings

```go
type Finding struct {
    Pos       token.Position  // file:line:column
    End       token.Position  // optional end position
    RuleID    string          // e.g. "syntax", "naming"
    Severity  Severity        // SeverityInfo (0), SeverityWarning (1), SeverityError (2)
    Message   string          // human-readable description
    FieldName string          // struct field name
    TagKey    string          // tag key involved, empty if N/A
    Fix       *SuggestedFix   // nil if no fix available
}
```

`Finding.String()` returns the standard format: `file:line:col: [severity] rule-id: message`

### Filtering Findings

```go
findings, _ := a.AnalyzePackages("./...")

// Filter by severity
var warnings []tagaudit.Finding
for _, f := range findings {
    if f.Severity >= tagaudit.SeverityWarning {
        warnings = append(warnings, f)
    }
}

// Filter by rule
var namingIssues []tagaudit.Finding
for _, f := range findings {
    if f.RuleID == "naming" {
        namingIssues = append(namingIssues, f)
    }
}

// Find fixable issues
var fixable []tagaudit.Finding
for _, f := range findings {
    if f.Fix != nil {
        fixable = append(fixable, f)
    }
}
```

### Severity Levels

```go
const (
    SeverityInfo    Severity = iota  // 0 — nice to fix
    SeverityWarning                   // 1 — should fix
    SeverityError                     // 2 — must fix
)
```

Use `Config.MinSeverity` to filter at analysis time, or filter findings after the fact.

## Configuration

### Config Struct

```go
type Config struct {
    Rules             []Rule              // rules to run
    NamingConventions map[string]string   // tag key -> convention
    RequiredTagKeys   []string            // keys required on all exported fields
    KnownTagKeys      []string            // allowlist for unknownkeys rule (nil = disabled)
    KnownOptions      map[string][]string // extra valid options per tag key
    MinSeverity       Severity            // filter threshold
}
```

### Config Constructors

| Constructor | Rules | Use Case |
|------------|-------|----------|
| `rules.DefaultConfig()` | All 8 | Most common — full config with sensible defaults |
| `rules.JSONPreset()` | All 8 | Same as DefaultConfig |
| `rules.APIModelPreset()` | All 8 | API models with validate options |
| `rules.GORMPreset()` | All 8 | GORM models with gorm options |
| `tagaudit.DefaultConfig()` | All 8* | Uses init hook — requires rules package import |
| `tagaudit.BaseConfig()` | None | Skeleton for manual rule setup |

\* Only if the `rules` package is imported (directly or transitively).

### Manual Config

```go
cfg := &tagaudit.Config{
    Rules: rules.All(),
    NamingConventions: map[string]string{
        "json": "snake_case",
        "yaml": "camelCase",
    },
    RequiredTagKeys: []string{"json", "yaml"},
    KnownTagKeys:    rules.DefaultKnownTagKeys,
    KnownOptions: map[string][]string{
        "gorm": {"primaryKey", "column", "type"},
    },
    MinSeverity: tagaudit.SeverityWarning,
}
```

## Key Types Reference

| Type | Package | Description |
|------|---------|-------------|
| `Analyzer` | tagaudit | Main analysis engine |
| `Config` | tagaudit | Configuration container |
| `Finding` | tagaudit | Single diagnostic result |
| `SuggestedFix` | tagaudit | Auto-fix description |
| `Severity` | tagaudit | Finding importance (int with constants) |
| `Rule` | tagaudit | Base rule interface |
| `FieldChecker` | tagaudit | Per-field rule interface |
| `StructChecker` | tagaudit | Cross-field rule interface |
| `FieldInfo` | tagaudit | Field context for checkers |
| `StructInfo` | tagaudit | Struct context for checkers |

## Complete Example: JSON Report

```go
package main

import (
    "encoding/json"
    "fmt"
    "log"
    "os"

    "github.com/emm5317/tagaudit"
    "github.com/emm5317/tagaudit/rules"
)

type Report struct {
    File     string `json:"file"`
    Line     int    `json:"line"`
    Rule     string `json:"rule"`
    Severity string `json:"severity"`
    Message  string `json:"message"`
    HasFix   bool   `json:"has_fix"`
}

func main() {
    cfg := rules.DefaultConfig()
    cfg.MinSeverity = tagaudit.SeverityWarning

    a := tagaudit.New(cfg)
    findings, err := a.AnalyzePackages("./...")
    if err != nil {
        log.Fatal(err)
    }

    var reports []Report
    for _, f := range findings {
        reports = append(reports, Report{
            File:     f.Pos.Filename,
            Line:     f.Pos.Line,
            Rule:     f.RuleID,
            Severity: f.Severity.String(),
            Message:  f.Message,
            HasFix:   f.Fix != nil,
        })
    }

    enc := json.NewEncoder(os.Stdout)
    enc.SetIndent("", "  ")
    enc.Encode(reports)
}
```

## DefaultRulesFunc Mechanism

The core `tagaudit` package cannot import the `rules` package (that would create a circular import, since `rules` imports `tagaudit`). Instead, the rules package sets `tagaudit.DefaultRulesFunc` in its `init()` function:

```go
// In rules/rules.go
func init() {
    tagaudit.DefaultRulesFunc = func() []tagaudit.Rule { return All() }
}
```

This means `tagaudit.DefaultConfig()` only includes rules when the `rules` package is imported. If you only import `github.com/emm5317/tagaudit`, `DefaultConfig()` returns a config with no rules. For this reason, prefer `rules.DefaultConfig()` which is always complete.

## See Also

- [[Custom Rules]] — Writing your own rules
- [[Go Analysis Integration]] — Using with go/analysis tools
- [[Configuration Guide]] — YAML config and all options
