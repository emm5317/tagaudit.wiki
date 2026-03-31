# Getting Started

Get from zero to your first findings in under 5 minutes.

## Prerequisites

- Go 1.24 or later

## Install

**As a CLI tool:**

```bash
go install github.com/emm5317/tagaudit/cmd/tagaudit@latest
```

**As a library:**

```bash
go get github.com/emm5317/tagaudit
```

## First Run

Analyze all packages in your project:

```bash
tagaudit ./...
```

With default settings, tagaudit runs all 8 built-in rules with sensible defaults: `snake_case` enforcement for `json` tags, `json` as a required tag key, and the standard set of known tag keys.

## Reading the Output

Each finding is printed as one line:

```
models/user.go:15:2: [warning] naming: field UserName: json tag "userName" does not follow snake_case convention, expected "user_name"
```

The format is:

```
file:line:column: [severity] rule-id: message
```

**Severity levels:**
- **error** — Must fix. Broken tags that won't parse.
- **warning** — Should fix. Duplicates, shadows, unknown keys, unexported field tags, invalid options.
- **info** — Nice to fix. Naming convention mismatches, missing tags.

After all findings, a summary line is printed:

```
5 finding(s): 1 error 3 warnings 1 info (2 fixable)
```

## Auto-Fix

Some rules provide automatic fixes. Apply them with `--fix`:

```bash
tagaudit --fix ./...
```

This rewrites source files in place and runs `go/format` to ensure valid Go. Rules that produce fixes:

| Rule | What gets fixed |
|------|----------------|
| **naming** | Renames tag values to match the expected convention |
| **options** | Corrects misspelled options (e.g., `omitemtpy` to `omitempty`) |
| **unknownkeys** | Corrects misspelled tag keys (e.g., `josn` to `json`) |

After applying fixes, tagaudit re-runs analysis and shows any remaining findings.

## Filter by Severity

Show only warnings and errors (skip info-level findings):

```bash
tagaudit --min-severity warning ./...
```

Show only errors:

```bash
tagaudit --min-severity error ./...
```

## Next Steps

- [[CLI Reference]] — All flags and output formats
- [[Configuration Guide]] — Create a `.tagaudit.yaml` config file
- [[Rules Reference]] — Deep dive into each rule
- [[Presets]] — Pre-built configurations for common project types
