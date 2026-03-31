# tagaudit

**A composable struct tag validation library and CLI for Go.**

`tagaudit` goes beyond `go vet`'s built-in struct tag check. It catches naming convention violations, duplicate tag values, shadowed embedded tags, missing tags, unknown keys with typo suggestions, and invalid options — with auto-fix support, YAML configuration, and `go/analysis` integration.

---

## What tagaudit catches

| Rule | What it detects |
|------|----------------|
| **syntax** | Malformed struct tag strings |
| **naming** | Naming convention violations (e.g., `camelCase` when `snake_case` expected) |
| **options** | Invalid tag options (e.g., `json:"foo,omitemtpy"`) |
| **unexported** | Encoding tags on unexported fields (silently ignored at runtime) |
| **unknownkeys** | Typos in tag keys (e.g., `josn` instead of `json`) |
| **completeness** | Missing tags when other fields in the struct have them |
| **duplicates** | Duplicate tag values within a struct, including via embedding |
| **shadow** | Outer field tags that silently override embedded field tags |

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Getting Started]] | Install tagaudit and run your first analysis |
| [[CLI Reference]] | Complete flag reference, output formats, and CI examples |
| [[Configuration Guide]] | YAML config file format and all configuration options |
| [[Rules Reference]] | In-depth documentation for every built-in rule |
| [[Presets]] | Pre-built configurations for JSON, API, and GORM projects |
| [[Custom Rules]] | How to write your own validation rules |
| [[Library API]] | Using tagaudit programmatically as a Go library |
| [[Go Analysis Integration]] | Integration with golangci-lint, multichecker, and singlechecker |
| [[Architecture]] | Internal design and contributor guide |
| [[FAQ and Troubleshooting]] | Common questions and solutions |

---

## Quick Links

- [README](https://github.com/emm5317/tagaudit) — Quick-start reference
- [pkg.go.dev](https://pkg.go.dev/github.com/emm5317/tagaudit) — API documentation
- [Issues](https://github.com/emm5317/tagaudit/issues) — Bug reports and feature requests
- [License](https://github.com/emm5317/tagaudit/blob/main/LICENSE) — MIT
