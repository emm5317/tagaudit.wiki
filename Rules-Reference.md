# Rules Reference

tagaudit ships with 8 built-in rules. Each rule implements either `FieldChecker` (analyzes individual fields) or `StructChecker` (analyzes fields in context of the whole struct).

## Quick Reference

| Rule | Type | Severity | Auto-Fix | Config Required |
|------|------|----------|----------|-----------------|
| [syntax](#syntax) | FieldChecker | Error | No | None |
| [naming](#naming) | FieldChecker | Info | Yes | `NamingConventions` |
| [options](#options) | FieldChecker | Warning | Yes | Optional `KnownOptions` |
| [unexported](#unexported) | FieldChecker | Warning | No | None |
| [unknownkeys](#unknownkeys) | FieldChecker | Warning | Yes | `KnownTagKeys` |
| [completeness](#completeness) | StructChecker | Info | No | `RequiredTagKeys` |
| [duplicates](#duplicates) | StructChecker | Warning | No | None |
| [shadow](#shadow) | StructChecker | Warning | No | None |

---

## syntax

**Type:** FieldChecker | **Severity:** Error | **Auto-Fix:** No

Validates that struct tag strings are syntactically well-formed using the `fatih/structtag` parser.

### What it catches

```go
type User struct {
    Name string `json:"name" xml:"name`   // missing closing quote
    Age  int    `json:name`               // missing quotes around value
}
```

### Configuration

None. This rule always applies and requires no config.

### Details

- Tags are parsed with `fatih/structtag`. If parsing fails, the error message from the parser is included in the finding.
- If a tag has a syntax error, other rules skip that field (they receive `Tags == nil`).
- This is the only rule at **Error** severity because a malformed tag means the field is completely broken.

---

## naming

**Type:** FieldChecker | **Severity:** Info | **Auto-Fix:** Yes

Enforces naming conventions on tag values.

### What it catches

```go
// With NamingConventions: {"json": "snake_case"}
type User struct {
    UserName  string `json:"userName"`   // should be "user_name"
    CreatedAt string `json:"createdAt"`  // should be "created_at"
    ID        int    `json:"ID"`         // should be "id"
}
```

### Configuration

Requires `NamingConventions` in config:

```yaml
naming_conventions:
  json: snake_case
  yaml: snake_case
```

Supported conventions: `snake_case`, `camelCase`, `PascalCase`, `kebab-case`.

### Auto-Fix

Produces a `SuggestedFix` that rewrites the tag value to match the expected convention:
- `json:"userName"` becomes `json:"user_name"` (with snake_case)

### Details

- Skips fields tagged with `"-"` (explicit opt-out).
- Skips fields where the tag key is not present.
- Handles Go acronyms correctly: `UserID` becomes `user_id`, `HTTPStatus` becomes `http_status`, `APIKey` becomes `api_key`.
- Recognized acronyms: ID, URL, HTTP, HTTPS, API, JSON, XML, SQL, HTML, CSS, UUID, URI, RPC, TCP, UDP, IP, SSH, TLS, SSL, EOF, OS, DB, IO, CPU, GPU, RAM.

---

## options

**Type:** FieldChecker | **Severity:** Warning | **Auto-Fix:** Yes (when typo detected)

Validates that tag options are recognized values for the tag key.

### What it catches

```go
type User struct {
    Name  string `json:"name,omitemtpy"`     // typo: should be "omitempty"
    Email string `json:"email,required"`      // "required" is not a valid json option
    Age   int    `xml:"age,omitEmpty"`        // wrong case
}
```

### Built-in Known Options

| Tag | Valid Options |
|-----|-------------|
| `json` | `omitempty`, `string`, `omitzero` (Go 1.24+) |
| `xml` | `attr`, `chardata`, `cdata`, `innerxml`, `comment`, `any`, `omitempty` |
| `yaml` | `omitempty`, `flow`, `inline` |

### Configuration

Use `KnownOptions` to add valid options for any tag key:

```yaml
known_options:
  gorm: [primaryKey, autoIncrement, column, type, size]
  validate: [required, min, max, email, url, uuid]
```

User-provided options are **merged** with built-in defaults. For tags without built-in options, the user list is the complete set.

### Auto-Fix

When a misspelled option is within edit distance 2 of a known option, the finding includes a suggested fix:
- `json:"name,omitemtpy"` fix: replace `omitemtpy` with `omitempty`

### Details

- Empty options are ignored.
- Typo detection uses Levenshtein distance with a maximum threshold of 2.
- If no close match is found, the finding reports the unknown option but offers no fix.

---

## unexported

**Type:** FieldChecker | **Severity:** Warning | **Auto-Fix:** No

Reports encoding tags on unexported (lowercase) fields.

### What it catches

```go
type User struct {
    name  string `json:"name"`   // json tag on unexported field — ignored by encoding/json
    email string `yaml:"email"`  // yaml tag on unexported field — ignored by encoding/yaml
}
```

### Encoding Tags Checked

`json`, `xml`, `yaml`, `toml`

### Configuration

None.

### Details

- Go's encoding packages silently ignore tags on unexported fields. The tag has no effect at runtime but may mislead readers.
- Only flags encoding-related tags. Non-encoding tags (like `validate` or `gorm`) on unexported fields are not flagged, since those libraries may use reflection to read them.

---

## unknownkeys

**Type:** FieldChecker | **Severity:** Warning | **Auto-Fix:** Yes (when typo detected)

Reports tag keys that are not in the configured known set.

### What it catches

```go
// With KnownTagKeys: ["json", "yaml", "xml", "db"]
type User struct {
    Name string `josn:"name"`       // typo: "josn" not in known keys
    Age  int    `jason:"age"`       // not a recognized tag key
}
```

### Configuration

Requires `KnownTagKeys` in config:

```yaml
known_tag_keys: [json, yaml, xml, toml, db, gorm, bson, mapstructure]
```

If `KnownTagKeys` is nil or empty, this rule is **completely disabled** and produces no findings.

### Auto-Fix

When the unknown key is within edit distance 2 of a known key, the finding includes a fix that replaces the key:
- `josn:"name"` fix: rename tag key `josn` to `json`

### Details

- The fix preserves the tag value and options, only changing the key.
- If no close match is found, the finding reports the unknown key but offers no fix.
- See [[Presets]] for `DefaultKnownTagKeys` — the standard set of 18 well-known tag keys.

---

## completeness

**Type:** StructChecker | **Severity:** Info | **Auto-Fix:** No

Checks that if any exported field in a struct has a required tag key, all exported fields have it too.

### What it catches

```go
// With RequiredTagKeys: ["json"]
type User struct {
    Name  string `json:"name"`
    Email string `json:"email"`
    Age   int                      // missing json tag — flagged
}
```

### Configuration

Requires `RequiredTagKeys` in config:

```yaml
required_tag_keys: [json]
```

### Details

- Only checks **exported** fields. Unexported fields are ignored.
- **Embedded (anonymous) fields are skipped** — they are not expected to have tags.
- If all fields with the required key use `"-"` (opt-out), the struct is treated as not using that tag at all. This prevents false positives on structs that explicitly opt out of serialization.
- The check runs per required key. If you require both `json` and `yaml`, each is checked independently.

### Example with opt-out

```go
type Internal struct {
    Secret string `json:"-"`   // explicit opt-out
    Key    string `json:"-"`   // explicit opt-out
    Value  int                  // NOT flagged — all json tags are "-"
}
```

---

## duplicates

**Type:** StructChecker | **Severity:** Warning | **Auto-Fix:** No

Detects duplicate tag values within a struct, including values inherited from embedded structs.

### What it catches

```go
type Base struct {
    ID int `json:"id"`
}

type User struct {
    Base                        // embeds Base with json:"id"
    Name     string `json:"name"`
    UserID   int    `json:"id"`  // duplicate: "id" already on Base.ID
}
```

### Identifier Tags Checked

Only tags where the value acts as a unique field name:

`json`, `xml`, `yaml`, `toml`, `db`, `bson`, `csv`, `avro`, `parquet`

Constraint tags like `validate`, `gorm`, `binding` are **not checked** — shared values are expected.

### Configuration

None.

### Details

- Fields tagged with `"-"` or empty values are skipped.
- Embedded structs are traversed **recursively** up to 10 levels deep.
- Cycle protection prevents infinite recursion on types that embed themselves.
- Findings are reported on the **direct fields** of the struct being analyzed, not on the embedded fields. The message indicates which other field(s) share the value.
- No auto-fix because it's ambiguous which field should change.

---

## shadow

**Type:** StructChecker | **Severity:** Warning | **Auto-Fix:** No

Detects when an outer struct field's tag value shadows (overrides) a tag value from an embedded struct field.

### What it catches

```go
type Base struct {
    Name string `json:"name"`
}

type User struct {
    Base
    FullName string `json:"name"`  // shadows Base.Name's json tag
}
```

In Go's encoding packages, when two fields serialize to the same key, the outer field wins and the embedded field is silently ignored. This rule makes the shadowing explicit.

### Identifier Tags Checked

Same as duplicates: `json`, `xml`, `yaml`, `toml`, `db`, `bson`, `csv`, `avro`, `parquet`

### Configuration

None.

### Details

- Only reports when a **direct** (non-embedded) field shadows an **embedded** field.
- Uses the same recursive embedded struct traversal as duplicates (up to 10 levels, with cycle protection).
- No auto-fix because shadowing may be intentional.
- The message identifies which embedded field is being shadowed.

### Difference from duplicates

| Scenario | duplicates | shadow |
|----------|-----------|--------|
| Two direct fields with same tag value | Reported | Not reported |
| Direct field shadows embedded field tag | Reported | Reported |
| Two embedded fields with same tag value | Reported | Not reported |

Shadow is specifically for the "outer overrides inner" pattern. If you want to catch all duplicate values regardless of source, the duplicates rule handles that.

---

## See Also

- [[Configuration Guide]] — How to configure rule behavior
- [[Presets]] — Pre-built configurations with these rules
- [[Custom Rules]] — Writing your own rules
