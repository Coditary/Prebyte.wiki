# Examples

## Greeting

```txt
Hello {{ name }}
```

## Include + Conditional

```txt
{{ include "partials/header" }}
{{ if enabled }}Enabled{{ else }}Disabled{{ endif }}
```

## Loop

```txt
{{ for item in items }}{{ loop.index }}={{ item }};{{ else }}empty{{ endfor }}
```

## Native Function

```txt
{{ fn greet(name) }}Hello {{ name }}{{ endfn }}
{{ greet("Ada") }}
```

## Lua Function

```txt
{{ fn users() lua:block }}
return { { name = "Ada" }, { name = "Grace" } }
{{ endfn }}

{{ for user in users() }}{{ user.name }};{{ endfor }}
```

## Builtins

```txt
{{ __DATE__ }}
{{ __FILENAME__ }}
{{ __UUID__ }}
```
