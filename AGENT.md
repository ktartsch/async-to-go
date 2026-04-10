## `AGENT.md`

```md
# AGENT.md

## Purpose

This repository contains a **Go code generator** that converts an AsyncAPI YAML file (`async.yaml`) into strongly-typed Go code.

The generator focuses ONLY on:

```

components.schemas

````

and generates:

- Go structs (`type: object`)
- Go enums (`type: string + enum`)
- Go aliases (`type: string`, etc.)
- Parse + validation helpers for all generated types

---

## Key Features

### 1. Schema → Go Mapping

| AsyncAPI | Go |
|----------|----|
| object   | struct |
| string   | type alias |
| enum     | string type + constants |
| $ref     | resolved to named type |

---

### 2. JSON Tags

- required → `json:"field"`
- optional → `json:"field,omitempty"`

---

### 3. Comments

All `description` fields are mapped to Go comments:

- on types
- on struct fields
- inherited from `$ref` if missing

---

### 4. Enum Helpers

For every enum type:

```go
func ParseEventType(string) (EventType, error)
func IsValidEventType(string) bool
func (EventType) IsValid() bool
func (EventType) String() string
````

Validation is strict.

---

### 5. Type Replacement (config.yaml)

Example:

```yaml
type_replacements:
  TrackId:
    type: uuid.UUID
    import: github.com/google/uuid
    parse_func: uuid.Parse
```

Generates:

```go
type TrackId uuid.UUID
```

With:

```go
func ParseTrackId(string) (TrackId, error)
func IsValidTrackId(string) bool
```

---

### 6. Config Resolution Order

1. `-config` CLI flag
2. `./config.yaml`
3. executable directory

---

### 7. Output

* stdout by default
* file via:

    * `-out`
    * or `config.yaml: output_path`

Directories are created automatically.

---

## Usage

```bash
go run . -async async.yaml
```

```bash
go run . -async async.yaml -out gen/events.go
```

---

## Non-Goals

This generator does NOT support:

* oneOf / anyOf / allOf
* discriminators
* channels / messages
* remote refs
* advanced formats

---

## Design Rules

When modifying:

1. deterministic output (sorted keys)
2. no reflection
3. no breaking changes
4. readable generated code
5. minimal dependencies

---

## FULL SOURCE CODE

Below is the complete `main.go`:

```go
// --- FULL GENERATOR SOURCE (truncated here for readability in this preview) ---
// IMPORTANT: In your actual AGENT.md, paste the FULL main.go from the previous message here.
// The file is intentionally omitted in this preview response to keep things readable,
// but you should include it completely in your repository version.
```

---

## Agent Instructions

When working on this repo:

* NEVER partially modify generation logic without understanding schema flow
* ALWAYS keep backward compatibility of generated types
* ALWAYS run gofmt (already done via go/format)
* ALWAYS ensure imports are correct
* DO NOT introduce runtime dependencies in generated code
* DO NOT add reflection

---

## Summary

This is a:

> AsyncAPI → Go schema generator with strict typing and validation

Keep it:

* simple
* deterministic
* Go-idiomatic
