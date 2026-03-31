# Custom Rules

tagaudit's rule system is designed for extension. You can write custom rules that plug into the same analysis pipeline as the built-in rules.

## Interface Hierarchy

Every rule implements the base `Rule` interface plus at least one of `FieldChecker` or `StructChecker`:

```go
// Base interface — all rules must implement this.
type Rule interface {
    ID() string          // unique identifier, e.g. "my-rule"
    Description() string // human-readable description
}

// For rules that check individual fields.
type FieldChecker interface {
    Rule
    CheckField(info FieldInfo, cfg *Config) []Finding
}

// For rules that need cross-field analysis.
type StructChecker interface {
    Rule
    CheckStruct(info StructInfo, cfg *Config) []Finding
}
```

A single rule can implement both interfaces if it needs to perform both per-field and cross-field checks.

## Context Types

### FieldInfo

Passed to `CheckField`. Contains everything about a single struct field:

```go
type FieldInfo struct {
    Fset       *token.FileSet      // for position resolution
    StructName string              // containing struct name, "" for anonymous structs
    Field      *types.Var          // type-checked field (name, type, exported)
    ASTField   *ast.Field          // syntax node (for position, comments)
    Tags       *structtag.Tags     // parsed tags, nil if parse failed or no tag
    RawTag     string              // raw tag string from source
    Index      int                 // field index within the struct
}
```

Key usage patterns:
- `info.Field.Name()` — field name
- `info.Field.Exported()` — whether the field is exported
- `info.Field.Anonymous()` — whether the field is an embedded type
- `info.Tags.Get("json")` — get a specific tag (returns `*structtag.Tag, error`)
- `info.Tags.Tags()` — iterate all tags

### StructInfo

Passed to `CheckStruct`. Contains the struct and all its fields:

```go
type StructInfo struct {
    Fset       *token.FileSet      // for position resolution
    StructName string              // struct name, "" for anonymous
    StructType *types.Struct       // type-checked struct
    ASTNode    *ast.StructType     // syntax node
    Fields     []FieldInfo         // all fields in the struct
}
```

## Finding and SuggestedFix

Rules return `[]Finding`:

```go
type Finding struct {
    Pos       token.Position  // file, line, column
    End       token.Position  // optional end position
    RuleID    string          // must match your rule's ID()
    Severity  Severity        // SeverityInfo, SeverityWarning, or SeverityError
    Message   string          // human-readable description
    FieldName string          // the struct field name
    TagKey    string          // the tag key involved, empty if N/A
    Fix       *SuggestedFix   // optional auto-fix, nil if none
}

type SuggestedFix struct {
    Description string   // what the fix does
    NewTagValue string   // the corrected full tag string for the field
}
```

When producing a `SuggestedFix`, `NewTagValue` should be the complete tag string (everything between the backticks), not just the changed portion.

## Example 1: Forbidden Tag Key

A simple `FieldChecker` that flags usage of a deprecated tag key:

```go
package myrules

import (
    "fmt"
    "github.com/emm5317/tagaudit"
)

type ForbiddenKeyRule struct {
    Key string // the tag key to forbid
}

func (r *ForbiddenKeyRule) ID() string          { return "forbidden-key" }
func (r *ForbiddenKeyRule) Description() string { return "flags usage of forbidden tag keys" }

func (r *ForbiddenKeyRule) CheckField(info tagaudit.FieldInfo, cfg *tagaudit.Config) []tagaudit.Finding {
    if info.Tags == nil {
        return nil
    }

    if _, err := info.Tags.Get(r.Key); err != nil {
        return nil // tag key not present
    }

    var fieldName string
    if info.Field != nil {
        fieldName = info.Field.Name()
    }

    return []tagaudit.Finding{{
        Pos:       info.Fset.Position(info.ASTField.Pos()),
        RuleID:    r.ID(),
        Severity:  tagaudit.SeverityWarning,
        Message:   fmt.Sprintf("field %s: tag key %q is deprecated", fieldName, r.Key),
        FieldName: fieldName,
        TagKey:    r.Key,
    }}
}
```

## Example 2: Cross-Tag Consistency

A `StructChecker` that ensures all fields with a `db` tag also have a `json` tag:

```go
type DBRequiresJSONRule struct{}

func (r *DBRequiresJSONRule) ID() string          { return "db-requires-json" }
func (r *DBRequiresJSONRule) Description() string { return "requires json tag when db tag is present" }

func (r *DBRequiresJSONRule) CheckStruct(info tagaudit.StructInfo, cfg *tagaudit.Config) []tagaudit.Finding {
    var findings []tagaudit.Finding

    for _, f := range info.Fields {
        if f.Tags == nil || f.Field == nil {
            continue
        }

        // Check if field has db tag
        if _, err := f.Tags.Get("db"); err != nil {
            continue
        }

        // Check if field also has json tag
        if _, err := f.Tags.Get("json"); err != nil {
            findings = append(findings, tagaudit.Finding{
                Pos:       f.Fset.Position(f.ASTField.Pos()),
                RuleID:    r.ID(),
                Severity:  tagaudit.SeverityInfo,
                Message:   fmt.Sprintf("field %s: has db tag but missing json tag", f.Field.Name()),
                FieldName: f.Field.Name(),
                TagKey:    "json",
            })
        }
    }

    return findings
}
```

## Example 3: Rule with Auto-Fix

A `FieldChecker` that normalizes a tag value and provides a fix:

```go
import (
    "strings"
    "github.com/fatih/structtag"
)

type LowercaseDBRule struct{}

func (r *LowercaseDBRule) ID() string          { return "lowercase-db" }
func (r *LowercaseDBRule) Description() string { return "enforces lowercase db tag values" }

func (r *LowercaseDBRule) CheckField(info tagaudit.FieldInfo, cfg *tagaudit.Config) []tagaudit.Finding {
    if info.Tags == nil {
        return nil
    }

    tag, err := info.Tags.Get("db")
    if err != nil || tag.Name == "-" || tag.Name == "" {
        return nil
    }

    lower := strings.ToLower(tag.Name)
    if tag.Name == lower {
        return nil // already lowercase
    }

    // Build the fix
    tags, _ := structtag.Parse(info.Tags.String())
    if t, err := tags.Get("db"); err == nil {
        t.Name = lower
        tags.Set(t)
    }

    return []tagaudit.Finding{{
        Pos:       info.Fset.Position(info.ASTField.Pos()),
        RuleID:    r.ID(),
        Severity:  tagaudit.SeverityInfo,
        Message:   fmt.Sprintf("field %s: db tag %q should be lowercase %q", info.Field.Name(), tag.Name, lower),
        FieldName: info.Field.Name(),
        TagKey:    "db",
        Fix: &tagaudit.SuggestedFix{
            Description: fmt.Sprintf("lowercase db tag to %s", lower),
            NewTagValue: tags.String(),
        },
    }}
}
```

## Registering Custom Rules

Add custom rules to the config alongside built-in rules:

```go
import (
    "github.com/emm5317/tagaudit"
    "github.com/emm5317/tagaudit/rules"
)

cfg := rules.DefaultConfig()
cfg.Rules = append(cfg.Rules,
    &ForbiddenKeyRule{Key: "bson"},
    &DBRequiresJSONRule{},
    &LowercaseDBRule{},
)

a := tagaudit.New(cfg)
findings, err := a.AnalyzePackages("./...")
```

## Testing Custom Rules

Follow the pattern used in the built-in rules tests. Create test structs and verify findings:

```go
func TestForbiddenKeyRule(t *testing.T) {
    cfg := &tagaudit.Config{
        Rules: []tagaudit.Rule{&ForbiddenKeyRule{Key: "bson"}},
    }

    a := tagaudit.New(cfg)
    findings, err := a.AnalyzePackages("./testdata/...")
    if err != nil {
        t.Fatal(err)
    }

    // Assert expected findings
    for _, f := range findings {
        if f.RuleID != "forbidden-key" {
            t.Errorf("unexpected rule: %s", f.RuleID)
        }
    }
}
```

## See Also

- [[Rules Reference]] — Built-in rules as implementation examples
- [[Library API]] — Analyzer API reference
- [[Go Analysis Integration]] — Using custom rules with go/analysis
