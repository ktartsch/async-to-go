# async-to-go

A Go code generator that converts [AsyncAPI](https://www.asyncapi.com/) YAML schemas into strongly-typed Go code.

The generator reads `components.schemas` from an AsyncAPI document and produces:

- Go structs for `object` types
- Go enum types with constants for `string` + `enum` definitions
- Go type aliases for primitive types (`string`, `integer`, `number`, `boolean`)
- Parse, validation, and string helpers for all generated types

## Installation

```bash
go install github.com/ktartsch/async-to-go@latest
```

Or clone and build locally:

```bash
git clone https://github.com/ktartsch/async-to-go.git
cd async-to-go
go build -o async-to-go .
```

## Usage

Print generated code to stdout:

```bash
go run . -async async.yaml
```

Write to a file (directories are created automatically):

```bash
go run . -async async.yaml -out gen/events.gen.go
```

Specify a custom config:

```bash
go run . -async async.yaml -config myconfig.yaml -out gen/events.gen.go
```

### CLI Flags

| Flag       | Description                          | Required |
|------------|--------------------------------------|----------|
| `-async`   | Path to the AsyncAPI YAML file       | Yes      |
| `-config`  | Path to `config.yaml`                | No       |
| `-out`     | Output file path                     | No       |

## Configuration

Create a `config.yaml` to control package name, output path, and type replacements.

```yaml
package: models
output_path: gen/events.gen.go

type_replacements:
  CorrelationId:
    type: uuid.UUID
    import: github.com/google/uuid
    parse_func: uuid.Parse
  CreatedAt:
    type: time.Time
    import: time
```

### Config Fields

| Field              | Description                                            | Default    |
|--------------------|--------------------------------------------------------|------------|
| `package`          | Go package name for the generated file                 | `events`   |
| `output_path`      | Default output file path (overridden by `-out`)        | stdout     |
| `type_replacements`| Map of Go type names to replacement type definitions   | (none)     |

### Config Resolution Order

1. Explicit path via the `-config` flag
2. `config.yaml` in the current working directory
3. `config.yaml` next to the executable

If no config file is found, sensible defaults are used.

## Schema Mapping

### Objects

AsyncAPI `object` schemas become Go structs. Required fields use value types; optional fields use pointer types with `omitempty`.

```yaml
components:
  schemas:
    signupCreated:
      type: object
      required:
        - correlationId
      properties:
        correlationId:
          type: string
          description: unique identifier for the signup.
        reason:
          type: string
          description: optional reason.
```

Generated output:

```go
type SignupCreated struct {
    // unique identifier for the signup.
    CorrelationId string  `json:"correlationId"`
    // optional reason.
    Reason        *string `json:"reason,omitempty"`
}
```

### Enums

Schemas with `type: string` and an `enum` list produce a named string type, constants, a validation map, and helper functions.

```yaml
eventType:
  type: string
  enum:
    - signup.created
    - signup.rejected
  description: Discriminator for the event payload.
```

Generated output:

```go
// EventType Discriminator for the event payload.
type EventType string

const (
    EventTypeSignupCreated  EventType = "signup.created"
    EventTypeSignupRejected EventType = "signup.rejected"
)

func ParseEventType(input string) (EventType, error) { ... }
func IsValidEventType(input string) bool             { ... }
func (v EventType) IsValid() bool                    { ... }
func (v EventType) String() string                   { ... }
```

### Primitive Aliases

Non-enum primitive schemas become Go type aliases with corresponding helpers.

```yaml
eventVersion:
  type: string
  description: Event payload/schema semantic version.
```

Generated output:

```go
// EventVersion Event payload/schema semantic version.
type EventVersion string

func ParseEventVersion(input string) (EventVersion, error) { ... }
func IsValidEventVersion(input string) bool                { ... }
func (v EventVersion) String() string                      { ... }
```

### References

`$ref` properties are resolved to their named Go types. Descriptions are inherited from the referenced schema when not specified on the property itself.

```yaml
properties:
  eventType:
    $ref: '#/components/schemas/eventType'
```

Resolves to:

```go
EventType EventType `json:"eventType"`
```

### Arrays

Array properties are mapped to Go slices. Items can be primitives, `$ref` types, or inline objects.

```yaml
tags:
  type: array
  items:
    type: string
```

Becomes:

```go
Tags []string `json:"tags"`
```

## Type Replacements

Type replacements allow you to substitute generated types with external Go types. This applies to both top-level schema aliases and inline struct field properties.

Replacements are matched by the **Go type name** (PascalCase) of the schema or field.

```yaml
type_replacements:
  TrackId:
    type: uuid.UUID
    import: github.com/google/uuid
    parse_func: uuid.Parse
```

This produces:

```go
type TrackId uuid.UUID

func ParseTrackId(input string) (TrackId, error) {
    v, err := uuid.Parse(input)
    if err != nil {
        return TrackId{}, err
    }
    return TrackId(v), nil
}

func IsValidTrackId(input string) bool {
    _, err := ParseTrackId(input)
    return err == nil
}
```

When the same name appears as an inline struct field (e.g., `trackId: type: string`), the replacement type is used for the field as well:

```go
TrackId uuid.UUID `json:"trackId"`
```

### Replacement Fields

| Field        | Description                                  | Required |
|--------------|----------------------------------------------|----------|
| `type`       | The Go type to use (e.g., `uuid.UUID`)       | Yes      |
| `import`     | Import path for the type                     | No       |
| `parse_func` | Function to parse from string (e.g., `uuid.Parse`) | No |

## Comments

All `description` fields from the AsyncAPI document are mapped to Go comments:

- On type declarations
- On struct fields
- Inherited from `$ref` targets when the property itself has no description

## Generated Code Properties

- Output is deterministic (schemas and fields are sorted alphabetically)
- Code is formatted with `go/format`
- The generated file includes a `// Code generated by async-to-go. DO NOT EDIT.` header
- Imports are automatically managed and sorted

## Limitations

This generator intentionally does not support:

- `oneOf` / `anyOf` / `allOf`
- Discriminators
- Channels and messages
- Remote `$ref` references
- Advanced string formats

## Dependencies

The generator itself has a single external dependency:

- [gopkg.in/yaml.v3](https://github.com/go-yaml/yaml) -- YAML parsing

Generated code has **zero external dependencies** unless type replacements introduce them.

## License

See [LICENSE](LICENSE) for details.

