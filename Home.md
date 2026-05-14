# Prebyte Wiki

Prebyte is text templating CLI and C++ library with includes, control flow, Lua opt-in, compiled templates, builtins, and user-defined functions.

## Pages

1. [CLI](CLI)
2. [Template Syntax](Template-Syntax)
3. [Builtins](Builtins)
4. [Functions](Functions)
5. [Lua](Lua)
6. [Rules and Settings](Rules-and-Settings)
7. [C++ API](C++-API)
8. [Architecture](Architecture)
9. [Examples](Examples)

## Quick Example

```txt
{{ fn greet(name) }}Hello {{ name }} from {{ __OS__ }}{{ endfn }}
{{ greet("Ada") }}
```
