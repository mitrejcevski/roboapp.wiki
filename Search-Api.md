# Find Matches Containing Keyword

Get a list of values where the keyword is contained partly or fully.

**URL** : `/search`

**Method** : `GET`

**Params** : `keyword`

**Example** : `/search?keyword=dev`

## Success Response

**Code** : `200`

#### Matches found
```json
[
    "device",
    "developer",
    "development"
]
```

#### No matches found
```json
[]
```

## Error response

**Code** : `4xx`

**Message** : `Bad query`