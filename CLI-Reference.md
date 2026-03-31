# CLI Reference

## Synopsis

```
tagaudit [flags] [packages]
```

Packages use the same patterns as `go build`:
- `./...` — all packages in the current module (default if no packages specified)
- `./internal/models` — a specific package
- `./api/...` — all packages under a directory

## Flags

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--config` | `-c` | _(none)_ | Path to a YAML config file. See [[Configuration Guide]]. |
| `--output` | `-o` | `text` | Output format: `text` or `json`. |
| `--fix` | | `false` | Apply suggested fixes to source files. |
| `--rules` | | _(all)_ | Comma-separated rule IDs to enable. Only these rules run. |
| `--disable-rules` | | _(none)_ | Comma-separated rule IDs to disable. |
| `--min-severity` | | `info` | Minimum severity threshold: `error`, `warning`, or `info`. |

## Flag Precedence

CLI flags override config file values:

1. If `--config` is provided, the YAML file is loaded as the base configuration.
2. If no `--config`, `rules.DefaultConfig()` is used (all rules, `snake_case` json, `json` required).
3. `--rules` and `--disable-rules` override the rule set from the config file.
4. `--min-severity` overrides the severity from the config file.

`--rules` and `--disable-rules` can be combined:

```bash
# Enable only syntax and naming, then disable naming
tagaudit --rules syntax,naming --disable-rules naming ./...
# Result: only syntax runs
```

## Output Formats

### Text (default)

One finding per line followed by a summary:

```
models/user.go:15:2: [warning] naming: field UserName: json tag "userName" does not follow snake_case convention, expected "user_name"
models/user.go:20:2: [error] syntax: malformed struct tag on field Email: bad syntax for struct tag value
2 finding(s): 1 error 1 warning (1 fixable)
```

The format per finding is:
```
file:line:column: [severity] rule-id: message
```

### JSON

An array of finding objects followed by the summary:

```json
[
  {
    "file": "models/user.go",
    "line": 15,
    "column": 2,
    "rule_id": "naming",
    "severity": "warning",
    "message": "field UserName: json tag \"userName\" does not follow snake_case convention, expected \"user_name\"",
    "field_name": "UserName",
    "tag_key": "json",
    "has_fix": true
  }
]
```

**JSON fields:**

| Field | Type | Description |
|-------|------|-------------|
| `file` | string | Source file path |
| `line` | int | Line number (1-based) |
| `column` | int | Column number (1-based) |
| `rule_id` | string | Rule that produced this finding |
| `severity` | string | `"error"`, `"warning"`, or `"info"` |
| `message` | string | Human-readable description |
| `field_name` | string | Struct field name (omitted if empty) |
| `tag_key` | string | Tag key involved (omitted if N/A) |
| `has_fix` | bool | Whether an auto-fix is available |

### Summary Line

Always printed after findings (in both formats):

```
5 finding(s): 1 error 3 warnings 1 info (2 fixable)
```

If there are no findings: `No findings.`

## Auto-Fix Pipeline

When `--fix` is used:

1. Findings with `Fix != nil` are grouped by file.
2. Within each file, fixes are sorted by line number in **reverse order** (bottom to top) so replacements don't shift line offsets.
3. Each fix replaces the backtick-quoted tag string on the finding's line with the corrected value.
4. The modified file is reformatted with `go/format` to ensure valid Go.
5. After all fixes are applied, tagaudit **re-runs analysis** and displays any remaining findings.

Output during fix:
```
Applied 3 fix(es)
models/user.go:20:2: [error] syntax: malformed struct tag on field Email: bad syntax
1 finding(s): 1 error
```

## CI Integration

### GitHub Actions Example

```yaml
- name: Run tagaudit
  run: |
    go install github.com/emm5317/tagaudit/cmd/tagaudit@latest
    tagaudit --min-severity warning --output json ./...
```

### Filtering JSON Output

```bash
# Pretty-print findings
tagaudit --output json ./... | jq '.'

# Count errors only
tagaudit --output json ./... | jq '[.[] | select(.severity == "error")] | length'

# List files with issues
tagaudit --output json ./... | jq -r '[.[].file] | unique[]'
```

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success (findings may still be present) |
| non-zero | Analysis failed (package load error, config error, etc.) |

Note: tagaudit exits 0 even when findings are reported. Use JSON output and a script to fail CI on specific findings if needed.
