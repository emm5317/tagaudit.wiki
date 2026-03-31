# Configuration Guide

tagaudit can be configured via a YAML file, CLI flags, or programmatically through the `Config` struct.

## YAML Config File

Create a `.tagaudit.yaml` file and pass it with `--config`:

```bash
tagaudit --config .tagaudit.yaml ./...
```

### Full Annotated Example

```yaml
# Which rules to run
rules:
  # If 'enable' is set, ONLY these rules run.
  # If omitted or empty, all rules run (minus any in 'disable').
  enable: [syntax, naming, duplicates, completeness, shadow, options, unknownkeys, unexported]

  # Rules to exclude. Can be combined with 'enable'.
  disable: []

# Naming convention per tag key.
# Supported values: snake_case, camelCase, PascalCase, kebab-case
naming_conventions:
  json: snake_case
  yaml: snake_case

# If any exported field has one of these tag keys, all exported fields must have it.
required_tag_keys: [json]

# Allowlist of recognized tag keys. Any key NOT in this list triggers a warning.
# Set to empty or omit to disable the unknown-keys check entirely.
known_tag_keys:
  - json
  - yaml
  - xml
  - toml
  - db
  - gorm
  - bson
  - mapstructure

# Additional valid options per tag key.
# These supplement the built-in defaults for json, xml, and yaml.
known_options:
  gorm: [primaryKey, autoIncrement, column, type, size, index, unique]
  validate: [required, min, max, email, url]

# Minimum severity: error, warning (or warn), info
# Default is info (show everything).
min_severity: warning
```

## Configuration Fields

### `rules.enable` / `rules.disable`

Controls which rules run:

| Scenario | Behavior |
|----------|----------|
| Neither set | All 8 built-in rules run |
| Only `enable` | Only listed rules run |
| Only `disable` | All rules except listed ones run |
| Both set | Rules in `enable` run, minus any also in `disable` |

Valid rule IDs: `syntax`, `naming`, `options`, `unexported`, `unknownkeys`, `completeness`, `duplicates`, `shadow`

### `naming_conventions`

Maps tag keys to expected naming styles. The naming rule checks each field's tag value against the specified convention.

| Convention | Example | Description |
|-----------|---------|-------------|
| `snake_case` | `user_name` | Words separated by underscores, all lowercase |
| `camelCase` | `userName` | First word lowercase, subsequent capitalized |
| `PascalCase` | `UserName` | All words capitalized |
| `kebab-case` | `user-name` | Words separated by hyphens, all lowercase |

The naming engine handles common Go acronyms correctly: `UserID` becomes `user_id` in snake_case (not `user_i_d`). Recognized acronyms include: ID, URL, HTTP, API, JSON, XML, SQL, HTML, UUID, and others.

### `required_tag_keys`

A list of tag keys that trigger the completeness check. If **any** exported field in a struct has one of these keys, **all** exported fields must have it. Fields tagged with `"-"` are treated as explicit opt-outs and won't trigger the check.

### `known_tag_keys`

An allowlist for the unknownkeys rule. Any tag key not in this list produces a warning with a typo suggestion (if a close match exists within edit distance 2).

If omitted or empty, the unknownkeys check is disabled entirely.

See [[Presets]] for the default known tag keys list.

### `known_options`

Maps tag keys to lists of valid options. These **supplement** the built-in defaults:

**Built-in known options:**

| Tag | Options |
|-----|---------|
| `json` | `omitempty`, `string`, `omitzero` |
| `xml` | `attr`, `chardata`, `cdata`, `innerxml`, `comment`, `any`, `omitempty` |
| `yaml` | `omitempty`, `flow`, `inline` |

Your `known_options` are merged with these defaults. For tags without built-in options (e.g., `gorm`, `validate`), your list becomes the complete set of valid options.

### `min_severity`

Filters findings to only include those at or above the specified level.

| Value | Shows |
|-------|-------|
| `info` | Everything (default) |
| `warning` (or `warn`) | Warnings and errors |
| `error` | Errors only |

## Precedence

When using both a config file and CLI flags:

1. The YAML file provides the base configuration.
2. `--rules` / `--disable-rules` **replace** the rule set from the file.
3. `--min-severity` **replaces** the severity from the file.
4. Other fields (naming conventions, known keys, etc.) come from the YAML file only — they cannot be overridden by CLI flags.

## Programmatic Configuration

When using tagaudit as a library, configure it directly with the `Config` struct:

```go
cfg := &tagaudit.Config{
    Rules:             rules.All(),
    NamingConventions: map[string]string{"json": "snake_case"},
    RequiredTagKeys:   []string{"json"},
    KnownTagKeys:      rules.DefaultKnownTagKeys,
    KnownOptions:      map[string][]string{
        "gorm": {"primaryKey", "autoIncrement"},
    },
    MinSeverity:       tagaudit.SeverityWarning,
}
```

### `DefaultConfig()` vs `BaseConfig()`

| Function | Rules | Defaults |
|----------|-------|----------|
| `rules.DefaultConfig()` | All 8 rules | json: snake_case, required: [json], known keys: DefaultKnownTagKeys |
| `tagaudit.DefaultConfig()` | All 8 rules (if `rules` package imported) | json: snake_case, required: [json] |
| `tagaudit.BaseConfig()` | None | json: snake_case, required: [json] |

`tagaudit.DefaultConfig()` uses a `DefaultRulesFunc` hook that the `rules` package sets via `init()`. This avoids a circular import between the core package and the rules package. If the rules package is not imported, `tagaudit.DefaultConfig()` returns a config with no rules.

For most use cases, use `rules.DefaultConfig()` — it's the most complete and explicit.

## See Also

- [[CLI Reference]] — How flags interact with config
- [[Presets]] — Pre-built configurations
- [[Rules Reference]] — What each rule does
