# FAQ and Troubleshooting

## Common Issues

### tagaudit reports no findings

**Check your rule configuration:**
- If using a config file, ensure `rules.enable` includes the rules you expect. An empty enable list runs all rules, but an explicit list limits to only those rules.
- If using `--rules`, only the listed rules run.

**Check severity filtering:**
- `--min-severity error` hides warnings and info. Try `--min-severity info` (the default) to see everything.

**Check known tag keys:**
- The `unknownkeys` rule is disabled when `KnownTagKeys` is nil or empty. If you're expecting unknown-key warnings, ensure `known_tag_keys` is set in your config.

**Verify packages are loaded:**
- Run `go build ./...` first to ensure your packages compile. tagaudit requires compilable code.

### False positives from the completeness rule

The completeness rule flags exported fields missing a required tag key when other fields have it.

**How to suppress:**
- Use `json:"-"` to explicitly opt out of serialization. If all fields with the required key use `"-"`, the struct is treated as not using that tag at all.
- Embedded (anonymous) fields are automatically skipped by the completeness rule.
- Remove the tag key from `required_tag_keys` if the check isn't useful for your project.

### "Anonymous structs in function signatures are not checked"

This is a known limitation. tagaudit analyzes:
- Named struct type declarations (`type Foo struct { ... }`)
- Anonymous structs in composite literals (`MyType{ ... }`)
- Anonymous structs in variable declarations (`var x = struct{ ... }{}`)

It does **not** analyze anonymous structs in function parameters or return types. This is rarely an issue in practice since function-local anonymous structs rarely have tags.

### Duplicate findings from embedded fields

The `duplicates` rule reports findings on the struct that contains the conflict, not on the embedded type. If struct `User` embeds `Base` and both have `json:"id"`, the finding appears on `User`, not `Base`.

This is by design — the conflict only exists in the context of the embedding struct.

### Fix didn't change my file

Possible reasons:
- The rule doesn't produce fixes. Only `naming`, `options`, and `unknownkeys` support auto-fix.
- The tag format on the source line couldn't be located (e.g., multi-line tag — not currently supported by the fix engine).
- The fix was applied but the finding was resolved. After fixing, tagaudit re-runs analysis.

## General Questions

### What Go versions are supported?

Go 1.24 and later. CI tests on Go 1.24 and 1.25. The `omitzero` json option (Go 1.24+) is recognized by the options rule.

### How do naming conventions handle Go acronyms?

The naming engine recognizes common Go acronyms and handles them correctly:

| Field Name | snake_case | camelCase | PascalCase |
|-----------|-----------|-----------|------------|
| `UserID` | `user_id` | `userId` | `UserId` |
| `HTTPStatus` | `http_status` | `httpStatus` | `HttpStatus` |
| `APIKey` | `api_key` | `apiKey` | `ApiKey` |

Recognized acronyms: ID, URL, HTTP, HTTPS, API, JSON, XML, SQL, HTML, CSS, UUID, URI, RPC, TCP, UDP, IP, SSH, TLS, SSL, EOF, OS, DB, IO, CPU, GPU, RAM.

### Can I use tagaudit in CI?

Yes. See [[CLI Reference]] for examples.

Quick setup:

```yaml
- name: Install tagaudit
  run: go install github.com/emm5317/tagaudit/cmd/tagaudit@latest

- name: Run tagaudit
  run: tagaudit --min-severity warning ./...
```

Note: tagaudit exits 0 even with findings. To fail CI on findings, parse JSON output:

```bash
count=$(tagaudit --output json --min-severity warning ./... | head -n -1 | jq length)
if [ "$count" -gt 0 ]; then
  echo "Found $count tag issues"
  exit 1
fi
```

### Can I use tagaudit with golangci-lint?

Yes, via the `go/analysis` integration. See [[Go Analysis Integration]] for details on creating a plugin.

### Can I ignore specific fields or files?

tagaudit does not currently have a per-field or per-file suppression mechanism. Workarounds:

- Use `json:"-"` to opt out of completeness checks for specific fields.
- Use `--rules` / `--disable-rules` to exclude entire rules.
- Use `--min-severity` to filter by importance.
- When using the library API, filter findings programmatically after analysis.

### How does the typo suggestion work?

The `unknownkeys` and `options` rules use [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance) to find close matches. A suggestion is offered when the edit distance between the unknown value and a known value is 2 or less.

Examples:
- `josn` to `json` (distance 2)
- `omitemtpy` to `omitempty` (distance 2)

If no match is within distance 2, the finding reports the unknown value without a suggestion.

### What's the difference between `duplicates` and `shadow`?

Both detect conflicting tag values, but for different scenarios:

| Rule | What it catches |
|------|----------------|
| `duplicates` | Any two fields in a struct (direct or embedded) with the same tag value |
| `shadow` | Specifically when a direct field overrides an embedded field's tag value |

A field conflict where both are direct fields triggers only `duplicates`. A conflict where one is embedded triggers both `duplicates` and `shadow`.

## See Also

- [[Getting Started]] — Initial setup
- [[Rules Reference]] — Detailed rule documentation
- [[Configuration Guide]] — All configuration options
