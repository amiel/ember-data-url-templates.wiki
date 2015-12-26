Url templates are compiled with [geraintluff/uri-templates](https://github.com/geraintluff/uri-templates), which fully implements [RFC 6570](http://tools.ietf.org/html/rfc6570) level 4.

## Overview

Url templates use variable expansion using single curly braces (ie `{variable}`).
Certain prefixes alter the way variables are expanded.

### Prefixes

* `+` - [Reserved Expansion](#reserved-expansion)
* `/` - [Path Segments](#path-segments)
* `?` - [Query Expansion](#query-expansion)
* `&` - [Query Continuation](#query-continuation)
* `#` - [Fragment Expansion](#other-options)
* `.` - [Label Expansion](#other-options)
* `;` - [Path-style Parameters](#other-options)

### Mofidiers

* `:` - The [Prefix Modifier](http://tools.ietf.org/html/rfc6570#section-2.4.1) limits the number of characters
  expanded, like truncate.
* `*` - The [Explode Modifier](http://tools.ietf.org/html/rfc6570#section-2.4.2) indicates
  that each member in a collection is to be expanded as a separate value.

## Examples

The following examples use the following inputs to demonstrate how different inputs are expanded.

```json
{
  "undef": undefined,
  "id": 123,
  "key": "abcdef",
  "string": "Hello World!",
  "path": "/foo/bar",
  "host": "http://example.com",
  "list": ["red", "green", "blue"],
  "list[]": ["magenta", "cyan", "yellow"],
  "object": { "category": "featured", "enabled": true },
}
```

### String Expansion

| Expression     | Expansion                        |
| -------------- | -------------------------------- |
| `{string}`     | `Hello%20World%21`               |
| `{string:6}`   | `Hello%20`                       |
| `/photos/{id}` | `/photos/123`                    |
| `{path}`       | `%2Ffoo%2Fbar`                   |
| `{host}`       | `http%3A%2F%2Fexample.com`       |
| `{list}`       | `red,green,blue`                 |
| `{object}`     | `category,featured,enabled,true` |
| `{object*}`    | `category=featured,enabled=true` |

### Reserved Expansion

| Expression  | Expansion             |
| ----------- | --------------------- |
| `{+string}` | `Hello World!`        |
| `{+path}`   | `/foo/bar`            |
| `{+host}`   | `http://example.com`  |

### Path Segments

| Expression  | Expansion           |
| ----------- | ------------------- |
| `{/string}` | `/Hello%20World%21` |
| `{/undef}`  | ` ` (empty string)  |
| `{/list}`   | `/red,green,blue`   |
| `{/list*}`  | `/red/green/blue`   |
| `{/key,id}` | `/abcdef/123`       |

### Query Expansion

| Expression      | Expansion                                    |
| --------------- | -------------------------------------------- |
| `{?undef}`      | ` ` (empty string)                           |
| `{?key,id}`     | `?key=abcdef&id=123`                         |
| `{?list}`       | `?red,green,blue`                            |
| `{?list*}`      | `?v=red&v=green&v=blue`                      |
| `{?list[]*}`    | `?list[]=magenta&list[]=cyan&list[]=yellow`  |
| `{?object}`      | `?category,featured,enabled,true`            |
| `{?object*}`     | `?category=featured&enabled=true`            |
| `{?object*,key}` | `?category=featured&enabled=true&key=abcdef` |

### Query Continuation

| Expression      | Expansion                                    |
| --------------- | -------------------------------------------- |
| `{&undef}`      | ` ` (empty string)                           |
| `{&key,id}`     | `&key=abcdef&id=123`                         |
| `{?key}{&id}`   | `?key=abcdef&id=123`                         |
| `{&list*}`      | `&v=red&v=green&v=blue`                      |
| `{&list[]*}`    | `&list[]=magenta&list[]=cyan&list[]=yellow`  |
| `{&object*}`     | `&category=featured&enabled=true`            |
| `{&object*,key}` | `&category=featured&enabled=true&key=abcdef` |


### Other Options

URI Templates are extremely powerful and not fully documented here.

To learn about all of the possibilities, check out [the RFC](http://tools.ietf.org/html/rfc6570).
