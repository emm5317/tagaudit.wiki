# Presets

Presets are pre-built `Config` values for common project types. They include all 8 built-in rules with settings tuned for specific ecosystems.

## Available Presets

### JSONPreset

For JSON-heavy codebases (REST APIs, config files, etc.):

```go
cfg := rules.JSONPreset()
```

**Settings:**
- Naming: `json` must be `snake_case`
- Required: `json`
- Known keys: `DefaultKnownTagKeys` (18 keys)
- Known options: built-in defaults only

### APIModelPreset

For API models that use json + yaml + validate:

```go
cfg := rules.APIModelPreset()
```

**Settings:**
- Naming: `json` and `yaml` must be `snake_case`
- Required: `json`
- Known keys: `DefaultKnownTagKeys` (18 keys)
- Known options: built-in defaults + `validate` options: `required`, `min`, `max`, `len`, `email`, `url`, `uuid`, `oneof`, `gte`, `lte`, `gt`, `lt`, `dive`, `omitempty`

### GORMPreset

For GORM database models:

```go
cfg := rules.GORMPreset()
```

**Settings:**
- Naming: `json` must be `snake_case`
- Required: `json`
- Known keys: `DefaultKnownTagKeys` (18 keys)
- Known options: built-in defaults + `gorm` options: `primaryKey`, `autoIncrement`, `column`, `type`, `size`, `index`, `unique`, `not null`, `default`, `embedded`, `embeddedPrefix`, `foreignKey`, `references`, `constraint`, `many2many`, `joinForeignKey`, `joinReferences`

## Comparison Table

| Setting | JSONPreset | APIModelPreset | GORMPreset |
|---------|-----------|---------------|-----------|
| `json` naming | snake_case | snake_case | snake_case |
| `yaml` naming | - | snake_case | - |
| Required keys | json | json | json |
| Known keys | DefaultKnownTagKeys | DefaultKnownTagKeys | DefaultKnownTagKeys |
| Extra options | - | validate (14 options) | gorm (17 options) |

## DefaultKnownTagKeys

All presets use `rules.DefaultKnownTagKeys`, which includes 18 well-known tag keys:

```
json, yaml, xml, toml, csv, db, gorm, bson, redis,
mapstructure, env, validate, form, query, param, header, binding,
protobuf, msgpack
```

## DefaultConfig vs Presets

`rules.DefaultConfig()` is functionally identical to `rules.JSONPreset()`:

```go
// These produce equivalent configs:
cfg1 := rules.DefaultConfig()
cfg2 := rules.JSONPreset()
```

Both set: all rules, `json: snake_case`, `required: [json]`, `known_tag_keys: DefaultKnownTagKeys`.

## Customizing a Preset

Presets return a `*tagaudit.Config` that you can modify:

```go
cfg := rules.APIModelPreset()

// Add yaml as a required tag
cfg.RequiredTagKeys = append(cfg.RequiredTagKeys, "yaml")

// Add a custom known tag key
cfg.KnownTagKeys = append(cfg.KnownTagKeys, "myapp")

// Add known options for a custom tag
cfg.KnownOptions["myapp"] = []string{"opt1", "opt2"}

// Raise minimum severity
cfg.MinSeverity = tagaudit.SeverityWarning
```

## When to Use Each

| Project Type | Recommended Preset |
|-------------|-------------------|
| REST API with JSON only | `JSONPreset()` or `DefaultConfig()` |
| API with JSON + YAML + validation | `APIModelPreset()` |
| GORM models with JSON serialization | `GORMPreset()` |
| None of the above | Build a custom `Config` (see [[Configuration Guide]]) |

## See Also

- [[Configuration Guide]] — Building custom configs
- [[Rules Reference]] — What each rule does
- [[Library API]] — Using presets programmatically
