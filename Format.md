# File Format

## Overview

NestedList documents use the `.nlist` file extension.

A `.nlist` file contains JSON data.

## Version 1.0.0

### Schema

```json
{
  "version": "1.0.0",
  "content": {
    "view": 1,
    "items": [Item]
  }
}
```

### ItemValue fields

| Field | Type | Required | Notes |
|---|---|---:|---|
| `options` | `Int` | Yes | Bitmask |
| `text` | `String` | Yes | Item text |
| `note` | `String` | No | Optional note |
| `uuid` | `String` | Yes | Unique identifier |
| `style` | `Object` | Yes | Visual style |

### Style variants

Regular item:

```json
{
  "style": {
    "item": {}
  }
}
```

Section item:

```json
{
  "style": {
    "section": {
      "icon": {
        "name": 10,
        "color": 3
      }
    }
  }
}
```

## Version 2.0.0

### Schema

```json
{
  "version": "2.0.0",
  "content": {
    "view": 1,
    "items": [Item]
  }
}
```

### ItemValue fields

| Field | Type | Required | Notes |
|---|---|---:|---|
| `options` | `Int` | Yes | Bitmask |
| `text` | `String` | Yes | Item text |
| `note` | `String` | No | Optional note |
| `uuid` | `String` | Yes | Unique identifier |
| `iconName` | `Int` | No | Section icon identifier |
| `tintColor` | `Int` | No | Section icon color identifier |

## Common rules

- `content.items` contains root items
- `children` contains nested items
- structure is recursive
- `children` is optional
- `note` is optional
- `options` is a bitmask
