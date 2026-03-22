# File Format

## Overview

NestedList documents use the `.nlist` file extension and store data as JSON.

## Version 1.0.0

```json
{
  "version": "1.0.0",
  "content": {
    "view": 1,
    "items": [
      {
        "children": [...],
        "value": {
          "options": 0,
          "text": "item",
          "note": "note",
          "uuid": "UUID",
          "style": {
            "item": {}
          }
        }
      }
    ]
  }
}
```

Section style variant:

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

### Fields

- `version` — document format version
- `content` — document payload
- `view` — view mode identifier
- `items` — root items
- `children` — nested items
- `value` — item payload
- `options` — flags bitmask
- `text` — item text
- `note` — optional note
- `uuid` — unique item identifier
- `style` — item style
- `item` — regular item style
- `section` — section style
- `icon.name` — icon identifier
- `icon.color` — icon color identifier

## Version 2.0.0

```json
{
  "version": "2.0.0",
  "content": {
    "view": 1,
    "items": [
      {
        "children": [...],
        "value": {
          "options": 0,
          "text": "item",
          "note": "note",
          "uuid": "UUID",
          "iconName": 10,
          "tintColor": 3
        }
      }
    ]
  }
}
```

### Fields

- `version` — document format version
- `content` — document payload
- `view` — view mode identifier
- `items` — root items
- `children` — nested items
- `value` — item payload
- `options` — flags bitmask
- `text` — item text
- `note` — optional note
- `uuid` — unique item identifier
- `iconName` — icon identifier
- `tintColor` — icon color identifier
