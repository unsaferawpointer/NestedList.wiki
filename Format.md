# File Format

NestedList documents are stored as JSON.

## Schema

```json
{
  "version": "1.0.0",
  "content": {
    "view": 1,
    "items": [Item]
  }
}
```

## Types

### Document

| Field | Type | Required | Description |
|---|---|---:|---|
| `version` | `String` | Yes | File format version |
| `content` | `Content` | Yes | Document payload |

### Content

| Field | Type | Required | Description |
|---|---|---:|---|
| `view` | `Int` | Yes | View mode identifier |
| `items` | `[Item]` | Yes | Root items |

### Item

```json
{
  "value": ItemValue,
  "children": [Item]
}
```

| Field | Type | Required | Description |
|---|---|---:|---|
| `value` | `ItemValue` | Yes | Item payload |
| `children` | `[Item]` | No | Nested child items |

### ItemValue

```json
{
  "options": 0,
  "text": "item text",
  "note": "optional note",
  "uuid": "4F1F2E4A-9688-4288-9C24-FDBBE7D9E584",
  "style": {}
}
```

| Field | Type | Required | Description |
|---|---|---:|---|
| `options` | `Int` | Yes | Bitmask of item flags |
| `text` | `String` | Yes | Item text |
| `note` | `String` | No | Optional note |
| `uuid` | `String` | Yes | Stable unique item identifier |
| `style` | `Style` | Yes | Visual style payload |

### Style

`style` is a tagged object. In format `1.0.0`, two variants are used.

Regular item:

```json
{
  "item": {}
}
```

Section item:

```json
{
  "section": {
    "icon": {
      "name": 10,
      "color": 3
    }
  }
}
```

### SectionIcon

| Field | Type | Required | Description |
|---|---|---:|---|
| `name` | `Int` | Yes | Icon identifier |
| `color` | `Int` | Yes | Icon color identifier |

## Rules

- `content.items` contains root items
- `children` contains nested items
- structure is recursive
- nesting depth is unlimited
- `children` is optional
- `note` is optional
- `options` is a bitmask
- `style` is interpreted by its variant key (`item` or `section`)

## Example

```json
{
  "content": {
    "view": 1,
    "items": [
      {
        "children": [
          {
            "children": [
              {
                "value": {
                  "options": 0,
                  "text": "item 0 0 0",
                  "note": "note 0 0 0",
                  "uuid": "4F1F2E4A-9688-4288-9C24-FDBBE7D9E584",
                  "style": {
                    "item": {}
                  }
                }
              }
            ],
            "value": {
              "options": 0,
              "text": "item 0 0",
              "uuid": "CFC579A2-0780-41D0-A714-B837F04AB629",
              "style": {
                "section": {
                  "icon": {
                    "name": 999,
                    "color": 999
                  }
                }
              }
            }
          }
        ],
        "value": {
          "options": 0,
          "text": "item 0",
          "uuid": "7D851F9C-BD99-4EA2-AB6E-BB73B861C93B",
          "style": {
            "section": {
              "icon": {
                "name": 10,
                "color": 3
              }
            }
          }
        }
      },
      {
        "value": {
          "options": 1,
          "text": "item 1",
          "uuid": "BE912955-2CE4-4C95-8379-48984DDF9F5C",
          "style": {
            "item": {}
          }
        }
      },
      {
        "value": {
          "options": 3,
          "text": "item 2",
          "uuid": "1476302F-8127-4B18-834D-A1A1E2485588",
          "style": {
            "item": {}
          }
        }
      }
    ]
  },
  "version": "1.0.0"
}
```

## Compatibility

- Parsers should tolerate missing optional fields
- Unknown fields should be ignored where possible for forward compatibility
- New format versions should be distinguished by `version`