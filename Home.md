# Prebyte CLI Wiki

[Prebyte](https://github.com/Coditary/Prebyte) is the command-line tool for the Prebyte templating engine. It renders `.pbt` templates, manages settings and profiles, and packages releases.

The template language, builtins, Lua, rules, and embed APIs are documented in the **[prebyte-engine wiki](https://github.com/Coditary/prebyte-engine/wiki)**.

## Pages

1. [Installation](Installation)
2. [CLI](CLI)

## Quick start

```bash
prebyte input.txt
prebyte input.txt -o output.txt -Dname=Ada
cat input.txt | prebyte
```

```txt
Hello {{ name }}
```

```bash
prebyte greeting.pbt -Dgreeting=World
```

## Where to read next

| Topic | Wiki |
| --- | --- |
| Commands, flags, profiles | [CLI](CLI) |
| Build from source, Docker, releases | [Installation](Installation) |
| Template syntax, Lua, builtins | [prebyte-engine wiki](https://github.com/Coditary/prebyte-engine/wiki) |
| C++ / C embed APIs | [prebyte-engine C++ API](https://github.com/Coditary/prebyte-engine/wiki/C++-API) |
